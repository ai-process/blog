---
layout: post
title: "GCRA rate limits in one Redis script"
date: 2026-12-10 07:00:00 +0000
reading_time: 6
tags:
  - golang
  - redis
  - rate-limiting
  - ktms
description: "How Keystone limits LLM calls per minute per key and per user across replicas: GCRA with one stored number per client, both limits checked before either is written, Redis as the clock, and what the caller gets back."
---

Keystone. The Model Switchboard. (KTMS) limits how many calls a minute a client key, and each end
user behind it, may send to each model. The limit has to hold across every replica of the gateway,
so it lives in Redis. And it runs on every attempt in a fallback chain, so it has to be one round
trip.

This post shows the algorithm we picked, GCRA, the script that runs it, and what a refused caller
sees. The code is in
[`internal/throttle/throttle.go`](https://github.com/ai-process/ktms/blob/main/internal/throttle/throttle.go).

---

## Why not a fixed window or a log

A fixed window counts calls per calendar minute. It's one `INCR`, and it lets a client send its
whole allowance at 10:00:59 and again at 10:01:00: twice the rate within two seconds. A sliding log
fixes that by storing a timestamp per call, which costs memory proportional to the rate, per client.

The Generic Cell Rate Algorithm, which comes from ATM networks, stores one number per client: the
theoretical arrival time (TAT) of the next call if the client sent at exactly the allowed rate.

- The emission interval is `60000 / rpm` milliseconds. At 60 rpm, one call a second.
- A call at time `now` is allowed if `TAT − now` is within the burst tolerance,
  `burst × interval`.
- An allowed call moves the TAT one interval forward, starting from `now` if the TAT is in the past.

No counters to reset, no windows to align, and an idle client's state can simply expire.

## The script

The core, per key:

```lua
local emission_interval = math.floor(60000 / rate)
if emission_interval < 1 then
    emission_interval = 1
end
local burst_tolerance = burst * emission_interval
local tat = redis.call('GET', key)
if not tat then
    tat = now
else
    tat = tonumber(tat)
    if tat < now then
        tat = now
    end
end
if (tat - now) > burst_tolerance then
    return false, nil, nil
end
local new_tat = tat + emission_interval
local ttl_ms = new_tat - now + 60000
```

![GCRA: one number per client, when the next call is allowed](/assets/posts/gcra-rate-limits/11-gcra.png)

Three details took longer than the algorithm.

**Both limits are checked before either is written.** A call may fall under the model's per-key
limit and a per-user limit set with `SetUserRateLimit`. The script runs `check_gcra` for the key,
then for the user, and only when both pass does it `SET` both new TATs. A call refused by the user
limit doesn't spend the key's allowance. Without that, one user hitting their own limit would slowly
starve every other user of the same key. `TestAllowRPMAtomicUserRejectDoesNotChargeKey` checks
exactly this: after `u_blocked` is refused, `u_other` on the same key still gets through.

**The clock is Redis, not Go.** In production the Go side passes `0` for `now`, and the script reads
the time from Redis:

```lua
local now = tonumber(ARGV[1])
if not now or now <= 0 then
    local time_res = redis.call('TIME')
    now = tonumber(time_res[1]) * 1000 + math.floor(tonumber(time_res[2]) / 1000)
end
```

Every replica now agrees on the time, however far their own clocks drift. Tests inject a fixed
`now` through the same argument. Redis 5 and later replicate a script's effects rather than the
script itself, which is what allows a write after a non-deterministic command like `TIME`.

**State expires on its own.** Each TAT is stored with a TTL of one minute past its own value. An
idle key costs nothing after that, and there is no cleanup job.

## Burst

`rpm_burst` sets how many calls may arrive back to back above the steady rate:

```yaml
models:
  - {id: gpt-4o, vendor: openai, rpm: 60, rpm_burst: 10}
user_rate_limits:
  - {user_id: "*", model_id: gpt-4o, rpm: 30}
```

`0` means the default of `rpm − 1`, a negative value disables burst
([`internal/proxydb/models.go`](https://github.com/ai-process/ktms/blob/main/internal/proxydb/models.go)).
With the default and 60 rpm, a fresh client can send 60 calls at once, then one a second.

Be clear about what that default buys. GCRA never allows two full bursts back to back, which is the
fixed window's failure. But a client that was idle can take its burst and then the steady rate, so
in the first minute after a quiet spell it gets up to 119 calls at 60 rpm, not 60. If you need a
strict cap on any sliding minute, lower `rpm_burst`; with burst disabled, calls are spaced exactly
one interval apart.

One more small thing: the interval is `math.floor(60000 / rate)` milliseconds, so for rates that
don't divide 60,000 evenly the limiter is a hair more generous than the configured rpm.

## What a refused caller gets

A model that is rate-limited is skipped, and the router tries the next model in the chain
([`internal/router/execute.go`](https://github.com/ai-process/ktms/blob/main/internal/router/execute.go)).
Often the caller never sees a refusal at all: a cheaper model answered instead, and
[the response says which one](/2026/11/26/which-model-answered/).

Only when every model in the chain is throttled does the call fail, with `RESOURCE_EXHAUSTED
throttled:rpm` over gRPC. The OpenAI-compatible HTTP API maps it to:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 1

{"error":{"code":"throttled:rpm","message":"throttled:rpm","param":null,"type":"rate_limit_error"}}
```

The per-model script answers only yes or no, so `Retry-After` is a fixed 1 second hint
([`internal/server/openai.go`](https://github.com/ai-process/ktms/blob/main/internal/server/openai.go)).
That's a deliberate trade: this path is mostly a signal to move down the chain, not a wait.

A key's own policy limits, `rpm_limit` and `tpm_limit` over all models, use a second GCRA script in
[`internal/throttle/keylimit.go`](https://github.com/ai-process/ktms/blob/main/internal/throttle/keylimit.go)
that also returns how long until the call would fit. Those refusals, `throttled:key_rpm` and
`throttled:key_tpm`, carry that wait as `Retry-After`. A single call larger than a minute of the
key's tokens can never fit, so it gets `400 request_too_large` instead of a 429 that would only be
retried.

The same rule applies to tokens there: the TPM limiter books the estimate before the call and
settles the real count after, the way spend caps do with money.

## When Redis fails

The limiter fails open:

```go
res, err := gcraScript.Run(ctx, t.client, keys, args...).Int()
if err != nil {
	observability.DependencyErrorsTotal.WithLabelValues("redis", "rpm").Inc()
	redisguard.Log(err).Err(err).Strs("keys", keys).Msg("throttle: gcra check failed, allowing (fail-open)")
	return true
}
```

Ten minutes without rate limits beats ten minutes of refusing every call. The failure isn't silent:
alert on `ktms_dependency_errors_total{dependency="redis",operation="rpm"}`. Refusals themselves are
counted in `ktms_throttled_total{reason="rpm"}`, which is exported at 0 from startup so an
`increase()` alert also catches the first refusal after a restart.

The keys carry no Redis Cluster hash tag, so this layout assumes one Redis primary: a multi-key
script under Cluster would need both keys in the same slot.

## Try it

Set `rpm: 2` on a model, point a loop at it, and watch the third call within a second fall through
to the next model in the chain, or come back as a 429 if the chain has only one. Every knob is in
the [limits table](https://github.com/ai-process/ktms/blob/main/docs/concepts.md#limits) and the
[config file reference](https://github.com/ai-process/ktms/blob/main/docs/configuration.md#configuration-as-a-file).
