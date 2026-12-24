# Advent of Cyber 2026 – Day 10: Let Myself In

**Platform:** TryHackMe  
**Room Creator:** cyb3rvalkyrie  
**Category:** Web Application Security / SQL Injection  
**Difficulty:** Beginner

---

## 1. Room Overview

In this room, I learned about **SQL Injection (SQLi)** and how attackers can exploit vulnerable login forms to bypass authentication.

The practical exercise used a simulated Bank of Wareville login portal. Its Query Preview feature displayed how user-provided input was inserted into an SQL query.

By crafting input that changed the query's logic, I learned how a vulnerable application could allow access without valid credentials.

The room also demonstrated how **parameterised queries** prevent this type of SQL injection.

## 2. Learning Objectives

- Understand SQL Injection and authentication bypass.
- Learn how vulnerable SQL queries can be manipulated.
- Understand how user input can change SQL query logic.
- Observe how SQL queries are constructed during login.
- Understand the difference between vulnerable and secure query construction.
- Learn how parameterised queries help prevent SQL injection.

## 3. Key Concepts Learned

### 3.1 SQL Injection (SQLi)

SQL Injection is a web application vulnerability that occurs when an application includes untrusted user input in an SQL query without properly separating data from SQL instructions.

An attacker can manipulate the query's logic by providing specially crafted input.

**Why it happens:**

- An application accepts user input.
- The input is directly combined with an SQL query.
- The database interprets the input as part of the SQL instructions.
- The query may perform an unintended operation.

### 3.2 Authentication Bypass

Authentication bypass occurs when someone gains access to an application without successfully providing valid authentication credentials.

In a vulnerable login system, SQL injection may allow an attacker to manipulate the login query and bypass the normal password verification process.

### 3.3 How a Vulnerable Login Query Works

A simplified login query might look like this:

```sql
SELECT * FROM users
WHERE username = 'user_input'
AND password = 'password_input';
```

The application checks whether a database record matches the supplied username and password.

If the application directly concatenates untrusted input into this query, an attacker may manipulate its conditions.

**Important:** The problem is not SQL itself. The problem is unsafe handling of user input when constructing SQL queries.

### 3.4 Parameterised Queries

Parameterised queries are a secure method of executing SQL statements by separating SQL instructions from user-provided values.

Instead of directly inserting input into the SQL query, the application uses placeholders and supplies the values separately.

Example:

```sql
SELECT * FROM users
WHERE username = ?
AND password = ?;
```

The application binds the username and password as parameters.

**Benefits:**

- User input is treated as data rather than SQL instructions.
- Prevents input from changing the intended query structure.
- Reduces the risk of SQL injection.
- Provides a safer way to interact with databases.

## 4. Practical Investigation

### 4.1 Exploring the Bank of Wareville Portal

I opened the Bank of Wareville portal using the green **View Site** button.

The room provided a browser-based simulation with a login form and a Query Preview feature.

I observed how the application inserted the entered username and password into its SQL query.

### 4.2 Testing the Login Query

I entered crafted input into the login form and observed how the Query Preview changed.

The exercise demonstrated how specially constructed input could modify the query's conditions and make the authentication check succeed without valid credentials.

**Security finding:** The simulated application was vulnerable because user input could influence the SQL query's logic.

### 4.3 Accessing the Admin Dashboard

After successfully bypassing the simulated login, I accessed the admin dashboard.

I inspected the dashboard to understand how the application handled authentication and how the vulnerable query differed from a secure implementation.

### 4.4 Understanding the Secure Solution

The dashboard included a **How to Fix This** panel.

It demonstrated how parameterised queries prevent user input from being interpreted as executable SQL instructions.

This helped me understand the difference between vulnerable query construction and secure database interaction.

## 5. Tools and Techniques Used

| Tool / Feature        | Purpose                                                 |
|-----------------------|---------------------------------------------------------|
| Web Browser           | Access the simulated banking portal.                    |
| Login Form            | Understand how authentication input is processed.       |
| Query Preview         | Observe how user input affects SQL query construction.  |
| SQL Injection         | Demonstrate manipulation of vulnerable SQL query logic. |
| Parameterised Queries | Understand the secure approach to database queries.     |

**Lab Environment:** Browser-based simulation. No AttackBox, virtual machine, or VPN was required.

## 6. Key Takeaways

- SQL Injection occurs when untrusted input is improperly included in SQL queries.
- Vulnerable login forms can allow authentication bypass.
- SQL query logic should never be controlled by untrusted user input.
- Parameterised queries separate SQL instructions from user-provided data.
- Secure database interaction is essential for protecting user accounts.
- Always validate and handle user input safely.
- Security testing should examine how applications interact with their databases.

## 7. Defensive Recommendations

Organizations should follow these security practices:

1. **Use parameterised queries:** Keep user input separate from SQL instructions.
2. **Avoid SQL string concatenation:** Never construct SQL queries by directly combining untrusted input with query text.
3. **Use secure database libraries:** Prefer prepared statements and trusted database access methods.
4. **Apply least privilege:** Give database accounts only the permissions they require.
5. **Handle errors securely:** Avoid exposing database errors and internal query details to users.
6. **Perform security testing:** Regularly test login forms and other database-driven features for SQL injection vulnerabilities.

## 8. Conclusion

This room helped me understand how SQL Injection can manipulate vulnerable database queries and bypass application authentication.

I learned how to observe SQL query construction through the Query Preview and compare vulnerable query behavior with a secure implementation.

The most important lesson is that **user input must always be treated as data, never as executable SQL instructions.**

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Let Myself In