# golang-migrate (Postgres driver) — full guide

Load this file when the user is using `golang-migrate/migrate` against Postgres — when they paste a `*.up.sql`/`*.down.sql` file, mention `migrate up`, `migrate force`, the `schema_migrations` table, or the `postgres://` / `pgx://` driver. The mechanics here are specific enough that generic Postgres advice gets the details wrong.

## Mental model

The single most important fact about golang-migrate's Postgres driver: **the entire contents of a migration file are sent to the server in one `Exec` call, which Postgres executes inside an implicit transaction**. This is not the same as "the file is wrapped in `BEGIN/COMMIT` by golang-migrate" — it's a lower-level consequence of how `lib/pq` and `pgx` send multi-statement strings. The result is the same: every statement in a migration runs inside a single transaction unless you tell the driver otherwise.

Two ways to opt out:

1. **Single-statement files**: if a migration file contains exactly one statement and that statement is one of the handful Postgres refuses to run inside a transaction (`CREATE INDEX CONCURRENTLY`, `DROP INDEX CONCURRENTLY`, `REINDEX CONCURRENTLY`, `ALTER TYPE ... ADD VALUE` pre-PG12, `VACUUM`, etc.), the driver detects this and executes the file outside a transaction. Single statement *per file*, not per migration.

2. **Multi-statement mode**: `x-multi-statement=true` in the connection URL splits the file on `;` boundaries and sends each statement as a separate `Exec`. This gives you per-statement autocommit, at the cost of losing atomicity within the file.

Pick one. They compose poorly.

Beyond the per-file transaction, golang-migrate also takes a Postgres advisory lock for the duration of any `migrate` run, so two concurrent `migrate up` calls serialize. The advisory lock timeout is the migrate-level `DefaultLockTimeout` (15s by default), which is a completely separate concept from Postgres's `lock_timeout` GUC — see the locking section below.

## File naming and directory layout

```
migrations/
├── 1715000000_create_users.up.sql
├── 1715000000_create_users.down.sql
├── 1715000060_add_users_email_index.up.sql
├── 1715000060_add_users_email_index.down.sql
└── ...
```

The version prefix can be sequential (`0001_`, `0002_`) or a Unix timestamp. Timestamps are almost always the right choice on teams with parallel branches — they avoid merge conflicts on version numbers. CLI to generate one:

```bash
migrate create -ext sql -dir migrations -seq add_users_email_index
# or with timestamp:
migrate create -ext sql -dir migrations add_users_email_index
```

`down.sql` files are mandatory in the sense that `migrate` will complain if they're missing, but for production-grade work most teams keep them as no-ops (or `SELECT 1;`) and forward-fix instead. Down migrations on a live database are usually a worse outage risk than the bug you're trying to undo.

## Connection URL options that matter for safety

```
postgres://user:pass@host:5432/db?
  sslmode=require&
  x-migrations-table=schema_migrations&
  x-statement-timeout=60000&
  x-multi-statement=true&
  x-multi-statement-max-size=10485760
```

| Option | What it does | When to set it |
|---|---|---|
| `x-statement-timeout` | Postgres `statement_timeout` in **milliseconds**, applied per Exec | Always. Bound runaway DDL. |
| `x-multi-statement` | Split file on `;` and send each statement separately | When you need CONCURRENTLY mixed with other statements (rare; usually better to split files) |
| `x-multi-statement-max-size` | Buffer size for the multi-statement splitter | Bump if files exceed default ~10MB |
| `x-migrations-table` | Override `schema_migrations` table name | Multi-schema or multi-tenant setups |
| `sslmode=require` | TLS to the database | Always in production |

`x-statement-timeout` is the closest thing golang-migrate gives you to a `lock_timeout` knob via URL, but it bounds the *total* statement wall-clock, not just the lock-acquisition wait. Use it as a backstop, not as the primary defense.

## Setting lock_timeout — three places it can live, in order of preference

**1. As a `SET` inside the migration file (best for one-off control):**
```sql
-- migrations/1715000060_add_users_email_index.up.sql
SET lock_timeout = '2s';
SET statement_timeout = '60s';

ALTER TABLE users ADD COLUMN email_verified boolean DEFAULT false;
```
This works because session-level `SET` persists for the duration of the implicit transaction the file runs in. For a single-statement CONCURRENTLY file (which runs outside a transaction), use `SET` at the session level — it persists for the connection golang-migrate is holding.

