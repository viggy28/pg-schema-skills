# scripts/

Tooling for enforcing the migration-safety rules from `../SKILL.md` outside of a chat session — at commit time, in CI, or from the command line.

## What's here

| File | Purpose |
|---|---|
| `lint_migration.py` | The linter. Parses `.sql` files with `pglast` (libpg_query under the hood) and flags risky patterns. |
| `.pre-commit-hooks.yaml` | Pre-commit hook definition. Lets other repos reference this skill as a hook source. |
| `github-action.yml` | Example GitHub Action workflow — lints changed migrations on every PR, annotates the diff. |

## Install

```bash
pip install 'pglast>=6.0'
```

That's the only runtime dependency. Python 3.10+.

## Use it as a CLI

```bash
# Lint one or more files
python3 lint_migration.py migrations/*.sql

# JSON output (for piping into other tools)
python3 lint_migration.py --format=json migrations/202605_add_column.up.sql

# Read from stdin
cat my_migration.sql | python3 lint_migration.py --stdin

# Treat warnings as errors
python3 lint_migration.py --strict migrations/*.sql
```

Exit codes: `0` = clean (or only warnings without `--strict`), `1` = errors / strict warnings, `2` = parse failure or bad invocation.

## Use it as a pre-commit hook

In the consumer repo's `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: local
    hooks:
      - id: lint-migration
        name: lint Postgres migrations
        entry: python3 path/to/lint_migration.py
        language: python
        additional_dependencies: ['pglast>=6.0']
        files: '^migrations/.*\.sql$'
        pass_filenames: true
```

If this skill lives in its own git repo, consumers can reference it remotely:

```yaml
repos:
  - repo: https://github.com/<your-org>/postgres-migration-safety
    rev: v0.1.0
    hooks:
      - id: lint-migration
```

## Use it in CI

Copy `github-action.yml` to `.github/workflows/lint-migrations.yml` in the consumer repo and adjust the migration path globs. The workflow:

1. Diffs against the PR base to identify added/modified `.sql` files (avoids re-flagging history).
2. Runs the linter in both human and JSON modes.
3. Emits `::error::` and `::warning::` annotations so findings show up inline on the PR diff.
4. Fails the job if there are any errors.

For other CI systems (GitLab, CircleCI, Jenkins), invoke `lint_migration.py --format=json` and parse the resulting array of findings.

## Rules

| Rule | Severity | Trigger |
|---|---|---|
| `INDEX_NOT_CONCURRENT` | error | `CREATE INDEX` or `DROP INDEX` without `CONCURRENTLY` |
| `CONCURRENT_WITH_OTHER_STMTS` | error | A `CONCURRENTLY` statement shares a file with non-`SET` statements (golang-migrate trap) |
| `CONSTRAINT_NO_NOT_VALID` | error | `ADD CONSTRAINT ... CHECK` or `ADD FOREIGN KEY` without `NOT VALID` |
| `SET_NOT_NULL_NO_CHECK` | warning | `ALTER COLUMN ... SET NOT NULL` (recommends prior validated `CHECK`) |
| `COLUMN_TYPE_CHANGE` | warning | `ALTER COLUMN ... TYPE` (recommends expand/contract) |
| `ADD_COLUMN_VOLATILE_DEFAULT` | error | `ADD COLUMN ... DEFAULT <volatile>` (now, gen_random_uuid, etc.) |
| `ADD_COLUMN_NOT_NULL_NO_DEFAULT` | error | `ADD COLUMN ... NOT NULL` without `DEFAULT` |
| `DROP_COLUMN` | warning | `DROP COLUMN` (recommends app-coupling check + space-reclaim plan) |
| `RENAME` | warning | `RENAME COLUMN` or `RENAME TABLE` (recommends expand/contract) |
| `DETACH_NOT_CONCURRENT` | error | `DETACH PARTITION` without `CONCURRENTLY` (PG14+) |
| `REINDEX_NOT_CONCURRENT` | error | `REINDEX` without `CONCURRENTLY` (PG12+) |
| `SET_TABLESPACE` | error | `ALTER TABLE ... SET TABLESPACE` (recommends `pg_repack --tablespace`) |
| `MISSING_LOCK_TIMEOUT` | warning | No `SET lock_timeout` anywhere in the file |
| `PARSE_ERROR` | error | `pglast` couldn't parse the file |

## Limitations

- **`MISSING_LOCK_TIMEOUT` is a heuristic** (regex), not parsed from the AST. It won't catch role-default `lock_timeout`s. If your environment sets `lock_timeout` via `ALTER ROLE migrator SET lock_timeout = '2s'`, suppress this rule per-file with a comment near the top that includes the phrase `SET lock_timeout` (yes, this is a hack — see the regex in `LOCK_TIMEOUT_RE`).
- **No semantic awareness across files.** `SET_NOT_NULL_NO_CHECK` fires even when an earlier file added the `CHECK` constraint. Treat it as a prompt to verify, not a hard block.
- **PL/pgSQL bodies aren't deeply analyzed.** A `DO $$ ... $$;` block hides DDL from the linter. Prefer plain DDL where possible.

## Extending the rules

Each rule is a function in `lint_migration.py` that takes a parsed AST node and returns a list of `Finding`s. Add a new rule by:

1. Writing a `check_<your_rule>(stmt, idx, file)` function.
2. Adding it to the dispatch loop in `lint_sql()`.
3. Documenting it in the table above.

For file-level rules (those that need to look at the whole file, like `CONCURRENT_WITH_OTHER_STMTS`), follow the pattern of `check_concurrent_with_other_stmts` — it takes the full parse list and the file text.
