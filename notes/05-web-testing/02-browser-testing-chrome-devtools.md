# Browser Testing with Chrome DevTools

## What is Chrome DevTools?
Chrome DevTools is a built-in browser tool that helps developers and QA testers inspect, debug, and investigate web applications.

Open it using:
- Right-click → Inspect.
- `F12` or `Ctrl + Shift + I` (Windows).
- `Cmd + Option + I` (Mac).

## Important DevTools Tabs

| Tab | Purpose |
|---|---|
| Elements | Inspect HTML and CSS |
| Console | Identify JavaScript errors |
| Network | Monitor requests and responses |
| Application | Inspect cookies and browser storage |

## Practical Testing Examples

**1. Elements**
- Inspect buttons, forms, and page elements.
- Check whether elements are displayed correctly.

**2. Console**
- Look for JavaScript errors.
- Investigate unexpected application behaviour.

**3. Network**
- Check API requests and responses.
- Identify failed requests.
- Inspect HTTP status codes.
- Check request and response payloads.

**4. Application**
- Inspect cookies.
- Check local storage and session storage.
- Investigate session-related issues.

## Practical Exercise

Test the QuickBite login page:

1. Open Chrome DevTools.
2. Navigate to Network.
3. Attempt to log in.
4. Find the login request.
5. Inspect its status code and response.
6. Check Console for errors.
7. Inspect Application storage for session information.

**Key Takeaway:** DevTools helps QA testers investigate issues beyond what is visible on the screen.