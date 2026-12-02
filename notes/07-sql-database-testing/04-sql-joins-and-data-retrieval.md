# SQL JOINs and Data Retrieval

## What is a SQL JOIN?
A JOIN combines records from two or more tables using related columns.

## Common Types of JOINs

**1. INNER JOIN**

Returns records that have matching values in both tables.

```sql
SELECT users.name, orders.total
FROM users
INNER JOIN orders
ON users.id = orders.user_id;
```

**2. LEFT JOIN**

Returns all records from the left table and matching records from the right table.

```sql
SELECT users.name, orders.total
FROM users
LEFT JOIN orders
ON users.id = orders.user_id;
```

Users without orders will still appear, with NULL order values.

**3. RIGHT JOIN**

Returns all records from the right table and matching records from the left table.

```sql
SELECT users.name, orders.total
FROM users
RIGHT JOIN orders
ON users.id = orders.user_id;
```

## Practical QA Examples

**Verify orders belong to the correct users:**

```sql
SELECT orders.id, users.email
FROM orders
INNER JOIN users
ON orders.user_id = users.id;
```

**Find users who have never placed an order:**

```sql
SELECT users.name
FROM users
LEFT JOIN orders
ON users.id = orders.user_id
WHERE orders.id IS NULL;
```

## What Should a QA Tester Verify?
- Are records associated with the correct users?
- Are expected records missing?
- Are duplicate results appearing unexpectedly?
- Are NULL values handled correctly?
- Are relationships correctly reflected in query results?

**Key Takeaway:** JOINs help QA testers verify relationships and retrieve related information across database tables.