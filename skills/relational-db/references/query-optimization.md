# Query Optimization

Optimize what the plan shows is slow, not what you assume is slow. Capture an
execution plan first (`execution-plans.md`), change one thing, re-measure.

## Keep predicates SARGable

SARGable = "Search ARGument able" = the optimizer can seek an index for it. Wrapping
an indexed column in a function or implicit cast forces a full scan.

```sql
-- ❌ Not SARGable: function on the indexed column
WHERE YEAR(created_at) = 2024
-- ✅ SARGable: range over the raw column (index seek)
WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'

-- ❌ Implicit cast (string column compared to number) defeats the index
WHERE phone = 1234567
-- ✅ Compare same types
WHERE phone = '1234567'

-- ❌ Leading wildcard can't seek
WHERE name LIKE '%smith'
-- ✅ Trailing wildcard can
WHERE name LIKE 'smith%'
```

## Select only what you need

- Avoid `SELECT *` — it defeats covering indexes, ships unused columns, and breaks
  silently when the schema changes.
- Project just the needed columns; filter and aggregate in SQL, not in app code.

## Set operations & subqueries

- `EXISTS` (or a join) usually beats `IN (correlated subquery)` for existence checks.
- `UNION ALL` over `UNION` when you don't need duplicate removal — `UNION` adds a
  distinct/sort pass.
- `JOIN` + `GROUP BY` often beats repeated correlated subqueries.

## Eliminate N+1 access

Fetching a list then querying once per row is the most common app-side slowdown.

```text
-- ❌ N+1: 1 query for orders + 1 per order for its lines
-- ✅ One query joining/batching: WHERE order_id IN (...) or a JOIN
```

Batch related lookups with `IN (...)` or a join; let the DB do the set work.

## Writes

- Batch inserts/updates (e.g. multi-row `INSERT`, a few hundred to a few thousand
  rows per statement) instead of row-at-a-time.
- Large `UPDATE`/`DELETE` should be chunked to bound lock scope and log/undo growth
  (see `migrations-and-ddl.md` and `locking-and-deadlocks.md`).

## Common mistakes

- Functions/casts on indexed columns in `WHERE` or `JOIN`.
- Leading-wildcard `LIKE`.
- `SELECT *` in hot paths.
- Optimizing without an execution plan — guessing the bottleneck.
- N+1 query patterns hidden behind an ORM.
