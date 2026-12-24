# Advent of Cyber 2026 – Day 1: Who’s Home?

**Platform:** TryHackMe  
**Room Creator:** NetworkChuck  
**Category:** Windows Security / User Account Management  
**Difficulty:** Beginner

## 1. Room Overview

This room introduces Windows user account management and the importance of reviewing accounts to identify unauthorized access.

The practical investigation focuses on understanding user privileges, examining account activity, correlating security events, and disabling suspicious accounts when necessary.

## 2. Learning Objectives

- Understand Windows operating systems and user accounts.
- Differentiate between Standard and Administrator accounts.
- Understand Windows user groups and permissions.
- Investigate local accounts and their properties.
- Analyze Windows Security Event Logs.
- Identify and contain potentially unauthorized accounts.

## 3. Key Concepts Learned

### 3.1 Operating Systems and User Accounts

An operating system manages computer hardware and software while providing an environment for users, applications, files, and system settings.

User accounts provide separate environments for different users, including their own files, settings, and desktop configurations.

**Security takeaway:** Accounts should be reviewed regularly, including accounts belonging to users who are no longer active.

### 3.2 Windows Account Types

| Account Type  | Description                                                                       |
|---------------|-----------------------------------------------------------------------------------|
| Standard User | Can run applications and manage personal files but has limited system privileges. |
| Administrator | Has extensive privileges to modify system settings and manage other accounts.     |
| Guest         | Intended for limited temporary access and generally disabled by default.          |

**Windows Groups:** Groups organize users and assign permissions. Group membership determines what actions a user can perform.

### 3.3 Local Users and Groups

The Local Users and Groups management console helps administrators:

- View local user accounts.
- Examine account properties.
- Check group memberships.
- Enable or disable accounts.

**Important:** Disabling an account prevents it from signing in without deleting the account or its associated information.

### 3.4 Windows Event Viewer

Event Viewer provides access to Windows system and security logs, helping investigators understand account-related activities.

Important Security Event IDs:

| Event ID | Description                        |
|----------|------------------------------------|
| 4720     | A user account was created.        |
| 4624     | An account successfully logged on. |

These events help investigators establish when accounts were created and when successful login activity occurred.

## 4. Practical Investigation

The room introduced a basic Windows account investigation workflow:

1. Review the available local user accounts.
2. Examine account properties and enabled/disabled status.
3. Check group memberships to identify privileged accounts.
4. Inspect Event Viewer for account creation and successful login events.
5. Correlate account activity with contextual information from the Mail and Notice Board.
6. Identify accounts that lack a legitimate explanation.
7. Disable a confirmed unauthorized account as a containment measure.

## 5. Security Concepts Demonstrated

- **Account Enumeration:** Identifying accounts present on a system.
- **Privilege Management:** Reviewing user permissions and group memberships.
- **Log Analysis:** Examining Windows Security Event Logs.
- **Event Correlation:** Connecting account activity with supporting evidence.
- **Incident Containment:** Disabling an unauthorized account to prevent further access.

## 6. Key Takeaways

- Unused accounts can create unnecessary security risks.
- Administrator privileges should be restricted to authorized users.
- Group memberships are important when investigating excessive privileges.
- Windows Event Logs provide valuable evidence of account activity.
- Account creation and login events should be correlated with other evidence.
- Disabling a suspicious account preserves it for further investigation while preventing sign-in.

## 7. Conclusion

This room provided an introduction to Windows user account security and basic workstation investigation.

It demonstrated how account enumeration, privilege review, event log analysis, and contextual evidence can be combined to identify unauthorized accounts and perform appropriate containment.

**Main Lesson:** Review accounts and their privileges, correlate account creation and login events with supporting evidence, and disable only accounts confirmed to be unauthorized.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Who’s Home? – NetworkChuck