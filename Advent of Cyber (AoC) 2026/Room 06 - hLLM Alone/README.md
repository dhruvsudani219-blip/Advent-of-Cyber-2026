# Advent of Cyber 2026 – Day 6: hLLM Alone

**Platform:** TryHackMe  
**Room Creator:** Cyber with Ben  
**Category:** Artificial Intelligence / LLM Security / Security Analysis  
**Difficulty:** Beginner

## 1. Room Overview

This room introduces Large Language Models (LLMs) and demonstrates how AI can assist with cybersecurity research, email analysis, and information gathering.

Through the room's AI agents, ELF and AIDE, the challenges explore how LLMs generate text, analyze suspicious emails, research infrastructure, and provide security recommendations.

The room also highlights the limitations of AI-generated responses and explains why human verification is important when using AI for cybersecurity tasks.

## 2. Learning Objectives

- Understand what Large Language Models (LLMs) are.
- Learn how LLMs generate text using prediction.
- Understand the limitations of AI-generated information.
- Explore AI-assisted email analysis.
- Use structured prompts for cybersecurity research.
- Understand how AI can support security investigations.
- Learn why human verification is necessary when using AI tools.

## 3. Key Concepts Learned

### 3.1 Large Language Models (LLMs)

A Large Language Model (LLM) is an AI model trained on large amounts of text data to understand and generate human-like responses.

LLMs can perform tasks such as:

- Answering questions.
- Generating text.
- Summarizing information.
- Analyzing provided content.
- Assisting with research and problem-solving.

**Security takeaway:** LLMs can support cybersecurity professionals by helping process information and assisting with security-related tasks.

### 3.2 How LLMs Generate Text

LLMs generate text by predicting likely next tokens based on the context provided.

A token can represent a complete word, part of a word, or another unit of text.

The general process involves:

1. Receiving a prompt from the user.
2. Processing the provided context.
3. Predicting a likely next token.
4. Repeating the prediction process.
5. Producing a complete response.

**Important:** LLMs can generate fluent and confident responses that contain incorrect information. This is commonly associated with AI hallucinations.

**Security takeaway:** A response sounding professional or convincing does not guarantee that its information is accurate.

### 3.3 AI-Assisted Email Analysis

AI can help analyze suspicious emails by examining their content and identifying possible phishing indicators.

Important elements to investigate include:

| Element        | What to Check                                                |
|----------------|--------------------------------------------------------------|
| Sender Address | Verify the actual sender and identify suspicious addresses.  |
| Urgency        | Look for pressure to perform immediate actions.              |
| Email Content  | Identify unusual requests or suspicious statements.          |
| Links          | Examine the actual destination before interacting with them. |
| Context        | Determine whether the message is expected and legitimate.    |

**Security takeaway:** AI can assist with initial email analysis, but suspicious messages should still be verified using independent evidence.

### 3.4 Structured Prompting

Prompting means providing instructions and relevant context to an AI model to obtain useful responses.

The room demonstrates how breaking a larger research task into smaller questions can improve the investigation process.

For example:

1. Identify the subject.
2. Gather relevant background information.
3. Identify important services or components.
4. Examine possible security risks.
5. Explore appropriate protection measures.

**Security takeaway:** Clear instructions and relevant context help guide an LLM toward more useful responses.

### 3.5 AI Limitations and Human Verification

AI-generated responses may contain inaccurate assumptions, incomplete information, or unsupported technical details.

This becomes especially important when using AI for security research and technical recommendations.

Best practices include:

- Verify important technical claims.
- Compare AI responses with trusted documentation.
- Provide sufficient context.
- Avoid blindly trusting generated recommendations.
- Apply human judgement before taking security-related actions.

**Security takeaway:** AI should assist human decision-making, not replace critical thinking and technical verification.

## 4. Practical Investigation – AI Agents

The room uses two AI agents, ELF and AIDE, to demonstrate different applications of LLMs.

### 4.1 Exploring ELF

**Focus:** Understanding LLM text generation.

Activities performed:
- Opened the ELF AI Agent panel.
- Asked ELF to generate a short out-of-office message.
- Explored how LLMs produce text based on context and prediction.
- Considered the reliability and limitations of generated responses.

**Learning outcome:** LLMs can generate natural-sounding text, but their responses should not automatically be considered factually correct.

### 4.2 Using AIDE for Email Analysis

**Focus:** Applying AI to suspicious email investigation.

Activities performed:
- Provided the complete email sample to AIDE.
- Asked the agent to assess the message.
- Examined the sender address, urgency, and suspicious link.

**Learning outcome:** AI can help identify potential phishing indicators and support initial email triage, but its findings require verification.

### 4.3 Wareville Harbour Research

**Focus:** Using AI for structured infrastructure research.

Activities performed:
- Asked AIDE to explain Wareville Harbour.
- Identified important services associated with the harbour.
- Explored potential security risks affecting those services.
- Considered possible protection measures.

**Learning outcome:** Breaking research into smaller questions helps organize information and develop a clearer understanding of infrastructure security.

### 4.4 Lighthouse Sensor Investigation

**Focus:** Understanding AI-assisted technical research.

Activities performed:
- Asked AIDE about the lighthouse sensor.
- Examined the technical explanation provided by the AI agent.
- Explored its suggested security configuration.
- Considered the importance of checking generated technical claims against the available evidence.

**Learning outcome:** AI-generated technical recommendations must be validated before being treated as reliable security guidance.

## 5. AI Tools and Techniques Used

| Tool / Technique      | Purpose                                                |
|-----------------------|--------------------------------------------------------|
| ELF                   | Explored LLM text generation and its limitations.      |
| AIDE                  | Assisted with email analysis and security research.    |
| Prompt Engineering    | Used clear instructions to guide AI responses.         |
| Email Analysis        | Examined potential phishing indicators.                |
| Information Gathering | Collected background information about infrastructure. |
| Human Verification    | Checked AI-generated claims for accuracy.              |

## 6. Key Takeaways

- LLMs generate text by predicting likely next tokens based on context.
- Fluent AI responses are not always factually accurate.
- AI can assist with phishing analysis and initial email triage.
- Providing relevant evidence improves the usefulness of AI analysis.
- Structured prompts help organize cybersecurity research.
- AI-generated technical recommendations require independent verification.
- Human judgement remains essential when making security decisions.

## 7. Conclusion

This room provided an introduction to Large Language Models and their applications in cybersecurity.

Through ELF and AIDE, it demonstrated how AI can assist with text generation, suspicious email analysis, infrastructure research, and security recommendations.

It also highlighted the limitations of LLMs, particularly their ability to produce confident but inaccurate information.

**Main Lesson:** Use AI as an assistant for cybersecurity research and analysis, provide clear context, and independently verify important claims before relying on its output.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** hLLM Alone – Cyber with Ben