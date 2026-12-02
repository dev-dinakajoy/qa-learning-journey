# Database Transactions and Rollback

## What is a Database Transaction?
A transaction is a group of database operations treated as one logical unit.

Either all required operations succeed, or the transaction is rolled back to prevent partial changes.

## ACID Properties

| Property | Meaning |
|---|---|
| Atomicity | All operations succeed or none do |
| Consistency | Data remains valid |
| Isolation | Concurrent transactions do not interfere incorrectly |
| Durability | Committed changes are saved |

## COMMIT

COMMIT permanently saves the changes made within a transaction.

```sql
BEGIN;

UPDATE orders
SET status = 'Cancelled'
WHERE id = 101;

COMMIT;
```

## ROLLBACK

ROLLBACK undoes uncommitted changes.

```sql
BEGIN;

UPDATE orders
SET status = 'Cancelled'
WHERE id = 101;

ROLLBACK;
```

The original order status remains unchanged.

## Practical QA Example: Preventing Overselling

Imagine QuickBite has only one item remaining.

Two users attempt to order it simultaneously.

The system should prevent both orders from successfully purchasing the same final item.

## What Should a QA Tester Verify?
- Failed transactions do not leave partial changes.
- Successful transactions are committed.
- Rollbacks restore the previous data.
- Concurrent requests do not cause inconsistent records.
- Stock quantities never become negative.

**Key Takeaway:** Transaction testing ensures that database operations remain reliable, even when errors occur.