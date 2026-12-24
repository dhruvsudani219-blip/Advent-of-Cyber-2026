# Advent of Cyber 2026 – Day 16: Footprints in the Snow

**Platform:** TryHackMe  
**Room Creator:** Cybersecurity with G  
**Category:** Linux Security / SSH Log Analysis / Brute-Force Detection  
**Difficulty:** Beginner

---

## 1. Room Overview

This room focuses on identifying SSH brute-force attacks by investigating Linux authentication logs.

SSH (Secure Shell) is a protocol used to access and manage remote systems securely. Linux authentication logs record login activity, including successful logins, failed attempts, and invalid usernames.

By analyzing these records, security analysts can identify suspicious login patterns and investigate possible password attacks.

## 2. Learning Objectives

- Understand the purpose of SSH in remote system administration.
- Learn where Linux stores authentication logs.
- Identify successful and failed SSH login attempts.
- Recognize patterns that may indicate brute-force activity.
- Use basic Linux commands to investigate authentication events.

## 3. Key Concepts Learned

### 3.1 Secure Shell (SSH)

SSH is a network protocol that allows users to securely connect to and manage remote systems.

It is commonly used by system administrators and security professionals to access Linux servers remotely.

### 3.2 Linux Authentication Logs

Linux records authentication-related events in log files.

One commonly used authentication log is:

```bash
/var/log/auth.log
```

Older or rotated authentication records may be stored in files such as:

```bash
/var/log/auth.log.1
```

These logs can contain information about:

- Successful login attempts.
- Failed login attempts.
- Invalid usernames.
- Source IP addresses.
- Login timestamps.

**Important:** Always inspect the log file specified by the investigation. An empty result in the current log does not necessarily mean there is no relevant evidence; older events may be stored in rotated logs.

### 3.3 SSH Brute-Force Attacks

A brute-force attack is an attempt to gain unauthorized access by repeatedly trying different passwords.

Common indicators include:

- Multiple failed login attempts.
- Repeated attempts from the same source IP address.
- Attempts against multiple usernames.
- A successful login following several failed attempts.

These patterns may indicate a password attack and should be investigated further.

## 4. Practical Investigation

The investigation involved examining SSH authentication activity on a Linux server.

### Step 1: Establish an SSH Connection

Connect to the target machine using the credentials provided in the room.

```bash
ssh username@TARGET_IP
```

### Step 2: Confirm the Current User

After connecting, use:

```bash
id
```

This command displays information about the current user, including the user ID and group memberships.

### Step 3: Inspect the Authentication Log

The room specifically directs the investigation toward the rotated authentication log:

```bash
cat /var/log/auth.log.1
```

This displays the authentication records stored in that file.

### Step 4: Find Failed Login Attempts

Use `grep` to filter failed password events:

```bash
grep "Failed password" /var/log/auth.log.1
```

This helps identify unsuccessful SSH login attempts.

### Step 5: Find Successful Login Attempts

Search for accepted password events:

```bash
grep "Accepted password" /var/log/auth.log.1
```

This helps identify successful password-based logins.

### Step 6: Analyze the Evidence

Compare the authentication records and look for:

- Source IP addresses.
- Usernames targeted.
- Repeated failed attempts.
- Timestamps of login attempts.
- Successful logins following repeated failures.

Combining these details helps determine whether the activity is suspicious.

## 5. Commands Reference

| Command | Purpose |
|---|---|
| `ssh username@TARGET_IP` | Connect to a remote system using SSH |
| `id` | Display current user and group information |
| `cat` | Display file contents |
| `grep` | Search for specific text patterns |
| `grep "Failed password" FILE` | Find failed password attempts |
| `grep "Accepted password" FILE` | Find successful password logins |

## 6. Defensive Recommendations

To reduce the risk of SSH brute-force attacks:

1. Use strong and unique authentication credentials.
2. Prefer SSH key-based authentication over password-based access where appropriate.
3. Restrict SSH access to trusted users and networks.
4. Monitor authentication logs for repeated failed attempts.
5. Use appropriate security controls to limit repeated login attempts.
6. Investigate unexpected successful logins, especially when they follow multiple failures.

## 7. Key Takeaways

- SSH provides secure remote access to Linux systems.
- Linux authentication logs are valuable sources of security evidence.
- Failed and successful login events help identify suspicious authentication patterns.
- Repeated failures followed by a successful login deserve further investigation.
- Log rotation means relevant evidence may exist in older log files.
- Authentication log analysis is an important skill for system administrators and security analysts.

## 8. Conclusion

In this room, I learned how to investigate SSH authentication activity using Linux logs.

By using commands such as `id`, `cat`, and `grep`, I practised identifying failed and successful login attempts and examining patterns that may indicate brute-force activity.

This exercise improved my understanding of Linux log analysis, authentication monitoring, and basic attack detection.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Day 16 – Footprints in the Snow