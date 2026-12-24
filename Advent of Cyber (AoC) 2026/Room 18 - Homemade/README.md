# Advent of Cyber 2026 – Day 18: Homemade

**Platform:** TryHackMe  
**Room Creator:** Cybrites  
**Category:** Windows Security / Digital Forensics / Threat Hunting  
**Difficulty:** Intermediate

---

## 1. Room Overview

In this room, I explored how attackers can abuse legitimate Windows tools to execute malicious activities and maintain access to a compromised system.

The investigation focused on a technique known as **Living Off the Land (LOTL)**, where attackers use trusted operating-system utilities instead of introducing their own malicious tools.

Using Windows Sysmon logs and Event Viewer, I investigated a simulated attack chain involving:

- User-triggered PowerShell execution.
- Encoded PowerShell commands.
- Suspicious network activity.
- Downloading files through legitimate Windows utilities.
- Scheduled-task creation for persistence.

This room demonstrated how security analysts can reconstruct an attack by correlating process, network, and file activity.

## 2. Learning Objectives

- Understand Living Off the Land (LOTL) techniques.
- Learn how attackers abuse legitimate Windows utilities.
- Understand encoded PowerShell commands.
- Investigate Windows Sysmon event logs.
- Correlate process creation, network connections, and file creation.
- Identify suspicious download activity.
- Understand scheduled-task persistence.
- Reconstruct an attack timeline using digital evidence.

## 3. Key Concepts Learned

### 3.1 Living Off the Land (LOTL)

Living Off the Land is an attack technique in which attackers use legitimate tools already available on a compromised system to perform malicious activities.

These tools are often trusted and commonly used by system administrators.

Examples include:

- PowerShell
- Certutil
- Task Scheduler utilities

The tools themselves are not necessarily malicious. Their usage, command-line arguments, parent processes, and surrounding activity determine whether an action is suspicious.

### 3.2 Encoded PowerShell Commands

Attackers may use encoded PowerShell commands to make command-line instructions less readable during initial inspection.

Base64 is commonly used for this purpose.

However, **Base64 is encoding, not encryption**. It does not provide confidentiality or prevent someone from recovering the original content.

In this room, the encoded command required two decoding steps:

1. Convert the Base64 content into bytes.
2. Decode the resulting text using UTF-16LE.

CyberChef can perform these operations using:

- From Base64
- Decode Text (UTF-16LE)

### 3.3 Fileless Execution

Fileless execution refers to techniques where malicious instructions are executed without necessarily creating a traditional executable or script file on disk.

For example, PowerShell can retrieve and execute script content in memory.

Although this can reduce obvious file artifacts, it does not make the activity invisible.

Security monitoring can still identify suspicious:

- Process creation.
- Command-line arguments.
- Network connections.
- Parent-child process relationships.

### 3.4 Sysmon and Windows Event Logs

Sysmon (System Monitor) is a Windows system service that records detailed information about system activity.

It is useful for investigating suspicious processes, network connections, and file operations.

Important Sysmon Event IDs covered in this room:

| Event ID | Description |
|---|---|
| Event ID 1 | Process creation |
| Event ID 3 | Network connection |
| Event ID 11 | File creation |

These events provide different pieces of evidence.

For example, an investigation can connect a suspicious process to its network activity and subsequently created files.

### 3.5 Process Relationships

When investigating process creation, it is important to examine the relationship between a process and its parent.

Important fields include:

| Field | Meaning |
|---|---|
| Image | Executable associated with the process |
| ParentImage | Executable that started the process |
| CommandLine | Command and arguments used to execute it |
| Process ID | Identifier associated with the process |

A legitimate executable running with unusual arguments or an unexpected parent process may indicate suspicious activity.

### 3.6 Persistence Through Scheduled Tasks

Persistence is a technique attackers use to maintain access to a compromised system.

Windows Scheduled Tasks can execute programs automatically based on configured triggers.

An attacker may create a scheduled task that launches a malicious program whenever a user logs in.

During an investigation, examine:

- Task creation command.
- Run-as account.
- Execution trigger.
- Program or action configured to run.

The task name alone is not enough to determine whether it is malicious.

## 4. Practical Investigation

The room provided Windows Event Viewer and saved EVTX log files for investigation.

The main objective was to reconstruct the simulated attack using recorded system events rather than executing the suspicious payload.

### Step 1: Investigate the Initial User Interaction

The investigation started with a local replica of the Wareville Rewards website.

The simulated interaction involved a fake CAPTCHA and clipboard behavior.

