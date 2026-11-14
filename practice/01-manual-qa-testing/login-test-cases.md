# Login Test Cases

## Feature

User Login

## Detailed Test Case

### Test Case ID
TC_LOGIN_001

### Title 
Verify that a registered user can log in with valid credentials.

### Requirement
R3

### Priority
High

### Precondition
A registered user account exists with valid credentials.

### Test Data
- Email: user1@test.com
- Password: <registered user's password>

### Steps
1. Open the Login page.
2. Enter the registered email address.
3. Enter the correct password.
4. Click Login.

### Expected Result
The user is authenticated successfully and redirected to the dashboard.

### Actual Result 
—

### Status
Not Run

### Postcondition
The user is logged in.

### Notes
—

## Test Cases

| ID    | Test Case                       | Expected Result                   |
| ----- | ------------------------------- | --------------------------------- |
| TC001 | Login with valid credentials    | User is logged in                 |
| TC002 | Login with invalid password     | Error message is displayed        |
| TC003 | Login with invalid email        | Error message is displayed        |
| TC004 | Login with empty email          | Validation message is displayed   |
| TC005 | Login with empty password       | Validation message is displayed   |
| TC006 | Login with both fields empty    | Validation messages are displayed |
| TC007 | Login with invalid email format | Validation message is displayed   |

## What I Practiced

* Positive testing
* Negative testing
* Validation testing
* Expected vs actual behavior
* Writing clear test cases

## What I Learned

A test case should be specific enough that another tester can understand what to do and what result to expect.
