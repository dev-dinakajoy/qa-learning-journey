# HTTP Methods, Status Codes and Headers

## HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create or submit data |
| PUT | Replace existing data |
| PATCH | Partially update data |
| DELETE | Delete data |

## HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 500 | Internal Server Error |

## HTTP Headers

Headers provide additional information about requests and responses.

Important examples:

- `Content-Type`: Describes the format of the request or response body.
- `Accept`: Specifies the response format the client can accept.
- `Authorization`: Carries authentication credentials or tokens.

## Important Testing Considerations

- A successful HTTP status does not automatically mean the business operation succeeded.
- POST may return 200 or 201 depending on the API requirements.
- DELETE may return 200 or 204.
- PUT should replace the resource, while PATCH updates selected fields.

**Key Takeaway:** Always verify status codes, headers, and actual response content against the API requirements.