# SQL Aggregate Functions and Grouping

## What are Aggregate Functions?
Aggregate functions perform calculations on multiple records and return a single result.

## Common Aggregate Functions

| Function | Purpose |
|---|---|
| COUNT() | Counts records |
| SUM() | Calculates the total |
| AVG() | Calculates the average |
| MIN() | Returns the smallest value |
| MAX() | Returns the largest value |

## Practical Examples

**1. COUNT — Count Orders**

```sql
SELECT COUNT(*) FROM orders;
```

**2. SUM — Calculate Total Sales**

```sql
SELECT SUM(total) FROM orders;
```

**3. AVG — Calculate Average Order Value**

```sql
SELECT AVG(total) FROM orders;
```

**4. MIN — Find Lowest Order Total**

```sql
SELECT MIN(total) FROM orders;
```

**5. MAX — Find Highest Order Total**

```sql
SELECT MAX(total) FROM orders;
```

## GROUP BY

GROUP BY groups records that share the same value.

Example: Count orders by status.

```sql
SELECT status, COUNT(*)
FROM orders
GROUP BY status;
```

## HAVING

HAVING filters grouped results.

Example:

```sql
SELECT status, COUNT(*)
FROM orders
GROUP BY status
HAVING COUNT(*) > 5;
```

Returns statuses with more than five orders.

## WHERE vs HAVING

- WHERE filters individual records before grouping.
- HAVING filters grouped results after grouping.

## What Should a QA Tester Verify?
- Are calculated totals accurate?
- Are record counts correct?
- Are averages calculated correctly?
- Are grouped results accurate?
- Are filters applied correctly?

**Key Takeaway:** Aggregate functions help QA testers verify totals, counts, and summary information.