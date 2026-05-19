---
name: postgres-migration-safety
description: "Use this skill whenever Postgres schema migrations, DDL statements, or ALTER TABLE operations come up — reviewing them, writing them, debugging slow or stuck ones, or planning rollouts to production. Trigger phrases include 'migration', 'ALTER TABLE', 'ADD COLUMN', 'CREATE INDEX', 'NOT NULL', 'foreign key', 'schema change', 'is this safe to run', 'zero-downtime', 'lock timeout', or any mention of Rails/Django/sqlc/Alembic/Flyway migrations against Postgres. Also use when the user pastes a .sql file or migration file and asks for review, even if they don't say the word 'safe'. Do NOT use for general SQL query optimization, application-level Postgres usage, or non-Postgres databases."
---

# Postgres Migration Safety

A guide for reviewing and writing Postgres schema migrations that won't take down production.

## Overview

Most outages caused by migrations come from a small set of operations that take strong locks (`ACCESS EXCLUSIVE`) and hold them for a long time — either because they rewrite the table, scan the whole table, or queue behind a long-running query. This skill catalogs the dangerous operations, the safe alternatives, and the operational safeguards (`lock_timeout`, retry loops) that turn a risky migration into a boring one.

**Default Postgres version assumption:** 13+. Where a behavior changed in a specific version, it's called out inline.

## How to use this skill

When the user pastes a migration or asks about one:

1. **Identify each DDL statement** and what lock it takes (use the matrix below).
2. **Flag the dangerous ones** — table rewrites, full table scans under `ACCESS EXCLUSIVE`, missing `CONCURRENTLY`, missing `NOT VALID`.
3. **Propose a safer rewrite** using the patterns in this doc. Always show the rewritten SQL, not just a description.
4. **Recommend operational safeguards**: `SET lock_timeout`, retry-with-backoff, batched backfills.
5. **Call out lock-queue risk** even on cheap operations — a `ACCESS EXCLUSIVE` lock waiting behind a long query blocks everything else in the queue.
6. **Check for replication/CDC implications** if the table is published or feeds a downstream system.
7. **Load a framework reference if relevant.** See the next section.

## Framework-specific references

The advice below is generic Postgres. The mechanics of *applying* a migration safely depend on the framework — what wraps statements in transactions, how to set `lock_timeout`, how to recover from a half-applied migration. When the user is using one of these, read the matching reference file before answering:

- **golang-migrate** — `references/golang-migrate.md`. Triggers: mention of `migrate up`/`migrate force`, `*.up.sql`/`*.down.sql` files, the `schema_migrations` table, `x-multi-statement`, "dirty database", or `postgres://...?` connection URLs with `x-` options.

## Tooling

A linter is included at `scripts/lint_migration.py` that flags the patterns in this doc using `pglast` for AST-based parsing (not regex). When reviewing a multi-statement migration file, consider running it as a cross-check:

```bash
python3 scripts/lint_migration.py path/to/migration.up.sql
# or
cat migration.sql | python3 scripts/lint_migration.py --stdin
```

See `scripts/README.md` for pre-commit and CI integration, and the full rule list.

## The dangerous-operations matrix

