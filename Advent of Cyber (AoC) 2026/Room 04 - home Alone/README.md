# Advent of Cyber 2026 – Day 4: /home Alone

**Platform:** TryHackMe  
**Room Creator:** Cyber Sasha  
**Category:** Linux Fundamentals / System Enumeration  
**Difficulty:** Beginner

## 1. Room Overview

This room introduces basic Linux system administration and enumeration through an investigation of an old Linux machine.

The objective is to understand the machine's environment, inspect its filesystem, identify system information, examine available resources, and investigate a running Apache web service.

The room uses a browser-based terminal, allowing learners to interact directly with the Linux machine.

## 2. Learning Objectives

- Understand basic Linux filesystem navigation.
- Identify the current user and hostname.
- Read and inspect files from the terminal.
- Gather Linux distribution and system information.
- Check memory and disk usage.
- Understand systemd and service management.
- Inspect the status of an Apache web server.
- Explore web application directories and files.

## 3. Key Concepts Learned

### 3.1 Linux Filesystem Navigation

Linux provides several commands for navigating and exploring the filesystem.

| Command | Description                             |
|---------|-----------------------------------------|
| `pwd`   | Displays the current working directory. |
| `ls`    | Lists files and directories.            |
| `cd `   | Changes the current directory.          |

These commands help users understand their current location and explore the filesystem efficiently.

### 3.2 User and System Identification

System identification commands provide useful information about the machine and its current environment.

| Command    | Description                                                       |
|------------|-------------------------------------------------------------------|
| `whoami`   | Displays the currently logged-in user.                            |
| `hostname` | Displays the system's hostname.                                   |
| `uptime`   | Shows how long the system has been running and its load averages. |

### 3.3 Reading Files

Linux provides different commands for displaying and examining file contents.

| Command | Description                                             |
|---------|---------------------------------------------------------|
| `cat`   | Displays file contents directly in the terminal.        |
| `less`  | Opens files in an interactive pager for easier reading. |

**Useful tip:** Press `q` to exit the `less` pager.

### 3.4 System Information and Resource Monitoring

System enumeration involves collecting information about the operating system and available hardware resources.

| Command          | Description                                              |
|------------------|----------------------------------------------------------|
| `lsb_release -a` | Displays Linux distribution information.                 |
| `free -h`        | Displays memory usage in human-readable format.          |
| `df -h`          | Displays filesystem disk usage in human-readable format. |

These commands help identify the operating system, available memory, and disk utilization.

### 3.5 Linux Services and systemd

Linux services are background processes that provide functionality to the operating system and applications.

`systemctl` is used to interact with systemd, the service and system manager used by many Linux distributions.

| Command                    | Description                                           |
|----------------------------|-------------------------------------------------------|
| `systemctl status`         | Displays systemd status information.                  |
| `systemctl status apache2` | Displays the status of the Apache web server service. |

**Security takeaway:** Inspecting running services helps identify applications and services that may require further security investigation.

### 3.6 Apache Web Server and Application Files

Apache is a widely used web server that delivers web content to clients over HTTP or HTTPS.

The room introduces the Apache web root directory:

`/var/www/`

Application files can be examined by navigating into their respective directories and inspecting their contents.

This demonstrates how service enumeration can lead to further investigation of application files and scripts.

## 4. Practical Investigation

The room follows a basic Linux machine inventory workflow.

### Step 1: Establish System Context

Identify the current directory, user, hostname, and system uptime.

```bash
pwd
whoami
hostname
uptime
```

### Step 2: Explore the Filesystem

List directory contents and navigate through the filesystem.

```bash
ls
cd /var/www/
cd ecto1
ls
```

### Step 3: Read Available Files

Inspect the note in the home directory and examine application files.

```bash
cat notes.txt
less notes.txt
```

### Step 4: Collect System Information

Identify the Linux distribution and examine memory and disk utilization.

```bash
lsb_release -a
free -h
df -h
```

### Step 5: Inspect Running Services

Examine systemd and check whether Apache is running.

```bash
systemctl status
systemctl status apache2
```

### Step 6: Inspect Application Files

Explore the Apache web directory and inspect the application shell script.

```bash
cd /var/www/
cd ecto1
ls
cat call-ecto1.sh | less
```

**Note:** The room also provides an optional SSH connection method for learners using their own machines.

```bash
ssh mcskidy@MACHINE_IP
```

Replace `MACHINE_IP` with the actual target machine IP address.

## 5. Commands Reference

| Command            | Purpose                               |
|--------------------|---------------------------------------|
| `ssh`              | Connect to a remote machine securely. |
| `pwd`              | Print working directory.              |
| `ls`               | List directory contents.              |
| `whoami`           | Identify current user.                |
| `hostname`         | Display hostname.                     |
| `uptime`           | Check system uptime and load.         |
| `cat`              | Display file contents.                |
| `less`             | Read files interactively.             |
| `lsb_release -a`   | Identify Linux distribution.          |
| `free -h`          | Check memory usage.                   |
| `df -h`            | Check disk usage.                     |
| `systemctl status` | Inspect systemd status.               |
| `cd`               | Change directory.                     |

## 6. Key Takeaways

- Linux filesystem navigation is essential for system investigation.
- Commands such as `whoami`, `hostname`, and `uptime` establish system context.
- `cat` and `less` are useful for examining files.
- `free -h` and `df -h` help monitor system resources.
- `systemctl` helps investigate system services.
- Apache web server files can be explored under `/var/www/`.
- Service discovery can provide useful starting points for application security investigations.

## 7. Conclusion

This room provided practical experience with Linux command-line operations and basic system enumeration.

It demonstrated how to gather system information, navigate directories, inspect files, monitor system resources, and investigate a running Apache web service.

These skills are important foundations for Linux administration, penetration testing, and cybersecurity investigations.

**Main Lesson:** Before investigating or securing a Linux machine, understand its environment, identify its users and services, examine important files, and establish a clear picture of the system.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** /home Alone – Cyber Sasha