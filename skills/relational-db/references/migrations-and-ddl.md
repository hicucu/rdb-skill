# Migrations & DDL

A schema migration must be **safe under live traffic** and **reversible**. The
risks are locking (a DDL statement blocking reads/writes) and breaking the
currently-deployed application during the rollout window.

## Expand → migrate → contract

Make every change backward-compatible so old and new code run simultaneously
during deploy:

1. **Expand** — add the new structure without removing the old: add a nullable
   column, a new table, a new index. Old code ignores it.
2. **Backfill / migrate** — populate new columns and dual-write from the app in
   **chunked batches** (bounded by PK ranges) so you never lock the whole table.
3. **Contract** — once all code uses the new shape, drop the old column/table in a
   later deploy.

This avoids the broken middle state where the schema and the running code disagree.

## Safe vs risky operations

| Usually safe / fast                      | Potentially locking or slow — plan carefully           |
| ---------------------------------------- | ------------------------------------------------------ |
| Add nullable column (no default rewrite) | Add `NOT NULL` column with a default on a huge table   |
| Add a new table/index (online)           | Change column type / narrow a type (table rewrite)     |
| Drop an unused index                     | Add/drop column on engines/versions without online DDL |
| Rename via add-and-swap                  | `RENAME`/restructure that rewrites the table           |

Behavior is version-specific — **confirm against the target engine + version**,
because the engine may turn the whole task into a fast metadata-only change:

```sql
-- MySQL 8.0.12+ / MariaDB 10.3+: INSTANT add column (no table rewrite, no lock).
-- This can make "add a column" a sub-second metadata change on a huge table.
ALTER TABLE big ADD COLUMN new_col INT NULL, ALGORITHM=INSTANT;

-- Otherwise request a non-locking in-place rebuild (still rewrites, but online):
ALTER TABLE big ADD COLUMN new_col INT NULL, ALGORITHM=INPLACE, LOCK=NONE;

-- MSSQL: many index/column ops accept ONLINE (Enterprise/Azure; edition-dependent):
ALTER TABLE big ADD new_col INT NULL;            -- adding a NULL column is metadata-only
CREATE INDEX ix ON big (new_col) WITH (ONLINE = ON);
```

Notes that change the plan:

- Adding a `NOT NULL` column **with a default** can be instant on modern engines
  but a full rewrite on older ones — which is exactly why the expand→backfill→
  contract path (add nullable first) is the version-agnostic safe default.
- If the statement fails fast with `LOCK=NONE`, the engine can't do it online —
  fall back to a copy-and-swap tool: **`pt-online-schema-change`** or **`gh-ost`**
  (MySQL/MariaDB), or a maintenance window. MSSQL: rebuild `WITH (ONLINE = ON)` or
  a copy table + rename swap.

## Backfilling large tables

```text
-- ❌ One statement locks/logs the whole table
UPDATE big SET new_col = compute(old_col);

-- ✅ Chunk by primary key range, commit each batch, throttle
WHERE id BETWEEN :lo AND :lo + 5000     -- loop, advancing :lo
```

Bound batch size, commit between batches, and pause if replication lag or load rises.

## Always have a rollback

- Each migration needs a tested **down** path (or a forward-fix plan if down is
  impossible, e.g. after a destructive contract step).
- For destructive steps (`DROP`, `TRUNCATE`, type narrowing), **confirm a backup
  exists** and get explicit human approval first.
- Verify after deploy: row counts, a sample query, the execution plan of affected
  queries.

## Common mistakes

- A single statement that locks or rewrites a large table during peak traffic.
- Dropping the old column in the same deploy that adds the new one (breaks the
  not-yet-updated app instances).
- Unchunked backfills.
- No rollback plan; destructive DDL without a verified backup.
