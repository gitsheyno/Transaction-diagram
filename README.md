# Invoice checkout: what changed

**Business rule used here:** A customer must still be approved for invoice payment when the order is accepted. Starting checkout does not reserve that approval. Checkout and an admin decision are separate requests, so their database operations can overlap.

## Before: an old approval could be used

```mermaid
graph TD
    A["Reads approved"]
    B["Admin rejects"]
    C["Uses old approval"]
    D["Accepts order"]
    E["Accepted after rejection"]
    A --> B
    B --> C
    C --> D
    D --> E
```

The old checkout checked approval, then later saved the order. It did **not** write to the customer record during checkout. If an admin's `rejected` update completed between those steps, nothing forced checkout to notice. Both database operations could succeed even though the order was accepted after approval changed.

## After: if the admin change wins

```mermaid
graph TD
    A["Reads approved"]
    B["Admin rejects"]
    C["Guarded user write"]
    D["Conflict"]
    E["Checkout stops"]
    A --> B
    B --> C
    C --> D
    D --> E
```

Inside the transaction, checkout checks the approval and invoice limit, then makes a conditional write to the customer record that requires status `approved`. The admin decision also writes to that record. If the admin's update takes effect first, checkout cannot quietly finish with its earlier read. A transaction retry starts the checks again and sees the new status; if the conflict is returned instead, the order is not accepted.

## After: if checkout wins

```mermaid
graph TD
    A["Reads approved"]
    B["Guarded user write"]
    C["Commits order"]
    D["Admin rejects"]
    E["Future checkouts blocked"]
    A --> B
    B --> C
    C --> D
    D --> E
```

This is a valid outcome under the stated rule: the order was accepted before rejection took effect. The fix does **not** mean an admin decision cancels an order that has already committed.

## Why both parts matter

**The transaction** makes the invoice checkout's database changes succeed or fail together. It reloads and validates the order, recalculates the total, checks invoice approval and limit, records the invoice payment, advances the order status, marks a promotion used when present, and saves the order. If a later step fails, the transaction rolls back its writes. This also prevents a promotion update from remaining committed when the order save fails.

**The guarded customer write** handles the approval race. A transaction gives checkout a consistent snapshot, but a snapshot alone does not make an earlier approval read current forever. Writing to the same customer record makes a concurrent admin change conflict with checkout's decision.
