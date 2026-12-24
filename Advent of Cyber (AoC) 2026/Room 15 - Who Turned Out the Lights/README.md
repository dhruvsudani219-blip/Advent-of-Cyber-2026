# Advent of Cyber 2026 – Day 15: Who Turned Out The Lights?

**Platform:** TryHackMe  
**Room Creator:** The Social Dork | Cyber Security  
**Category:** Network Security / Wireshark / Traffic Analysis  
**Difficulty:** Beginner

---

## 1. Room Overview

In this room, I learned how to investigate network traffic using **Wireshark**, a popular network protocol analyzer.

The investigation focused on a blackout incident in Wareville. McSkidy's SOC had captured network traffic before the incident, and my task was to examine the packet captures to understand the communication and identify suspicious activity.

I worked with PCAP files, applied display filters, followed HTTP streams, inspected request headers, and examined authentication information.

This room demonstrated how captured network traffic can help security analysts reconstruct activities and investigate potential security incidents.

## 2. Learning Objectives

- Understand what packet captures (PCAPs) are.
- Learn the basic Wireshark interface.
- Understand how packets are displayed and analyzed.
- Apply display filters to identify specific network traffic.
- Follow HTTP streams to reconstruct conversations.
- Inspect HTTP headers and authentication information.
- Identify repeated request patterns and suspicious network activity.
- Understand how network traffic analysis supports incident investigations.

## 3. Key Concepts Learned

### 3.1 Packet Capture (PCAP)

A Packet Capture (PCAP) is a record of network packets transmitted across a network.

It allows security analysts to examine communication between devices and investigate network-related activities.

PCAP files can contain information such as:

- Source and destination IP addresses.
- Communication protocols.
- Packet timestamps.
- Request and response information.
- Network headers and payload data.

Wireshark can open and analyze packet capture files to help understand network communication.

### 3.2 Wireshark

Wireshark is a network protocol analyzer used to capture and inspect network traffic.

It helps security professionals:

- Monitor network communication.
- Investigate suspicious traffic.
- Identify communication between devices.
- Analyze protocols such as HTTP, DNS, and TCP.
- Examine network activity during security incidents.

### 3.3 Understanding the Wireshark Packet List

The Wireshark packet list provides a summary of captured network packets.

| Column | Meaning |
|---|---|
| No. | Packet number in the capture. |
| Time | Time when the packet was captured. |
| Source | IP address or source of the packet. |
| Destination | IP address or destination of the packet. |
| Protocol | Network protocol used. |
| Length | Packet size in bytes. |
| Info | Brief description of packet activity. |

These details help analysts identify relevant packets before examining them further.

### 3.4 Display Filters

Display filters help narrow down the packets shown in Wireshark.

They do not modify or delete the original captured packets. They only control which packets are displayed.

Common filters:

| Filter | Purpose |
|---|---|
| `http` | Display HTTP traffic. |
| `dns` | Display DNS traffic. |
| `tcp` | Display TCP traffic. |
| `ip.addr == 192.168.1.10` | Display traffic involving a specific IP address. |

Using display filters reduces unnecessary information and makes investigations easier.

### 3.5 Following HTTP Streams

HTTP communication usually involves requests from clients and responses from servers.

Wireshark's **Follow HTTP Stream** feature reconstructs the conversation between the communicating systems.

It helps analysts inspect:

- HTTP requests.
- HTTP responses.
- Requested URLs and resources.
- Headers.
- Readable data exchanged between client and server.

This is useful when individual packets do not provide enough context to understand an entire communication.

### 3.6 HTTP Basic Authentication

HTTP Basic Authentication is an authentication method that sends a username and password together in an Authorization header.

The credentials are encoded using Base64.

Example header:

```http
Authorization: Basic dXNlcjpwYXNzd29yZA==
```

The encoded value can be decoded to reveal the original credentials.

**Important:** Base64 is encoding, not encryption. Basic Authentication over unencrypted HTTP can expose credentials to anyone who can capture the traffic.

HTTPS should be used to protect authentication data during transmission.

### 3.7 User-Agent Header

The User-Agent is an HTTP request header that provides information about the client making the request.

It may identify details such as:

- Browser type.
- Browser version.
- Operating system.
- Client software.

Repeated or unusual User-Agent values can help analysts group related requests and identify traffic patterns.

However, User-Agent values can be modified or spoofed, so they should not be treated as reliable proof of an attacker's identity.

## 4. Practical Investigation

### 4.1 Opening the Packet Capture Files

I opened Wireshark and explored the provided packet capture files.

The room included two important files:

