# Advent of Cyber 2026 – Day 9: Next Door Neighbour

**Platform:** TryHackMe  
**Room Creator:** Medusa  
**Category:** Web Application Security / Access Control  
**Difficulty:** Beginner

---

## 1. Room Overview

In this room, I learned about **Insecure Direct Object Reference (IDOR)**, a web application vulnerability that occurs when an application allows users to access resources belonging to other users without properly checking their permissions.

The practical investigation involved a subscriber portal where changing a `user_id` value in the URL allowed access to another subscriber's private information.

This room demonstrated why authentication alone is not enough to protect user data. Applications must also enforce proper authorization checks.

## 2. Learning Objectives

- Understand what IDOR is and how it works.
- Learn the difference between authentication and authorization.
- Understand how user-controlled identifiers can create security risks.
- Learn why Base64 encoding does not provide security.
- Understand why random identifiers alone cannot prevent IDOR.
- Identify how organizations can prevent broken access control.

## 3. Key Concepts Learned

### 3.1 Insecure Direct Object Reference (IDOR)

IDOR is a vulnerability that occurs when an application uses a user-controlled identifier to access a resource but fails to verify whether the current user has permission to access it.

For example, a subscriber portal may use the following URL:

```text
http://example.com/account?user_id=54
```

If changing `user_id=54` to `user_id=55` displays another subscriber's private information, the application has an access-control vulnerability.

**Why it happens:**

- The application accepts an identifier supplied by the user.
- The server retrieves the requested record.
- The server fails to verify whether the signed-in user is authorized to access that record.

### 3.2 Authentication vs Authorization

These two concepts are important for securing web applications.

| Authentication                                               | Authorization                         |
|--------------------------------------------------------------|---------------------------------------|
| Verifies who the user is.                                    | Determines what the user can access.  |
| Usually involves login credentials or other identity checks. | Checks permissions and access rights. |
| Answers: Who are you?                                        | Answers: What are you allowed to do?  |

**Example:** Logging into a subscriber portal proves your identity. However, it does not automatically give you permission to view another subscriber's account.

### 3.3 Base64 Encoding Is Not Encryption

Base64 is an encoding method that converts data into a different representation. It does not encrypt or protect the information.

For example:

```text
Original value: 54
Base64 value: NTQ=
```

The encoded value can easily be decoded:

```bash
echo "NTQ=" | base64 --decode
```

**Important:** Encoding an identifier does not prevent users from discovering or changing it. Access control must be enforced independently of the identifier's format.

### 3.4 Why Random Identifiers Are Not Enough

Applications may use random or unpredictable identifiers instead of simple sequential numbers.

This can make identifiers harder to guess, but it does not solve the underlying access-control problem.

If an attacker obtains a valid identifier for another user's account, they may still access that account if the server does not verify permissions.

Therefore, unpredictable identifiers should only be considered an additional security measure, not the primary protection.

## 4. Practical Investigation

### 4.1 Accessing the Subscriber Portal

I used the provided lab environment and opened the Gazette subscriber portal through a web browser.

I signed in using my own subscriber account and examined the URL.

### 4.2 Identifying the IDOR Vulnerability

After signing in, I noticed that the URL contained a `user_id` parameter.

The application used this identifier to determine which subscriber account information to display.

By changing the identifier, I discovered that the application could display another subscriber's private account information without properly checking authorization.

**The lower the number, the more you reach near the privileged accounts.**

**Security finding:** The application trusted the supplied identifier instead of verifying whether the authenticated user had permission to access the requested account.

### 4.3 Understanding the Base64 Example

The room also demonstrated that identifiers can be encoded using Base64.

For example:

```text
user_id=NTQ=
```

The value `NTQ=` represents the number `54` in Base64.

However, encoding does not provide access control because the value can be decoded and modified.

## 5. How Organizations Can Prevent IDOR

Organizations should implement proper server-side authorization checks for every request that accesses a protected resource.

**Recommended security practices:**

1. **Server-side authorization:** Verify that the signed-in user has permission to access the requested resource before returning data.
2. **Object ownership checks:** Confirm that the requested account or record belongs to the current user, unless another permission explicitly allows access.
3. **Access control on every request:** Never assume that a user who has already logged in can access every resource.
4. **Avoid trusting user-controlled identifiers:** Treat URL parameters, form fields, and request data as untrusted input.
5. **Use unpredictable identifiers carefully:** Random identifiers can make guessing harder, but they must not replace authorization checks.
6. **Security testing:** Test whether changing object identifiers allows unauthorized access to other users' information.

### Example of the Correct Security Approach

When a signed-in user requests account `54`, the server should:

1. Identify the authenticated user.
2. Receive the requested account identifier.
3. Check whether that user is authorized to access account `54`.
4. Return the account information only if access is permitted.
5. Otherwise, deny the request.

## 6. Key Takeaways

- IDOR is a broken access-control vulnerability.
- User-controlled identifiers can expose private information when authorization checks are missing.
- Authentication and authorization are two different security concepts.
- Base64 is encoding, not encryption.
- Random identifiers do not guarantee secure access control.
- Authorization must be checked on the server for every protected request.
- Users should only be able to access resources they are authorized to view.

## 7. Conclusion

This room helped me understand how IDOR vulnerabilities can expose sensitive user information in web applications.

I learned how changing a URL parameter can reveal an access-control weakness and why hiding, encoding, or randomizing identifiers is not a proper security solution.

The most important lesson is that **the server must verify authorization before providing access to any protected resource.**

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Next Door Neighbour