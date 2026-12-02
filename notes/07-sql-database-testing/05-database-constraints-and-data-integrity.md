# Database Constraints and Data Integrity

## What are Database Constraints?
Constraints are rules applied to database columns to maintain accurate and valid data.

## Common Constraints

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies each record |
| FOREIGN KEY | Maintains relationships between tables |
| UNIQUE | Prevents duplicate values |
| NOT NULL | Prevents missing values |
| CHECK | Enforces specific conditions |
| DEFAULT | Provides a default value |

## Practical Examples

**1. UNIQUE**

Two users should not register with the same email address.

**2. NOT NULL**

A user record must contain an email address.

**3. FOREIGN KEY**

An order must reference an existing user.

**4. CHECK**

An order total must not be negative.

**5. DEFAULT**

A new order should automatically receive the status `Placed` if no status is supplied.

## What is Data Integrity?
Data integrity ensures that information remains accurate, consistent, and reliable.

## What Should a QA Tester Verify?
- Duplicate emails are rejected.
- Required fields cannot be NULL.
- Invalid foreign key references are rejected.
- Negative order totals are prevented.
- Default values are applied correctly.
- Related records remain consistent.

**Key Takeaway:** Constraints protect the database from invalid and inconsistent information.