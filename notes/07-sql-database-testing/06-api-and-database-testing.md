# API and Database Testing

## What is API and Database Testing?
It involves verifying that data returned or modified through an API matches what is stored in the database.

## Why is it Important?
An API may return a successful response even when the database contains incorrect information.

QA testers should verify both layers.

## Practical Example: QuickBite Order Creation

**API Request:**

```http
POST /api/orders
```

Request body:

```json
{
  "userId": 1,
  "total": 5000,
  "status": "Placed"
}
```

**Expected API Response:**
- Status code: 201 Created.
- Correct user ID.
- Correct order total.
- Initial status is Placed.

**Database Verification:**

```sql
SELECT * FROM orders
WHERE user_id = 1
ORDER BY created_at DESC;
```

Verify that the new order contains the correct information.

## Important Test Scenarios
- Verify that successful API requests create database records.
- Verify that updates are reflected in the database.
- Verify that deleted records are handled correctly.
- Verify that invalid requests do not create unwanted records.
- Verify that API responses match stored data.

## Practical Test Case

**Test ID:** TC-DB-API-001

**Title:** Verify that an order status update is reflected in the database.

**Steps:**
1. Create an order with status Placed.
2. Send an API request to cancel the order.
3. Verify the API response.
4. Query the database.
5. Confirm that the order status is Cancelled.

**Expected Result:** The API response and database record should reflect the updated status.

**Key Takeaway:** API and database testing together help verify end-to-end data accuracy.