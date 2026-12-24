# Advent of Cyber 2026 – Day 2: Key Under the Mat

**Platform:** TryHackMe  
**Room Creator:** UnixGuy | Cyber Security  
**Category:** Password Security / Authentication  
**Difficulty:** Beginner

## 1. Room Overview

This room introduces password security and explains how weak password habits can expose user accounts to unauthorized access.

Through the PassSec Arcade challenges, the room demonstrates common password attacks, strong password creation, password managers, and Multi-Factor Authentication (MFA).

## 2. Learning Objectives

- Understand the importance of password security.
- Identify common password weaknesses.
- Understand dictionary and brute-force attacks.
- Learn how to create strong passwords and passphrases.
- Understand password managers and their benefits.
- Learn how Multi-Factor Authentication (MFA) improves account security.
- Recognize the risks of password reuse and personal information exposure.

## 3. Key Concepts Learned

### 3.1 Common Password Weaknesses

Weak passwords often contain predictable words, patterns, or personal information.

Attackers use different techniques to guess passwords:

| Attack Technique   | Description                                                                   |
|--------------------|-------------------------------------------------------------------------------|
| Dictionary Attack  | Tests passwords from lists of common words and previously leaked credentials. |
| Brute-Force Attack | Attempts different character combinations until a matching password is found. |
| Password Guessing  | Uses predictable patterns and personal information to guess passwords.        |

**Security takeaway:** Avoid common passwords, predictable substitutions, keyboard patterns, and information that others can easily discover.

### 3.2 Strong Password Construction

A strong password should be:

- Long and difficult to predict.
- Unique for every account.
- Free from easily identifiable personal information.
- Resistant to common guessing patterns.

**Passphrases:** A randomly generated combination of words can provide a strong and memorable alternative to short, predictable passwords.

A simple word followed by a number or symbol does not automatically make a password secure.

### 3.3 Password Managers

A password manager securely stores and manages passwords in an encrypted vault.

Its key benefits include:

- Generating strong and random passwords.
- Storing unique credentials for different accounts.
- Reducing password reuse.
- Making password management easier.

The vault is protected by a master password, which should itself be strong and unique.

### 3.4 Multi-Factor Authentication (MFA)

MFA requires additional verification beyond a password to confirm a user's identity.

Common authentication factor categories include:

| Factor             | Example                               |
|--------------------|---------------------------------------|
| Something You Know | Password or PIN                       |
| Something You Have | Authentication device or security key |
| Something You Are  | Fingerprint or facial recognition     |

**Security takeaway:** MFA adds another layer of protection, making unauthorized account access more difficult even when a password is compromised.

## 4. Practical Challenges – PassSec Arcade

The room includes three mini-games designed to demonstrate real-world password security concepts.

### 4.1 The Break-In

**Objective:** Understand how attackers attempt to guess weak passwords.

Concepts demonstrated:
- Common and famous passwords.
- Dictionary-based guessing.
- Predictable numbers and symbols.
- Character combinations and brute-force attempts.

**Learning outcome:** Passwords should not follow predictable patterns that attackers can easily test.

### 4.2 The Stalker's Notebook

**Objective:** Understand how publicly available personal information can help attackers guess passwords.

Concepts demonstrated:
- Information gathered from public posts.
- Personal details used in password guessing.
- Risks of predictable security habits.

**Learning outcome:** Avoid using personal information in passwords, even when it seems difficult for strangers to discover.

### 4.3 The Spare Key

**Objective:** Understand password reuse and additional authentication protection.

Concepts demonstrated:
- Risks of reusing passwords across multiple accounts.
- How an additional verification step protects accounts.
- How password managers help maintain unique credentials.

**Learning outcome:** Every account should have a distinct password, supported by MFA wherever available.

## 5. Security Practices Learned

| Security Practice                 | Purpose                                                            |
|-----------------------------------|--------------------------------------------------------------------|
| Use Long Passwords                | Makes password guessing more difficult.                            |
| Avoid Predictable Patterns        | Reduces the effectiveness of common guessing techniques.           |
| Use Unique Passwords              | Prevents one compromised password from exposing multiple accounts. |
| Use a Password Manager            | Helps generate and securely store credentials.                     |
| Enable MFA                        | Adds another layer of authentication.                              |
| Limit Public Personal Information | Reduces information available for targeted password guessing.      |

## 6. Key Takeaways

- Password predictability is a major security weakness.
- Dictionary and brute-force attacks are common password-guessing techniques.
- Password length and unpredictability are important for password strength.
- Unique passwords reduce the impact of credential compromise.
- Password managers simplify secure credential management.
- MFA provides an additional layer of account protection.
- Personal information shared publicly can assist targeted password guessing.

## 7. Conclusion

This room provided practical knowledge of password security through interactive challenges.

It demonstrated how attackers exploit weak passwords, predictable patterns, personal information, and password reuse. It also introduced effective security practices such as strong passphrases, password managers, and Multi-Factor Authentication.

**Main Lesson:** Use long, unpredictable, and unique passwords for every account, store them securely with a password manager, and enable MFA to strengthen account protection.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Key Under the Mat – UnixGuy | Cyber Security