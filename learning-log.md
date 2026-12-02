# QA Learning Log

## August 23, 2026

### What I learned

Today I learned the fundamentals of Manual QA:

* QA vs Software Testing
* SDLC
* STLC
* Test Scenarios
* Test Cases
* Bug Lifecycle
* Severity vs Priority
* Functional vs Non-functional Testing
* Smoke Testing
* Sanity Testing
* Regression Testing
* Exploratory Testing
* Agile/Scrum and how QA works in a development team

### What clicked for me

I understood that testing isn't just about finding bugs.

A QA tester needs to understand what the software is supposed to do, think about what could go wrong, design tests, communicate defects clearly, and work with the rest of the team.

### What I practiced

I created login test cases and started thinking about positive, negative, and boundary scenarios.

### What I still need to understand

* Test design techniques
* Equivalence partitioning
* Boundary value analysis
* Decision tables
* State transition testing

### Next

Learn and practice test design techniques.

## August 31, 2026

### What I learned

Today I learned the fundamentals of Test Design:

* Why test design techniques are important
* Equivalence Partitioning (EP)
* Boundary Value Analysis (BVA)
* Decision Table Testing
* State Transition Testing
* Error Guessing
* Positive and Negative Testing

### What clicked for me

I understood that good testing isn't about randomly trying inputs.

Test design techniques help me decide what to test and why.

Instead of testing every possible input, I can identify representative test cases that give me better coverage with less unnecessary effort.

I also learned that different requirements call for different techniques:

* EP => divide inputs into valid and invalid groups
* BVA => focus on values around boundaries
* Decision Tables => test combinations of conditions and business rules
* State Transition => test how the system behaves when moving between states
* Error Guessing => use experience and intuition to predict likely failures
* Positive/Negative Testing => verify both expected and invalid behavior

### What I practiced

I practiced applying test design techniques to real requirements.

For example:

* Used EP + BVA for a product quantity range.
* Used a Decision Table for checkout conditions.
* Used State Transition Testing for payment states.
* Used Positive and Negative Testing for input validation.
* Thought about edge cases such as maximum order limits and actions that should not be allowed after an order reaches a certain state.

### What I still need to understand

* Writing professional test cases
* Choosing the right test cases from my test designs
* Test data
* Preconditions and postconditions
* Expected vs. actual results
* Test execution

### Next

Move from designing tests to writing and executing professional test cases.

## September 21, 2026

### What I learned

Today I started learning **Test Execution & Documentation**.

I learned about:

* Writing professional test cases
* Test case structure
* Test scenarios vs. test cases
* Test data
* Preconditions and postconditions
* Expected vs. actual results
* Test execution
* Test statuses: Pass, Fail, Blocked, and Not Run
* Bug reporting
* Test execution reports
* Test summary reports
* Requirements Traceability Matrix (RTM)

### What clicked for me

I understood that writing a test case is only part of the testing process.

A QA tester also needs to **execute the test, record what actually happened, compare it with the expected result, and document any differences clearly**.

I also understood the difference between a test scenario and a test case:

* A **test scenario** describes what needs to be tested at a high level.
* A **test case** describes how to test it in detail.

Test documentation makes testing **repeatable, measurable, and easier for the team to understand**.

### What I practiced

I practiced writing professional test cases with:

* Test case IDs
* Test case descriptions
* Preconditions
* Test data
* Test steps
* Expected results
* Actual results
* Test status

I also practiced executing test cases and recording whether they **Passed, Failed, were Blocked, or were Not Run**.

I created test scenarios and test cases for features such as:

* User Login
* Product Search

I also practiced documenting bugs found during test execution and linking them back to the relevant test cases and requirements.

### What I still need to understand

* Writing clear and reproducible bug reports
* Test execution and summary reports
* Requirements Traceability Matrix (RTM)
* How to organize test documentation for a real QA project
* How all these documents fit together during a testing cycle

### Next

Complete a practical QA project by creating and executing test documentation for a real-world application.

## October 2, 2026

### What I learned

Today I learned the fundamentals of **Test Planning**:

* What is Test Planning?
* Purpose of a Test Plan
* Test Plan structure
* Test objectives
* Test scope
* In-scope and out-of-scope features
* Testing types
* Test environment
* Test data
* Roles and responsibilities
* Test schedule
* Entry and exit criteria
* Risks and assumptions
* Deliverables

### What clicked for me

I understood that testing should not begin with simply opening the application and looking for bugs.

**Test planning helps define what we are going to test, how we will test it, who will do the testing, what resources we need, and when the testing should happen.**

I also learned that defining the **scope** is important because we cannot necessarily test everything.

A good test plan sets clear expectations for the testing process and helps the team understand what is covered and what is not.

### What I practiced

I created a **Test Plan for QuickBite: A Food Delivery Web Application**.

I defined:

* Test Plan ID
* Test objectives
* Scope
* In-scope features
* Out-of-scope features
* Testing types
* Test environment
* Test roles and responsibilities
* Test schedule
* Entry and exit criteria
* Risks and assumptions
* Test deliverables

The application features included:

* User Registration
* User Login
* Restaurant Search
* Menu Viewing
* Adding Food to Cart
* Placing Orders
* Order History

### What I still need to understand

* How to identify testing risks more effectively
* How to define realistic entry and exit criteria
* How to estimate testing effort and timelines
* How Test Plans are used in real QA teams