| File | Purpose |
|---|---|
| `training.pcapng` | Practice basic packet analysis and HTTP investigation. |
| `blackout.pcapng` | Investigate network activity related to the Wareville blackout. |

I first explored the packet list to understand the captured network communication.

### 4.2 Filtering HTTP Traffic

I applied the following display filter:

```text
http
```

This helped me focus on HTTP packets instead of examining all captured traffic.

I also learned that other filters, such as `dns` and `tcp`, can be used to investigate different protocols.

### 4.3 Following HTTP Conversations

Using the `training.pcapng` file, I followed an HTTP stream to reconstruct the communication between the client and server.

I examined the HTTP conversation to understand the page content and identify the HTML page title.

I also investigated login-related requests and inspected the Authorization header associated with a successful request.

This demonstrated how sensitive authentication information may be exposed in unencrypted HTTP traffic.

### 4.4 Investigating the Blackout Capture

Next, I examined `blackout.pcapng` to investigate the network activity associated with the incident.

My investigation involved:

1. Filtering HTTP traffic.
2. Inspecting request headers.
3. Identifying repeated User-Agent values.
4. Following relevant HTTP streams.
5. Examining request URIs and decoded headers.
6. Investigating sensitive requests and associated authentication information.

**Security observation:** Repeated request patterns and HTTP headers can help analysts identify related network activity and reconstruct an incident timeline.

However, a repeated User-Agent alone does not establish the identity of an attacker.

## 5. Tools and Techniques Used

| Tool / Technique | Purpose |
|---|---|
| Wireshark | Analyze captured network traffic. |
| PCAP / PCAPNG | Store captured network packets for investigation. |
| Display Filters | Narrow down packets based on protocols or conditions. |
| HTTP Stream Analysis | Reconstruct HTTP requests and responses. |
| HTTP Header Inspection | Examine request and response metadata. |
| Basic Authentication Analysis | Understand how encoded credentials may be exposed. |
| User-Agent Analysis | Identify repeated client request patterns. |
| Network Traffic Analysis | Investigate suspicious communication and build an incident timeline. |

## 6. Important Wireshark Filters to Remember

These are useful beginner-level display filters for network traffic analysis.

| Filter | Use |
|---|---|
| `http` | Find HTTP traffic. |
| `https` | Filter traffic identified as HTTPS. |
| `dns` | Find DNS queries and responses. |
| `tcp` | Find TCP packets. |
| `udp` | Find UDP packets. |
| `icmp` | Find ICMP traffic. |
| `ip.addr == 192.168.1.10` | Find packets involving a particular IP address. |
| `http.request` | Display HTTP requests. |
| `http.response` | Display HTTP responses. |

## 7. Defensive Recommendations

Organizations should follow these practices to improve network security:

1. **Use HTTPS:** Protect sensitive information and authentication data during transmission.
2. **Avoid Basic Authentication over HTTP:** Never transmit credentials through unencrypted connections.
3. **Monitor network traffic:** Regularly inspect unusual communication patterns.
4. **Centralize network logs:** Use network monitoring and SIEM solutions to improve visibility.
5. **Investigate suspicious headers:** Examine unusual or repeated request patterns as part of a broader investigation.
6. **Preserve packet captures:** Retain relevant network evidence for incident response and forensic analysis.
7. **Correlate multiple indicators:** Combine IP addresses, timestamps, request paths, and other evidence instead of relying on a single header.

## 8. Key Takeaways

- PCAP files contain captured network communication.
- Wireshark helps analysts inspect and investigate network packets.
- Display filters make network analysis more efficient.
- Following HTTP streams helps reconstruct complete conversations.
- Basic Authentication uses Base64 encoding, not encryption.
- Unencrypted HTTP can expose sensitive authentication information.
- User-Agent headers can help identify repeated traffic patterns.
- Network traffic analysis helps SOC analysts reconstruct incident timelines.
- Multiple pieces of evidence should be correlated before reaching conclusions.

## 9. Further Learning

The room recommends exploring these topics to improve network traffic analysis skills:

- **Traffic Analysis Essentials:** Build a stronger foundation in network traffic investigation.
- **TShark:** Learn command-line network packet analysis.

TShark is the command-line version of Wireshark and is useful for automating traffic analysis tasks.

## 10. Conclusion

This room helped me develop practical knowledge of network traffic analysis using Wireshark.

I learned how to inspect PCAP files, apply display filters, follow HTTP conversations, analyze authentication headers, and identify repeated network request patterns.

The most important lesson is that **network traffic contains valuable evidence that can help security analysts understand suspicious activities and investigate security incidents.**

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Who Turned Out The Lights?