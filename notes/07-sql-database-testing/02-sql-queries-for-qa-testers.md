# SQL Queries for QA Testers

SQL queries allow QA testers to retrieve, insert, update, and delete database records.

## 1. SELECT — Retrieve Data

```sql
SELECT * FROM users;
```

Retrieves all records from the users table.

To retrieve specific columns:

```sql
SELECT name, email FROM users;
```

## 2. WHERE — Filter Records

```sql
SELECT * FROM users
WHERE email = 'joy@example.com';
```

Retrieves users matching the specified email.

## 3. ORDER BY — Sort Records

```sql
SELECT * FROM orders
ORDER BY created_at DESC;
```

Displays the newest orders first.

## 4. INSERT — Add Records

```sql
INSERT INTO users (name, email)
VALUES ('Joy', 'joy@example.com');
```

Adds a new user record.

## 5. UPDATE — Modify Records

```sql
UPDATE orders
SET status = 'Cancelled'
WHERE id = 101;
```

Updates the status of order 101.

## 6. DELETE — Remove Records

```sql
DELETE FROM users
WHERE id = 5;
```

Deletes the user with ID 5.

**Important:** Always use a WHERE condition when updating or deleting specific records. Without it, the operation may affect every record.

## Useful SQL Operators

| Operator | Purpose |
|---|---|
| = | Equal to |
| != | Not equal to |
| > | Greater than |
| < | Less than |
| >= | Greater than or equal to |
| <= | Less than or equal to |
| LIKE | Pattern matching |
| IN | Match multiple values |
| BETWEEN | Match a range |
| IS NULL | Check for missing values |

## Practical QA Examples

**Find cancelled orders:**

```sql
SELECT * FROM orders
WHERE status = 'Cancelled';
```

**Find orders above ₦10,000:**

```sql
SELECT * FROM orders
WHERE total > 10000;
```

**Find users with Gmail addresses:**

```sql
SELECT * FROM users
WHERE email LIKE '%@gmail.com';
```

## What Should a QA Tester Verify?
- Does the query return the correct records?
- Are filters working correctly?
- Are updates reflected in the database?
- Are deleted records actually removed?
- Are unrelated records unaffected?

**Key Takeaway:** SQL queries help QA testers verify whether application data is handled correctly.