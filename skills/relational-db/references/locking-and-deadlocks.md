# Locking & Deadlocks

Locks serialize conflicting access so transactions stay isolated. Contention shows
up as blocking (waiting) or **deadlocks** (mutual waiting the engine must break).

## Lock basics

- **Shared (read) vs exclusive (write)** locks: reads can share; a write excludes.
- Writes (`UPDATE`/`DELETE`/`INSERT`) take exclusive locks on affected rows/index
  entries. Plain `SELECT` usually takes no lock (snapshot/consistent read) unless
  you ask for one.
- **Locking reads** request a lock explicitly:
  - `SELECT ... FOR UPDATE` — exclusive; for "read a row, then update it" safely.
  - `SELECT ... FOR SHARE` (MySQL/MariaDB) / `WITH (UPDLOCK/HOLDLOCK)` hints (MSSQL).
- Lock **granularity** matters: row locks allow concurrency; lock escalation or
  table locks serialize everything. Touching more rows = more/larger locks.

## Why deadlocks happen

Two transactions acquire locks in **opposite order**:

```text
T1: lock A ... then wants B
T2: lock B ... then wants A     → cycle → engine aborts one (the "victim")
```

## Preventing deadlocks

1. **Acquire locks in a consistent order** everywhere (e.g. always update parent
   before child, or order rows by primary key). This is the single biggest lever.
2. **Keep transactions short** and touch the fewest rows — narrow predicates on
   good indexes lock fewer rows. A query that scans extra rows also _locks_ extra
   rows.
3. **Don't interleave** unrelated updates inside one long transaction.
4. Use a **consistent access pattern** for hot rows; consider a single
   atomic statement (e.g. `UPDATE ... SET n = n + 1`) over read-modify-write.

## Handle the deadlock you can't prevent

Deadlocks are normal under contention — **detect and retry**. The engine aborts
the victim with a specific error (MySQL/MariaDB error **1213**; MSSQL error
**1205**). Catch it and retry the whole transaction with a short randomized
backoff, capped at a few attempts. Make the transaction idempotent so retry is safe.

## Diagnosing

- MySQL/MariaDB: `SHOW ENGINE INNODB STATUS` shows the latest deadlock; enable
  `innodb_print_all_deadlocks` for logging.
- MSSQL: deadlock graph via Extended Events / trace flag 1222.

## Common mistakes

- Inconsistent lock ordering across code paths.
- Long transactions holding locks during I/O or user think-time.
- Read-modify-write where one atomic `UPDATE` would do.
- Treating a deadlock as a crash instead of a retryable, expected event.
- Lock-heavy full scans caused by missing indexes (fix the index, not the lock).
