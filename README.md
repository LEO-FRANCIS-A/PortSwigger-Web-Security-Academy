#  PortSwigger Web Security Academy — Hands-on Labs & Research

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PortSwigger%20Web%20Security%20Academy-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Web%20Application%20Security-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Active%20Learning-success?style=for-the-badge" />
</p>

<p align="center">
  <b>Breaking Down Vulnerabilities. Understanding Exploitation. Building Security Knowledge.</b>
</p>

---

## 👋 Introduction

Welcome to my **PortSwigger Web Security Academy** learning repository!

This repository serves as a central hub for documenting my hands-on journey through web application security using [PortSwigger Web Security Academy](https://portswigger.net/web-security).

Rather than simply completing labs, my objective is to understand the underlying mechanisms of vulnerabilities, investigate how they can be exploited, analyze the techniques involved, and understand how they can be prevented.

Each vulnerability category is maintained in a separate repository, containing individual lab writeups, technical explanations, exploitation methodologies, and security observations.

This repository brings all those research repositories together in one place.

---

## 🎯 Learning Objectives

My primary objectives throughout this journey are:

- Understand common and advanced web application vulnerabilities.
- Develop practical vulnerability identification and exploitation skills.
- Understand HTTP communication, application behavior, and attack surfaces.
- Analyze vulnerabilities through hands-on security testing.
- Explore exploitation techniques, payloads, and security bypasses.
- Understand the root causes of vulnerabilities and their remediation.
- Develop a strong foundation in offensive web application security.

---

## 📚 Vulnerability Research & Lab Collections

The following repositories contain my practical work, organized by vulnerability category.

### 01. 🌐 Web LLM Attacks

**Exploring Security Vulnerabilities in LLM-Integrated Web Applications**

As Large Language Models become integrated into modern web applications, they introduce new attack surfaces involving prompt injection, sensitive information exposure, excessive agency, and insecure interactions with external tools and APIs.

This collection explores vulnerabilities that arise when web applications integrate LLMs into their functionality.

**Topics explored:**
- Prompt Injection
- Indirect Prompt Injection
- LLM Information Disclosure
- Excessive Agency
- Insecure LLM Integration
- API and Tool Exploitation

🔗 **Repository:** [Web LLM Attacks — Web Security Academy](https://github.com/LEO-FRANCIS-A/Web-LLM-Attacks-Web-Security-Academy-)

---

### 02. ⚡ Web Cache Deception

**Understanding Cache Behavior and Exploiting Caching Inconsistencies**

Web Cache Deception occurs when differences in how caching systems and origin servers interpret URLs allow attackers to trick caches into storing sensitive, user-specific information.

This collection focuses on understanding caching mechanisms, URL normalization, path mapping, and the inconsistencies that can lead to sensitive information disclosure.

**Topics explored:**
- Cache Behavior and Cache Keys
- Path Mapping
- Path Delimiters
- Origin Server Normalization
- Cache Server Normalization
- Exact-Match Cache Rules
- Sensitive Information Exposure

🔗 **Repository:** [Web Cache Deception — Web Security Academy](https://github.com/LEO-FRANCIS-A/Web-Cache-Deception-Web-Security-Academy-)

---

### 03. 💉 Cross-Site Scripting (XSS)

**Understanding Client-Side Injection and JavaScript Execution**

Cross-Site Scripting (XSS) is a web security vulnerability that allows attackers to inject malicious scripts into web pages viewed by other users.

This collection explores different types of XSS vulnerabilities, JavaScript execution contexts, DOM manipulation, and techniques used to bypass security restrictions.

**Topics explored:**
- Reflected XSS
- Stored XSS
- DOM-Based XSS
- JavaScript Sources and Sinks
- HTML and JavaScript Contexts
- XSS Filter Bypasses
- Content Security Policy (CSP)
- AngularJS Sandbox Escapes

🔗 **Repository:** [XSS — Web Security Academy](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-)

---

## 🛠️ Tools & Technologies

The following tools and technologies are used throughout my practical security research.

| Tool / Technology | Purpose |
|---|---|
| Burp Suite | Web application security testing and traffic analysis |
| Burp Repeater | Manual HTTP request manipulation and testing |
| Browser Developer Tools | Client-side debugging and JavaScript analysis |
| JavaScript | Understanding client-side vulnerabilities |
| HTML | Analyzing HTML contexts and injection points |
| HTTP | Understanding request and response behavior |
| PortSwigger Web Security Academy | Hands-on security labs and learning |

---

## 🔬 My Lab Analysis Approach

I follow a structured approach when investigating and documenting vulnerabilities.

1. **Understand the Vulnerability** — Study the underlying concept and identify the security weakness.

2. **Analyze the Application** — Inspect application behavior, HTTP requests, responses, and relevant source code.

3. **Identify the Attack Surface** — Determine potential entry points, user-controlled inputs, and vulnerable components.

4. **Investigate the Vulnerability** — Test hypotheses and understand how the application processes attacker-controlled input.

5. **Develop the Exploitation Technique** — Identify the conditions and techniques required to demonstrate the vulnerability.

6. **Analyze the Root Cause** — Understand why the vulnerability exists and what security assumptions failed.

7. **Explore Mitigation** — Investigate appropriate security controls and defensive approaches.

---

## ✍️ Handwritten Notes — Learning Through My Own Understanding

I believe completing a security lab is not the same as truly understanding the vulnerability. Being able to reproduce an exploit is important, but being able to independently explain what happened, why it happened, and how it was exploited is equally important.

That's why I've started maintaining **handwritten notes for the labs and concepts I learn** throughout my PortSwigger journey.

My approach is different from simply copying lab descriptions, theoretical explanations, or AI-generated notes.

### 🧠 My Learning Process

I follow a simple process:

1. **Learn & Explore** — I begin by understanding the vulnerability or concept, exploring the application, and working through the lab. I use AI as a learning assistant whenever I need clarification, technical explanations, or guidance.

2. **Understand the Exploitation** — I focus on understanding how I identified the vulnerability, why the application was vulnerable, how the attack worked, and how the payload was constructed.

3. **Disconnect & Recall** — Once I complete the lab or finish learning a concept, I close my laptop. I deliberately step away from the screen instead of immediately copying explanations or generating notes.

4. **Write From Memory** — I take my notebook and write down everything I understood in my own words:
   - What vulnerability or concept did I learn?
   - How did I identify the vulnerability in the application?
   - What made the application vulnerable?
   - How did I approach the exploitation?
   - How did I construct the payload?
   - What did I learn from the entire process?

5. **Reconstruct My Understanding** — I use my handwritten notes to recall and explain the entire process independently, without relying on AI-generated content or copying existing explanations.

### 📓 Current Progress

I've started this practice with my Cross-Site Scripting (XSS) labs, where I have already maintained handwritten notes for more than 10 labs.

My Web LLM Attacks and Web Cache Deception collections currently do not have handwritten documentation. However, as I progress into upcoming vulnerability categories and complete more labs, I intend to gradually extend this practice to every lab.

### 🎯 Why I Follow This Approach

My objective is not just to collect solved labs or accumulate technical documentation.

I want to develop the ability to independently recall, understand, explain, and reproduce the security concepts and exploitation techniques I've learned.

**AI helps me learn, but my understanding should not depend on AI.**

I want my handwritten notes to reflect what I actually learned, what I understood, and how I approached a vulnerability — not simply what an AI tool or an online resource told me.

---

## 📖 Learning Resources

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [OWASP Foundation](https://owasp.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

## 📈 Progress & Future Research

This repository is continuously evolving as I progress through PortSwigger Web Security Academy.

New vulnerability categories, lab writeups, technical observations, and exploitation techniques will be added as I continue exploring different areas of web application security.

**Currently documented domains:**

- [x] Web LLM Attacks
- [x] Web Cache Deception
- [x] Cross-Site Scripting (XSS)

More vulnerability categories will be added as my learning progresses.

---

## ⚠️ Disclaimer

This repository is intended strictly for educational purposes and authorized security research.

All practical exploitation techniques and security testing activities are performed within intentionally vulnerable environments, primarily PortSwigger Web Security Academy.

The information provided should not be used against systems without proper authorization.

---

<p align="center">
  <b>Learning by Breaking. Understanding by Analyzing. Securing by Knowledge.</b>
  <br><br>
  Made with dedication to Web Application Security.
</p>
