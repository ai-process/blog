---
layout: post
title: "A Postgres transaction after an error is dead: idempotent inserts in Go"
date: 2026-11-30 07:00:00 +0000
reading_time: 6
tags:
  - go
  - postgres
  - idempotency
  - ktms
description: "Why you can't recover from a unique violation inside the same Postgres transaction, and the three rules Keystone's batch store follows instead: ON CONFLICT DO NOTHING with a rows check, state guards on every UPDATE, and side effects only after COMMIT."
---

![After an error, the transaction is dead](/assets/posts/postgres-failed-transaction/12-postgres.png)

**In Postgres, a transaction that hit an error is finished.** Not rolled back yet, but unusable.
Every statement you send after the error fails with:

```
ERROR:  current transaction is aborted, commands ignored until end of transaction block
```

That is SQLSTATE `25P02`. The only thing the transaction will still accept is `ROLLBACK` (or
`ROLLBACK TO SAVEPOINT`, if you set one before the error).

This catches Go code that treats a database error like any other error value: check it, decide
it's fine, carry on with the same `tx`. Here is how the batch store in Keystone. The Model
Switchboard. (KTMS) handles the case where that's most tempting, an idempotent insert, and the two
rules that come with it.

---

## The problem: a client sends the same batch twice

KTMS accepts asynchronous batch jobs over gRPC (`SubmitBatch`) and sends them to a vendor's batch
API. A client may pass a `client_batch_id`. Sending the same batch again with the same id must
return the existing batch, not create a second one. Retries after a timeout make that common, not
exotic.

