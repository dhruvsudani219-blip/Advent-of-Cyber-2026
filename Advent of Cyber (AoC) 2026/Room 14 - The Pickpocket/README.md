# Advent of Cyber 2026 – Day 14: The Pickpocket

**Platform:** TryHackMe  
**Room Creator:** Talking Sasquash  
**Category:** Malware Analysis / Information Stealers / Password Security  
**Difficulty:** Beginner

---

## 1. Room Overview

In this room, I learned about malware, particularly **Information Stealers (Info Stealers)**, which are malicious programs designed to collect sensitive information from a victim's device.

The room focused on how malware can target browser-saved passwords and how deceptive downloads can help attackers compromise a system.

Through a safe demonstration in the practice machine, I observed how browser-stored credentials could be exposed by a malicious tool. I also explored how a password manager's locked vault can provide additional protection.

## 2. Learning Objectives

- Understand what malware is and how it affects computer systems.
- Learn about Information Stealers and their purpose.
- Understand common malware types.
- Recognize how deceptive downloads can spread malware.
- Understand the risks of storing passwords in browsers.
- Observe how malware can access stored credentials.
- Learn how password managers and other security controls reduce risks.

## 3. Key Concepts Learned

### 3.1 Malware

Malware stands for **Malicious Software**. It refers to software designed to harm systems, steal information, disrupt operations, or perform unauthorized activities.

Malware can enter a device through:

- Malicious email attachments.
- Deceptive software downloads.
- Compromised websites.
- Malicious links.
- Infected files and applications.

### 3.2 Information Stealers (Info Stealers)

An Information Stealer is a type of malware designed to secretly collect sensitive information from a compromised device.

It may target:

- Browser-saved usernames and passwords.
- Session cookies.
- Authentication tokens.
- Personal information.
- Other sensitive data stored on the device.

**Why it is dangerous:** Stolen credentials may allow attackers to access online accounts without knowing the victim's original password.

### 3.3 Common Types of Malware

| Malware Type | Description |
|---|---|
| Virus | Attaches itself to files or programs and spreads when the infected content is executed. |
| Worm | Can spread automatically between systems without requiring a host file. |
| Trojan | Disguises itself as legitimate software to trick users into installing it. |
| Ransomware | Locks or encrypts data and demands payment for recovery. |
| Adware | Displays unwanted advertisements, sometimes tracking user activity. |
| Spyware | Secretly monitors user activity and collects information. |
| Information Stealer | Collects sensitive information such as passwords and browser data. |

### 3.4 Browser-Saved Password Risks

Modern browsers provide password-saving features to make login processes easier.

However, if malware runs under a user's account, it may be able to access sensitive information stored by the browser, depending on the browser's security protections and the malware's capabilities.

Potential risks include:

- Exposure of saved credentials.
- Unauthorized access to online accounts.
- Theft of authentication information.
- Compromise of multiple accounts through one infected device.

### 3.5 Password Managers

A Password Manager is an application designed to securely store and manage passwords.

Instead of remembering multiple passwords, users can protect their credentials inside an encrypted vault.

A properly configured password manager can provide additional protection through:

- A strong master password.
- Encrypted password storage.
- Automatic password generation.
- Secure password organization.
- Multi-Factor Authentication (MFA), where supported.

A locked vault can prevent unauthorized access to stored credentials, although protection depends on the password manager's design and the security of the device.

## 4. Practical Investigation

### 4.1 Accessing the Practice Machine

I accessed the room's practice machine through the browser-based environment.

The room did not require a separate AttackBox.

### 4.2 Exploring the Demonstration Tool

I opened the terminal and navigated to the recovered-tool directory.

```bash
cd ~/recovered-tool
```

I listed the available files:

```bash
ls
```

I then executed the demonstration script:

```bash
./peek-passwords.sh
```

The script demonstrated how a tool could access the simulated browser login data.

**Security observation:** The demonstration displayed made-up browser credentials in plain text. This showed how information stealers can expose browser-stored passwords when they gain sufficient access to a user's device.

### 4.3 Testing Password Manager Protection

Next, I ran the demonstration against the password manager's vault:

```bash
./peek-passwords.sh --target vault
```

I examined the final output to understand how the locked vault responded to the tool.

The demonstration showed that the password manager's locked vault, protected by a master password that was not stored on the machine, could prevent this particular tool from accessing its contents.

**Important:** This does not mean password managers are completely immune to malware. Malware may still steal information through other methods, including capturing credentials after a vault is unlocked.

## 5. Tools and Techniques Used

| Tool / Technique | Purpose |
|---|---|
| Practice Machine | Safely explore the malware demonstration. |
| Linux Terminal | Execute commands inside the practice environment. |
| `cd` | Navigate to the demonstration tool directory. |
| `ls` | List available files and directories. |
| `peek-passwords.sh` | Demonstrate access to simulated browser-saved credentials. |
| `--target vault` | Test the demonstration against the password manager vault. |
| Password Manager | Understand secure credential storage. |

## 6. How Organizations and Users Can Prevent Information Stealers

Organizations and individuals should follow these security practices:

1. **Download carefully:** Install software only from trusted and verified sources.
2. **Use a password manager:** Store credentials in a reputable password manager with a strong master password.
3. **Enable MFA:** Add another authentication factor to important accounts.
4. **Keep systems updated:** Regularly update operating systems, browsers, and security software.
5. **Use endpoint protection:** Deploy antivirus or Endpoint Detection and Response (EDR) solutions to detect suspicious activity.
6. **Avoid suspicious attachments:** Do not open unexpected files or links from untrusted sources.
7. **Monitor account activity:** Review login notifications and account activity for suspicious access.
8. **Protect unlocked devices:** Lock devices when not in use and avoid leaving password manager vaults unlocked unnecessarily.

## 7. Key Takeaways

- Malware is software designed to perform malicious activities.
- Information Stealers target sensitive information such as passwords and authentication data.
- Deceptive downloads are a common way malware can reach a device.
- Browser-saved credentials may become accessible to malware running under the user's account.
- Password managers provide an additional layer of protection through encrypted vaults.
- A locked vault can prevent certain tools from accessing stored credentials.
- MFA reduces the risk of account compromise when passwords are stolen.
- No single security measure guarantees complete protection against malware.

## 8. Conclusion

This room helped me understand how Information Stealers can compromise sensitive information stored on a device.

I gained practical experience with a safe demonstration tool that showed how browser-saved credentials could be exposed and how a locked password manager vault could prevent access in that particular scenario.

The most important lesson is that **protecting passwords requires more than simply storing them in a browser. Secure credential management, MFA, and safe downloading habits are essential for reducing the risk of credential theft.**

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** The Pickpocket