# Advent of Cyber 2026 – Day 8: Behind Every Door

**Platform:** TryHackMe  
**Room Creator:** Brendis!  
**Category:** Web Enumeration / Directory Brute-Forcing  
**Difficulty:** Beginner

---

## 1. Room Overview

In this room, I learned how attackers discover hidden directories and files on a web server using directory brute-forcing techniques.

A website may contain pages that are not linked from its homepage. However, these pages can still be accessible if someone knows their URLs. Attackers use automated tools such as **Gobuster** to discover these hidden resources.

The room demonstrated how exposed configuration files can reveal sensitive information, including credentials, and how attackers may use this information to access administrative areas.

## 2. Learning Objectives

- Understand directory brute-forcing and its purpose.
- Learn the difference between Pure Brute Force and Dictionary Attacks.
- Understand how to use Gobuster for web directory enumeration.
- Identify hidden directories and files on a web server.
- Understand HTTP response codes during enumeration.
- Recognise the security risks of exposed configuration files.

## 3. Key Concepts Learned

### 3.1 Directory Brute-Forcing

Directory brute-forcing is a web enumeration technique used to discover hidden directories and files on a website.

A tool sends HTTP requests using different possible names and checks the server's responses.

For example, a website may have an administrative page that is not linked anywhere on the homepage. Directory brute-forcing can help discover its URL.

### 3.2 Pure Brute Force

Pure Brute Force tries a large number of possible combinations to discover a valid directory or file name.

- It can generate many possible combinations.
- It may require significant time and resources.
- It is useful when the possible names are not known in advance.

### 3.3 Dictionary Attack

A Dictionary Attack uses a predefined list of commonly used words, directory names, and file names.

- It tests entries from an existing wordlist.
- It is generally faster than trying every possible combination.
- Its success depends on the quality of the wordlist.

### 3.4 Difference Between the Techniques

| Technique               | Working Method                                                                                 |
|-------------------------|------------------------------------------------------------------------------------------------|
| Pure Brute Force        | Tests generated combinations of possible names.                                                |
| Dictionary Attack       | Tests words and names from a predefined list.                                                  |
| Directory Brute-Forcing | Uses automated requests to discover website directories and files; it commonly uses wordlists. |

### 3.5 HTTP Response Codes

During enumeration, HTTP response codes help identify how the server responds to requested paths.

| Status Code           | Meaning                                     |
|-----------------------|---------------------------------------------|
| 200 OK                | The requested resource is accessible.       |
| 301 Moved Permanently | The resource redirects to another location. |
| 403 Forbidden         | Access to the resource is denied.           |
| 404 Not Found         | The requested resource was not found.       |

A `301` response may still indicate an interesting resource because the requested path redirects elsewhere.

## 4. Practical Investigation

### 4.1 Checking Website Availability

First, I started the target machine and AttackBox, then opened the Wareville Gazette website to confirm that the web server was reachable.

Checking availability is important before starting enumeration.

### 4.2 Using Gobuster

I used **Gobuster**, a command-line tool that helps discover directories and files on web servers.

The following command performs directory enumeration:

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
```

**Command explanation:**

| Option     | Purpose                                  |
|------------|------------------------------------------|
| `gobuster` | Runs the Gobuster tool.                  |
| `dir`      | Selects directory/file enumeration mode. |
| `-u`       | Specifies the target website URL.        |
| `-w`       | Specifies the wordlist to use.           |

### 4.3 Searching for Specific File Extensions

I also used the `-x` option to search for files with the `.env` extension.

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env
```

The `-x env` option tells Gobuster to check for files ending in `.env`.

### 4.4 Findings

During the enumeration process, I discovered:

1. A hidden administrative route that was not linked from the main website.
2. An exposed configuration file containing sensitive credentials.
3. The credentials could be used to access the administrative panel.

**Security observation:** Configuration files such as `.env` files should never be publicly accessible because they may contain database credentials, API keys, passwords, and other sensitive information.

## 5. Tools and Techniques Used

| Tool / Technique       | Purpose                                                                           |
|------------------------|-----------------------------------------------------------------------------------|
| Gobuster               | Discover hidden directories and files.                                            |
| Wordlists              | Provide possible directory and file names.                                        |
| Directory Enumeration  | Identify resources that are not linked from the website.                          |
| HTTP Response Analysis | Understand whether requested resources are accessible, redirected, or restricted. |
| `.env` File Inspection | Identify the risks of exposed configuration information.                          |

## 6. Key Takeaways

- A page that is not linked from a website is not necessarily protected.
- Directory brute-forcing helps discover hidden web resources.
- Gobuster automates directory and file enumeration.
- Wordlists help identify commonly used directory and file names.
- HTTP response codes provide useful information during web enumeration.
- Exposed configuration files can reveal sensitive credentials.
- Administrative pages must use proper authentication and access controls.
- Security teams should monitor unusual patterns of repeated requests that may indicate automated enumeration.

## 7. Defensive Recommendations

- Never rely on hidden URLs as a security mechanism.
- Protect administrative functions with strong authentication and proper authorization.
- Keep configuration, backup, and sensitive files outside publicly accessible web directories.
- Disable public access to sensitive files such as `.env`.
- Monitor web server logs for rapid and repeated requests to different paths.
- Use appropriate rate limiting and security monitoring to detect suspicious enumeration activity.

## 8. Conclusion

This room helped me understand how attackers discover hidden website resources through directory brute-forcing.

I gained practical experience with Gobuster, wordlists, HTTP response codes, and file extension enumeration. I also learned how exposed configuration files can create serious security risks.

These concepts are important foundations for web application security testing and penetration testing.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Behind Every Door