The database enforces it with a partial unique index
([`migrations/20261007120000_batch.sql`](https://github.com/ai-process/ktms/blob/main/migrations/20261007120000_batch.sql)):

```sql
CREATE UNIQUE INDEX IF NOT EXISTS idx_batch_client_batch_id ON batch (api_key_id, client_batch_id)
WHERE client_batch_id IS NOT NULL AND client_batch_id != '';
```

## The tempting version

```go
// Don't do this.
_, err := tx.Exec(ctx, `INSERT INTO batch (...) VALUES (...)`, ...)
var pgErr *pgconn.PgError
if errors.As(err, &pgErr) && pgErr.Code == "23505" {
	return getByClientBatchID(ctx, tx, keyID, clientID) // fails: 25P02
}
```

It reads well. The insert hit a unique violation (`23505`), so the batch exists; fetch it and
return it. But the `SELECT` runs on the aborted transaction and fails with `25P02`, and the client
gets an error for a perfectly valid retry.

A mock database won't catch this. It will happily answer a query on a transaction that a real
Postgres would refuse.

## Rule 1: don't make the error, and if you do, leave the transaction

Here is the real code, trimmed
([`internal/proxydb/batch.go`](https://github.com/ai-process/ktms/blob/main/internal/proxydb/batch.go)):

```go
tag, err := tx.Exec(ctx, `INSERT INTO batch (id, client_batch_id, api_key_id, ...)
	 VALUES ($1, $2, $3, ...)
	 ON CONFLICT (api_key_id, client_batch_id) WHERE client_batch_id IS NOT NULL AND client_batch_id != '' DO NOTHING`,
	b.ID, b.ClientBatchID, b.APIKeyID, ...)
if err != nil {
	_ = tx.Rollback(ctx)
	var pgErr *pgconn.PgError
	if errors.As(err, &pgErr) && pgErr.Code == "23505" && b.ClientBatchID != "" {
		existing, getErr := d.GetBatchByClientBatchID(ctx, b.APIKeyID, b.ClientBatchID)
		if getErr == nil {
			return existing, nil
		}
	}
	return nil, fmt.Errorf("insert batch: %w", err)
}
if tag.RowsAffected() == 0 && b.ClientBatchID != "" {
	_ = tx.Rollback(ctx)
	existing, getErr := d.GetBatchByClientBatchID(ctx, b.APIKeyID, b.ClientBatchID)
	if getErr == nil {
		return existing, nil
	}
	return nil, fmt.Errorf("batch insert conflict, but failed to fetch existing batch: %w", getErr)
}
```

Three things are going on.

**`ON CONFLICT ... DO NOTHING` turns the conflict into a non-error.** The insert succeeds and
affects zero rows. The transaction stays healthy, so there is nothing to recover from. The conflict
target repeats the index predicate, which is how Postgres picks a partial unique index as the
arbiter.

**`RowsAffected() == 0` is the signal.** It means another request already inserted that
`(api_key_id, client_batch_id)`. Under concurrent inserts, Postgres makes the second insert wait for
the first transaction; if the first commits, the second does nothing.

**The existing row is read through the pool, not the transaction.** `GetBatchByClientBatchID` uses
`d.pool`, after an explicit rollback. That's deliberate even on the `RowsAffected` path, where the
transaction is still usable: this request isn't going to insert anything, so there's no reason to
keep its transaction open.

The `23505` branch stays as a second line of defence. `ON CONFLICT` only absorbs conflicts on its
arbiter index; a unique violation anywhere else is still an error. When one happens, the code does
what the tempting version should have done: roll back first, then read through the pool.

One more detail: `CreateBatch` also looks the batch up inside the transaction **before** the
insert. That is safe. A `SELECT` that finds nothing isn't an error in Postgres (`pgx.ErrNoRows` is
the driver's, not the server's), so the transaction is still clean when the insert runs.

## Rule 2: every state change says which states it may leave

A batch is `PENDING`, then `RUNNING`, and ends `SUCCEEDED`, `FAILED`, `CANCELLED` or `EXPIRED`. A
poller moves it along. Every transition is guarded in SQL and checked in Go:

```go
tag, err := tx.Exec(ctx,
	`UPDATE batch
	 SET state = $1, done_count = $2, failed_count = $3, completed_at = $4, leased_until = NULL
	 WHERE id = $5 AND state IN ('PENDING', 'RUNNING')`,
	finalState, doneCount, failedCount, completedAt, id)
if err != nil {
	return fmt.Errorf("update batch final state: %w", err)
}
if tag.RowsAffected() == 0 {
	return ErrNotFound
}
```

The same `AND state IN ('PENDING', 'RUNNING')` is on `UpdateBatchRunning` and `ExpireBatch`. A
finished batch can never move again, whatever two pollers or a late vendor status try. Pollers
lease work with `FOR UPDATE SKIP LOCKED`, which keeps two replicas off the same batch most of the
time. The state guard covers the rest, at no extra cost.

## Rule 3: side effects only after COMMIT

When a batch finishes, KTMS writes the final state and item results, then emits usage events and
charges the daily token budget. The order matters
([`internal/batch/poller.go`](https://github.com/ai-process/ktms/blob/main/internal/batch/poller.go)):

```go
// Commit DB state before external effects so failures don't record usage twice
if err := p.db.CompleteBatch(ctx, b.ID, finalState, doneCount, failedCount, completedAt, itemsToUpdate); err != nil {
	return err
}
for _, u := range usageQueue {
	p.emitUsage(b, m, u.customID, u.usage, u.status, u.errReason)
}
```

A rollback can't un-send a usage event or un-charge a budget. If the commit fails, nothing outside
the database has happened, and the next poll tries again. If the commit succeeds, the state guard
from rule 2 makes sure the next poll can't complete the batch a second time.

The same idea works in the other direction. The vendor job is created before the database row, so
when `CreateBatch` fails or loses the idempotency race, the gRPC handler cancels the vendor job it
just created instead of leaving an orphan that someone gets billed for.

## Test it against a real Postgres

[`TestBatchCreate_ConcurrentIdempotentInsert`](https://github.com/ai-process/ktms/blob/main/internal/proxydb/batch_test.go)
starts 10 goroutines that call `CreateBatch` with the same `client_batch_id` and fails unless all
of them get the same batch ID back, without an error. It runs against Postgres 17 in CI, where
`REQUIRE_DB` turns a missing database into a failure instead of a skip.

## The rules, as we keep them

These three rules are written in
[`AGENTS.md`](https://github.com/ai-process/ktms/blob/main/AGENTS.md) in the KTMS repository,
because they came out of code review and are easy to break in a refactor:

1. Never run another query on a `tx` that returned an error. Use `ON CONFLICT DO NOTHING`, a
   savepoint, or roll back and use the pool.
2. Every `UPDATE` that changes state has `AND state IN (...)`, and the code checks rows affected.
3. Usage events, budget charges and anything external happen after the commit.

If you prefer savepoints: in pgx v5, calling `Begin` on a `pgx.Tx` creates a savepoint, and
rolling that inner transaction back makes the outer one usable again. It costs a round trip per
savepoint. For a plain idempotent insert, `ON CONFLICT` does the same job in one statement.