| Operation | Lock | Why it hurts | Safe alternative |
|---|---|---|---|
| `ADD COLUMN ... NOT NULL` (no DEFAULT) | ACCESS EXCLUSIVE | Table rewrite (pre-PG11) or scan to verify | Add nullable → backfill → add CHECK NOT VALID → VALIDATE → SET NOT NULL using the CHECK proof (PG12+) |
| `ADD COLUMN ... DEFAULT <volatile>` | ACCESS EXCLUSIVE | Full table rewrite | Add nullable column, backfill in batches |
| `ADD COLUMN ... DEFAULT <constant>` | ACCESS EXCLUSIVE (brief) | None on PG 11+ (metadata-only) | Safe as-is on PG 11+ |
| `ALTER COLUMN ... TYPE ...` | ACCESS EXCLUSIVE | Usually rewrites the table; always rewrites indexes | Add new column, dual-write, backfill, swap |
| `ALTER COLUMN ... SET NOT NULL` | ACCESS EXCLUSIVE | Full table scan to verify | PG 12+: add `CHECK (col IS NOT NULL) NOT VALID`, `VALIDATE CONSTRAINT`, then `SET NOT NULL` uses the proof and skips the scan |
| `CREATE INDEX` (no CONCURRENTLY) | SHARE | Blocks writes for the duration | `CREATE INDEX CONCURRENTLY` |
| `DROP INDEX` (no CONCURRENTLY) | ACCESS EXCLUSIVE | Brief but blocks behind lock queue | `DROP INDEX CONCURRENTLY` |
| `ADD CONSTRAINT ... CHECK (...)` | ACCESS EXCLUSIVE | Full table scan | Add `NOT VALID`, then `VALIDATE CONSTRAINT` (only SHARE UPDATE EXCLUSIVE) |
| `ADD FOREIGN KEY` | ACCESS EXCLUSIVE on both tables | Scan to verify | Add `NOT VALID`, then `VALIDATE CONSTRAINT` |
| `ADD COLUMN ... PRIMARY KEY` | ACCESS EXCLUSIVE | Rewrite + scan | Add column, backfill, create unique index CONCURRENTLY, then `ADD CONSTRAINT ... PRIMARY KEY USING INDEX` |
| Renaming column/table | ACCESS EXCLUSIVE (brief) | Application breakage, not lock | Expand/contract: add new, dual-write, migrate readers, drop old |
| `DROP COLUMN` | ACCESS EXCLUSIVE (brief) | Application breakage + space not reclaimed + `pg_attribute` residue | Stop reading → stop writing → drop → schedule `pg_repack` if churn-prone |
| `REINDEX` (no CONCURRENTLY) | ACCESS EXCLUSIVE | Blocks reads + writes | `REINDEX ... CONCURRENTLY` (PG 12+) |
| `ATTACH PARTITION` | SHARE UPDATE EXCLUSIVE on parent (PG12+) | Bounds-check scan on the partition; scans default partition | Pre-add a matching `CHECK NOT VALID` + `VALIDATE` on the partition before attaching |
| `DETACH PARTITION` (no CONCURRENTLY) | ACCESS EXCLUSIVE on parent + partition | Blocks all reads/writes on parent | `DETACH PARTITION CONCURRENTLY` (PG14+) |
| `ALTER TYPE foo ADD VALUE` (enum) | ACCESS EXCLUSIVE on type (brief) | Pre-PG12: cannot run inside a transaction | Safe on PG12+; on older versions, run outside the migration tx |
| Remove an enum value | N/A | Not supported by Postgres | Create new enum, swap columns, drop old |
| `ALTER TABLE ... SET TABLESPACE` | ACCESS EXCLUSIVE | Rewrites the entire table to the new tablespace | `pg_repack --tablespace` or per-index moves via `CREATE INDEX CONCURRENTLY` in the new tablespace |

## Safe patterns

### Adding a NOT NULL column with a default

**Unsafe:**
```sql
ALTER TABLE orders ADD COLUMN status text NOT NULL DEFAULT 'pending';
```
On PG 11+ a constant default is metadata-only, so this one is actually fine. But if the default is volatile (e.g. `now()`, `gen_random_uuid()`) or the column type forces a rewrite, do this instead:

**Safe (multi-step):**
```sql
-- Step 1: add as nullable
ALTER TABLE orders ADD COLUMN status text;

-- Step 2: backfill in batches (app or one-off script)
-- UPDATE orders SET status = 'pending' WHERE status IS NULL AND id BETWEEN ? AND ?;

-- Step 3: add a CHECK constraint that proves NOT NULL, without scanning
ALTER TABLE orders ADD CONSTRAINT orders_status_not_null CHECK (status IS NOT NULL) NOT VALID;

-- Step 4: validate the constraint (acquires SHARE UPDATE EXCLUSIVE, not ACCESS EXCLUSIVE)
ALTER TABLE orders VALIDATE CONSTRAINT orders_status_not_null;

-- Step 5 (PG 12+): SET NOT NULL uses the validated CHECK as proof, no scan
ALTER TABLE orders ALTER COLUMN status SET NOT NULL;

-- Step 6: drop the redundant CHECK
ALTER TABLE orders DROP CONSTRAINT orders_status_not_null;
```

### Adding an index

```sql
-- Always
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders(user_id);

-- If it fails (e.g. unique violation), the index is left INVALID:
-- DROP it and retry, don't just rerun
DROP INDEX CONCURRENTLY IF EXISTS idx_orders_user_id;
```
`CONCURRENTLY` cannot run inside a transaction block. Most migration frameworks need a flag to disable the implicit transaction (Rails: `disable_ddl_transaction!`; Alembic: `op.execute` with autocommit; sqlc/golang-migrate: `-- migrate:up notransaction`).

