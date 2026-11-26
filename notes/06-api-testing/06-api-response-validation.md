# API Response Validation

## What is Response Validation?
Response validation checks whether an API returns the correct data and behaviour according to requirements.

## What Should Be Validated?

1. **Status Code:** Is the returned HTTP status correct?
2. **Response Body:** Is the expected information present?
3. **Data Types:** Are values returned in the correct format?
4. **Required Fields:** Are mandatory fields included?
5. **Data Accuracy:** Are the returned values correct?
6. **Response Structure:** Does the JSON structure match expectations?
7. **Error Handling:** Are invalid requests handled correctly?

## Example

Expected response:

```json
{
  "id": 101,
  "name": "Pizza Palace",
  "available": true
}
```

Validation checks:
- `id` is a number.
- `name` is a string.
- `available` is a boolean.
- The restaurant name is correct.

## Important Testing Concept

**HTTP Success vs Business Success**

An API can return `200 OK` while producing an incorrect business result.

Example:

A restaurant search returns 200 but includes restaurants that do not match the search term.

The HTTP request succeeded, but the search functionality failed.

**Key Takeaway:** Never rely on status codes alone. Validate the actual response data against requirements.