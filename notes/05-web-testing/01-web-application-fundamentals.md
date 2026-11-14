# Web Application Fundamentals

## What is a Web Application?
A web application is software accessed through a web browser. Examples include online shopping platforms, banking websites, and food delivery applications.

## How Web Applications Work
Web applications typically use a client-server architecture:

1. **Client:** The browser sends a request.
2. **Server:** Processes the request.
3. **Database:** Stores or retrieves information when needed.
4. **Response:** The server sends data back to the browser.

**Example:** When a user searches for a restaurant, the browser sends a request to the server, which retrieves matching restaurants and returns the results.

## Important Web Concepts

- **URL:** The address used to access a web resource.
- **HTTP:** A protocol used for communication between clients and servers.
- **HTTPS:** HTTP secured with encryption.
- **HTTP Methods:** Define the action being requested.
  - GET – Retrieve data.
  - POST – Submit or create data.
  - PUT – Replace existing data.
  - PATCH – Update part of existing data.
  - DELETE – Remove data.
- **HTTP Status Codes:** Indicate the result of a request.
  - 200 – OK
  - 201 – Created
  - 400 – Bad Request
  - 401 – Unauthorized
  - 403 – Forbidden
  - 404 – Not Found
  - 500 – Internal Server Error

## Browser Storage

| Storage | Purpose |
|---|---|
| Cookies | Store small pieces of information, often used for sessions |
| Session Storage | Stores data for a browser tab session |
| Local Storage | Stores data across browser sessions |
| Cache | Stores resources to improve loading speed |

## What Should a QA Tester Check?
- Does the application load correctly?
- Do links and URLs work?
- Are HTTP requests successful?
- Is sensitive information transmitted securely?
- Does session information behave correctly?
- Is stored data handled correctly?

**Key Takeaway:** Understanding how browsers, servers, and storage work helps QA testers investigate web application issues.