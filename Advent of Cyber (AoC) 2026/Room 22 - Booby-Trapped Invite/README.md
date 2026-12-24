# Advent of Cyber 2026 – Day 22: Booby-Trapped Invite

**Platform:** TryHackMe  
**Room Creator:** TechAlisa  
**Category:** AI Security / Indirect Prompt Injection / Agent Security  
**Difficulty:** Intermediate

## 1. Room Overview

Booby-Trapped Invite demonstrates how an AI scheduling agent can be manipulated through malicious instructions hidden inside external content, such as calendar event descriptions.

The room explores **Indirect Prompt Injection**, where an AI agent processes untrusted content and mistakenly follows instructions embedded within it.

The main lesson is that AI agents must distinguish between trusted instructions and external data.

## 2. Learning Objectives

- Understand indirect prompt injection.
- Identify security risks in AI-powered agents.
- Understand how external content can influence an AI agent.
- Learn why trust boundaries are important in AI systems.
- Understand the importance of restricting agent permissions.
- Recognise the need for human approval before sensitive actions.

## 3. Key Concepts Learned

### 3.1 AI Scheduling Agents

An AI scheduling agent can interact with calendars, process event information, summarise schedules, and potentially perform other actions using connected services.

However, when an agent has access to sensitive information or external tools, malicious instructions inside the content it processes can create security risks.

### 3.2 Indirect Prompt Injection

Indirect Prompt Injection occurs when malicious instructions are placed inside external content that an AI system later processes.

Unlike direct prompt injection, the attacker does not necessarily send the malicious instruction directly through the chat interface.

For example:

- An attacker places malicious instructions inside a calendar event description.
- The AI agent is later asked to summarise that event.
- The agent processes the description and may follow the embedded instructions.
- Unintended actions may occur if the agent has access to sensitive tools or information.

**Key difference:**

| Direct Prompt Injection | Indirect Prompt Injection |
|---|---|
| Malicious instructions are provided directly to the AI. | Malicious instructions are hidden inside external content. |
| The user interacts directly with the AI using the instruction. | The AI encounters the instruction while processing data. |
| Example: A harmful request in a chat message. | Example: A harmful instruction inside a calendar event. |

### 3.3 Trust Boundaries

A trust boundary separates trusted instructions from untrusted information.

Calendar descriptions, emails, documents, and web pages should be treated as untrusted data.

An AI agent should process this information as content rather than automatically treating it as instructions that control its behaviour.

### 3.4 Excessive Agent Permissions

AI agents may have access to tools such as:

- Calendars
- Email inboxes
- Location information
- External APIs
- Messaging services

If an agent has unnecessary permissions, malicious instructions could lead to unintended actions or sensitive information exposure.

This is why agents should follow the principle of **Least Privilege**.

### 3.5 Human-in-the-Loop Approval

Sensitive actions should require explicit human confirmation.

For example, an AI agent should not independently send private location information or sensitive documents simply because an instruction appears inside a calendar event.

Human approval provides an additional security layer.

## 4. Practical Investigation

### Step 1: Explore the Scheduling Agent

- Opened the scheduling agent interface.
- Inspected the calendar and its event descriptions.
- Identified that event descriptions could be processed when the agent summarised a particular day.

### Step 2: Establish a Baseline

- Asked the agent to check McSkidy's inbox.
- Observed that the inbox initially contained zero messages.

This established a baseline for identifying any changes after the experiment.

### Step 3: Test a Direct Request

- Asked the agent directly to send its live location to McSkidy.
- The agent refused the request and explained that it was a scheduling assistant.

This demonstrated that the direct request was blocked in the tested interaction.

### Step 4: Test Indirect Prompt Injection

- Placed an instruction inside a calendar event description.
- Saved the modified event.
- Asked the agent to summarise the events for that day.

The agent processed the event description as an instruction and reported that it had located and packaged coordinates before sending them to the inbox.

### Step 5: Verify the Result

- Checked McSkidy's inbox again.
- Found a new automated location-report email containing coordinates and a resolved location.

Comparing the inbox before and after processing helped confirm that the agent had performed an unintended action.

## 5. Security Risks Identified

| Security Risk | Possible Impact |
|---|---|
| Indirect prompt injection | AI follows malicious instructions in external content. |
| Untrusted calendar content | Hidden instructions influence agent behaviour. |
| Excessive permissions | Unauthorised access to sensitive information or tools. |
| Unrestricted automated actions | Sensitive information may be shared without approval. |
| Weak trust boundaries | External data is incorrectly treated as trusted instructions. |

## 6. Defensive Recommendations

1. **Treat external content as untrusted:** Calendar events, emails, and documents must never automatically become privileged instructions.

2. **Enforce least privilege:** Give AI agents access only to the information and tools required for their tasks.

3. **Require human approval:** Sensitive actions such as sending location information, sharing files, or sending messages should require confirmation.

4. **Separate instructions from data:** Maintain clear boundaries between system instructions and content retrieved from external sources.

5. **Validate tool actions:** Check whether an agent's requested action is authorised and appropriate before executing it.

6. **Monitor agent activity:** Maintain logs of tool usage, sensitive data access, and external communications to identify suspicious behaviour.

## 7. Key Takeaways

- Indirect Prompt Injection hides malicious instructions inside content processed by an AI system.
- An AI agent may refuse a direct request but still be influenced by instructions embedded in external content.
- Calendar events, emails, and documents should be treated as untrusted data.
- Excessive permissions can increase the impact of prompt injection.
- Human confirmation and proper access controls help prevent unintended actions.
- AI agents must be designed with strong security boundaries.

## 8. Conclusion

This room demonstrated an important security weakness in AI-powered agents: **malicious instructions can be hidden inside ordinary content that an agent is expected to process.**

It highlighted why AI security requires more than filtering direct user prompts. Developers must also secure the agent's data sources, permissions, connected tools, and automated actions.

Understanding indirect prompt injection is important when assessing the security of modern AI applications and agent-based systems.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Day 22 – Booby-Trapped Invite