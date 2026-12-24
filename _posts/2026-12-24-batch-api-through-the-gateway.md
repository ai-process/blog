---
layout: post
title: "Half price, a day late: vendor Batch APIs through Keystone"
date: 2026-12-24 07:00:00 +0000
reading_time: 6
tags:
  - batch
  - ktms
  - cost
  - postgres
description: "How Keystone submits work to a vendor Batch API, tracks the job through its states, prices each item at the batch rate and attributes it, and where spend caps behave differently for batches than for interactive calls."
---

![Spend caps and batch](/assets/posts/batch-api-through-the-gateway/04-spend-and-batch.gif)

A lot of LLM work doesn't need an answer in two seconds. Enriching a product catalog, backfilling
summaries, re-labelling a dataset: it needs an answer by tomorrow, at the lowest price. Vendor
Batch APIs sell exactly that, at about half the price, with results within a day.

Calling a Batch API directly means a second integration next to your interactive one: another
upload format, another job id to poll, another place where spend escapes your caps and reports.
Keystone. The Model Switchboard. (KTMS) puts batches behind the same key, rules, prices and usage
events as everything else. This post follows a batch from submission to the last usage event.

---

## Submitting

A batch is a list of ordinary `GenerateTextRequest`s, each with a `custom_id`, plus one set of needs and
one set of attributes for the whole batch:

```bash
grpcurl -plaintext -H "authorization: Bearer ktms_<key>" -d '{
  "needs": {"general": "basic"},
  "attributes": {"task": "catalog_enrichment"},
  "client_batch_id": "job-2026-10-07-001",
  "items": [
    {"custom_id": "item-1", "request": {
      "messages": [{"role": "MESSAGE_ROLE_USER", "text": "Extract attributes from product 1"}],
      "response_schema": {"type": "object", "properties": {"color": {"type": "string"}}, "required": ["color"]}}}
  ]
}' localhost:9090 ktms.v1.GatewayService/SubmitBatch
```

Before anything reaches a vendor, `SubmitBatch` checks every item: a non-empty, unique `custom_id`,
some content, valid sampling fields, and no multimodal parts, which batches don't support yet. The
item count is capped by `BATCH_MAX_ITEMS` (10,000 by default). With guardrails on, all items'
texts are screened in one pass, and with PII redaction mode on, batches are refused outright.

## Routing once

An interactive call walks its fallback chain on every request. A batch can't: once the vendor has
the job, there is nothing to fall back to. So the route is resolved once, at submission, by the
same rule match as `GenerateText`, canary weights included. Then `router.ResolveBatchModel` takes
the first model of the chain that:

* declares the `batch` capability,
* is allowed by the key's and the team's model policy,
* has a vendor key for this client,
* and whose token budgets and spend caps aren't already exhausted.

On main, the adapter that implements the batch interface is Google's, so the model that qualifies
is a Gemini model with `batch` in its capabilities. Small batches go to the Gemini Batch API
inline; above about 15 MB they are uploaded as a JSONL file first.

## Idempotency, because you will retry the submit

A network error on `SubmitBatch` leaves the client not knowing whether the vendor has the job.
Resubmitting must not create a second paid job, so a batch can carry a `client_batch_id`, unique
per client key in Postgres:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS idx_batch_client_batch_id ON batch (api_key_id, client_batch_id)
WHERE client_batch_id IS NOT NULL AND client_batch_id != '';
```

The handler looks it up before calling the vendor, and returns the existing batch if there is one.
The interesting branch is the lookup failing:

```go
if err != nil && !errors.Is(err, proxydb.ErrNotFound) {
	// Unknown is not "new": submitting now could pay the vendor for the same batch twice.
	return nil, status.Error(codes.Unavailable, "storage_unavailable")
}
```

The other order matters too. The vendor job is created first, then `CreateBatch` writes the batch
row and its items in one transaction. If that write fails, or loses a race to a concurrent submit
with the same id, Keystone cancels the vendor job it just created.

What Postgres keeps is the bookkeeping: `custom_id`, position, the response schema and, later, the
result and token counts. The prompts go to the vendor and are not stored in the gateway's database.

## The state machine

A batch row has one of six states:

```text
PENDING → RUNNING → SUCCEEDED | FAILED | CANCELLED | EXPIRED
```

Nobody pushes updates; a poller pulls them. Every `BATCH_POLL_SECONDS` (60 by default), each
replica leases up to 20 unfinished batches for five minutes:

```sql
UPDATE batch SET leased_until = NOW() + $1
WHERE id IN (
    SELECT id FROM batch
    WHERE state IN ('PENDING', 'RUNNING')
      AND (leased_until IS NULL OR leased_until < NOW())
    ORDER BY created_at ASC LIMIT $2
    FOR UPDATE SKIP LOCKED)
