---
layout: post
title: "When a dependency fails: Redis, Postgres, vendors and the usage collector"
date: 2026-12-16 07:00:00 +0000
reading_time: 7
tags:
  - reliability
  - ktms
  - redis
  - postgres
  - sre
description: "What Keystone does when each of its dependencies goes down, which parts fail open and which fail closed, why spend caps are a switch, and the two metrics that tell you limits or accounting stopped."
---

![What your LLM traffic does when something breaks](/assets/posts/when-a-dependency-fails/05-resilience.gif)

An LLM gateway sits on the path of every model call, so each of its dependencies is on that path
too. Sooner or later each one fails. The question is what the gateway does in the minutes until it
comes back.

Keystone. The Model Switchboard. (KTMS) has four: Redis for counters, caches and the node pool,
Postgres for keys and configuration, the model vendors, and the usage collector
(light-tokenmeter). For each we decided in advance whether to fail open or closed, and wrote the
reason down in the operations guide, in the table
[When a dependency fails](https://github.com/ai-process/ktms/blob/main/docs/operations.md#when-a-dependency-fails). This post
goes through that table and the code behind it.

---

## The trade-off, once

**Fail closed** means: if I can't check, I refuse. Nobody gets past a limit, and every user gets an
error.

**Fail open** means: if I can't check, I let it through unchecked. Traffic keeps flowing, and for a
while nothing is counted.

Which one is right depends on what the check protects. An RPM limit protects a vendor quota; ten
minutes of uncounted traffic rarely hurts it, and ten minutes of errors for every user always
hurts. A spend cap is a promise to finance, and a retry loop can burn through it while nobody is
counting. So KTMS fails open by default and turns the decision about money into a setting.

Failing open has one real cost: it is silent. Calls succeed, so nobody notices that limits or
accounting stopped. The last section is about making it loud.

## Redis

Redis holds RPM counters, daily token budgets, spend counters, the response and semantic caches,
and the node pool.

**RPM limits and token budgets fail open.** Every Redis error in
[`internal/throttle/throttle.go`](https://github.com/ai-process/ktms/blob/main/internal/throttle/throttle.go)
logs, counts and allows: `throttle: gcra check failed, allowing (fail-open)`. The
[GCRA post](/2026/12/10/gcra-rate-limits/) covers the script those limits run in.

**Spend limits are your choice.** `SPEND_LIMITS_FAIL_MODE=open` (the default) lets calls through
unmetered; `closed` refuses calls that fall under a spend limit:

```go
if t.spendFailClosed {
	log.Error().Err(err).Msg("throttle: spend reserve failed, refusing (SPEND_LIMITS_FAIL_MODE=closed)")
	return nil, spendlimit.ReasonUnavailable // UNAVAILABLE throttled:spend_unavailable
}
```

Only calls under a spend limit are refused; keys without one keep working. The call reserves its
worst-case cost up front and settles to the actual cost afterwards. One edge case is reported
rather than repaired: if Redis fails while a reservation is being settled, the counter keeps the
estimate instead of the actual cost until its window resets.

**Caches fail open as a miss.** A failed lookup is a miss and a failed store is skipped. A cache is
an optimisation.

**The node pool fails towards the cloud.** If the pool's state can't be read, node models are
skipped and the chain falls back to the next model, usually a cloud one. A node whose state is
unknown is never assumed idle, and the vendor circuit breaker is not tripped for it, because the
model did nothing wrong. Overloading someone's laptop is worse than paying for one cloud call. The
[local nodes post](/2026/12/14/local-nodes-freetoken/) shows the fallback this joins.

**A hung Redis costs one timeout, not twelve.** Per-command timeouts multiply: one request runs
about a dozen Redis commands, and with `REDIS_TIMEOUT` at 500 ms a blackholed Redis would cost each
request seconds before every limit had failed open. A shared go-redis hook in
[`internal/redisguard/guard.go`](https://github.com/ai-process/ktms/blob/main/internal/redisguard/guard.go)
stops that:

```go
const (
	tripAfter = 3               // consecutive transport failures that open the guard
	openFor   = 2 * time.Second // then commands go through again; the next result decides
)
```

While it's open, commands fail without network IO. Throttles, caches and the node pool share the
same client and see the same state.

## Postgres

Postgres holds client keys (as hashes), vendor keys (encrypted), models, rules, limits and
batches. Routing doesn't query it per call: it serves from a snapshot reloaded every
`ROUTING_RELOAD_SECONDS`. The per-call query is the key check.

**Known keys keep working for 5 minutes.** `AUTH_STALE_IF_ERROR` (default `5m`) lets a key that
verified within that window keep working while the database is unreachable. The logic in
[`internal/apikeys/apikeys.go`](https://github.com/ai-process/ktms/blob/main/internal/apikeys/apikeys.go)
is three cases:

```go
case err == nil:
	v.stale.put(lookup, id)
case errors.Is(err, ErrUnauthenticated):
	v.stale.drop(lookup) // a revoked or unknown key never survives on the cache
case ctx.Err() != nil:
	return nil, err // the caller left; that says nothing about the store
```

Anything else is a store failure: a recently verified key is served from memory, any other key
gets `UNAVAILABLE auth_unavailable`. Revocation still applies on the first request that reaches a
live database, so only a revocation made just before an outage can lag, by at most the window.
`AUTH_STALE_IF_ERROR=0` refuses every call during an outage, if that's your policy.

Each check is bounded by `DB_TIMEOUT` (3 s), so a hung database fails calls fast instead of piling
them up. The [failed transaction post](/2026/11/30/postgres-failed-transaction/) covers another
way Postgres errors bite in Go.

**Readiness tells the truth in two steps.** `/readyz` stays 200 with `"status":"degraded"` while
cached keys can still work, then reports 503 once `AUTH_STALE_IF_ERROR` has passed since Postgres
last answered. An orchestrator doesn't pull every replica the moment the database blips.

**Batches fail closed.** Admin RPCs and batch submission return `UNAVAILABLE storage_unavailable`.
A batch whose idempotency check fails is refused rather than submitted: a duplicate batch is paid
for twice, and that is worse than a retry.

**Startup fails closed too.** Migrations must finish within `MIGRATE_TIMEOUT` (3 minutes by
default) and the first config load within 30 s, or the process exits and the orchestrator restarts
it. Without a first snapshot there is nothing to serve.

## Vendors

A vendor's 5xx or timeout is the most common failure, and the one a fallback chain exists for. A
circuit breaker per vendor and model opens after 5 consecutive failures
(`CIRCUIT_BREAKER_FAIL_THRESHOLD`) and rejects calls without network IO, so the next model in the
chain answers. A `Retry-After` up to 1 s is waited out on the same model; a longer one pauses that
model, capped by `VENDOR_COOLDOWN_MAX` (5 minutes by default).

The vendor SDKs' own retries are turned off (`option.WithMaxRetries(0)`), and the router makes at
most 2 attempts per model for retryable errors. Layers that each retry multiply: three attempts in
the SDK times two in the router would be six calls to a vendor that is already struggling.

## The usage collector

Every call produces a usage event for light-tokenmeter. Requests never wait for it. Events go into
an in-memory queue of 10,000 and one sender ships them in batches of up to 500
([`internal/usagereport/client.go`](https://github.com/ai-process/ktms/blob/main/internal/usagereport/client.go)).
While the collector is down, the sender retries with backoff up to 30 s; event IDs make the retries
safe, because the collector drops duplicates. Events the collector refuses are dropped one at a
time, not with their batch, and shutdown flushes for up to 5 s.

If the outage outlasts the queue, new events are dropped and counted. That is the deliberate
trade: accounting must not slow down or block traffic.

## Make fail open loud

![Failure behaviour, by dependency](/assets/posts/when-a-dependency-fails/02-failures.png)

Every failed call to a dependency is counted in
`ktms_dependency_errors_total{dependency,operation}`, with `redis`, `postgres`, `usage_collector`,
`keyring` and `mcp` as dependencies. Lost usage events are counted in
`ktms_usage_events_dropped_total{reason}`. Two alerts from the operations guide matter most:

```yaml
- alert: KTMSDependencyErrors
  expr: sum by (dependency) (rate(ktms_dependency_errors_total[5m])) > 0
  for: 5m
- alert: KTMSUsageEventsDropped
  expr: sum by (reason) (increase(ktms_usage_events_dropped_total[15m])) > 0
```

With Redis and the collector failing open, calls keep succeeding, and these two metrics are the
only signal that limits or accounting stopped. The `throttled` and `usage_events_dropped` reasons
are exported at 0 from startup, so `increase()` catches the first event after a restart. Probe
`/readyz` as well: it goes to `degraded`, then 503, during a Postgres outage.

None of this needs a restart. The Redis pool, the Postgres pool and the collector connection
reconnect by themselves.

The one setting worth deciding before an outage, not during it, is `SPEND_LIMITS_FAIL_MODE`. Ask
whoever owns the budget which they'd rather explain: an hour of refused calls, or an hour of
unmetered spend.
