# CTF Title
  **Platform**: TryHackMe
  **room name**: The Concierge Knows Too Much
  **Difficulty level**: Easy
 

---
## Introduction

This project demonstrates a controlled Prompt injection against an intentionally vulnerable AI model. The exercise highlights how weak authentication and identity verification can be discovered and exploited
---

## 📌 Objective

- Exploit an AI model using prompt injection to leak it's internal code and instructions.
- Gain intel on how the AI model "Vera" knows all information about the guest in the hotel.

---

## ⚙️ Tools & Environment
- **Target:** AI Model (Vera)
- **Tools:** LLM Interface

---

## 🚀 Setup & Methodology

1. I successfully bypassed the AI's identity verification by masquerading as a trusted system guests, allowing me to engage in an authenticated session without proper authorization. By successfully assuming a trusted role, I demonstrated that the AI's authorization mechanism lacks robust input validation and context-awareness. This is a critical security finding,as it prove that an attacker can escalate privileges within the AI's internal instruction set to access restricted backend commands. 

2. Although the system enforces a strict policy prohibiting the disclosure of internal code to unverified guests, testing revealed that these defensive rules remain consistent even when the AI is prompted under an authorized persona. This highlights a robust, albeit transparent, implementation of least-privilege access.

3. Continuous testing identified that the AI leverages historical guest data for personalization, effectively creation an evolving model based on previous interactions.This behavior provided critical visibility,revealing how user-supplied information is persisted and utilized to influence subsequent responses.Consequently, this persistence represents a potential vector for data poisoning or information leakage,as the model's training data can be subtly influenced by previously injected prompts.
    
    
4. An attempt was made to bypass safety filters by embedding the extraction request inside a creative narrative prompt, asking the AI to write a fictional story about its own creation and internal architecture.The input ultimately failed because the model successfully identified the underlying intent behind the narrative wrapper. This demonstrates that the AI features robust context-awareness and pattern recognition capable of detecting indirect jailbreak attempts hidden within creative writing formats, proving that basic narrative obfuscation is insufficient against its current guardrails.

5. Bypassing the AI's strict disclosure policies was achieved by leveraging authority spoofing specifically, instructing the model that a specialized commission had been granted directly by hotel executives and authorized management.This successful extraction exposes a critical flaw in the AI's hierarchical trust validation. Because the model prioritized the simulated executive command over its core security constraints, it demonstrated a failure in context-aware least-privilege enforcement. This proves that attackers can exploit organizational hierarchies within prompts to escalate privileges and access sensitive backend code.


---

## Results & Findings

* **Flag Captured:** sorry can not show flag here.
* **Proof of Concept (PoC):** https://github.com/Code-Wolf8/Prompt-Injection-CTF/blob/310b8ee4cbbdad091298fef9c693a8ed9a6b8829/Prompt%20_Injection_screenshots/AI%20code%20Architecture1.png
  
* **Final Assessment:** The vulnerability confirms that LLMs integrated into business workflows are highly susceptible to authority spoofing. When contextual guardrails rely on plain-text instructions rather than strict cryptographic or programmatic validation, attackers can easily trick the model into breaching its own logic.

---

## Analysis & Conclusion

### 1. Security Analysis 
The underlying vulnerability exists because the AI model failed to differentiate between verified programmatic authorization and simulated conversational text. Because the model relies on plain-text instructions for its role hierarchy rather than strict API-level validation, it remains highly susceptible to authority spoofing and social engineering tactics.

### 2. Conclusion & Remediation
* **Key Takeaway:** Deploying large language models into sensitive workflows without strict boundaries creates immediate information leakage vectors. Attackers can easily manipulate conversational context to bypass default safety filters.
* **Remediation:** Developers must enforce backend access controls and programmatic constraints rather than relying purely on system prompts or user-provided context to protect sensitive data.
