# SQL and Database Testing Fundamentals

## What is a Database?
A database is an organized collection of information stored electronically so it can be accessed, managed, and updated.

Example: QuickBite stores user accounts, restaurants, food items, and orders in a database.

## What is DBMS?
A Database Management System (DBMS) is software used to create, manage, and interact with databases.

Examples:
- MySQL
- PostgreSQL
- Microsoft SQL Server
- MongoDB

## What is SQL?
SQL (Structured Query Language) is used to communicate with relational databases.

QA testers use SQL to verify application data, investigate defects, and confirm that database operations work correctly.

## What is Database Testing?
Database testing verifies that data is stored, retrieved, updated, and deleted correctly.

## What Should a QA Tester Verify?
- Data accuracy and completeness.
- Data integrity.
- Database constraints.
- Correct insert, update, and delete operations.
- Relationships between tables.
- Consistency between API responses and database records.

## Example

A user places an order on QuickBite.

A QA tester should verify:
1. The API returns the expected response.
2. The order is stored in the database.
3. The correct user ID is associated with the order.
4. The order total is accurate.
5. The initial order status is `Placed`.

## SQL vs Database Testing

| SQL | Database Testing |
|---|---|
| A language for querying databases | A testing activity |
| Used to retrieve and manipulate data | Verifies database behaviour and accuracy |
| Includes SELECT, INSERT, UPDATE, DELETE | Includes data integrity and constraint checks |

**Key Takeaway:** SQL helps QA testers inspect database records, while database testing verifies that the application handles data correctly.