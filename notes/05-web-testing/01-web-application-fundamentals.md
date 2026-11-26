# Web Application Basics

## Overview

Web applications are software applications that users access through web browsers. Examples include online banking platforms, e-commerce websites, food delivery applications, and social media platforms.

As a QA tester, understanding how web applications work helps me investigate defects, identify possible causes of unexpected behavior, and design effective test scenarios.

This note covers the fundamental concepts of web testing:

- Client and server
- Web browsers
- HTTP and HTTPS
- HTTP requests and responses
- URLs
- Cookies
- Sessions
- Browser cache

## 1. Client and Server

### What is a Client?

A client is software that requests services or resources from a server. In web applications, the web browser usually acts as the client.

Examples of web browsers include Google Chrome, Mozilla Firefox, Safari, and Microsoft Edge.

### What is a Server?

A server receives requests and provides responses or services. A web application server may process business logic, communicate with databases, and return data to the browser.

### How Client-Server Communication Works

Consider a food delivery application where a user searches for pizza.

1. The user enters "Pizza" into the search field.
2. The browser sends a request containing the search criteria to the server.
3. The server processes the request and retrieves matching data from the appropriate data source.
4. The server returns a response.
5. The browser displays the matching restaurants or an appropriate no-results message.

The simplified flow is:

Browser → Request → Server → Data source → Server → Response → Browser

The exact implementation depends on the application's architecture.

### Why Client-Server Communication Matters to QA

When a feature fails, the cause may not be the user interface alone.

Possible causes include:

- The browser does not send the expected request.
- The request contains incorrect data.
- The server returns an error.
- The server returns incorrect data.
- A dependent service or database is unavailable.
- The browser fails to display the response correctly.

As a QA tester, I should investigate the available evidence instead of immediately assuming where the defect originates.

For example, browser developer tools can help me inspect network requests, responses, and HTTP status codes.

## 2. Web Browser

A web browser is software used to access and interact with web applications.

A browser performs several functions:

- Sends requests to servers.
- Receives server responses.
- Interprets HTML.
- Applies CSS.
- Executes JavaScript.
- Displays web pages.
- Manages cookies and browser storage.
- Caches certain resources.

### Why Browsers Matter to QA

A web application may behave differently across browsers because of differences in rendering, JavaScript behavior, supported features, and browser-specific implementations.

Examples of possible defects include:

- A button overlaps another element in Safari.
- A form behaves differently in Firefox.
- A date picker does not work as expected in a supported browser.
- A page displays incorrectly in Chrome.

A QA tester should test the application in the browsers specified by its requirements and supported-browser policy.

## 3. HTTP

HTTP stands for **HyperText Transfer Protocol**.

It is a protocol used for communication between clients and servers.

When a browser requests a web resource, it sends an HTTP request. The server processes the request and returns an HTTP response.

### HTTP Request

An HTTP request may contain:

- Method
- URL or path
- Headers
- Query parameters
- Request body, where applicable

For example:

`GET /products`

This represents a request to retrieve a products resource.

### HTTP Response

An HTTP response may contain:

- Status code
- Headers
- Response body

Common HTTP status codes include:

| Status code | Meaning |
|---|---|
| 200 OK | The request succeeded. |
| 201 Created | A resource was created successfully. |
| 400 Bad Request | The server cannot process the request because of a client-side request problem. |
| 401 Unauthorized | Valid authentication credentials are missing or not accepted. |
| 403 Forbidden | Access to the requested resource is denied. |
| 404 Not Found | The requested resource was not found. |
| 500 Internal Server Error | The server encountered an unexpected error. |

These codes provide useful information when investigating web application defects. Their precise meaning should be interpreted in the context of the request and application.

### Why HTTP Matters to QA

I should understand how to:

- Identify the request triggered by a user action.
- Check whether the request was sent.
- Inspect request parameters and payloads.
- Examine the response and status code.
- Compare the response with the expected behavior.