```

`SKIP LOCKED` lets several replicas poll at once without asking the vendor about the same batch
twice, and a replica that dies mid-poll only holds its batches until the lease runs out.

For each leased batch the poller asks the vendor for the job state. Gemini's states fold into
Keystone's: queued is `PENDING`, updating and cancelling count as `RUNNING`. While it runs, the row
gets the progress counts. When the job ends, the poller fetches all results, and one transaction
writes the final state and every item. Each update is guarded by
`WHERE state IN ('PENDING', 'RUNNING')`, so a finished batch can't be moved again.

A few details decide what a client sees:

* A batch is `FAILED` only when items failed and none succeeded. Partial success is `SUCCEEDED`
  with a non-zero `failed` count, so read the counts, not just the state.
* `CancelBatch` is a request. The row stays `RUNNING` until the vendor confirms; finished items keep
  their results and the rest fail with `batch_cancelled`.
* The vendor gives a batch 48 hours. An expired batch fails its pending items with `batch_expired`.
* Results are kept for `RESULTS_RETENTION_DAYS` (7 by default), then deleted by an hourly cleanup.

Failed items come back from `ListBatchResults` with a gRPC code and a reason:
`output_truncated`, `vendor_error`, `batch_expired` or `batch_cancelled`.

## Pricing and attribution

Every model has batch prices. Left at `0`, they default to half the regular ones:

```go
func (m *Model) BatchPriceInPerMtok() float64 {
	if m.PriceInBatchPerMtok > 0 {
		return m.PriceInBatchPerMtok
	}
	return m.PriceInPerMtok / 2.0
}
```

Cached input is priced at the cache rates scaled for batch the same way. When results arrive, the
poller emits one usage event per item, success or failure, with the batch's attributes, the org and
team of the key, `batch_id`, `custom_id`, the batch prices used and `cost_usd`. The `action_id` is
the batch's, or the first item's, so a nightly job shows up in light-tokenmeter under its own name
next to the interactive traffic of the same service.

The poller commits the final state before it sends usage events. A crash in between loses events
rather than doubling them, and the code says so: "Commit DB state before external effects so
failures don't record usage twice".

## Spend caps: checked before, charged after

Here batches differ from interactive calls, and it is worth knowing before you put a nightly job
under a tight cap.

An interactive call reserves its worst case on every applicable counter before the model is
called, in one Redis script, and settles to the actual cost afterwards. The KTMS docs describe the
mechanism under [Spend limits](https://github.com/ai-process/ktms/blob/main/docs/configuration.md#5-spend-limits-optional). A batch has no worst case
to reserve: ten thousand items, each with its own output, a day from now.

So a batch is checked at submission and charged when results arrive. The check refuses only a
counter that is already at or over its cap:

```go
if val >= tg.limit {
	return tg.reason
}
```

When the results come in, `ChargeDailyBudget` adds the tokens to the token budgets and the batch
cost to the spend counters of the key, the user and the team. RPM limits don't apply to batches at
all.

The consequence: a batch submitted with one dollar left under a daily cap is accepted, and if it
costs fifty, the counter ends up forty-nine over. Nothing is lost, since the cost is real and fully
counted, and every call or batch that hits the same counter is refused until the period resets. But a cap is a
ceiling for interactive traffic and a gate for batches. If a nightly job must never exceed a
budget, give it its own client key with its own cap, sized for the whole job, and keep it away from
the key your users' requests depend on.

## When to use it

Batch fits work where a day of latency costs nothing: backfills, enrichment, evaluation runs,
anything a cron job starts. It doesn't fit anything a user waits for, anything multimodal yet, or
anything that needs a fallback when the vendor has a bad day.

* Docs: [Batch text generation](https://github.com/ai-process/ktms/blob/main/docs/grpc-api.md#batch-text-generation),
  [Spend limits](https://github.com/ai-process/ktms/blob/main/docs/configuration.md#5-spend-limits-optional)
* Code: [`internal/grpcapi/batch.go`](https://github.com/ai-process/ktms/blob/main/internal/grpcapi/batch.go),
  [`internal/batch/poller.go`](https://github.com/ai-process/ktms/blob/main/internal/batch/poller.go),
  [`internal/proxydb/batch.go`](https://github.com/ai-process/ktms/blob/main/internal/proxydb/batch.go)
