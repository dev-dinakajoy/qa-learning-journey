# API Security Testing

## What is API Security Testing?
API security testing identifies weaknesses that could expose sensitive information or allow unauthorized actions.

## Important Security Checks

**1. Sensitive Data Exposure**
- Are passwords returned in API responses?
- Are confidential details exposed unnecessarily?
- Are sensitive values included in error messages?

**2. SQL Injection**
- Can malicious SQL input affect database queries?
- Does the API safely handle special characters and unexpected input?

Example search input:

```sql
' OR '1'='1
```

Expected: The API should handle the input safely without exposing unauthorized records or database information.

**3. Broken Authentication**
- Can users access protected endpoints without valid tokens?
- Are expired tokens rejected?

**4. Broken Authorization**
- Can users access another user's information?
- Can normal users perform restricted actions?

**5. Excessive Data Exposure**
- Does the API return more information than the client needs?

**6. Input Validation**
- Are invalid data types rejected?
- Are required fields enforced?
- Are input limits applied?

## Practical Example

Registration API:

`POST /api/register`

Submit valid registration details and inspect the response.

Check that:
- Passwords are not returned in plain text.
- Sensitive information is not unnecessarily exposed.
- Invalid inputs are rejected.
- Appropriate error messages are returned.

**Key Takeaway:** API security testing helps protect user information, application resources, and backend systems.