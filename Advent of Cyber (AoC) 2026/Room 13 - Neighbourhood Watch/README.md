# Advent of Cyber 2026 – Day 13: Neighbourhood Watch

**Platform:** TryHackMe  
**Room Creator:** The Bearded I.T. Dad  
**Category:** Security Operations Centre (SOC) / SIEM / Alert Triage  
**Difficulty:** Beginner

---

## 1. Room Overview

In this room, I learned how a Security Operations Centre (SOC) monitors an organization's network, collects security logs, investigates alerts, and responds to suspicious activities.

The practical investigation focused on McSkidy's SOC, which monitored Wareville using records collected from different devices and services.

I learned how to understand network records, distinguish events from logs and alerts, investigate suspicious activity using available context, and prepare a clear analyst hand-off.

The room demonstrated that an alert is a reason to investigate, not automatic proof of an attack.

## 2. Learning Objectives

- Understand the basic responsibilities of a SOC.
- Learn how network records provide information about communication.
- Understand the difference between events, logs, and alerts.
- Learn how a SIEM collects and analyzes security logs.
- Understand alert triage and investigation.
- Correlate suspicious activity with timelines and approved maintenance schedules.
- Preserve evidence and prepare investigation hand-offs.
- Learn why analysts must distinguish observations from conclusions.

## 3. Key Concepts Learned

### 3.1 Security Operations Centre (SOC)

A Security Operations Centre (SOC) is a team or department responsible for monitoring an organization's systems, networks, and security activities.

Its main responsibilities include:

- Monitoring network and system activity.
- Collecting and analyzing security logs.
- Identifying suspicious behaviour.
- Investigating security alerts.
- Detecting potential threats.
- Escalating incidents to the appropriate security teams.

### 3.2 Understanding Network Records

Network records contain information about communication between devices and services.

Common fields include:

| Field       | Meaning                                                 |
|-------------|---------------------------------------------------------|
| Timestamp   | When the activity occurred.                             |
| Source      | Where the communication originated.                     |
| Destination | Where the communication was directed.                   |
| Action      | What the security rule or system did with the activity. |

For example, an `Allowed` action means that a security rule permitted the connection.

**Important:** An allowed connection is not automatically safe. Analysts must examine its source, destination, timing, and context.

### 3.3 Events, Logs, and Alerts

These three terms are closely related but have different meanings.

| Term  | Meaning | Example |
|-------|--------------------------------------|---|
| Event | Something that happens in a system or network. | A user logs in. |
| Log   | A recorded entry describing an event. | A login record containing a timestamp and username. |
| Alert | A notification generated when activity matches a detection rule or requires investigation. | An alert about unusual network communication. |

A SOC uses these records to understand what is happening across an organization's environment.

### 3.4 Security Information and Event Management (SIEM)

A SIEM is a security platform that collects, centralizes, and analyzes logs from different sources.

**How a SIEM works:**

1. Collects logs from devices, servers, applications, and network services.
2. Centralizes the collected information.
3. Analyzes records using detection rules and other analysis methods.
4. Generates alerts when suspicious activity is identified.
5. Helps security analysts investigate and respond to potential threats.

**Why SIEM is important:**

- Provides centralized security monitoring.
- Helps correlate events from different sources.
- Identifies suspicious patterns.
- Supports incident investigation.
- Improves security visibility across an organization.

### 3.5 Device Logs vs Network Logs

| Device Logs | Network Logs |
|---|---|
| Record activities occurring on individual systems. | Record network communication and traffic activity. |
| May include login attempts, process activity, and system changes. | May include source, destination, connection time, and action. |
| Help investigate endpoint-related activity. | Help investigate network-related activity. |

Combining both types of logs gives SOC analysts a more complete picture of an incident.

### 3.6 Alert Triage

Alert triage is the process of reviewing and prioritizing security alerts to determine which activities require further investigation.

An alert should not immediately be considered a confirmed security incident.

Analysts should examine:

- Timestamp of the activity.
- Affected device or asset.
- Source and destination.
- Related logs and events.
- Approved maintenance schedules.
- Whether the activity matches expected behaviour.

This helps distinguish legitimate activity from suspicious behaviour.

### 3.7 Evidence-Based Investigation

During an investigation, analysts must separate observed facts from assumptions.