**2. As a role default (best for an environment-wide guardrail):**
```sql
-- One-time, run as superuser:
ALTER ROLE migrator SET lock_timeout = '2s';
ALTER ROLE migrator SET statement_timeout = '120s';
```
Every connection by the `migrator` role inherits these. If your CI runs migrations as a dedicated role, this is the cleanest setup — no per-file `SET` needed, no risk of a developer forgetting.

**3. As a database default (last resort):**
```sql
ALTER DATABASE production SET lock_timeout = '2s';
```
Too broad — affects every connection to the database, including application traffic. Only use if you're confident no app code needs to wait longer than the timeout.

**What does *not* work:** putting `lock_timeout=2s` in the connection URL. golang-migrate's Postgres driver does not parse arbitrary GUCs from the URL — only the `x-` options listed above are recognized.

## The CONCURRENTLY problem — concrete recipes

### Single index, single file (the simple case)

```sql
-- migrations/1715000060_add_users_email_index.up.sql
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);
```

```sql
-- migrations/1715000060_add_users_email_index.down.sql
DROP INDEX CONCURRENTLY IF EXISTS idx_users_email;
```

This works *because* the file contains exactly one statement. Adding a comment is fine. Adding a `SET` is **not** fine — the driver counts it as a second statement and wraps the whole file in a tx, then Postgres refuses.

If you want `SET lock_timeout` for this file, do it via role default (option 2 above), not inline.

### Multiple concurrent indexes — split into multiple files

```sql
-- migrations/1715000060_add_users_email_index.up.sql
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);
```
```sql
-- migrations/1715000061_add_users_created_at_index.up.sql
CREATE INDEX CONCURRENTLY idx_users_created_at ON users(created_at);
```

One CONCURRENTLY statement per file. This is the boring, reliable pattern. The alternative (`x-multi-statement=true`) works but couples the safety of every migration in the project to a URL parameter that's easy to forget in some environments and remember in others.

### CONCURRENTLY failure recovery

If `CREATE INDEX CONCURRENTLY` fails (e.g. unique constraint violation, statement_timeout), the index is left in an `INVALID` state, and the migration is marked dirty. The recovery dance:

```sql
-- 1. Drop the invalid index
DROP INDEX CONCURRENTLY IF EXISTS idx_users_email;
```
```bash
# 2. Clear the dirty flag (force to the previous version, since the failed migration didn't succeed)
migrate -path migrations -database "$DATABASE_URL" force 1715000059

# 3. Fix the underlying problem (e.g. dedupe data), then re-run
migrate -path migrations -database "$DATABASE_URL" up
```

A common mistake is `force <failed_version>` — that marks the failed migration as applied, and subsequent `migrate up` skips it. Force to the *previous* version.

## Realized safe patterns

### Pattern: add a NOT NULL column with a default (volatile or expensive)

Split across four files, deployed in two or more app rollouts:

```sql
-- migrations/1715000100_add_users_subscription_nullable.up.sql
SET lock_timeout = '2s';
ALTER TABLE users ADD COLUMN subscription boolean;
```

```sql
-- migrations/1715000101_backfill_users_subscription.up.sql
-- Backfill in batches. For very large tables, do this outside migrate
-- in a separate batched script and use this file as a no-op marker.
SET lock_timeout = '2s';
UPDATE users SET subscription = false WHERE subscription IS NULL;
```

```sql
-- migrations/1715000102_users_subscription_check_not_null.up.sql
SET lock_timeout = '2s';
ALTER TABLE users ADD CONSTRAINT users_subscription_not_null
  CHECK (subscription IS NOT NULL) NOT VALID;
ALTER TABLE users VALIDATE CONSTRAINT users_subscription_not_null;
```

```sql
-- migrations/1715000103_users_subscription_set_not_null.up.sql
SET lock_timeout = '2s';
ALTER TABLE users ALTER COLUMN subscription SET NOT NULL;
ALTER TABLE users DROP CONSTRAINT users_subscription_not_null;
```

For tables with hundreds of millions of rows, the backfill step (`1715000101`) is the danger zone — running a single `UPDATE` will bloat the table and lock for too long. Move it out of `migrate` entirely:

