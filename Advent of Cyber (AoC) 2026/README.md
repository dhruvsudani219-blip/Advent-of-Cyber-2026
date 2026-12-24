# TryHackMe – Advent of Cyber 2026

A 24-day cybersecurity learning journey with **TryHackMe Advent of Cyber 2026**.

This repository documents my learning experience, practical investigations, important concepts, tools, techniques, and key takeaways from all 24 rooms of Advent of Cyber 2026.

The event provided hands-on exposure to different areas of cybersecurity, including Linux, Windows security, networking, web application security, digital forensics, threat hunting, cloud security, and AI security.

## About Advent of Cyber

**Advent of Cyber** is an annual cybersecurity learning event organised by TryHackMe. It introduces learners to cybersecurity concepts through daily challenges, practical exercises, and interactive learning environments.

During this event, I explored different cybersecurity domains and developed a better understanding of how security concepts are applied in real-world scenarios.

## Learning Objectives

Throughout these 24 rooms, my objectives were to:

- Strengthen my cybersecurity fundamentals.
- Practise Linux and Windows security investigation.
- Understand web application vulnerabilities and attack techniques.
- Develop basic network traffic analysis skills.
- Explore digital forensics and malware analysis.
- Understand SOC operations, SIEM, and threat hunting.
- Learn about AI security and prompt injection.
- Explore AWS IAM and cloud security fundamentals.
- Improve security assessment, enumeration, and reporting skills.

## 📚 Room Documentation

Below is the complete list of rooms completed during Advent of Cyber 2026.

| Day | Room Name | Main Topics |
|---|---|---|
| 01 | Who's Home? | Windows Security, User Account Management |
| 02 | Key Under the Mat | Password Security, Authentication |
| 03 | Gone Phishing | Phishing, Social Engineering |
| 04 | /home Alone | Linux Fundamentals, System Enumeration |
| 05 | Open House | OSINT, Information Gathering |
| 06 | hLLM Alone | Artificial Intelligence, LLM Security |
| 07 | Home (Page) Alone | Web Fundamentals, HTTP |
| 08 | Behind Every Door | Web Enumeration, Directory Brute-Forcing |
| 09 | Next Door Neighbour | IDOR, Access Control |
| 10 | Let Myself In | SQL Injection, Web Application Security |
| 11 | Say the Magic Words | Prompt Injection, AI Security |
| 12 | Last Cookie Standing | Race Conditions, Web Application Security |
| 13 | Neighbourhood Watch | SOC, SIEM, Alert Triage |
| 14 | The Pickpocket | Malware Analysis, Information Stealers |
| 15 | Who Turned Out The Lights? | Wireshark, Network Traffic Analysis |
| 16 | Footprints in the Snow | SSH Log Analysis, Brute-Force Detection |
| 17 | Unwrap the Evidence | Digital Forensics, File Analysis |
| 18 | Homemade | Windows Forensics, Threat Hunting, LOTL |
| 19 | Battle Plan | Penetration Testing, Security Assessment |
| 20 | Casing the Joint | Nmap, Network Reconnaissance, Port Knocking |
| 21 | Top of the Stairs | Linux Privilege Escalation, Sudo Security |
| 22 | Booby-Trapped Invite | Indirect Prompt Injection, AI Agent Security |
| 23 | IAM Home Alone | AWS IAM, Cloud Security |
| 24 | Merry Christmas, Ya Filthy Animal | Cybersecurity Fundamentals, Knowledge Revision |

> Each room has its own documentation containing an overview, learning objectives, key concepts, practical investigation, tools and techniques, defensive recommendations (where relevant), and key takeaways.

## Skills and Tools Practised

### 1. Operating Systems and System Administration
- Linux command-line fundamentals.
- Windows user and account management.
- Linux system enumeration.
- File and directory permissions.
- Process and service inspection.
- SSH authentication and log analysis.

### 2. Networking and Reconnaissance
- TCP/IP and networking fundamentals.
- DNS and HTTP protocols.
- Network traffic analysis.
- Nmap scanning and service detection.
- Directory enumeration using Gobuster.
- Port knocking.
- Wireshark and PCAP analysis.

### 3. Web Application Security
- HTTP requests and responses.
- SQL Injection fundamentals.
- Insecure Direct Object Reference (IDOR).
- Race conditions.
- Directory brute-forcing.
- Authentication and authorization.
- Access control vulnerabilities.

### 4. Digital Forensics and Malware Analysis
- File signature analysis.
- Metadata extraction using ExifTool.
- Hexadecimal file inspection.
- Hidden data and embedded file analysis.
- Windows Event Log analysis.
- Sysmon event investigation.
- Information stealer behaviour.
- Living Off the Land (LOTL) techniques.

