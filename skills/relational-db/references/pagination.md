# Pagination

Paginating with a large `OFFSET` gets slower the deeper you go — the engine still
reads and discards every skipped row. Use **keyset (cursor) pagination** for
large or deep result sets.

## The OFFSET problem

```sql
-- Page 10,000 (page size 20): engine reads 200,020 rows, throws away 200,000
... ORDER BY created_at, id LIMIT 20 OFFSET 200000;   -- O(offset)
```

Cost grows linearly with the offset. Fine for the first few pages, bad for deep ones.

## Keyset pagination (seek method)

Remember the sort key of the last row seen and filter past it — every page costs
the same, and an index makes it a seek.

```sql
-- First page
SELECT id, created_at, ...
FROM events
ORDER BY created_at, id
LIMIT 20;                       -- engine note: see syntax table below

-- Next page: pass the last row's (created_at, id) as the cursor
SELECT id, created_at, ...
FROM events
WHERE (created_at, id) > (:last_created_at, :last_id)   -- row-value comparison
ORDER BY created_at, id
LIMIT 20;
```

Requirements:

- Sort on a **unique, stable** key (append a tiebreaker like `id` so the order is
  deterministic and the cursor is unambiguous).
- An index matching the `ORDER BY` columns (see `composite-indexes.md`).
- Row-value comparison `(a, b) > (?, ?)` is supported by MySQL/MariaDB and MSSQL;
  if you avoid it, expand to the equivalent `a > ? OR (a = ? AND b > ?)`.

Trade-off: keyset gives next/prev and infinite scroll naturally, but not random
"jump to page N". For that, OFFSET on shallow pages is acceptable.

## Limit syntax (engine note)

| Engine          | Top-N                 | Skip + take                                                       |
| --------------- | --------------------- | ----------------------------------------------------------------- |
| MySQL / MariaDB | `LIMIT 20`            | `LIMIT 20 OFFSET 200000` (or `LIMIT 200000, 20`)                  |
| MSSQL           | `SELECT TOP (20) ...` | `ORDER BY ... OFFSET 200000 ROWS FETCH NEXT 20 ROWS ONLY` (2012+) |

MSSQL's `OFFSET ... FETCH` **requires** an `ORDER BY`.

## Common mistakes

- Deep `OFFSET` paging on large tables.
- Non-deterministic ordering (no unique tiebreaker) → rows skipped or repeated
  across pages.
- `ORDER BY` that no index supports → a full sort on every page.
