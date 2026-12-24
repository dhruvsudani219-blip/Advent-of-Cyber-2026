# Advent of Cyber 2026 – Day 21: Top of the Stairs

**Platform:** TryHackMe  
**Room Creator:** Cyber Ryan | Cyber Security  
**Category:** Linux Privilege Escalation / SUID / Sudo Security  
**Difficulty:** Easy

---

## 1. Room Overview

In this room, I explored Linux privilege escalation and learned how an attacker can move from a low-privilege user account to root access by exploiting a vulnerability in a privileged system component.

The investigation focused on identifying the current user's permissions, checking the installed Sudo version, understanding the vulnerability associated with CVE-2025-32463, and examining how the provided exploit demonstrates privilege escalation.

This room highlighted the importance of Linux enumeration, vulnerability identification, and verifying elevated privileges.

## 2. Learning Objectives

- Understand Linux privilege levels.
- Learn the difference between horizontal and vertical privilege escalation.
- Understand the role of the root account and UID 0.
- Learn about SUID permissions.
- Enumerate user privileges and Sudo configurations.
- Identify vulnerable software versions.
- Understand CVE-2025-32463.
- Practise controlled privilege escalation in a lab environment.
- Verify root access and understand defensive measures.

## 3. Key Concepts Learned

### 3.1 Linux Privileges

Linux uses user accounts and permissions to control access to system resources.

A normal user generally has limited permissions, while the root account has administrative privileges.

The root account is identified by:

```text
UID: 0
```

Root privileges allow users to perform administrative operations such as modifying protected system files, managing accounts, and changing system configurations.

### 3.2 Privilege Escalation

Privilege escalation occurs when a user gains permissions beyond their originally assigned access level.

There are two major types:

| Type | Explanation |
|---|---|
| Horizontal Privilege Escalation | Gaining access to another user's account or resources at a similar privilege level |
| Vertical Privilege Escalation | Moving from a lower privilege level to a higher one, such as a normal user to root |

This room focused on vertical privilege escalation.

### 3.3 SUID (Set User ID)

SUID is a special Linux file permission associated with executable files.

When an executable with the SUID permission is run, it executes with the privileges of the file's owner rather than simply the privileges of the user launching it.

For example, if a SUID executable is owned by root, it may run with root privileges.

SUID is useful for certain legitimate system operations, but incorrectly configured or vulnerable SUID programs can introduce security risks.

### 3.4 Sudo

`sudo` allows authorised users to execute commands with elevated privileges according to the system's Sudo policy.

Administrators configure these permissions through the Sudoers configuration.

Two useful commands for investigating Sudo are:

```bash
sudo --version
```

Displays the installed Sudo version.

```bash
sudo -l
```

Lists the commands the current user is permitted to execute through Sudo.

A user may have Sudo installed on the system without having permission to execute administrative commands.

### 3.5 CVE-2025-32463

CVE-2025-32463 is a Sudo privilege-escalation vulnerability involving the `--chroot` option.

The vulnerability can allow a local attacker to gain root privileges through unsafe path resolution involving a user-controlled chroot environment.

The room demonstrates how this weakness can be exploited through a provided script and shared library.

**Important:** The presence of a vulnerable software version is an indication that further investigation is required. Version identification alone does not prove successful exploitation.

### 3.6 Shared Libraries and Constructors

A shared library is a reusable collection of compiled code that can be loaded by programs.

The room's demonstration uses a shared library built from `library.c`.

A constructor function in a shared library can execute automatically when that library is loaded.

The exploit demonstrates how the vulnerable Sudo behaviour can cause a user-controlled library to be loaded in a privileged context.

This helps explain how the vulnerability can lead to root access.

## 4. Practical Investigation

The room provided a Linux target machine and credentials for an ordinary user account.

The investigation followed a structured privilege-escalation workflow.

### Step 1: Connect to the Target

Use the credentials supplied by the room to establish access to the Linux machine.

```bash
ssh username@MACHINE_IP
```

