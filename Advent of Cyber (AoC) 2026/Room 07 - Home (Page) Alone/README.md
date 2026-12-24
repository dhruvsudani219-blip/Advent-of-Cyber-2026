# Advent of Cyber 2026 – Day 7: Home (Page) Alone

**Platform:** TryHackMe  
**Room Creator:** Cyber with Nelia  
**Category:** Web Fundamentals / HTTP / Web Technologies  
**Difficulty:** Beginner

## 1. Room Overview

This room introduces the basic technologies behind websites and explains how browsers communicate with web servers.

Through an interactive phishing-page demonstration, the room explores HTML, CSS, JavaScript, DNS resolution, HTTP requests, and server responses.

It also demonstrates how to inspect a webpage's source code and understand the network communication that takes place when a user visits a website or submits a form.

## 2. Learning Objectives

- Understand the basic structure of a webpage.
- Learn the roles of HTML, CSS, and JavaScript.
- Understand how web browsers communicate with servers.
- Learn how DNS resolves domain names into IP addresses.
- Understand HTTP requests and responses.
- Differentiate between GET and POST methods.
- Identify HTTP headers and status codes.
- Understand the importance of HTTPS encryption.

## 3. Key Concepts Learned

### 3.1 HTML, CSS, and JavaScript

Modern websites commonly use three fundamental technologies to build and operate webpages.

| Technology | Full Form                 | Purpose                                                    |
|------------|---------------------------|------------------------------------------------------------|
| HTML       | HyperText Markup Language | Defines the structure and content of a webpage.            |
| CSS        | Cascading Style Sheets    | Controls the appearance, layout, and styling of a webpage. |
| JavaScript | JavaScript                | Adds interactive and dynamic functionality to a webpage.   |

**Understanding the difference:**

- HTML creates the webpage structure.
- CSS makes the webpage visually attractive.
- JavaScript makes the webpage interactive.

### 3.2 HTML Forms and Data Submission

HTML forms allow users to enter information and submit it to a web server.

Common examples include:

- Login forms.
- Registration forms.
- Contact forms.
- Search fields.

When a form is submitted, the browser can send the entered information to a server through an HTTP request.

The room demonstrates a POST request when the demonstration form is submitted.

**Security takeaway:** Attackers may create fake login pages to collect credentials. Always verify the website's authenticity before entering sensitive information.

### 3.3 Domain Name System (DNS)

DNS stands for Domain Name System.

It translates human-readable domain names into IP addresses that computers use to communicate over networks.

For example:

`example.com → IP Address`

Basic DNS resolution process:

1. A user enters a domain name in the browser.
2. The browser or operating system checks available DNS information.
3. A DNS resolver obtains the corresponding IP address if needed.
4. The browser uses that address to connect to the web server.

**Security takeaway:** DNS is an important part of web communication because browsers need to locate the destination server.

### 3.4 HTTP (HyperText Transfer Protocol)

HTTP is an application-layer protocol used for communication between web clients and servers.

A browser sends an HTTP request, and the server returns an HTTP response.

Two important HTTP methods introduced in the room are:

| Method | Purpose                                                    |
|--------|------------------------------------------------------------|
| GET    | Requests information or resources from a server.           |
| POST   | Sends data to a server, commonly through form submissions. |

**Example:**

- GET: Retrieving a webpage.
- POST: Submitting information through a login form.

### 3.5 HTTP Request and Response

An HTTP request is sent by the client to ask the server for a resource or perform an action.

An HTTP response is returned by the server with the requested content or the result of the operation.

An HTTP request commonly contains:

- Request method.
- Requested path.
- HTTP version.
- Request headers.
- Optional request body.

An HTTP response commonly contains:

- HTTP version.
- Status code.
- Status message.
- Response headers.
- Optional response body.

### 3.6 HTTP Headers

HTTP headers provide additional information about requests and responses.

For example:

| Header          | Purpose                                             |
|-----------------|-----------------------------------------------------|
| User-Agent      | Identifies information about the client software.   |
| Host            | Identifies the target host requested by the client. |
| Content-Type    | Indicates the media type of the message body.       |
| Content-Length  | Specifies the size of the message body in bytes.    |

**Security takeaway:** HTTP headers provide useful information during web application analysis and troubleshooting.

### 3.7 HTTP Status Codes

HTTP status codes indicate the result of a client's request.

