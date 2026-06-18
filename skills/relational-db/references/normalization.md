# Normalization

Normalization removes redundancy so each fact is stored once. Start normalized;
denormalize only with a measured read-performance reason.

## The forms (apply in order)

| Form     | Rule                                                                                      | Fixes                                                   |
| -------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **1NF**  | Atomic column values; no repeating groups or arrays-in-a-column; a primary key exists.    | Comma-lists, `phone1/phone2/phone3` columns.            |
| **2NF**  | 1NF + every non-key column depends on the **whole** composite key, not part of it.        | Partial dependency on one column of a composite PK.     |
| **3NF**  | 2NF + no non-key column depends on **another non-key** column (no transitive dependency). | `zip → city` stored alongside `zip`.                    |
| **BCNF** | 3NF + every determinant is a candidate key.                                               | Overlapping candidate keys; rare edge cases 3NF misses. |

For most OLTP schemas, **3NF (often effectively BCNF) is the target.**

## Worked example

```text
-- Unnormalized: one row per order, line items repeated and customer data duplicated
orders(order_id, customer_name, customer_email, item1, qty1, item2, qty2, ...)

-- Normalized (3NF):
customers(customer_id PK, name, email)
orders(order_id PK, customer_id FK → customers, ordered_at)
order_lines(order_id FK, product_id FK, quantity, PK(order_id, product_id))
products(product_id PK, name, unit_price)
```

Each entity owns its facts; updating an email touches one row.

## When to denormalize (deliberately)

Denormalization trades write complexity and consistency risk for read speed.
Justify it with evidence, and document how the redundant copy stays in sync.

- **Read-heavy aggregates**: store a maintained `order_total` instead of summing
  `order_lines` on every read — kept correct via trigger/app logic.
- **Reporting/analytics tables**: a separate denormalized table, not the OLTP one.
- **Caching computed values**: acceptable when recomputation is expensive and
  staleness is tolerable.

Avoid premature denormalization: redundant data drifts out of sync and is the
most common source of "the report doesn't match the detail" bugs.

## Common mistakes

- Treating denormalization as the default for performance — fix indexing and
  queries first.
- Storing derived values (age, totals) that can be computed, without a sync plan.
- Multi-value columns (`tags = "a,b,c"`) — these break filtering, indexing, and
  joins. Use a child table.
