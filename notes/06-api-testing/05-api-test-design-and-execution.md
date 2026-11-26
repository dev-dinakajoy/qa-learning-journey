# API Test Design and Execution

## What is API Test Design?
API test design involves creating test scenarios and test cases to verify API behaviour under different conditions.

## Types of API Testing

**1. Positive Testing**

Verify that valid inputs produce expected results.

Example: Search for an existing restaurant.

**2. Negative Testing**

Verify that invalid inputs are handled correctly.

Example: Submit an empty email during registration.

**3. Boundary Testing**

Test values at and around defined limits.

Example: If the maximum quantity is 99, test 98, 99, and 100.

**4. Validation Testing**

Verify that required fields, formats, and data types are enforced.

Example: Submit an invalid email address.

## Practical Example: QuickBite Restaurant Search

**Test ID:** TC_API_001

**Title:** Search using a valid restaurant name.

**Request:**

`GET /api/restaurants/search?name=Pizza`

**Expected Results:**
- Status code is 200.
- Response contains matching restaurants.
- Returned restaurant names match the search criteria.

## Execution Status

| Status | Meaning |
|---|---|
| Pass | Actual result matches expected result |
| Fail | Actual result differs from expected result |
| Blocked | Testing cannot continue |
| Not Run | Test has not been executed |

**Key Takeaway:** Good API test cases cover valid, invalid, boundary, and unexpected inputs.