For example:

- **Observation:** A grid controller communicated with an unusual destination.
- **Observation:** The controller subsequently stopped sending its heartbeat.
- **Conclusion:** The sequence is suspicious and requires further investigation.

The observations support escalation, but they do not independently prove the cause of the incident.

## 4. Practical Investigation

### 4.1 Understanding Normal Network Activity

I examined baseline network records to understand ordinary activity.

I identified important fields such as timestamps, sources, destinations, and actions.

This provided a reference point for recognizing unusual activity later in the investigation.

### 4.2 Understanding Centralized Log Collection

I explored how different devices and services send their logs to a centralized SIEM.

I learned how the SIEM processes collected records and generates alerts for security analysts.

### 4.3 Investigating the Generator-Access Alert

I examined an alert related to generator access.

Instead of immediately treating it as malicious, I compared its timestamp and details with the approved maintenance schedule.

This demonstrated why security analysts must consider operational context before making decisions.

### 4.4 Investigating the Blackout

I investigated the activity involving a grid controller.

The investigation focused on:

- The controller's activity timeline.
- Its approved communication destinations.
- An unusual connection.
- The controller subsequently losing its heartbeat.

I identified relevant timeline evidence, preserved it, and selected an appropriate response.

**Security observation:** The unusual connection followed by the loss of the controller's heartbeat supported escalation. However, this evidence alone did not confirm an attack or establish its cause.

### 4.5 Preparing the Analyst Hand-off

After investigating the available evidence, I prepared a concise hand-off for further investigation.

A useful analyst hand-off should include:

1. **Affected asset:** Identify the device or system involved.
2. **Observations:** Describe the relevant events and timeline.
3. **Evidence:** Include important records and findings.
4. **Assessment:** Explain why the activity requires attention.
5. **Next action:** Recommend an appropriate follow-up investigation.

The most important principle is to avoid making claims that are not supported by evidence.

## 5. Tools and Techniques Used

| Tool / Technique | Purpose |
|---|---|
| SIEM Concepts | Understand centralized security monitoring. |
| Network Log Analysis | Examine communication between devices and services. |
| Device Log Analysis | Understand activities occurring on individual systems. |
| Alert Triage | Review and prioritize security alerts. |
| Timeline Analysis | Understand the sequence of events. |
| Contextual Correlation | Compare alerts with maintenance schedules and approved activity. |
| Evidence Preservation | Retain relevant information for further investigation. |
| Analyst Hand-off | Communicate findings and recommended next steps. |

## 6. How Organizations Can Improve SOC Operations

Organizations should follow these practices to improve security monitoring and incident investigation.

1. **Centralize log collection:** Collect logs from endpoints, servers, applications, and network devices using a SIEM.
2. **Maintain accurate timestamps:** Synchronize system clocks to make event correlation more reliable.
3. **Create effective detection rules:** Configure alerts for suspicious activities and unusual communication patterns.
4. **Use contextual information:** Compare alerts with maintenance schedules, approved destinations, and normal system behaviour.
5. **Preserve investigation evidence:** Maintain relevant logs and records for further analysis.
6. **Document findings clearly:** Separate confirmed observations from assumptions and potential explanations.
7. **Establish escalation procedures:** Ensure serious or unresolved alerts reach the appropriate security team.

## 7. Key Takeaways

- A SOC monitors and investigates an organization's security activities.
- Network records contain important information about communication.
- Events are activities, logs are their recorded entries, and alerts identify activity requiring attention.
- A SIEM centralizes logs and helps detect suspicious behaviour.
- Device logs and network logs provide different but complementary information.
- Alert triage requires investigation and contextual understanding.
- Maintenance schedules and approved destinations help analysts identify expected activity.
- Evidence must be preserved and conclusions must be based on available facts.
- A clear analyst hand-off helps the next security team continue the investigation.

## 8. Conclusion

This room helped me understand the basic workflow of a Security Operations Centre, from collecting security logs to investigating alerts and preparing an analyst hand-off.

I learned how SIEM platforms centralize security information, how analysts correlate events using timelines and contextual information, and why alerts must be investigated before reaching conclusions.

The most important lesson is that **effective security analysis depends on evidence, context, and careful investigation rather than assumptions.**

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Neighbourhood Watch