### Adding a foreign key

```sql
-- Two-step: add invalid, then validate
ALTER TABLE orders
  ADD CONSTRAINT fk_orders_user
  FOREIGN KEY (user_id) REFERENCES users(id)
  NOT VALID;

ALTER TABLE orders VALIDATE CONSTRAINT fk_orders_user;
```
`NOT VALID` only locks briefly; `VALIDATE CONSTRAINT` takes `SHARE UPDATE EXCLUSIVE` (allows reads and writes, blocks other schema changes).

### Changing a column type

This almost always needs expand/contract:

```sql
-- Expand
ALTER TABLE orders ADD COLUMN total_v2 numeric(12,2);
-- Backfill in batches, dual-write from the app

-- Contract (separate migration, after dual-write is in prod and stable)
ALTER TABLE orders DROP COLUMN total;
ALTER TABLE orders RENAME COLUMN total_v2 TO total;
```

### Renaming a column (the right way)

Renaming is fast at the DB level but breaks any running app code referencing the old name. The safe approach:
1. Add the new column.
2. Backfill + write to both.
3. Switch reads to the new column (deploy).
4. Stop writing the old column (deploy).
5. Drop the old column.

### Attaching a partition without the bounds-check scan

By default, `ATTACH PARTITION` scans the partition to confirm every row matches the bounds. Avoid the scan by pre-proving the bounds with a `CHECK` constraint:

```sql
-- Step 1: create the new partition as a standalone table
CREATE TABLE measurements_2026_05 (LIKE measurements INCLUDING ALL);

-- Step 2: pre-load or migrate data into it

-- Step 3: add a CHECK that exactly matches the partition bounds
ALTER TABLE measurements_2026_05
  ADD CONSTRAINT pcheck CHECK (
    created_at >= '2026-05-01' AND created_at < '2026-06-01'
  ) NOT VALID;
ALTER TABLE measurements_2026_05 VALIDATE CONSTRAINT pcheck;

-- Step 4: attach — Postgres uses the validated CHECK as proof, skips the scan
ALTER TABLE measurements
  ATTACH PARTITION measurements_2026_05
  FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');

-- Step 5: drop the now-redundant CHECK
ALTER TABLE measurements_2026_05 DROP CONSTRAINT pcheck;
```

**Default partition trap:** if a default partition exists, `ATTACH` still has to scan the default to confirm no rows there belong in the new partition. On a large default, this is the slow part. Either keep the default small or move rows out before attaching.

**Indexes on partitioned tables:** `CREATE INDEX CONCURRENTLY` is not supported directly on a partitioned parent. The pattern is:
```sql
-- Build the index on each partition concurrently
CREATE INDEX CONCURRENTLY idx_p1 ON measurements_2026_05(user_id);
CREATE INDEX CONCURRENTLY idx_p2 ON measurements_2026_04(user_id);
-- Create on the parent without scanning anything
CREATE INDEX idx_parent ON ONLY measurements(user_id);
-- Attach each child index
ALTER INDEX idx_parent ATTACH PARTITION idx_p1;
ALTER INDEX idx_parent ATTACH PARTITION idx_p2;
```
Once all children are attached, the parent index becomes valid.

### Modifying an enum

```sql
-- PG12+: safe inside a transaction, brief lock on the type
ALTER TYPE order_status ADD VALUE 'returned';
ALTER TYPE order_status ADD VALUE 'refunded' BEFORE 'returned';

-- Renaming a value: metadata only
ALTER TYPE order_status RENAME VALUE 'refunded' TO 'reimbursed';
```

Removing an enum value isn't supported. To remove one, build the replacement and swap:
```sql
CREATE TYPE order_status_v2 AS ENUM ('pending', 'shipped', 'delivered');
ALTER TABLE orders
  ALTER COLUMN status TYPE order_status_v2
  USING status::text::order_status_v2;  -- this rewrites the table
DROP TYPE order_status;
ALTER TYPE order_status_v2 RENAME TO order_status;
```

The `USING ... ::text::...` cast forces a full table rewrite. On large tables, prefer a `text` column with a `CHECK` constraint or a lookup table over an enum, specifically because the can't-remove rule makes them a one-way door.

## Operational safeguards

Always set these at the start of a migration session:

