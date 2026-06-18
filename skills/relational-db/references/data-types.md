# Data Types

Pick the **narrowest type that correctly holds every valid value**. Narrow types
mean smaller rows, smaller indexes, more rows per page, and faster I/O.

## Choosing by category

| Need                     | Choose                                                                  | Avoid                                              |
| ------------------------ | ----------------------------------------------------------------------- | -------------------------------------------------- |
| Whole numbers            | Smallest integer that fits (`INT` for IDs up to ~2.1B, `BIGINT` beyond) | Oversized `BIGINT` everywhere by default           |
| Money / exact decimals   | `DECIMAL(p, s)` (exact)                                                 | `FLOAT`/`DOUBLE` (rounding errors)                 |
| Short text               | `VARCHAR(n)` with a real bound                                          | `VARCHAR(max)`/`TEXT` for everything               |
| Large text/blobs         | `TEXT` / `VARCHAR(MAX)` / `NVARCHAR(MAX)`                               | Storing files inline when a path/object store fits |
| Timestamps               | A date/time type (see below)                                            | Strings or epoch ints for human dates              |
| Boolean flags            | Engine boolean (see below)                                              | `VARCHAR('Y'/'N')`                                 |
| Enums / small fixed sets | Lookup table + FK, or `CHECK ... IN (...)`                              | Free-text status columns                           |

## Numbers

- `DECIMAL(p,s)` for currency and anything requiring exact arithmetic. `FLOAT`/
  `DOUBLE` are approximate — never compare them for equality or sum money with them.
- Choose integer width by range, and prefer `UNSIGNED` (MySQL/MariaDB) for
  non-negative values to double the positive range. **Note:** MSSQL has no
  `UNSIGNED`; use the next-larger signed type if needed.

## Strings & character sets

- Use Unicode for user text. **Note:** MySQL/MariaDB → `VARCHAR` with charset
  `utf8mb4` (full Unicode incl. emoji; plain `utf8` is a 3-byte subset — avoid).
  MSSQL → `NVARCHAR` for Unicode (`VARCHAR` is non-Unicode/codepage-bound;
  modern MSSQL also offers UTF-8 collations).
- Bound `VARCHAR(n)` to a realistic max — it documents intent and guards input.
- Comparison case-sensitivity is **collation-driven**, not type-driven, and
  defaults differ by engine/column. Set collation explicitly when it matters.

## Dates & times

- Store timestamps in UTC; convert at the edges. Store a date as a date type.
- **Note (precision/range):** MySQL/MariaDB `DATETIME` (no TZ) vs `TIMESTAMP`
  (UTC-converted, narrower range ~1970–2038); use `DATETIME(6)` for microseconds.
  MSSQL: prefer `DATETIME2` (wider range + precision) over legacy `DATETIME`;
  `DATETIMEOFFSET` carries a timezone offset.

## Booleans

- MySQL/MariaDB: `BOOLEAN` is an alias for `TINYINT(1)` (0/1). MSSQL: use `BIT`.
  Don't store booleans as text.

## Common mistakes

- `FLOAT`/`DOUBLE` for money.
- Defaulting every string to `TEXT`/max length — hurts indexability and row size.
- Local-time or string timestamps — breaks sorting, ranges, and TZ math.
- `utf8` (3-byte) instead of `utf8mb4` in MySQL/MariaDB — truncates 4-byte chars.
- A `VARCHAR` status column instead of a constrained set or lookup table.