```go
// In a separate command, e.g. cmd/backfill_subscription/main.go
const batchSize = 5000
for {
    res, err := db.Exec(`
        WITH batch AS (
          SELECT id FROM users
          WHERE subscription IS NULL
          ORDER BY id
          LIMIT $1
          FOR UPDATE SKIP LOCKED
        )
        UPDATE users SET subscription = false
        WHERE id IN (SELECT id FROM batch)
    `, batchSize)
    n, _ := res.RowsAffected()
    if n == 0 { break }
    time.Sleep(100 * time.Millisecond)
}
```

Then `1715000101` becomes a sanity check:

```sql
-- migrations/1715000101_backfill_users_subscription.up.sql
DO $$
BEGIN
  IF EXISTS (SELECT 1 FROM users WHERE subscription IS NULL LIMIT 1) THEN
    RAISE EXCEPTION 'backfill not complete; run cmd/backfill_subscription first';
  END IF;
END $$;
```

### Pattern: add a foreign key without scanning

```sql
-- migrations/1715000200_add_orders_user_fk_not_valid.up.sql
SET lock_timeout = '2s';
ALTER TABLE orders
  ADD CONSTRAINT fk_orders_user
  FOREIGN KEY (user_id) REFERENCES users(id)
  NOT VALID;
```

```sql
-- migrations/1715000201_validate_orders_user_fk.up.sql
-- VALIDATE CONSTRAINT takes SHARE UPDATE EXCLUSIVE, allows reads + writes.
-- It can run for a while on large tables — don't fight it with a tight
-- statement_timeout. Set statement_timeout = 0 just for this file.
SET lock_timeout = '2s';
SET statement_timeout = 0;
ALTER TABLE orders VALIDATE CONSTRAINT fk_orders_user;
```