More advanced request and response testing will be covered in the API Testing level.

## 4. HTTPS

HTTPS stands for **HyperText Transfer Protocol Secure**.

It uses Transport Layer Security (TLS) to protect communication between the browser and server.

Unlike unencrypted HTTP, HTTPS provides encryption in transit, helps detect modification of transmitted data, and authenticates the server through its TLS certificate.

### Why HTTPS Matters to QA

HTTPS is particularly important when an application handles sensitive information, such as:

- Login credentials
- Personal information
- Account details
- Checkout information

QA checks may include:

- Verify that the login page uses HTTPS.
- Verify that login requests are transmitted over HTTPS.
- Verify that HTTP URLs redirect to HTTPS when required.
- Verify that secure resources load without certificate or mixed-content errors.

Using HTTPS does not automatically make an application completely secure. Other security controls are also necessary.

## 5. URLs

URL stands for **Uniform Resource Locator**.

A URL identifies the location of a resource on the web.

Example:

`https://foodapp.example/restaurants?location=owerri&page=2`

Its components include:

- Scheme: `https`
- Host: `foodapp.example`
- Path: `/restaurants`
- Query parameters: `location=owerri` and `page=2`

Query parameters are commonly used to provide search criteria, filtering options, sorting preferences, and pagination information.

### Why URLs Matter to QA

URL-related testing may include:

- Verify that links navigate to the correct destinations.
- Verify that navigation leads to the expected page.
- Verify that valid query parameters produce the expected results.
- Verify that invalid or unsupported parameters are handled appropriately.
- Verify that protected pages cannot be accessed without the required authentication.
- Verify that invalid routes display the expected error page or redirect.

A URL that displays a page does not necessarily mean the user is authorized to access the information on that page.

## 6. Cookies

A cookie is a small piece of data that a website stores in the browser.

Cookies may support:

- Authentication and login persistence
- Session identification
- User preferences
- Other application functionality

For example, a website may use a cookie containing a session identifier to associate later requests with an authenticated user.

### Why Cookies Matter to QA

Cookie-related test scenarios may include:

- Verify that the application maintains login state as expected.
- Verify that relevant preferences persist after navigating between pages.
- Verify that cookie consent choices behave as specified.
- Verify that authentication cookies have appropriate security attributes.
- Verify that the application behaves correctly when relevant cookies are removed or expire.

Cookies are not the only way to maintain login state. Applications may also use tokens, browser storage, or other mechanisms.

Therefore, observing that a user remains logged in does not, by itself, prove that cookies caused the behavior.

## 7. Sessions

A session represents state associated with a user's interaction with an application.

For example, an authenticated user may browse restaurants, add products to a cart, and view order history during an active session.

A common implementation uses a session identifier stored in a cookie. The server uses that identifier to associate requests with session information.

However, session management varies between applications.

### Session-Related QA Scenarios

**Session persistence**

Verify that the user remains authenticated while navigating between pages, according to the application's requirements.

**Logout**

Verify that logging out prevents further authenticated access.

**Session expiration**

Verify that an expired session is handled correctly and that the user is prompted to authenticate again when required.

**Protected pages**

Verify that unauthenticated users cannot access restricted account pages or perform protected actions.

### Important Distinction: Logout and Browser History

After logging out, pressing the browser's Back button might display a previously visited page.

This does not necessarily mean the session remains active. The browser may be displaying a cached copy of the page.

To investigate, I should check whether the user can:

- Refresh the page and retrieve protected information.
- Navigate to another protected page.
- Perform an authenticated action.
- Access protected data through another request.

The application should enforce authorization on the server or through its appropriate security architecture, rather than relying only on hiding content in the browser.

## 8. Browser Cache

A cache stores copies of resources or data so that they may be reused instead of being downloaded or calculated again.

Browsers may cache resources such as:

- Images
- CSS files
- JavaScript files
- Fonts
- Certain HTTP responses

Caching can improve performance and reduce unnecessary network requests.

