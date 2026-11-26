# API Testing with Postman

## What is Postman?
Postman is a tool used to send API requests, inspect responses, and test API functionality.

## Sending Your First Request

1. Open Postman.
2. Create a new HTTP request.
3. Select GET.
4. Enter an API endpoint.
5. Click Send.
6. Inspect the response.

## Example: GET Request

Endpoint:

`https://jsonplaceholder.typicode.com/users/1`

Expected:
- Status code: 200.
- Response contains user information.
- User ID is 1.

## Testing Different HTTP Methods

| Method | Example Activity |
|---|---|
| GET | Retrieve a user |
| POST | Create a user |
| PUT | Replace user information |
| PATCH | Update user information |
| DELETE | Delete a user |

## Postman Request Configuration

- Params: Add query parameters.
- Authorization: Configure authentication.
- Headers: Add request headers.
- Body: Provide request data.
- Tests / Scripts: Write automated assertions.

## Important Note
JSONPlaceholder is a testing API. Its POST, PUT, PATCH, and DELETE operations simulate changes but do not permanently modify its database.

**Key Takeaway:** Postman allows QA testers to execute API requests and inspect their behaviour without using the application's UI.