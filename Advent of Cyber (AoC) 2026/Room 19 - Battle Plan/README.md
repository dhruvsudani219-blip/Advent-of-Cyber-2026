# Advent of Cyber 2026 – Day 19: Battle Plan

**Platform:** TryHackMe  
**Room Creator:** Vicious Chxld  
**Category:** Penetration Testing / Security Assessment / Reporting  
**Difficulty:** Easy

---

## 1. Room Overview

In this room, I learned how to plan and conduct an authorised security assessment using the browser-based Operation Board.

The exercise focused on the importance of defining the assessment scope, understanding the authorised testing environment, following an approved attack path, demonstrating potential security impact safely, and preparing a professional report.

Unlike traditional hands-on penetration-testing rooms, this exercise did not require a target machine, AttackBox, or VPN. All activities were performed through the room's Operation Board.

## 2. Learning Objectives

- Understand the importance of written authorisation.
- Define the scope and boundaries of a security assessment.
- Understand how attackers plan their methods.
- Build an assessment path using available information.
- Perform controlled and authorised security testing.
- Demonstrate security impact using reversible actions.
- Restore systems after testing.
- Prepare clear and professional security assessment reports.

## 3. Key Concepts Learned

### 3.1 Authorisation and Scope

Before conducting any security assessment, written permission must be obtained from the responsible organisation.

The **scope** defines which systems, accounts, activities, and actions are authorised for testing.

It helps prevent accidental disruption or unauthorised access.

In this room, the authorisation covered the training controller, not the live production grid or resident accounts.

Important elements of assessment scope include:

- Target systems.
- Approved testing methods.
- Permitted accounts.
- Restricted systems and activities.
- Testing time limits.
- Conditions for stopping the assessment.

**Key lesson:** Never assume that a system is in scope simply because it appears on an assessment board. Always understand the written authorisation.

### 3.2 Reconnaissance and Preparation

Reconnaissance is the process of gathering information about a target before performing security tests.

Preparation involves reviewing the available information and understanding the environment.

In an authorised assessment, useful preparation helps identify a logical testing path without unnecessary scanning or guessing.

The next action should be based on available evidence rather than assumptions.

### 3.3 Attack Path Planning

An attack path describes the sequence of steps that could allow an attacker to reach a target or demonstrate a security weakness.

In this room, the assessment path was built using the account and equipment specified in the authorisation brief.

Important principles include:

- Follow the approved route.
- Use only authorised accounts.
- Avoid password guessing when it is outside the approved scope.
- Do not access unrelated systems.
- Base testing decisions on observed information.

### 3.4 Safe and Controlled Security Testing

Security testing should demonstrate a vulnerability or potential impact without causing unnecessary damage.

The room introduced the concept of using the smallest reversible action necessary to demonstrate risk.

The test involved an approved communication path and a simulated heartbeat interruption.

After the interruption was recorded, the heartbeat was restored and testing stopped.

Important principles:

1. Stay within the authorised time window.
2. Use proportionate testing actions.
3. Avoid unnecessary disruption.
4. Restore the affected system immediately.
5. Stop when the testing objective has been achieved.

### 3.5 Security Assessment Reporting

A security assessment report communicates the findings and explains their potential impact.

A professional finding should contain:

| Report Element | Description |
|---|---|
| Finding | What security issue or behaviour was observed |
| Evidence | Observations supporting the finding |
| Potential Impact | Possible consequences of the issue |
| Recommendation | Practical steps to reduce the risk |
| Limitations | What the assessment did not test or prove |

A report must distinguish between confirmed observations and possible risks.

For example, demonstrating an interruption in a training environment does not prove that the live production grid can be disrupted.

## 4. Practical Assessment Workflow

The room used the Operation Board to guide the authorised assessment.

### Step 1: Establish the Assessment Brief

Review the written authorisation and identify:

- Assessment objective.
- Approved systems.
- Permitted activities.
- Restricted systems and accounts.
- Conditions for ending the assessment.

The training controller was authorised for testing, while the live production grid and resident accounts were outside the scope.

### Step 2: Understand the Attacker's Method

Review the supplied information to understand the attacker's approach.

Identify useful information and distinguish between preparation and active testing.

The next testing action should be supported by available evidence.

### Step 3: Build the Authorised Path

Follow the route described in the assessment brief.

Use only the supplied account and approved equipment to establish the legitimate path to the training system.

Do not attempt password guessing or access systems outside the authorised scope.

### Step 4: Test the Path Safely

Confirm the approved communication path using the supplied material and authorised listener.

Next, use the simulated heartbeat to demonstrate the potential impact within the permitted time window.

Once the interruption is recorded:

- Restore the heartbeat.
- Verify that the system has returned to its expected state.
- Stop testing.

### Step 5: Prepare the Assessment Report

Use the recorded evidence and account-permission review to prepare the final finding.

The report should explain:

- What happened during testing.
- What evidence supports the observation.
- What the potential impact could be.
- What security improvements are recommended.
- Which systems and activities were not tested.

Avoid making claims about the live production grid because it was outside the authorised scope.

## 5. Important Security Assessment Principles

| Principle | Why It Matters |
|---|---|
| Written Authorisation | Confirms permission to conduct testing |
| Scope Definition | Prevents testing beyond approved boundaries |
| Evidence-Based Testing | Avoids unsupported assumptions |
| Least Impact | Reduces unnecessary disruption |
| Reversibility | Allows the tested system to be restored |
| Time Restrictions | Ensures testing stays within approved windows |
| Accurate Reporting | Communicates findings without exaggeration |

## 6. Key Takeaways

- Every security assessment must begin with written authorisation.
- Understanding the scope is essential before testing any system.
- Testing activities must follow the approved route and methods.
- Security testing should demonstrate risk with minimal impact.
- Reversible actions help prevent unnecessary disruption.
- Systems should be restored after testing.
- Professional reports must include evidence, impact, and recommendations.
- Findings must be limited to what the assessment actually demonstrated.
- Never claim that an out-of-scope system is vulnerable without supporting evidence.

## 7. Conclusion

In this room, I learned how to approach an authorised security assessment from planning to reporting.

I explored the importance of defining scope, understanding an attacker's method, following an approved testing path, demonstrating impact safely, and preparing evidence-based findings.

This exercise helped me understand that professional penetration testing is not just about discovering vulnerabilities. It also requires responsibility, controlled execution, proper documentation, and clear communication.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Day 19 – Battle Plan