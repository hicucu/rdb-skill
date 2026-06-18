# Keys & Constraints

Constraints enforce correctness in the database, where it cannot be bypassed by a
buggy or new client. Prefer schema-level guarantees over application-only checks.

## Primary keys

- Every table needs one. It must be **stable** (never updated) and **unique**.
- **Surrogate vs natural key**: a surrogate (generated `id`) is usually safer —
  natural keys (email, SSN) change and leak business meaning into FKs. Use a
  natural key only when it is truly immutable and you need it unique anyway.
- **Narrow and monotonic** is best for the PK, because most engines physically
  order or cluster data and secondary indexes by it. Auto-increment / IDENTITY /
  sequence-backed integers are ideal. Avoid random UUIDv4 as the clustered PK —
  random inserts fragment the index and bloat secondary indexes; if you need a
  UUID, prefer a time-ordered form (UUIDv7/ULID) or keep UUID as a unique
  secondary column over an integer PK. (See `data-types.md`, `indexing.md`.)

## Foreign keys

- Declare FKs to enforce referential integrity; an orphaned child row is a bug
  the DB can prevent. Index the FK column — most engines do **not** auto-create
  that index, and unindexed FKs make parent deletes/updates slow and lock-heavy.
- Choose `ON DELETE` / `ON UPDATE` behavior explicitly: `RESTRICT`/`NO ACTION`
  (default, safest), `CASCADE` (use cautiously — silent mass deletes), `SET NULL`.

## Other constraints

| Constraint | Use for                                                                                                                  |
| ---------- | ------------------------------------------------------------------------------------------------------------------------ |
| `NOT NULL` | Required fields. Default everything to NOT NULL; make nullability a deliberate choice.                                   |
| `UNIQUE`   | Business-unique values (email, slug). Creates an index.                                                                  |
| `CHECK`    | Domain rules (`price >= 0`, `status IN (...)`). Enforced by all three engines (MySQL 8.0.16+, MariaDB 10.2+, MSSQL all). |
| `DEFAULT`  | Sensible defaults (`created_at = CURRENT_TIMESTAMP`, `status = 'pending'`).                                              |

## NULL semantics (portable gotchas)

- `NULL` means _unknown_: `NULL = NULL` is **not** true. Use `IS NULL`.
- `UNIQUE` allows multiple NULLs in MySQL/MariaDB and MSSQL (NULLs are distinct),
  so a UNIQUE column that is nullable does not guarantee one row per "no value".
- Aggregates skip NULLs (`COUNT(col)` ignores them; `COUNT(*)` does not).

## Common mistakes

- No index on a foreign key column.
- Nullable columns that should be `NOT NULL` — forces defensive `COALESCE`
  everywhere and hides missing-data bugs.
- Validating uniqueness only in the application (race conditions create dupes) —
  add a `UNIQUE` constraint as the real guarantee.
- Mutable primary keys (e.g. using `username` as PK, then allowing renames).
