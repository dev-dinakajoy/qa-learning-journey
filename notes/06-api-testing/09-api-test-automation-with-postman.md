# API Test Automation with Postman

## What is API Test Automation?
API test automation involves writing scripts that automatically verify API responses instead of checking everything manually.

Postman supports JavaScript-based test scripts.

## Basic Status Code Assertion

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

This verifies that the API returns HTTP 200.

## Validate Response Body

```javascript
pm.test("Response contains user ID", function () {
    const response = pm.response.json();

    pm.expect(response.id).to.exist;
});
```

## Validate Response Data

```javascript
pm.test("Username is correct", function () {
    const response = pm.response.json();

    pm.expect(response.username).to.eql("Bret");
});
```

## Validate Response Time

```javascript
pm.test("Response time is below 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

## Postman Variables

Variables allow testers to reuse values across requests.

Example:

```javascript
pm.environment.set("userId", 1);
```

Use the variable in an endpoint:

```text
/users/{{userId}}
```

## Collections

A Postman Collection groups related API requests together.

Example:
- Register user.
- Login user.
- Retrieve user profile.
- Update user profile.
- Delete user.

Collections help organize and execute API tests.

**Key Takeaway:** Postman automation makes API testing faster, repeatable, and easier to maintain.