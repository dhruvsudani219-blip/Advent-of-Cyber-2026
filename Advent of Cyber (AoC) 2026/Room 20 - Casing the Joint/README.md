# Advent of Cyber 2026 – Day 20: Casing the Joint

**Platform:** TryHackMe  
**Room Creator:** Cyber With Nelia  
**Category:** Network Reconnaissance / Nmap / Port Knocking  
**Difficulty:** Easy

---

## 1. Room Overview

In this room, I explored network reconnaissance techniques to identify exposed services and discover a hidden control channel protected by a firewall.

The investigation involved scanning TCP and UDP ports, identifying running services, examining service banners, and following a port-knocking sequence to access a restricted service.

I used Nmap and Netcat to perform the investigation against the authorised TryHackMe lab environment.

This room demonstrated how systematic reconnaissance can reveal services that are not immediately accessible through a basic network scan.

## 2. Learning Objectives

- Understand the fundamentals of network reconnaissance.
- Perform basic and full-range TCP port scans using Nmap.
- Identify service versions running on open ports.
- Understand the differences between TCP and UDP scanning.
- Perform banner grabbing using Netcat.
- Interpret information revealed by web services.
- Understand how port knocking works.
- Verify and connect to a previously restricted service.

## 3. Key Concepts Learned

### 3.1 Network Reconnaissance

Network reconnaissance is the process of gathering information about a target system and its exposed services.

It helps security professionals understand:

- Which ports are accessible.
- Which services are running.
- What software versions are exposed.
- Whether network filtering is present.
- Which services require further investigation.

Reconnaissance is usually one of the first stages of an authorised penetration test.

### 3.2 TCP Port Scanning

TCP port scanning helps identify accessible TCP services on a target machine.

Nmap reports different port states:

| Port State | Meaning |
|---|---|
| Open | A service is accepting connections. |
| Closed | The port is reachable, but no service is listening. |
| Filtered | A firewall or network filter prevents Nmap from determining whether the port is open or closed. |

A default Nmap scan checks the 1,000 most commonly used TCP ports.

However, services may run on uncommon ports, so a full-range scan can reveal additional information.

### 3.3 Service and Version Detection

Identifying an open port does not always tell us which software is running on it.

For example, port 8080 may commonly be associated with HTTP services, but that does not confirm the actual software.

Nmap's version detection feature (`-sV`) probes services to identify their software and version information.

This information helps security professionals investigate outdated software and potential vulnerabilities.

### 3.4 Banner Grabbing

Banner grabbing is a technique used to collect information directly from a running network service.

A service may reveal information such as:

- Software name.
- Service version.
- Welcome messages.
- Server information.
- Other configuration details.

Netcat (`nc`) can establish a direct connection to a service and display any banner it sends.

Exposing unnecessary service information can help attackers identify potential targets.

### 3.5 UDP Scanning

UDP (User Datagram Protocol) is a connectionless transport-layer protocol.

Unlike TCP, UDP does not establish a connection using a handshake.

UDP scanning can be less conclusive because a service may not respond to a probe even when the port is open.

Common UDP scan results include:

- **Open:** A UDP service responded.
- **Closed:** The target indicated that the port is unavailable.
- **Open|Filtered:** Nmap could not determine whether the port was open or filtered.

UDP scans may also take longer than TCP scans.

### 3.6 Port Knocking

Port knocking is a network access-control technique in which a specific sequence of connection attempts is used to unlock a restricted service.

A firewall monitors incoming connection attempts and waits for the correct sequence.

When the sequence is received, the firewall may temporarily allow access to a previously restricted port.

In this room, a UDP beacon provided the required sequence for accessing a hidden TCP service.

**Important:** Port knocking is not a replacement for strong authentication. It should be combined with proper security controls.

## 4. Practical Investigation

The room used an AttackBox and a separate Linux target machine.

After starting the target, its IP address was available on the machine card.

Replace `MACHINE_IP` in the commands below with the actual target address.

### Step 1: Perform a Default TCP Scan

Start with a basic Nmap scan:

```bash
nmap MACHINE_IP
```

This scans Nmap's 1,000 most commonly used TCP ports.

The example investigation identified four open ports:

| Port | Identified Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 3000 | Service requiring further investigation |
| 8080 | Service requiring further investigation |

The service names shown by a basic scan may be based on conventional port assignments rather than confirmed software identification.

### Step 2: Perform a Full TCP Port Scan

To scan all 65,535 TCP ports:

```bash
nmap -p- MACHINE_IP
```

