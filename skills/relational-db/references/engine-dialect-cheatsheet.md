# Engine Dialect Cheatsheet

The concepts in this skill are portable; the **syntax often is not**. Confirm the
target engine + version before writing SQL that must run as-is. MySQL and MariaDB
are largely compatible (MariaDB began as a MySQL fork); MSSQL (T-SQL) diverges most.

## Quick comparison

| Concern                | MySQL / MariaDB                                                                     | SQL Server (MSSQL / T-SQL)                             |
| ---------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Auto-generated key     | `INT AUTO_INCREMENT`                                                                | `INT IDENTITY(1,1)`                                    |
| Sequences              | MariaDB 10.3+ `CREATE SEQUENCE`; MySQL: **none** (use AUTO_INCREMENT)               | `CREATE SEQUENCE` (2012+)                              |
| Identifier quoting     | `` `col` `` (backticks)                                                             | `[col]` or `"col"` (with `QUOTED_IDENTIFIER ON`)       |
| String literal         | `'text'` (double quotes are strings unless `ANSI_QUOTES`)                           | `'text'` (`"..."` are identifiers)                     |
| Top-N                  | `LIMIT 20`                                                                          | `SELECT TOP (20) ...`                                  |
| Skip + take            | `LIMIT 20 OFFSET 40`                                                                | `ORDER BY ... OFFSET 40 ROWS FETCH NEXT 20 ROWS ONLY`  |
| String concat          | `CONCAT(a, b)` (double-pipe `OR` operator unless `PIPES_AS_CONCAT` is set)          | `a + b` or `CONCAT(a, b)`                              |
| NULL fallback          | `IFNULL(x, y)`, `COALESCE(...)`                                                     | `ISNULL(x, y)`, `COALESCE(...)`                        |
| Current timestamp      | `NOW()`, `CURRENT_TIMESTAMP`                                                        | `SYSDATETIME()`, `GETDATE()`, `CURRENT_TIMESTAMP`      |
| Boolean type           | `BOOLEAN`/`TINYINT(1)`                                                              | `BIT`                                                  |
| Unicode string         | `VARCHAR` + `utf8mb4` charset                                                       | `NVARCHAR` (`N'...'` literals)                         |
| Unsigned ints          | `UNSIGNED` supported                                                                | **not supported** (use larger signed type)             |
| Datetime type          | `DATETIME` / `TIMESTAMP` / `DATETIME(6)`                                            | `DATETIME2` (preferred) / `DATETIMEOFFSET`             |
| Limit in UPDATE/DELETE | `... LIMIT n` supported                                                             | `UPDATE TOP (n) ...` / `DELETE TOP (n)`                |
| Default isolation      | REPEATABLE READ                                                                     | READ COMMITTED                                         |
| Deadlock victim error  | `1213` (lock-wait-timeout `1205` is a separate setting: `innodb_lock_wait_timeout`) | `1205`                                                 |
| Get execution plan     | `EXPLAIN` / `EXPLAIN ANALYZE`                                                       | "Actual Execution Plan" / `SET STATISTICS IO, TIME ON` |
| Update statistics      | `ANALYZE TABLE t`                                                                   | `UPDATE STATISTICS t`                                  |
| Stored proc delimiter  | `DELIMITER $$ ... $$` then reset                                                    | batch `GO` separator; no delimiter change needed       |
| Variable               | `SET @v = 1;` / `DECLARE` in routines                                               | `DECLARE @v INT = 1;`                                  |

(The string-concat `||` operator: in MySQL/MariaDB `||` means logical OR by
default and only concatenates strings when `PIPES_AS_CONCAT`/`ANSI` SQL mode is
on; use `CONCAT()` for portable concatenation.)

## Upsert (insert-or-update)

Insert-or-update has **no portable standard form**:

```sql
-- MySQL / MariaDB
INSERT INTO t (id, n) VALUES (1, 5)
ON DUPLICATE KEY UPDATE n = VALUES(n);     -- or n = n + 1, etc.

-- MariaDB / MySQL also offer INSERT IGNORE and REPLACE INTO (different semantics).

-- MSSQL: MERGE (mind documented concurrency caveats — guard with HOLDLOCK),
-- or an explicit UPDATE-then-INSERT in a transaction.
MERGE t AS tgt
USING (VALUES (1, 5)) AS src(id, n) ON tgt.id = src.id
WHEN MATCHED THEN UPDATE SET tgt.n = src.n
WHEN NOT MATCHED THEN INSERT (id, n) VALUES (src.id, src.n);
```

## Case sensitivity

- **Identifiers**: MySQL table-name case sensitivity depends on the host
  filesystem and `lower_case_table_names`; MariaDB similar; MSSQL identifiers are
  case-insensitive by default. Pick one casing convention and stick to it.
- **String comparison**: governed by **collation**, not the type. Default
  collations are commonly case-insensitive (`*_ci` / `*_CI_*`), so `'A' = 'a'` may
  be true. Set collation explicitly when comparisons must be case-sensitive.

## Guidance

- For genuinely portable SQL, stick to ANSI features: `COALESCE`, `CASE`,
  standard joins, `FETCH`/`OFFSET` (where supported), and avoid engine-only
  functions.
- When portability isn't required, use the target engine's idiomatic form — don't
  contort SQL for portability you don't need.
- Always note the **major version**; many of these behaviors changed across
  versions (e.g. CHECK enforcement, online DDL, `EXPLAIN ANALYZE`).