The objective was to understand how a user interaction could lead to subsequent PowerShell execution.

**Important:** Inspect copied commands as evidence. Do not execute suspicious clipboard instructions.

### Step 2: Investigate PowerShell Execution

Open the provided `task3-logs.evtx` file in Windows Event Viewer.

Focus on Sysmon Event ID 1 (Process Creation).

Examine:

- Process executable.
- Parent process.
- Command-line arguments.
- Encoded PowerShell content.

The encoded command can be investigated using CyberChef.

**CyberChef decoding workflow:**

1. Open CyberChef.
2. Add the `From Base64` operation.
3. Add the `Decode Text` operation.
4. Select `UTF-16LE`.
5. Examine the decoded content.

Next, inspect Sysmon Event ID 3 to investigate related network activity.

This helps connect the process execution with possible external communication.

### Step 3: Investigate Native-Tool Downloads

Open `task4-logs.evtx` in Event Viewer.

Examine the following events:

- **Event ID 1:** Identify the process and its command-line arguments.
- **Event ID 3:** Investigate related network connections.
- **Event ID 11:** Identify file creation activity.

The investigation demonstrates how a trusted Windows utility can be abused to retrieve a file.

Correlating these events helps establish the relationship between command execution, network activity, and the resulting file artifact.

### Step 4: Investigate Scheduled-Task Persistence

Open `task5-logs.evtx` in Event Viewer.

Locate the scheduled-task creation activity and inspect its associated process-creation record.

Pay attention to:

- Command used to create the task.
- Run-as account.
- Trigger configuration.
- Program or action executed by the task.

A logon-triggered task may allow a program to execute automatically when a user signs in.

### Step 5: Correlate the Evidence

The final objective was to connect the individual events into a logical attack sequence.

A useful investigation timeline is:

1. User interacts with a suspicious verification page.
2. PowerShell execution is recorded.
3. Network activity is observed.
4. A legitimate Windows utility is used for file retrieval.
5. File creation is recorded.
6. A scheduled task is configured for persistence.

Each stage should be supported by the relevant event records rather than assumptions.

## 5. Tools and Techniques Reference

| Tool / Technique | Purpose |
|---|---|
| Windows Event Viewer | Opens and investigates Windows event logs |
| Sysmon | Records detailed system activity |
| EVTX files | Store Windows event log records |
| CyberChef | Decodes encoded commands and data |
| PowerShell | Windows command-line and scripting environment |
| Certutil | Legitimate Windows certificate utility that can also be abused for file operations |
| Task Scheduler | Manages automatic task execution |
| Base64 | Encoding scheme used to represent binary data as text |
| UTF-16LE | Text encoding used when decoding the PowerShell command in this room |

### Important Sysmon Events

| Event ID | Investigation Focus |
|---|---|
| 1 | Process creation and command-line activity |
| 3 | Network connections |
| 11 | File creation |

## 6. Defensive Recommendations

To reduce the risk of Living Off the Land attacks:

1. Educate users about suspicious verification pages and unexpected clipboard instructions.
2. Restrict unnecessary script execution where operationally feasible.
3. Use application control to limit unauthorized program execution.
4. Monitor unusual PowerShell command-line arguments, especially encoded commands.
5. Investigate suspicious parent-child process relationships.
6. Monitor unexpected outbound network connections.
7. Alert on suspicious use of native Windows download utilities.
8. Monitor newly created scheduled tasks and their execution settings.
9. Retain Sysmon process, network, and file-creation events for investigations.

## 7. Key Takeaways

- Attackers can abuse legitimate Windows utilities to perform malicious activities.
- Living Off the Land techniques can make malicious activity harder to distinguish from normal administration.
- Base64 encoding does not provide encryption.
- UTF-16LE is important when decoding certain encoded PowerShell commands.
- Sysmon Event ID 1 records process creation.
- Sysmon Event ID 3 records network connections.
- Sysmon Event ID 11 records file creation.
- Correlating multiple events helps reconstruct an attack timeline.
- Scheduled tasks can be abused to establish persistence.
- Suspicious commands should be investigated, not executed.

## 8. Conclusion

In this room, I learned how to investigate a simulated Windows intrusion using Sysmon event logs and forensic analysis techniques.

I explored Living Off the Land attacks, examined encoded PowerShell commands, investigated network and file activity, and learned how scheduled tasks can be abused for persistence.

This exercise improved my understanding of Windows event analysis, attack-chain reconstruction, and threat detection.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Day 18 – Homemade