Replace the placeholders with the lab-provided username and target IP address.

### Step 2: Identify the Current User and Groups

Use:

```bash
id
```

This displays:

- User ID (UID).
- Group ID (GID).
- Supplementary group memberships.

This helps establish the current privilege level before performing further investigation.

### Step 3: Check the Sudo Version

Use:

```bash
sudo --version
```

This displays information about the installed Sudo version.

The room identified version `1.9.15p5` as falling within the affected range for CVE-2025-32463.

### Step 4: Inspect Sudo Permissions

Use:

```bash
sudo -l
```

This displays the Sudo permissions available to the current user.

The investigation demonstrated that the account did not have ordinary Sudoers permissions.

**Key lesson:** Checking the installed version and checking user permissions are two different steps. Both are important when investigating privilege-escalation possibilities.

### Step 5: Understand the Provided Exploit

The room supplied two important files:

- `exploit.sh`
- `library.c`

The script demonstrates the vulnerability by building a shared library and using the vulnerable Sudo behaviour to trigger privileged library loading.

The investigation focused on understanding the relationship between:

1. The vulnerable Sudo version.
2. The `--chroot` path-resolution behaviour.
3. The shared library.
4. The constructor function.
5. The resulting privilege escalation.

### Step 6: Execute the Lab Demonstration

The room provides an exploit script for the controlled lab environment.

Review the supplied script and follow the room's instructions to execute the demonstration.

```bash
./exploit.sh
```

This step demonstrates how the vulnerability can be used to obtain elevated privileges.

### Step 7: Verify Root Access

After the demonstration, use:

```bash
id
```

Check the output for:

```text
uid=0(root)
```

UID 0 confirms that the current process has root-level identity.

Do not rely only on a changed terminal prompt when verifying privilege escalation.

### Step 8: Understand the Proof of Access

The room uses a root-protected proof file to demonstrate that elevated access has been obtained.

This confirms that the privilege-escalation demonstration was successful.

The proof value is intentionally not included in this documentation.

## 5. Tools and Commands Reference

| Command / Tool | Purpose |
|---|---|
| `ssh` | Connects to a remote Linux machine |
| `id` | Displays current user and group information |
| `sudo --version` | Checks the installed Sudo version |
| `sudo -l` | Displays the user's permitted Sudo commands |
| `./exploit.sh` | Runs the provided lab demonstration |
| `library.c` | Source code used to build the shared library |
| `exploit.sh` | Script used to demonstrate the vulnerability |

## 6. Defensive Recommendations

To reduce the risk of Linux privilege-escalation attacks:

1. Keep Sudo updated to a secure version.
2. Apply security patches promptly.
3. Follow the principle of least privilege.
4. Review Sudoers configurations regularly.
5. Monitor unusual privileged process execution.
6. Audit SUID executables and remove unnecessary permissions.
7. Investigate unexpected shared-library loading.
8. Restrict access to sensitive system resources.

The room identifies Sudo version `1.9.17p1` as the fixed version for the demonstrated vulnerability.

## 7. Key Takeaways

- Linux root is the highest-privilege account and uses UID 0.
- Privilege escalation allows users to gain access beyond their original permissions.
- Horizontal and vertical privilege escalation are different concepts.
- SUID executables run with the privileges of their file owner.
- Sudo permissions must be checked rather than assumed.
- Software version identification helps detect potentially vulnerable components.
- CVE-2025-32463 demonstrates how a vulnerability in a trusted privileged utility can lead to root access.
- A successful privilege escalation should be verified using `id`.
- Keeping privileged software patched is essential for system security.

## 8. Conclusion

In this room, I learned how a low-privilege Linux account can potentially gain root access through a vulnerability in Sudo.

I practised user and permission enumeration, checked the installed Sudo version, investigated CVE-2025-32463, and explored how the provided exploit demonstrates privilege escalation through shared-library loading.

This exercise improved my understanding of Linux privilege management, vulnerability analysis, and controlled exploitation.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Day 21 – Top of the Stairs