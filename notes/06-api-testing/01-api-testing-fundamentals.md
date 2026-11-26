# API Testing Fundamentals

## What is an API?

An API (Application Programming Interface) allows different software applications to communicate and exchange data.

## What is API Testing?

API testing verifies that an API works correctly, returns expected responses, handles errors, and protects data.

## How APIs Work

1. Client sends a request.
2. API receives the request.
3. Server processes it.
4. Database is accessed when necessary.
5. API returns a response to the client.

**Example:** QuickBite receives a restaurant search request and returns matching restaurants.

## API Testing vs UI Testing

| API Testing                    | UI Testing                     |
| ------------------------------ | ------------------------------ |
| Tests backend communication    | Tests visible interface        |
| Uses requests and responses    | Uses buttons, forms, and pages |
| Often uses Postman             | Often uses browser tools       |
| Checks data and business logic | Checks user interactions       |

## Common API Testing Tools

- Postman
- Browser Developer Tools
- Swagger / OpenAPI
- REST Assured

## What Should a QA Tester Verify?

- Correct response status codes.
- Accurate response data.
- Proper input validation.
- Correct error handling.
- Authentication and authorization.
- Data security.

**Key Takeaway:** API testing verifies that applications communicate correctly and exchange accurate, secure data.