This helps identify services running on uncommon ports.

The investigation revealed TCP port 1225 as filtered.

This suggested that the port was being restricted by network filtering and required further investigation.

### Step 3: Inspect the Web Dashboard

Open the target's web service in a browser:

```text
http://MACHINE_IP
```

Alternatively, retrieve the page using:

```bash
curl http://MACHINE_IP
```

Inspect the available information and page source for useful reconnaissance clues.

The dashboard provided information about a UDP beacon, identifying port 40311 as the next investigation target.

**Key lesson:** Information exposed by a web application can help guide further network reconnaissance.

### Step 4: Identify the Service Version on Port 8080

Use Nmap version detection:

```bash
nmap -sV -p 8080 MACHINE_IP
```

Explanation:

- `-sV` enables service and version detection.
- `-p 8080` limits the scan to TCP port 8080.

The example output identified GridManager version 1.6.1.

Version detection provides more useful information than relying only on the port number.

### Step 5: Perform Banner Grabbing on Port 3000

Use Netcat to connect directly to the service:

```bash
nc MACHINE_IP 3000
```

This establishes a connection and allows you to inspect the service's response.

The room's example revealed a Techo relay banner containing information useful to the investigation.

Press `Ctrl+C` to close the connection when finished.

### Step 6: Investigate the UDP Beacon

Perform a targeted UDP scan:

```bash
sudo nmap -sUVC -p 40311 MACHINE_IP
```

Explanation:

| Option | Purpose |
|---|---|
| `sudo` | Runs the scan with elevated privileges |
| `-sU` | Performs UDP scanning |
| `-sV` | Enables service and version detection |
| `-sC` | Runs Nmap's default scripts |
| `-p 40311` | Scans the specified UDP port |

Inspect the response from the beacon and identify the ordered port-knocking sequence.

UDP services may not always respond clearly, so interpret the scan results carefully.

### Step 7: Perform Port Knocking

After identifying the required sequence, send connection attempts to the ports in the exact order provided by the beacon.

Command pattern:

```bash
nmap -Pn -n -p FIRST_PORT MACHINE_IP && nmap -Pn -n -p SECOND_PORT MACHINE_IP && nmap -Pn -n -p THIRD_PORT MACHINE_IP
```

Explanation:

| Option | Purpose |
|---|---|
| `-Pn` | Skips host discovery |
| `-n` | Disables DNS resolution |
| `-p` | Specifies the port to scan |
| `&&` | Executes the next command only if the previous command succeeds |

Replace the placeholders with the actual ports discovered during the lab investigation.

The sequence must be sent in the correct order to trigger the firewall's port-knocking mechanism.

### Step 8: Verify and Access the Control Channel

After completing the knocking sequence, check whether TCP port 1225 has become accessible:

```bash
nmap -p 1225 MACHINE_IP
```

If the service is reachable, connect using Netcat:

```bash
nc MACHINE_IP 1225
```

Inspect the service response to confirm access to the previously restricted control channel.

## 5. Tools and Commands Reference

| Tool / Command | Purpose |
|---|---|
| `nmap` | Network and port scanning |
| `nmap -p-` | Scans all TCP ports |
| `nmap -sV` | Identifies service versions |
| `nmap -sU` | Performs UDP scanning |
| `nmap -sC` | Runs default Nmap scripts |
| `nc` | Establishes direct network connections |
| `curl` | Retrieves content from web services |
| `sudo` | Executes commands with elevated privileges |

## 6. Key Takeaways

- Network reconnaissance helps identify exposed services and potential entry points.
- A default Nmap scan does not cover every TCP port.
- Full-range scans can reveal services running on uncommon ports.
- Port numbers alone do not confirm the software running on a service.
- Version detection helps identify the software behind an open port.
- Banner grabbing can reveal information directly from network services.
- UDP scanning is often slower and less conclusive than TCP scanning.
- Web dashboards can provide useful reconnaissance clues.
- Port knocking uses an ordered sequence of connection attempts to unlock restricted access.
- Always verify service accessibility after completing a port-knocking sequence.

## 7. Conclusion

In this room, I learned how to perform network reconnaissance using Nmap and Netcat.

I practised default and full-range TCP scanning, service version detection, banner grabbing, and UDP scanning.

I also explored port knocking and understood how an ordered sequence of connection attempts can temporarily expose a restricted network service.

This exercise strengthened my understanding of network enumeration and service discovery, which are important foundations for ethical hacking and penetration testing.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Day 20 – Casing the Joint