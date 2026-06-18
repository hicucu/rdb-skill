# Execution Plans

The execution plan is how the engine _actually_ runs a query. Reading it is the
single most useful query-tuning skill: it replaces guessing with evidence.

## How to get one (engine note)

| Engine  | Estimated plan                                             | Actual plan + runtime                                            |
| ------- | ---------------------------------------------------------- | ---------------------------------------------------------------- |
| MySQL   | `EXPLAIN <query>` (add `FORMAT=JSON` for detail)           | `EXPLAIN ANALYZE <query>` (8.0.18+)                              |
| MariaDB | `EXPLAIN <query>`                                          | `ANALYZE <query>`; `EXPLAIN ANALYZE`                             |
| MSSQL   | `SET SHOWPLAN_ALL ON` / "Display Estimated Execution Plan" | "Include Actual Execution Plan", or `SET STATISTICS IO, TIME ON` |

Prefer the **actual** plan — estimates can be wrong when statistics are stale.

## What to look for (universal red flags)

- **Full table / clustered scan** where you expected a seek → missing/unusable
  index, or a non-SARGable predicate (see `query-optimization.md`).
- **Large estimated vs actual row counts diverging** → stale statistics; update
  them (`ANALYZE TABLE` / `UPDATE STATISTICS`).
- **Sort / "Using filesort"** → no index satisfies `ORDER BY`/`GROUP BY`.
- **Temporary table / "Using temporary"** / spool → materialization step worth
  removing with a better index or rewrite.
- **Nested-loop join over a large unindexed inner table** → index the join column.
- **High rows-examined ÷ rows-returned ratio** → the query reads far more than it
  keeps; tighten the index or predicate.

## A reading workflow

1. Find the operator with the **highest actual cost / row count** — start there,
   not at the top of the tree.
2. Ask why: missing index? wrong index order? non-SARGable predicate? stale stats?
3. Make **one** change, re-run the actual plan, compare rows-examined and timing.
4. Keep the change only if the evidence improves; indexes have write cost.

## Statistics

Plans depend on table statistics (row counts, value distribution). After bulk
loads or big data shifts, refresh them so the optimizer chooses well:
`ANALYZE TABLE t` (MySQL/MariaDB) / `UPDATE STATISTICS t` (MSSQL).

## Common mistakes

- Tuning by intuition without reading the plan.
- Trusting the estimated plan when stats are stale.
- Adding indexes until something works, instead of diagnosing the costly operator.
- Ignoring the rows-examined-vs-returned ratio.
