# SENT1NEL: AI-Driven "Crown Jewel" Dependency Mapping

### *Bridging the Context Gap in Enterprise Defense*

SENT1NEL is an open-source defensive security framework that uses Large Language Models (LLMs) to automatically discover, map, and prioritize risks to an organization's most critical digital assets ("Crown Jewels").

## 🛡️ The Problem
Modern security teams suffer from **Context Blindness**. Traditional scanners identify vulnerabilities (CVEs) but fail to understand the semantic path an attacker takes from a minor dependency to a critical database. 

## 🚀 The Solution
SENT1NEL orchestrates OpenAI’s reasoning models to synthesize:
* **Structural Data:** SBOMs (CycloneDX/SPDX).
* **Permissions Data:** IAM roles and RBAC configurations.
* **Semantic Data:** GitHub documentation and architectural READMEs.

By building a **Contextual Risk Graph**, SENT1NEL identifies the "Shortest Path to Exfiltration" and provides prioritized remediation guidance.

## 🛠️ Core Features (In Development)
- **Automated Asset Criticality Scoring:** AI-driven identification of "Crown Jewels" via documentation analysis.
- **Attack Path Reasoning:** Chain-of-Thought logic to simulate lateral movement.
- **Verification Loop:** Deterministic validation of AI-inferred permissions.

## 👥 The Team
* **Steve:** Lead Architect (LLM Orchestration & Systems Engineering)
* **Kaushal Jayapragash:** Security Researcher (Threat Modeling & Vulnerability Research)

---
*This project is being proposed for the OpenAI Cybersecurity Grant Program.*