### Why Cache Matters to QA

Caching can sometimes contribute to inconsistent behavior or stale content.

For example, a developer deploys an updated restaurant menu, but a tester continues to see an older version.

Possible causes include:

- Browser cache
- Server-side caching
- Content delivery network (CDN) caching
- An incomplete deployment
- Different environments or application versions
- Data not being updated correctly

### Cache Troubleshooting

When investigating stale content, I can:

1. Refresh the page normally.
2. Perform a hard refresh.
3. Open the application in a private/incognito window.
4. Test in another browser.
5. Clear the browser cache if appropriate.
6. Inspect network requests and caching-related response headers.
7. Compare the environment and deployed version.

Clearing the cache is a troubleshooting step, not proof that the cache caused the defect.

A hard refresh also does not guarantee that every resource or data source bypasses all caching layers.

## 9. Practical Exercise: Food Delivery Web Application

### Application Features

The application supports:

- Registration
- Login
- Restaurant search
- Viewing restaurant menus
- Adding food to a cart
- Placing orders
- Viewing order history
- Logout

### Exercise 1: Client-Server Communication

When a user searches for pizza:

1. The browser sends a request containing the search criteria.
2. The server processes the request and retrieves matching data.
3. The server returns a response.
4. The browser displays the results or an appropriate no-results message.

### Exercise 2: HTTPS

If the login page uses HTTP instead of HTTPS, sensitive credentials may be exposed to interception or modification in transit.

The concern is that the communication is not protected by TLS.

### Exercise 3: Cookies and Login Persistence

If a user remains logged in after reopening the browser, a persistent cookie or another authentication mechanism may be responsible.

Further investigation is needed to identify the implementation.

### Exercise 4: Sessions and Logout

If the browser's Back button displays an account page after logout, I should investigate whether it is displaying cached content or whether protected actions and data remain accessible.

### Exercise 5: Cache and Stale Content

If one tester sees old behavior while another sees the updated version, I should investigate browser caching, server/CDN caching, deployment status, and environment differences.

## 10. Practical Test Scenarios

| ID | Test scenario | Related concept |
|---|---|---|
| TS001 | Verify that HTTP requests are redirected to HTTPS where required. | HTTP/HTTPS |
| TS002 | Verify that a user cannot access protected functionality after logout. | Sessions |
| TS003 | Verify that cart contents persist during navigation as specified. | Session/state management |
| TS004 | Verify that updated menu items and prices are displayed after deployment. | Cache |
| TS005 | Verify that directly accessing a protected profile URL without authentication is handled correctly. | URLs/authentication |
| TS006 | Verify that restaurant search returns the expected results. | Client/server |
| TS007 | Verify that the application behaves correctly in supported browsers. | Browser |

## 11. Key QA Principles

### Separate observations from assumptions

Observed behavior:

> The user remains logged in after reopening the browser.

Possible explanation:

> A persistent cookie or authentication token may be maintaining the login state.

The observation is evidence; the explanation is a hypothesis to investigate.

### Investigate before concluding

If a page displays stale information, do not immediately conclude that the browser cache is responsible. Gather evidence and consider alternative causes.

### Focus on expected behavior

Test the application's requirements rather than assuming that every application must use a particular implementation.

For example, the expected cart persistence behavior should come from the requirements, not an assumption that every application must store the cart in a session.

### Use evidence when reporting defects

Useful evidence includes:

- Steps to reproduce
- Expected and actual results
- Browser and environment
- Screenshots or recordings
- Network requests and responses, when relevant
- Console errors, when relevant

## Conclusion

Understanding web application basics helps me investigate defects beyond the visible user interface.

As a QA tester, I should understand how browsers communicate with servers, how HTTP and HTTPS work, how URLs identify resources, how cookies and sessions can maintain application state, and how caching can affect displayed content.

These concepts provide a foundation for web UI testing, cross-browser testing, compatibility testing, exploratory testing, and eventually API testing.