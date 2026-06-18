# Indexing

An index is a sorted lookup structure (almost always a B-tree) that turns a scan
into a seek. It speeds reads and **slows writes** and uses space — every index is
a trade-off, so add them by evidence, not reflex.

## What to index

- Columns in `WHERE` equality/range filters, `JOIN` conditions, and `ORDER BY`/
  `GROUP BY`.
- High-**selectivity** columns first — an index pays off when it eliminates most
  rows. Indexing a column with 2–3 distinct values rarely helps a plain lookup.
- Foreign keys (most engines do not auto-index them; see `keys-and-constraints.md`).

## What not to index

- Columns you never filter/join/sort on.
- Very low-selectivity columns alone (e.g. a boolean flag), unless part of a
  composite or used with a covering strategy.
- Redundant indexes: an index on `(a)` is covered by the leftmost prefix of
  `(a, b)` — drop the standalone `(a)`. (See `composite-indexes.md`.)

## Clustered vs secondary (engine note)

The **clustered index** determines the physical row order; a table has at most one.

- **MySQL/MariaDB (InnoDB):** the table is _always_ clustered by the primary key
  (or a hidden key if none). Every secondary index stores the PK as its row
  pointer — so a wide PK bloats _all_ secondary indexes. Keep the PK narrow.
- **MSSQL:** a clustered index is optional. A `PRIMARY KEY` creates a clustered
  index _by default_ but can be declared `NONCLUSTERED`; other tables are heaps.
  Secondary (nonclustered) indexes point via the clustered key or a row locator.

Practical upshot is the same everywhere: **keep the primary/clustered key narrow,
stable, and monotonic.**

## Maintenance & audit

- Periodically find unused indexes (read count ~0) and duplicates, then drop them
  to reclaim write throughput and space. Each engine exposes usage stats
  differently (e.g. `performance_schema`/`sys` in MySQL, DMVs like
  `sys.dm_db_index_usage_stats` in MSSQL).
- Indexes fragment over time; rebuild/reorganize as part of maintenance when
  fragmentation degrades scans.

## Common mistakes

- One single-column index per column "just in case" — bloats writes, and the
  optimizer can only use them well via index merge.
- Indexing a low-selectivity column and expecting a seek.
- Forgetting that the index must match the query's filter/sort shape to be used
  (see `composite-indexes.md` and `query-optimization.md` for SARGability).
- A wide or random primary key, which cascades cost into every secondary index.