```sql
SET lock_timeout = '2s';
SET statement_timeout = '60s';
```

`lock_timeout` is the critical one. Without it, an `ALTER TABLE` waiting on a long-running query will sit in the lock queue and **block every other query** that wants the same table. With `lock_timeout = '2s'`, the ALTER fails fast and you retry — far better than a cascading outage.

**Retry pattern (Rails-style pseudocode):**
```
retries = 0
while retries < 50:
    begin
        SET lock_timeout = '2s'
        ALTER TABLE orders ADD COLUMN ...
        commit
        break
    rescue LockNotAvailable
        sleep(random 1-5s)
        retries += 1
```

### Connection pooler caveats

If the app talks to Postgres through PgBouncer (or pgcat, supavisor, etc.), the pooling mode silently changes what `SET` does:

- **Session mode** — `SET lock_timeout` persists for the session. Behaves like a direct connection.
- **Transaction mode** — session-level `SET` is silently broken. The next checkout gets a different backend with default settings. Use `SET LOCAL` inside an explicit `BEGIN`/`COMMIT`, or set the timeout via `ALTER ROLE` / `ALTER DATABASE` so it's the default.
- **Statement mode** — most session features are broken, including multi-statement migrations. Don't run migrations through it.

A common failure mode: a migration runs through PgBouncer in transaction mode, the `SET lock_timeout = '2s'` doesn't carry across the connection reuse, and the subsequent `ALTER TABLE` blocks for minutes. **For one-off migrations, connect directly to Postgres**, not through the pooler.

### Batched backfill pattern

Backfills should be chunked and throttled, not one giant `UPDATE`:

```sql
-- Loop in the app, not in SQL
DO $$
DECLARE
  batch_size int := 5000;
  rows_affected int;
BEGIN
  LOOP
    WITH batch AS (
      SELECT id FROM orders
      WHERE status IS NULL
      ORDER BY id
      LIMIT batch_size
      FOR UPDATE SKIP LOCKED
    )
    UPDATE orders SET status = 'pending'
    WHERE id IN (SELECT id FROM batch);
    GET DIAGNOSTICS rows_affected = ROW_COUNT;
    EXIT WHEN rows_affected = 0;
    COMMIT;
    PERFORM pg_sleep(0.1);
  END LOOP;
END $$;
```

`FOR UPDATE SKIP LOCKED` avoids blocking concurrent writers. `pg_sleep` throttles WAL pressure. For very large tables, batch on the PK range rather than `IS NULL` to keep the scan bounded.

## Replication and CDC interactions

Schema changes have a second life if the table is published (built-in logical replication, Debezium, custom CDC, Streambed, etc.) or replicates to a downstream.

- **DDL doesn't propagate.** Adding a column on the primary doesn't show up on subscribers; you have to ALTER both sides. Tools like pglogical and pgEdge ship DDL replication helpers; vanilla logical replication does not.
- **`DROP COLUMN` can break replication.** Subscribers with `binary = true` will refuse rows whose tuple shape no longer matches. Even non-binary subscribers error if the dropped column had no default on the subscriber side. Always drop on subscribers first when running expand/contract.
- **`REPLICA IDENTITY` determines what UPDATE/DELETE events carry.** Tables without a PK or with `REPLICA IDENTITY NOTHING` produce empty old-row data — CDC consumers silently lose before-images. Check `relreplident`:
  ```sql
  SELECT relname, relreplident FROM pg_class WHERE relname = 'orders';
  -- d = default (PK), n = nothing, f = full, i = using index
  ```
- **`REPLICA IDENTITY FULL`** includes TOASTed values in the old-row image, which can explode WAL volume on wide tables. Use it deliberately; prefer `USING INDEX` with a covering unique index where possible.
- **`REPLICA IDENTITY USING INDEX`** requires the index to be unique, NOT NULL, immutable, and not partial. Create the index with `CREATE UNIQUE INDEX CONCURRENTLY` first, then `ALTER TABLE ... REPLICA IDENTITY USING INDEX`.
- **Logical decoding slot lag.** A long-running migration that produces WAL faster than subscribers can consume it can fill the slot's retention and stall the primary. Monitor `pg_replication_slots.confirmed_flush_lsn` before kicking off a large rewrite or backfill.

## What `DROP COLUMN` actually does

`DROP COLUMN` is metadata-only and fast — but the data sticks around:

