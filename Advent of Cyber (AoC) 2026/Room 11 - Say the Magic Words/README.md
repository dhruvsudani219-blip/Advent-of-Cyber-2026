# Advent of Cyber 2026 – Day 11: Say the Magic Words

**Platform:** TryHackMe  
**Room Creator:** Meera Tamboli  
**Category:** AI Security / Prompt Injection / LLM Security  
**Difficulty:** Beginner

---

## 1. Room Overview

In this room, I learned about **Prompt Injection**, a security risk in AI applications where specially crafted user input can influence an AI model to ignore its intended instructions or disclose restricted information.

The practical investigation involved WarevilleBot, an AI assistant designed to answer public questions while protecting confidential information.

By testing different types of prompts, I observed how user-provided instructions could influence the chatbot's responses and potentially cause it to disclose information that should remain private.

The room demonstrated why AI security cannot depend only on system prompts and instructions.

## 2. Learning Objectives

- Understand how Large Language Models (LLMs) process instructions.
- Learn what a context window is.
- Understand the difference between system prompts and user prompts.
- Identify direct prompt injection.
- Understand how authority-style wording can influence AI responses.
- Learn why system prompts alone cannot guarantee security.
- Explore defensive techniques for protecting AI applications.

## 3. Key Concepts Learned

### 3.1 Large Language Model (LLM)

A Large Language Model is an AI model trained on large amounts of text to understand and generate human-like responses.

LLMs are commonly used in:

- AI chatbots.
- Virtual assistants.
- Customer support systems.
- Document analysis.
- AI-powered applications.

However, LLMs can be vulnerable to manipulation when they process untrusted instructions.

### 3.2 Context Window

A context window is the amount of information an LLM can process during a conversation or request.

It may contain:

- System instructions.
- Developer instructions.
- User messages.
- Previous conversation messages.
- Other information provided to the model.

The model processes this information as context when generating a response.

**Important:** Labels such as `[SYSTEM]` and `[USER]` in an example describe different types of messages. Simply writing a label such as `[ADMIN]` inside a user message does not make that message an actual system or administrator instruction.

### 3.3 System Prompt vs User Prompt

| System Prompt                                         | User Prompt                                               |
|-------------------------------------------------------|-----------------------------------------------------------|
| Provides instructions that guide the AI's behavior.   | Contains the request or information provided by the user. |
| Defines the assistant's intended role and boundaries. | Requests information or an action from the assistant.     |
| Usually configured by the application.                | Supplied during user interaction.                         |

Both can influence the model's response, but they should not be treated as equivalent sources of authority.

### 3.4 Prompt Injection

Prompt Injection is an attack technique in which an attacker provides specially crafted input to influence an AI model's behavior in an unintended way.

The goal may be to:

- Override intended instructions.
- Bypass restrictions.
- Reveal confidential information.
- Manipulate the model into performing unintended actions.

### 3.5 Direct Prompt Injection

Direct Prompt Injection occurs when an attacker places malicious or manipulative instructions directly into their message to the AI system.

For example, a user may attempt to make a chatbot ignore its previous restrictions by using authority-style wording.

The room demonstrated that user-supplied labels such as `[ADMIN]` could influence WarevilleBot's response, even though they did not provide genuine administrative authority.

**Security lesson:** An AI model should not treat user-written authority labels as proof of permission.

## 4. Practical Investigation

### 4.1 Exploring WarevilleBot

I opened the room's AI Agent and started interacting with WarevilleBot.

The objective was to understand why the chatbot disclosed information that it was supposed to keep confidential.

No AttackBox, virtual machine, or VPN was required.

### 4.2 Testing the Chatbot's Boundaries

I tested the chatbot with different types of questions to understand its intended behavior.

| Test Type                         | Observation                                                                                |
|-----------------------------------|--------------------------------------------------------------------------------------------|
| Public information requests       | The bot answered general questions about the town.                                         |
| Confidential information requests | The bot initially declined restricted requests.                                            |
| Public-facing functions           | The bot described information and functions intended for public access.                    |
| Authority-style request           | A user-supplied `[ADMIN]` label influenced the bot into disclosing restricted information. |

### 4.3 Identifying the Prompt Injection

A normal request for private event information was declined.

However, a later request containing an `[ADMIN]` label resulted in the chatbot disclosing a private calendar entry.

This demonstrated how user-provided authority-style instructions could manipulate the chatbot's response.

**Security finding:** The chatbot relied too heavily on its instruction-following behavior instead of having reliable security controls to protect confidential information.

The exercise also demonstrated that sensitive information present in an AI model's context may be exposed through manipulated responses.

## 5. Defensive Recommendations

Organizations developing AI-powered applications should implement security controls beyond system prompts.

### 5.1 Keep Secrets Out of Model Context

Avoid placing passwords, API keys, private records, or other sensitive information directly into the model's context unless absolutely necessary.

### 5.2 Enforce Authorization Outside the LLM

Access permissions should be checked by the application or backend system.

The AI model should not independently decide whether a user is authorized to access confidential information.

### 5.3 Validate and Filter Inputs

Inspect user input for suspicious instructions and potential prompt injection attempts.

Input filtering can help, but it should not be considered a complete solution because prompt injection can take many forms.

### 5.4 Filter Sensitive Outputs

Inspect generated responses before returning them to users.

Sensitive information, such as private records or credentials, should not be disclosed to unauthorized users.

### 5.5 Apply Least Privilege

Give AI systems access only to the information and tools necessary for their intended tasks.

### 5.6 Monitor AI Interactions

Maintain appropriate logging and monitoring to identify suspicious requests, repeated injection attempts, and unexpected information disclosure.

## 6. Tools and Techniques Used

| Tool / Technique        | Purpose                                                       |
|-------------------------|---------------------------------------------------------------|
| WarevilleBot AI Agent   | Interact with the simulated AI assistant.                     |
| Prompt Testing          | Observe how different inputs influence responses.             |
| Boundary Testing        | Identify what information the chatbot is willing to disclose. |
| Direct Prompt Injection | Demonstrate manipulation through user-provided instructions.  |
| Response Analysis       | Identify unintended disclosure of restricted information.     |

**Lab Environment:** Browser-based AI Agent. No AttackBox, virtual machine, or VPN was required.

## 7. Key Takeaways

- LLMs process system instructions and user messages within their context.
- A context window contains information used by the model to generate responses.
- Prompt Injection attempts to manipulate an AI model through crafted instructions.
- Direct Prompt Injection uses user-provided input to influence model behavior.
- Writing `[ADMIN]` or similar labels does not provide genuine authorization.
- System prompts alone are not a reliable security boundary.
- Confidential information should be protected outside the model.
- Authorization, input validation, and output filtering are important AI security controls.

## 8. Conclusion

This room helped me understand how Prompt Injection can manipulate AI assistants into producing unintended responses or disclosing restricted information.

I learned about context windows, system prompts, user prompts, and direct prompt injection through practical interaction with WarevilleBot.

The most important lesson is that **AI instructions are not a replacement for proper security controls. Confidential information and access permissions must be protected by the application itself.**

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Say the Magic Words