Common examples:

| Status Code               | Meaning                                                       |
|---------------------------|---------------------------------------------------------------|
| 200 OK                    | Request completed successfully.                               |
| 301 Moved Permanently     | Resource has been permanently redirected.                     |
| 400 Bad Request           | Server cannot process the request due to a client-side error. |
| 403 Forbidden             | Server refuses access to the requested resource.              |
| 404 Not Found             | Requested resource could not be found.                        |
| 500 Internal Server Error | Server encountered an unexpected error.                       |

### 3.8 HTTPS (HyperText Transfer Protocol Secure)

HTTPS is the secure version of HTTP.

It uses TLS (Transport Layer Security) to protect communication between a browser and a web server.

Its main security benefits include:

- **Confidentiality:** Encrypts communication to prevent unauthorized reading.
- **Integrity:** Helps detect unauthorized modification of transmitted data.
- **Authentication:** Uses digital certificates to help verify the server's identity.

**Security takeaway:** HTTPS protects data in transit, but it does not automatically guarantee that a website itself is trustworthy.

## 4. Practical Investigation

The room uses a static demonstration website to connect webpage structure with browser network activity.

### Step 1: Inspect the Demonstration Website

Open **View Site** in Task 2 and examine the webpage under the **The Site** tab.

Observe:
- Page layout.
- Text and content.
- Forms and buttons.
- Overall website appearance.

**Learning outcome:** Understand what a webpage looks like from a visitor's perspective.

### Step 2: Examine the Source Code

Open the **The Code** tab to inspect the technologies used to build the webpage.

Focus on:
- HTML structure.
- CSS styling rules.
- JavaScript functionality.

**Learning outcome:** Understand how frontend technologies work together to create a webpage.

### Step 3: Understand Form Submission

Observe the demonstration form and how submitting it generates a POST request.

**Learning outcome:** Understand how information entered into a webpage can be transmitted to a server.

**Safety note:** Never enter real passwords or personal information into demonstration phishing forms.

### Step 4: Examine DNS Resolution

Open the **The Request** tab and inspect the DNS LOOKUP section.

Observe how the domain name is resolved into an IP address.

**Learning outcome:** Understand how browsers locate web servers using DNS.

### Step 5: Analyze HTTP Requests

Inspect the REQUEST section.

Pay attention to:
- Request method.
- Requested path.
- HTTP version.
- Request headers.
- User-Agent information.

**Learning outcome:** Understand the information a browser sends when communicating with a web server.

### Step 6: Analyze HTTP Responses

Inspect the RESPONSE section, particularly its first line.

Identify:
- HTTP version.
- Status code.
- Status message.
- Response headers.

**Learning outcome:** Understand how servers communicate the result of a client's request.

## 5. Web Technologies and Protocols Reference

| Technology / Protocol | Main Purpose                             |
|-----------------------|------------------------------------------|
| HTML                  | Defines webpage structure.               |
| CSS                   | Controls webpage styling.                |
| JavaScript            | Adds webpage interactivity.              |
| DNS                   | Resolves domain names into IP addresses. |
| HTTP                  | Enables browser-server communication.    |
| HTTPS                 | Protects HTTP communication using TLS.   |
| GET                   | Retrieves resources from a server.       |
| POST                  | Submits data to a server.                |

## 6. Key Takeaways

- HTML, CSS, and JavaScript are fundamental technologies used to build websites.
- HTML forms can transmit user information through HTTP requests.
- DNS translates domain names into IP addresses.
- HTTP enables communication between browsers and web servers.
- GET is commonly used to retrieve resources, while POST is commonly used to submit data.
- HTTP headers provide additional information about requests and responses.
- HTTP status codes indicate the result of a request.
- HTTPS uses TLS to protect communication between clients and servers.
- Inspecting webpage source code and network requests helps understand how websites operate.

## 7. Conclusion

This room provided a practical introduction to web technologies and browser-server communication.

It demonstrated how HTML, CSS, and JavaScript create webpages and how DNS, HTTP methods, headers, and status codes support communication between browsers and web servers.

These fundamentals are important for understanding web application security, phishing investigations, and penetration testing.

**Main Lesson:** To understand web application security, first understand how webpages are built, how browsers communicate with servers, and how HTTP requests and responses work.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Home (Page) Alone – Cyber with Nelia