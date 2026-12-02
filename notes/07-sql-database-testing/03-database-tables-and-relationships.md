# Database Tables and Relationships

## What is a Database Table?
A table stores related information in rows and columns.

Example: `users` table

| id | name | email |
|---|---|---|
| 1 | Joy | joy@example.com |
| 2 | David | david@example.com |

- **Column:** A category of information, such as name or email.
- **Row:** A single database record.
- **Primary Key:** Uniquely identifies each record.
- **Foreign Key:** Connects a record to another table.

## Database Relationships

**1. One-to-One**

One record is associated with one record in another table.

Example: One user has one profile.

**2. One-to-Many**

One record can be associated with multiple records.

Example: One user can place many orders.

**3. Many-to-Many**

Multiple records can be associated with multiple records.

Example: Orders can contain many food items, and food items can appear in many orders.

## Example: QuickBite Database

**Users**

| id | name |
|---|---|
| 1 | Joy |
| 2 | David |

**Orders**

| id | user_id | total |
|---|---|---|
| 101 | 1 | 5000 |
| 102 | 1 | 8000 |
| 103 | 2 | 3000 |

Here, `user_id` in the orders table references `id` in the users table.

This represents a one-to-many relationship.

## What Should a QA Tester Verify?
- Every record has the correct primary key.
- Foreign keys reference existing records.
- Relationships are maintained.
- Duplicate records are handled correctly.
- Deleting or updating related records does not create invalid data.

**Key Takeaway:** Understanding database relationships helps QA testers verify that records are correctly connected.