Splitting into two files lets you run the `NOT VALID` addition during peak hours (it's cheap) and schedule `VALIDATE` for an off-peak window if needed.

### Pattern: rename a column across deploys

A rename can't be a single migration — the app reads the old name while migrate runs and the new name after. The sequence is three migrations across two or three deploys:

```sql
-- migrations/1715000300_add_users_full_name.up.sql
-- Deploy N: schema changes, app still reads/writes "name"
SET lock_timeout = '2s';
ALTER TABLE users ADD COLUMN full_name text;
```

App deploy N+1: app dual-writes to both `name` and `full_name`, still reads `name`. Run a batched backfill (separately) to copy `name` → `full_name` for existing rows.

App deploy N+2: app reads `full_name`, still writes both.

```sql
-- migrations/1715000301_drop_users_name.up.sql
-- Deploy N+3 schema: app no longer references "name"
SET lock_timeout = '2s';
ALTER TABLE users DROP COLUMN name;
```

The down migrations for steps that drop a column are unrecoverable in practice — data is gone. Keep `down.sql` as `SELECT 1;` and forward-fix.

### Pattern: attach a partition without the bounds-check scan

Split into three files, but the first two can run in any order before the attach:

```sql
-- migrations/1715000400_create_measurements_partition_2026_05.up.sql
CREATE TABLE measurements_2026_05 (LIKE measurements INCLUDING ALL);
```

```sql
-- migrations/1715000401_constrain_measurements_2026_05_bounds.up.sql
SET lock_timeout = '2s';
ALTER TABLE measurements_2026_05
  ADD CONSTRAINT pcheck_2026_05 CHECK (
    created_at >= '2026-05-01' AND created_at < '2026-06-01'
  ) NOT VALID;
ALTER TABLE measurements_2026_05 VALIDATE CONSTRAINT pcheck_2026_05;
```

```sql
-- migrations/1715000402_attach_measurements_2026_05.up.sql
SET lock_timeout = '2s';
ALTER TABLE measurements
  ATTACH PARTITION measurements_2026_05
  FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
ALTER TABLE measurements_2026_05 DROP CONSTRAINT pcheck_2026_05;
```

## Multi-statement files, statement_timeout, and a footgun

When `x-multi-statement=true` is set, `statement_timeout` and `lock_timeout` set via `SET` (not `SET LOCAL`) persist across the statements in the file because they all execute on the same backend. But there's a subtle trap: if the splitter mis-parses (e.g. a `;` inside a dollar-quoted function body), you can end up with truncated statements being sent. Avoid putting `CREATE FUNCTION ... $$ ... $$;` blocks in multi-statement files; use the single-statement-per-file pattern instead, or `\;` escape if you really must.

## Dirty database recovery

When a migration fails mid-execution, `schema_migrations.dirty = true`. `migrate up` refuses to proceed:

```
error: Dirty database version 1715000060. Fix and force version.
```

Inspect:
```sql
SELECT version, dirty FROM schema_migrations;
```

Diagnose what was applied:
```sql
-- For ADD COLUMN failures
\d users
-- For CREATE INDEX failures
SELECT indexname, indexdef FROM pg_indexes WHERE indexname = 'idx_users_email';
-- INVALID indexes:
SELECT c.relname FROM pg_index i
JOIN pg_class c ON c.oid = i.indexrelid
WHERE NOT i.indisvalid;
```

Choose your fix and force:
```bash
# If the failed migration left partial state, manually undo it, then:
migrate -path migrations -database "$URL" force <PREVIOUS_VERSION>
# Now re-run, after fixing the migration file if needed
migrate -path migrations -database "$URL" up
```

**Never force forward past a failed migration without verifying the state.** Forcing to the failed version's number tells migrate "this migration succeeded," and any subsequent migration will be applied on top of partial state.

## Library usage (embedding migrations in the Go binary)

For production deploys, embed migrations into the binary using `go:embed` and apply them on startup:

```go
import (
    "embed"
    "github.com/golang-migrate/migrate/v4"
    "github.com/golang-migrate/migrate/v4/database/pgx/v5"
    "github.com/golang-migrate/migrate/v4/source/iofs"
)

//go:embed migrations/*.sql
var migrationsFS embed.FS

func runMigrations(databaseURL string) error {
    src, err := iofs.New(migrationsFS, "migrations")
    if err != nil { return err }
    m, err := migrate.NewWithSourceInstance("iofs", src, databaseURL)
    if err != nil { return err }
    defer m.Close()
    if err := m.Up(); err != nil && !errors.Is(err, migrate.ErrNoChange) {
        return err
    }
    return nil
}
```

Two operational notes:
- Running migrations on app startup is fine for small teams and small schemas. At scale, decouple: run migrations as a separate step in your deploy pipeline (a one-shot job), and have the app refuse to start if `SELECT MAX(version) FROM schema_migrations` doesn't match an expected value baked into the binary.
- `m.Close()` releases the advisory lock. Always defer it.

## Common errors

| Error | Meaning | Fix |
|---|---|---|
| `Dirty database version N. Fix and force version.` | A previous migration failed mid-way | Inspect state, manually undo if needed, `migrate force N-1`, re-run |
| `pq: CREATE INDEX CONCURRENTLY cannot run inside a transaction block` | File has multiple statements or contains a `SET` along with the CONCURRENTLY | Move to its own file with no other statements |
| `pq: canceling statement due to lock timeout` | Set `lock_timeout` triggered while waiting for ACCESS EXCLUSIVE | Retry; if persistent, find blocking query via `pg_blocking_pids` |
| `pq: canceling statement due to statement timeout` | Statement exceeded `statement_timeout` | For `VALIDATE CONSTRAINT` or `CREATE INDEX CONCURRENTLY`, raise `statement_timeout` for that file with `SET statement_timeout = 0` |
| `ErrLocked` (Go) / `pq: could not obtain lock on relation` | Another `migrate` instance is running (advisory lock held) | Wait, or find the holding session and decide whether to terminate |
| `migrate: file does not exist` | Source path wrong, or in library mode the embed FS root is mismatched | Confirm `migrations/` prefix matches the `iofs.New` second argument |

## Things to flag during review of a golang-migrate migration

When reviewing a migration in this stack specifically, beyond the generic Postgres concerns:

1. **CONCURRENTLY in a multi-statement file** — will fail at runtime. Either split into a single-statement file or enable `x-multi-statement`.
2. **No `SET lock_timeout`** at the top, and the role default isn't documented as having one set — high risk of cascading lock queue.
3. **Long-running operations with default `statement_timeout`** — `VALIDATE CONSTRAINT` on a billion-row table will time out at 60s. Either bump it for that file or move to a separate operational tool.
4. **Down migrations that touch data** — almost always wrong. They run in production during an emergency rollback; the time to think carefully is now, not at 3am.
5. **Backfills inside `migrate up`** for large tables — should be a separate batched job, with the migration acting only as a structural guard.
