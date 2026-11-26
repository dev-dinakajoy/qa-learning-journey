# API Requests and Responses

## API Request
A request is sent by a client to an API to perform an operation.

A request usually contains:

- Method
- Endpoint/URL
- Headers
- Parameters
- Request body (when required)

## API Response
A response is returned by the server after processing a request.

It usually contains:

- Status code
- Response headers
- Response body

## Parameters

**1. Path Parameters**

Identify a specific resource.

Example:
`GET /api/restaurants/101`

**2. Query Parameters**

Filter or search for information.

Example:
`GET /api/restaurants/search?name=Pizza`

## Request Body

Used to send data to an API, commonly with POST, PUT, and PATCH.

Example:

```json
{
  "name": "Joy",
  "email": "joy@example.com",
  "password": "Tester@101"
}
```

## JSON

JSON (JavaScript Object Notation) is a common format for exchanging API data.

Example response:

```json
{
  "id": 101,
  "name": "Pizza Palace",
  "location": "Lagos"
}
```

## What Should a QA Tester Validate?
- Correct endpoint and HTTP method.
- Required headers and parameters.
- Valid request body.
- Correct response structure.
- Expected data types and values.
- Missing or unexpected fields.

**Key Takeaway:** Understanding requests and responses helps testers identify API defects accurately.