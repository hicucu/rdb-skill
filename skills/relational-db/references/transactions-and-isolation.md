# Transactions & Isolation

A transaction groups statements into an all-or-nothing unit with **ACID**
guarantees (Atomicity, Consistency, Isolation, Durability). Isolation level is the
knob that trades concurrency against the anomalies you'll tolerate.

## The four ANSI levels and what they allow

| Level            | Dirty read  | Non-repeatable read | Phantom |
| ---------------- | ----------- | ------------------- | ------- |
| READ UNCOMMITTED | ✅ possible | ✅                  | ✅      |
| READ COMMITTED   | ❌          | ✅                  | ✅      |
| REPEATABLE READ  | ❌          | ❌                  | ✅\*    |
| SERIALIZABLE     | ❌          | ❌                  | ❌      |

- **Dirty read**: seeing another transaction's uncommitted change.
- **Non-repeatable read**: re-reading a row returns a different value.
- **Phantom**: re-running a range query returns new/missing rows.
- \*MySQL/MariaDB InnoDB's REPEATABLE READ uses gap/next-key locks and consistent
  snapshots that prevent most phantoms in practice.

## Default level differs by engine (important)

| Engine                   | Default             | Notes                                                                                        |
| ------------------------ | ------------------- | -------------------------------------------------------------------------------------------- |
| MySQL / MariaDB (InnoDB) | **REPEATABLE READ** | Snapshot reads; gap locks.                                                                   |
| MSSQL                    | **READ COMMITTED**  | Lock-based by default; can enable READ COMMITTED **snapshot** (RCSI) for non-blocking reads. |

Never assume the default — it changes behavior of "read a row, then act on it"
logic. State the engine and version when advising.

## Practical rules

1. **Keep transactions short.** Open late, commit early. Never hold a transaction
   open across network calls, user input, or slow computation.
2. **Do I/O and slow work outside the transaction.**
3. Wrap multi-statement invariants (transfer money, check-then-insert) in one
   transaction at the **lowest level that's still correct** for your workload.
4. For "check then write" races, don't rely on isolation alone — use a `UNIQUE`
   constraint plus upsert, or a locking read (`SELECT ... FOR UPDATE`). See
   `locking-and-deadlocks.md` and `engine-dialect-cheatsheet.md` for upsert syntax.
5. Raising isolation increases locking/aborts. Prefer READ COMMITTED for high
   contention; reach for SERIALIZABLE only when correctness truly requires it.

## Autocommit

By default each statement is its own committed transaction (autocommit on). A
multi-statement transaction needs an explicit `BEGIN`/`START TRANSACTION` …
`COMMIT`/`ROLLBACK`. Know your client/driver's autocommit setting.

## Common mistakes

- Assuming the same default isolation across engines.
- Long-running transactions that hold locks and block others (and bloat undo/log).
- Relying on the isolation level to prevent duplicate inserts instead of a `UNIQUE`
  constraint.
- Forgetting to `ROLLBACK` on error paths, leaking open transactions.