### Next

Continue practicing Test Planning and learn how to create a complete, professional test plan for a real-world application.

## October 24, 2026

### What I learned

Today I learned the fundamentals of Web Testing:

- How web applications work
- Client-server architecture
- HTTP and HTTPS
- HTTP methods: GET, POST, PUT, PATCH, and DELETE
- HTTP status codes
- Request and response headers
- Cookies and sessions
- Browser DevTools
- Inspecting network requests and responses
- Basic web security testing
- Authentication and authorization
- Identifying potential security defects

### What clicked for me

I understood that testing a web application involves more than checking whether the user interface works correctly.

A QA tester also needs to understand how the browser communicates with the server, how requests and responses work, and how to investigate problems using browser developer tools.

I also learned that the Network tab can help me investigate what happens behind the scenes when I perform an action, such as logging in or placing an order.

For security testing, I understood that I need to investigate suspicious behavior carefully and collect evidence before reporting a confirmed defect.

### What I practiced

I practiced using browser DevTools to investigate web application behavior.

My practical exercises included:

- Inspecting HTTP requests and responses in the Network tab
- Identifying HTTP methods and status codes
- Examining request and response headers
- Observing how the application behaves during authentication
- Investigating whether protected pages remain accessible after logout
- Checking how the application handles unauthorized access
- Recording evidence to support potential security defect reports

I also practiced distinguishing between a potential security issue and a confirmed defect, using observed behavior and available evidence to support my findings.

### What I still need to understand

- HTTP request and response analysis in more depth
- Common web security vulnerabilities
- How to document reproducible security defects
- How to use DevTools more effectively during investigations

### Next

Continue practicing web testing and learn more about web security testing, including common web security vulnerabilities and document findings clearly.

## November, 12 2026

### What I learned

Today I learned the fundamentals of API Testing:

- What APIs are and how they work
- How frontend applications communicate with backend services
- HTTP methods: GET, POST, PUT, PATCH, and DELETE
- HTTP status codes
- Request headers and response headers
- JSON request and response bodies
- API testing with Postman
- API test scenarios and test cases
- Authentication and authorization
- Token-based authentication
- Positive and negative API testing
- API security testing
- SQL injection concepts
- Writing automated API assertions in Postman

### What clicked for me

I understood that API testing allows QA testers to verify how different parts of an application communicate without relying on the user interface.

An API can return a successful status code while still providing incorrect data or exposing sensitive information.

I also learned that testing APIs involves checking more than status codes. I need to verify response bodies, headers, data accuracy, authentication, authorization, and how the API handles invalid requests.

### What I practiced

I practiced API testing using Postman and JSONPlaceholder.

My exercises included:

- Sending GET, POST, PUT, PATCH, and DELETE requests.
- Checking HTTP status codes and response bodies.
- Testing valid and invalid registration data.
- Writing API test scenarios and test cases.
- Testing login and token authentication scenarios.
- Checking missing, invalid, expired, and tampered tokens.
- Investigating authorization issues such as IDOR.
- Testing restaurant search with valid and potentially malicious inputs.
- Writing bug reports for API defects.
- Creating basic automated assertions in Postman using JavaScript.

I also practiced writing test cases for the QuickBite API.

### What I still need to understand

- Writing more advanced Postman automation scripts.
- Organizing API test collections.
- Environment variables and reusable test data.
- Chaining API requests.
- Running automated API test collections.
- API performance testing.
- Integrating API tests into CI/CD pipelines.

### Next

Move to **Level 7 — SQL & Database Testing** and learn how to verify data stored in databases, write SQL queries, and identify data-related defects.

## November, 24 2026

### What I learned

Today I learned the fundamentals of SQL and Database Testing:

- Database, DBMS, and RDBMS
- Tables, rows, and columns
- SQL basics
- SELECT, INSERT, UPDATE, and DELETE
- Filtering and sorting records
- SQL JOIN operations
- Aggregate functions: COUNT, SUM, AVG, MIN, and MAX
- GROUP BY and HAVING
- Database constraints: PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK, and DEFAULT
- Data integrity testing
- API and database verification
- Database transactions: COMMIT and ROLLBACK

### What clicked for me

I understood that API testing alone isn't always enough to confirm that an application handles data correctly.

A successful API response doesn't necessarily mean the correct data was stored in the database.

As a QA tester, I need to verify that data is inserted, updated, retrieved, and deleted correctly.

I also learned that database constraints help maintain data integrity, while transactions ensure that related database operations are completed successfully or rolled back when something goes wrong.

### What I practiced

I practiced writing SQL queries and verifying database behavior.

My exercises included:

- Retrieving records using SELECT.
- Filtering records using WHERE.
- Inserting, updating, and deleting records.
- Joining related tables.
- Using aggregate functions and GROUP BY.
- Testing database constraints.
- Verifying order totals and statuses.
- Comparing API responses with database records.
- Testing database transactions using COMMIT and ROLLBACK.
- Investigating scenarios that could cause duplicate records or overselling.

I also practiced using QuickBite order examples to verify data consistency between the API and database.

### What I still need to understand

- Writing more complex SQL queries.
- Advanced JOIN operations and subqueries.
- Database performance testing.
- Indexing and query optimization.
- Working with database testing tools.
- Automating database tests.

### Next

Move to **Level 8 — Test Automation** and learn how to automate repetitive tests using automation tools and frameworks.