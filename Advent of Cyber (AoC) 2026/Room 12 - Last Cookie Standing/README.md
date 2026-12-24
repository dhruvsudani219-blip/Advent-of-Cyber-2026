# Advent of Cyber 2026 – Day 12: Last Cookie Standing

**Platform:** TryHackMe  
**Room Creator:** Bitten Tech  
**Category:** Web Application Security / Race Conditions  
**Difficulty:** Beginner

---

## 1. Room Overview

In this room, I learned about **Race Condition vulnerabilities** and how multiple requests executing at nearly the same time can cause unexpected behaviour in a web application.

The practical investigation involved the Wareville Incident Review Portal, where users could request an investigation token for a report.

The application had a business rule that each report should have only one valid investigation token. However, by sending multiple requests concurrently, I learned how an attacker could potentially bypass this restriction.

This room demonstrated why applications must handle concurrent requests safely.

## 2. Learning Objectives

- Understand what a race condition is.
- Learn how concurrent requests interact with shared application data.
- Identify race conditions in web applications.
- Understand the difference between sequential and concurrent requests.
- Inspect HTTP requests and responses using browser developer tools.
- Use Python and the `requests` library to send concurrent requests.
- Learn defensive techniques for preventing race conditions.

## 3. Key Concepts Learned

### 3.1 Race Condition

A Race Condition occurs when multiple operations access or modify shared data at nearly the same time, and the final result depends on the timing or order of their execution.

It can happen when an application does not properly coordinate concurrent operations.

**Simple example:**

Imagine a system where each report is allowed to have only one investigation token.

1. Request A checks whether a token already exists.
2. Request B checks the same condition before Request A finishes.
3. Both requests find that no token exists.
4. Both requests attempt to create a token.

As a result, the application may issue more than one token when only one should be allowed.

### 3.2 Sequential vs Concurrent Requests

| Sequential Requests                                              | Concurrent Requests                                                      |
|------------------------------------------------------------------|--------------------------------------------------------------------------|
| Requests execute one after another.                              | Multiple requests execute with overlapping execution times.              |
| The previous operation usually completes before the next begins. | Operations may access shared data before previous changes are completed. |
| Timing-related issues may remain hidden.                         | Can expose race condition vulnerabilities.                               |

### 3.3 HTTP POST Method

The HTTP POST method is commonly used to submit data or perform actions that change server-side state.

In this room, the investigation token was issued through a POST request.

The endpoint followed this pattern:

```text
/api/reports/{id}/issue-token
```

For report 12, the request targeted the corresponding report-specific endpoint.

**Important:** POST requests are not automatically protected against duplicate operations. The server must enforce the application's business rules.

### 3.4 Atomic Operations

An atomic operation is an operation that executes as a single indivisible unit.

Other operations cannot interfere with it halfway through its execution.

Atomic operations help prevent race conditions because the application can safely check and update shared data without allowing competing requests to violate the same rule.

### 3.5 Idempotency

An operation is idempotent when repeating the same request produces the same intended result without creating additional unintended effects.

For example, requesting an investigation token multiple times should not create multiple tokens if the business rule allows only one.

An **idempotency key** can help a server recognise repeated requests and avoid processing the same operation more than once.

## 4. Practical Investigation

### 4.1 Connecting to the Portal

I started the AttackBox and opened the Wareville Incident Review Portal using a web browser.

The room required the AttackBox, but a separate target virtual machine was not needed.

### 4.2 Exploring Normal Portal Behaviour

I explored the portal and located the **Issue Investigation Token** action for report 12.

I clicked the button once and inspected the browser's network activity to understand the request and response.

I identified the following details:

| Item             | Observation                              |
|------------------|------------------------------------------|
| Action           | Issue Investigation Token                |
| HTTP Method      | POST                                     |
| Endpoint Pattern | `/api/reports/{id}/issue-token`          |
| Report ID        | 12                                       |
| Business Rule    | One valid investigation token per report |

I then clicked the button again to observe how the application handled a second request during normal sequential usage.

### 4.3 Testing Concurrent Requests

After understanding the normal behaviour, I reset the lab so that the report had no existing token.

I then used Python and the `requests` library to send multiple POST requests close together.

The purpose was to test whether overlapping requests could bypass the application's one-token restriction.

**Security finding:** Concurrent requests can expose timing gaps in application logic when the server does not safely coordinate access to shared data.

### 4.4 Verifying the Result

After running the room-provided Python script, I refreshed the portal and opened **Token History**.

I compared the portal's recorded token history with the success responses returned by the script.

This helped me verify whether concurrent requests had caused the application to issue multiple tokens.

## 5. Tools and Techniques Used

| Tool / Technique           | Purpose                                               |
|----------------------------|-------------------------------------------------------|
| TryHackMe AttackBox        | Access the lab environment.                           |
| Web Browser                | Interact with the incident review portal.             |
| Browser Developer Tools    | Inspect HTTP requests and responses.                  |
| HTTP POST                  | Understand the state-changing token issuance request. |
| Python                     | Automate multiple requests.                           |
| Python `requests` Library  | Send HTTP requests to the application.                |
| Concurrent Request Testing | Identify possible race condition vulnerabilities.     |
| Token History              | Verify the result of the test.                        |

## 6. How Organizations Can Prevent Race Conditions

Organizations should ensure that critical operations remain safe even when multiple requests arrive simultaneously.

### 6.1 Use Atomic Operations

Combine the validation and state update into a single atomic operation wherever possible.

This prevents multiple requests from independently passing the same condition before any of them updates the data.

### 6.2 Use Database Transactions and Locks

Database transactions and appropriate locking mechanisms help coordinate concurrent operations.

For example, the application can ensure that only one request successfully claims an investigation token for a particular report.

### 6.3 Re-check Business Rules

The server must verify the one-token restriction at the time of the actual state change, not only during an earlier check.

### 6.4 Implement Idempotency

Use idempotency keys or equivalent server-side mechanisms to prevent repeated requests from creating duplicate effects.

### 6.5 Test Concurrent Operations

Test important application functions with multiple simultaneous requests.

Pay special attention to operations involving:

- Payments and financial transactions.
- Coupon and discount redemption.
- Inventory management.
- Account balance updates.
- Token and resource issuance.

## 7. Key Takeaways

- Race conditions occur when concurrent operations interact with shared data unsafely.
- Sequential testing may not reveal timing-related vulnerabilities.
- Concurrent requests can cause business rules to be violated.
- HTTP POST is commonly used for state-changing operations.
- Python's `requests` library can help automate HTTP request testing.
- Atomic operations, database transactions, and locks help prevent race conditions.
- Idempotency helps prevent duplicate effects from repeated requests.
- Critical business rules must always be enforced on the server.

## 8. Conclusion

This room helped me understand how race condition vulnerabilities can affect web application logic.

I learned how to inspect HTTP POST requests, compare sequential and concurrent behaviour, and use Python to test multiple requests against a web application.

The most important lesson is that **critical operations must be handled safely even when multiple requests arrive at the same time.**

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Last Cookie Standing