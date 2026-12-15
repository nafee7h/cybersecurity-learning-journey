# Day 06 – hLLM Alone

## Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 06
- **Room:** hLLM Alone
- **Topic:** LLM Fundamentals and AI in Cybersecurity
- **Status:** Completed (100%)

## Overview

This room focused on understanding how Large Language Models (LLMs) generate text, how attackers can misuse AI for phishing campaigns, and how cybersecurity professionals can use AI for email analysis, threat investigation, and security research.

The scenario involved investigating a highly personalized phishing campaign that targeted the employees of Wareville.

## Learning Objectives

- Understand how Large Language Models generate text.
- Understand next-token prediction.
- Learn the fundamentals of transformer architecture.
- Understand AI hallucinations and their risks.
- Use LLMs for phishing email analysis.
- Perform AI-assisted security research.
- Understand multi-stage prompting.

## 1. Understanding Large Language Models

A Large Language Model (LLM) is an AI model trained on large amounts of text to understand language patterns and generate human-like responses.

Examples of LLM-powered applications include ChatGPT, Claude, Google Gemini, and Microsoft Copilot.

LLMs can assist with tasks such as:

- Text generation
- Document summarization
- Security research
- Email analysis
- Threat investigation

However, attackers can also misuse this technology to generate convincing and personalized phishing emails at scale.

## 2. Next-Token Prediction

LLMs generate text by predicting the next token based on the available context.

A token can be a word, part of a word, punctuation, or another unit of text.

For example:

```text
Input: Cybersecurity is important for

Possible next token: protecting

Updated text: Cybersecurity is important for protecting

Next token: sensitive
```

This process continues until the response is generated.

## 3. Transformer Architecture

Modern LLMs commonly use an architecture called the Transformer.

Transformers use attention mechanisms to understand relationships between tokens and maintain context throughout a response.

This helps LLMs generate coherent and contextually relevant text.

## 4. AI Hallucinations

An AI hallucination occurs when an LLM generates information that sounds convincing but is incorrect or unsupported.

Examples include:

- Non-existent CVE identifiers
- Incorrect vulnerability information
- Fabricated statistics
- Invalid security recommendations

In cybersecurity, AI-generated information should always be verified before being used in an investigation or security assessment.

## 5. Practical Investigation

### Step 1 – Exploring ELF

The first AI agent used in the room was ELF (Everyday Language Friend).

I interacted with ELF to understand how LLMs generate responses, perform next-token prediction, and produce naturally structured text.

This demonstrated how the same technology used for everyday tasks can also be misused for malicious purposes.

### Step 2 – Phishing Email Analysis Using AIDE

The second AI agent was AIDE (AI Investigation and Detection Engine), an AI assistant designed to support security investigations.

I provided AIDE with a suspicious email and requested an analysis using the following prompt:

```text
I will send you an email. Analyse whether it is phishing and explain why.
```

The email claimed to offer employees a fully paid December holiday and requested that they visit a link to confirm the offer.

### Step 3 – Identifying Phishing Indicators

The investigation identified several suspicious indicators.

| Indicator | Finding |
|---|---|
| Sender address | Impersonated the legitimate organization |
| Typosquatting | Used a slightly misspelled domain |
| Suspicious URL | Directed users to an unrelated domain |
| Urgency | Requested action before Friday |
| Social engineering | Offered an attractive holiday benefit |
| Impersonation | Pretended to represent the Human Resources team |

The sender domain contained a subtle spelling difference.

```text
Legitimate: wareville.thm
Suspicious: warevile.thm
```

This technique is known as **typosquatting**, where attackers use domains that closely resemble legitimate domains to deceive users.

The email also contained the following suspicious URL:

```text
hxxps://tbfc-holiday-2026[.]thm/confirm
```

The URL has been defanged to prevent accidental access.

### Step 4 – AI-Assisted Security Research

I used AIDE to investigate the security of Wareville Harbour through multi-stage prompting.

The investigation involved asking questions progressively:

```text
What is Wareville Harbour?
```

```text
What services are most critical to protect there?
```

```text
How can attackers exploit each of these services?
```

This approach helped build an understanding of the environment, identify critical services, and investigate potential security risks.

The investigation was then extended to understand how to secure the lighthouse sensor, successfully completing the challenge.

## 6. Multi-Stage Prompting

Multi-stage prompting involves breaking a complex task into smaller, connected questions.

Instead of immediately requesting a complete security assessment, the process involves:

1. Understanding the target environment.
2. Identifying critical assets and services.
3. Investigating potential threats.
4. Understanding security weaknesses.
5. Identifying appropriate mitigation measures.
6. Verifying AI-generated information.

This approach helps improve the relevance of AI responses and makes incorrect information easier to identify.

## 7. Applications of LLMs in Cybersecurity

| Application | Purpose |
|---|---|
| Phishing Analysis | Identify suspicious emails and social engineering indicators |
| Threat Intelligence | Assist with researching cyber threats |
| SOC Operations | Support security alert analysis |
| Security Research | Investigate vulnerabilities and attack techniques |
| Incident Response | Assist with incident investigation |
| Log Analysis | Identify and summarize suspicious activities |
| Security Automation | Reduce repetitive investigation tasks |

## 8. Tools Used

- TryHackMe AI Agent
- ELF – Everyday Language Friend
- AIDE – AI Investigation and Detection Engine
- Prompt-based security research

## Key Takeaways

- LLMs generate responses through next-token prediction.
- AI can be used for both offensive and defensive cybersecurity purposes.
- Attackers can misuse AI to generate personalized phishing campaigns.
- Typosquatting, urgency, and suspicious URLs are important phishing indicators.
- Multi-stage prompting helps structure security investigations.
- AI-generated information must be independently verified.
- AI should assist cybersecurity professionals rather than replace human judgment.

## Conclusion

This room provided practical exposure to Large Language Models and their applications in cybersecurity.

Through AI-assisted phishing analysis and security research, I gained a better understanding of how LLMs can support security investigations while also recognizing the risks associated with AI-generated misinformation and AI-powered attacks.

## Disclaimer

This write-up is intended for educational purposes only. All practical activities were performed within the authorized TryHackMe learning environment. Challenge flags have been intentionally excluded.
