# Composite Indexes

A composite (multi-column) index orders rows by its columns left to right, like a
phone book sorted by (last_name, first_name). Column order is the whole game.

## Leftmost prefix rule

Index `(a, b, c)` can serve queries that use a **left-anchored prefix**:

- `WHERE a` ✅ (uses `a`)
- `WHERE a AND b` ✅ (uses `a, b`)
- `WHERE a AND b AND c` ✅ (uses all)
- `WHERE a AND c` ⚠️ (uses only `a`; `c` can't be sought without `b`)
- `WHERE b` ❌ / `WHERE b AND c` ❌ (no leftmost column → index not usable for seek)

So one well-ordered composite index can replace several single-column ones — but
only for queries that start from its leftmost column.

## Column order: equality first, then range/sort

Put **equality** predicates first, then a **range**, then **sort** columns:

```sql
-- Query: WHERE tenant_id = ? AND status = ? AND created_at > ? ORDER BY created_at
-- Best index:
CREATE INDEX ix ON events (tenant_id, status, created_at);
--                          equality   equality  range + sort
```

A **range predicate stops index usage for every column after it** — once the
B-tree fans out on a range, later columns aren't in sorted order within it. So a
range column should come last among the columns you need for seeking, and any
`ORDER BY` should align with it.

## Sort order must match

If the query sorts `ORDER BY a ASC, b DESC`, an index of `(a ASC, b ASC)` can't be
read in order for both. Match ascending/descending in the index (engines that
support per-column direction) or the engine adds a sort step.

## Covering indexes

If an index contains **every column the query reads** (filter + select), the engine
answers from the index alone — no row lookup. Add output-only columns as trailing
index columns (or as `INCLUDE` columns in MSSQL, which keeps them out of the
B-tree key but available for covering). Watch index width — covering everything
recreates the table.

## Composite vs multiple single-column indexes

Prefer one composite index designed for your actual query shapes over many
single-column indexes. Single-column indexes can be combined (index merge) but
that is usually slower than a purpose-built composite.

## Common mistakes

- Wrong column order — putting a low-selectivity or range column first.
- A range column in the middle, expecting later columns to still seek.
- `ORDER BY` direction not matching the index, forcing a sort.
- Duplicating a prefix: keeping `(a)` when `(a, b)` exists.