### 5. Security Operations and Threat Detection
- Security log analysis.
- SIEM fundamentals.
- Alert triage.
- Network traffic investigation.
- SSH brute-force detection.
- Incident timeline creation.
- Evidence collection and reporting.

### 6. Artificial Intelligence Security
- Large Language Model (LLM) fundamentals.
- Direct and indirect prompt injection.
- AI agent security.
- Trust boundaries in AI applications.
- Excessive permissions in AI agents.
- Human approval for sensitive AI actions.

### 7. Cloud Security
- AWS Identity and Access Management (IAM).
- IAM users, roles, and policies.
- AWS STS and role assumption.
- IAM trust relationships.
- Amazon S3.
- AWS Lambda.
- Principle of Least Privilege.

### 8. Security Assessment and Privilege Escalation
- Security assessment planning.
- Scope definition and authorization.
- Network reconnaissance.
- Service enumeration.
- Linux privilege escalation.
- Sudo and SUID security concepts.
- Security reporting and remediation recommendations.

## Tools and Technologies

The following tools, commands, services, and technologies were explored during the event:

| Tool / Technology | Purpose |
|---|---|
| Linux Terminal | System navigation and enumeration |
| Windows Event Viewer | Windows event investigation |
| PowerShell | Windows administration and investigation |
| Nmap | Network scanning and service detection |
| Gobuster | Directory enumeration |
| Wireshark | Network traffic analysis |
| TShark | Command-line packet analysis |
| ExifTool | Metadata extraction |
| `xxd` | Hexadecimal file inspection |
| `hexedit` | Binary file inspection |
| CyberChef | Data decoding and analysis |
| `grep` | Searching through text and logs |
| `ssh` | Remote system access |
| Netcat (`nc`) | Network connections and banner grabbing |
| Python | Scripting and HTTP request testing |
| AWS IAM | Cloud identity and access management |
| Amazon S3 | Cloud object storage |
| AWS Lambda | Serverless function execution |
| Sysmon | Windows system monitoring |

*Note: Not every tool was used in every room. The list represents the tools and technologies explored across the event.*

## Key Learning Outcomes

Completing Advent of Cyber 2026 helped me understand several important cybersecurity principles:

- **Enumeration before exploitation:** Understand the target and available information before attempting security tests.
- **Authentication vs. Authorization:** Verifying identity and verifying permissions are two different security processes.
- **Defence in Depth:** Multiple security controls help reduce the impact of an attack.
- **Least Privilege:** Users, applications, and services should receive only the permissions they require.
- **Evidence-Based Investigation:** Security conclusions should be supported by logs, observations, and collected evidence.
- **Secure AI Integration:** AI agents require proper trust boundaries, permission controls, and human oversight.
- **Responsible Security Testing:** Every security assessment must have proper authorization and a clearly defined scope.

## Repository Structure

```text
Advent-of-Cyber-2026/
│
├── README.md
│
├── Day-01-Who's-Home/
│   └── README.md
│
├── Day-02-Key-Under-the-Mat/
│   └── README.md
│
├── Day-03-Gone-Phishing/
│   └── README.md
│
├── Day-04-home-Alone/
│   └── README.md
│
├── ...
│
├── Day-22-Booby-Trapped-Invite/
│   └── README.md
│
├── Day-23-IAM-Home-Alone/
│   └── README.md
│
└── Day-24-Merry-Christmas-Ya-Filthy-Animal/
    └── README.md
```

*The structure above illustrates the organisation of the repository. Each day contains its own room documentation.*

## Final Thoughts

Advent of Cyber 2026 was a valuable learning experience that allowed me to explore multiple cybersecurity domains through practical challenges.

From Linux enumeration and network reconnaissance to digital forensics, web application security, AI security, and AWS cloud security, each room introduced concepts that helped strengthen my technical foundation.

More importantly, this journey helped me connect different cybersecurity concepts and understand how they contribute to identifying, investigating, and preventing security threats.

**24 Rooms. 24 Days. One Step Forward in My Cybersecurity Journey.**

## Acknowledgements

A special thanks to **TryHackMe** for organising Advent of Cyber 2026 and providing an engaging platform to learn cybersecurity through practical challenges.

Thanks to all the room creators and contributors for sharing their knowledge and creating these learning experiences.

---

**Author:** Dhruv Sudani  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Rooms Completed:** 24 / 24  
**Focus:** Cybersecurity | Ethical Hacking | Network Security | Digital Forensics | AI Security | Cloud Security

[TryHackMe](https://tryhackme.com/) | [Advent of Cyber](https://tryhackme.com/room/adventofcyber2026)