- The dropped column's data sits in the heap until each row is next updated, or until `VACUUM FULL` or `pg_repack` rewrites the table.
- The column row stays in `pg_attribute` with `attisdropped = true`. **It counts toward the 1600-attribute limit.** A high-churn ETL or audit-log table that has had hundreds of columns added and dropped can hit the limit even though `\d` shows 50 visible columns.
- Statistics for the dropped column linger until the next `ANALYZE`.
- Indexes that referenced the column are dropped, but composite indexes including it are dropped entirely (not silently reshaped).

For tables with high column churn, periodically `pg_repack` or rebuild. Don't rely on autovacuum — it never rewrites heap structure.

## Diagnostic queries when a migration is stuck

```sql
-- What's blocking what (PG 9.6+)
SELECT
  blocked.pid               AS blocked_pid,
  blocked.usename           AS blocked_user,
  left(blocked.query, 80)   AS blocked_query,
  blocking.pid              AS blocking_pid,
  blocking.usename          AS blocking_user,
  blocking.state            AS blocking_state,
  left(blocking.query, 80)  AS blocking_query,
  now() - blocking.xact_start AS blocking_xact_age
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking
  ON blocking.pid = ANY(pg_blocking_pids(blocked.pid))
WHERE blocked.pid <> blocking.pid;

-- The lock queue on a specific relation
SELECT pid, mode, granted, left(query, 80) AS query
FROM pg_locks l
JOIN pg_stat_activity a USING (pid)
WHERE l.relation = 'users'::regclass
ORDER BY granted DESC, pid;

-- Long-running transactions (these are why ALTERs block)
SELECT pid, usename, state, now() - xact_start AS xact_age, left(query, 80) AS query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
  AND now() - xact_start > interval '1 minute'
ORDER BY xact_start;

-- Idle-in-transaction sessions (the classic silent killer)
SELECT pid, usename, state, now() - state_change AS idle_for, left(query, 80) AS last_query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
ORDER BY state_change;
```

**Cancel vs terminate:**
- `pg_cancel_backend(pid)` — sends `SIGINT`. The backend rolls back the current statement. Try this first.
- `pg_terminate_backend(pid)` — sends `SIGTERM`. Kills the connection entirely. Safe (Postgres is crash-safe by design) but the lock queue waiting behind that backend all wakes up at once, which can hammer the system. Use only if cancel didn't work.

## Version cliffs to remember

- **PG 11**: `ADD COLUMN ... DEFAULT <non-volatile>` no longer rewrites the table.
- **PG 12**: `ALTER COLUMN ... SET NOT NULL` can use a validated `CHECK` constraint as proof, skipping the table scan. `REINDEX CONCURRENTLY`. `ATTACH PARTITION` lowered from `ACCESS EXCLUSIVE` to `SHARE UPDATE EXCLUSIVE` on the parent. `ALTER TYPE ... ADD VALUE` can run inside a transaction.
- **PG 13**: parallel `VACUUM`. `DROP DATABASE ... WITH (FORCE)`.
- **PG 14**: `REINDEX CONCURRENTLY` supported on partitioned tables. `DETACH PARTITION CONCURRENTLY`. Logical replication can stream large in-progress transactions.
- **PG 15**: `MERGE` available, but it still takes the same locks as the underlying operations. Public schema permissions changed.
- **PG 16**: logical replication from standbys. Improved parallel query for FULL/RIGHT joins.

## When the safe rewrite is too painful

Reach for tooling instead of hand-rolling:
- **pg-osc** (Shopify): online schema change via triggers + shadow table, modeled on `gh-ost`. Good for type changes and column drops on huge tables.
- **pgroll** (Xata): declarative migrations with automatic expand/contract and view-based versioning.
- **pg_repack**: not strictly migrations, but the standard tool for rebuilding bloated tables, fixing dropped-column residue, and moving tables between tablespaces without long locks.

## What to always include in the output

When reviewing a migration, the response should have:
1. **Verdict line**: "Safe", "Risky — needs lock_timeout", or "Unsafe — will rewrite/block".
2. **The specific lock(s) taken** and why.
3. **A rewritten safe version** as runnable SQL.
4. **Operational notes**: `lock_timeout`, whether `CONCURRENTLY` requires disabling the migration framework's transaction wrapping, batching guidance.
5. **Replication/CDC callout** if the table is likely published (named like a domain entity, has a PK that downstream consumers key on, etc.) — even a one-liner pointing the user at `pg_publication_tables`.
