# API Authentication and Authorization

## Authentication
Authentication verifies who a user is.

Example: Logging in with an email and password.

## Authorization
Authorization determines what an authenticated user is allowed to access.

Example: A normal user should not access an administrator's dashboard.

## Authentication Testing

Common test scenarios:

- Login with valid credentials.
- Login with an incorrect password.
- Submit an empty login request.
- Access a protected endpoint without a token.
- Use an invalid token.
- Use an expired token.
- Use a tampered token.

## Common Authentication Responses

| Status | Meaning |
|---|---|
| 401 | Missing or invalid authentication |
| 403 | Authenticated but not permitted |

## Access Tokens

An access token is commonly returned after successful login and used to access protected endpoints.

Example:

```http
Authorization: Bearer <access_token>
```

## Authorization Testing

Verify that:
- Users can access their own resources.
- Users cannot access other users' private information.
- Normal users cannot perform admin-only actions.
- Changing a user ID in a request does not bypass access restrictions.

## IDOR (Insecure Direct Object Reference)

IDOR occurs when users can access another person's resources by manipulating an object identifier.

Example:

`GET /api/orders/101`

Changing the ID to `/api/orders/102` should not expose another user's order without authorization.

**Key Takeaway:** Authentication verifies identity; authorization verifies permissions.