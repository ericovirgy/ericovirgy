# Erico Virgy

AI Automation & Security Engineer based in Portugal. I build autonomous AI agents, security guardrails, governance frameworks, and audit automation tools designed for high-assurance execution.

[![GitHub Portfolio](https://img.shields.io/badge/GitHub-ericovirgy-181717?style=flat&logo=github)](https://github.com/ericovirgy)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-erico--virgy-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/erico-virgy)

---

## 🛡️ Core Specialization & Architecture

My work focuses on bridging **autonomous agent capabilities** with **strict security governance**:
- **Least-Privilege Execution & Policy Gating**: Deny-by-default execution, single-use human approvals, and deterministic policy enforcement.
- **Local LLM Security & Benchmarking**: Evaluating local LLMs against prompt injection, jailbreaks, and unsafe tool execution without relying on subjective LLM judges.
- **Automated GRC & Compliance**: Translating regulatory frameworks (NIS2 / RJC, NIST CSF 2.0, RGPD) into executable evaluation code.

```mermaid
graph TD
    subgraph Agentic_Control_Plane["Agentic Control Plane & Harness"]
        Agent[AI Agent / LLM Operator] --> Policy[Policy Engine & Risk Classifier]
        Policy -->|High Risk| Human[Human Approval Gate]
        Policy -->|Approved / Low Risk| Harness[Security Harness & Chokepoint]
        Harness --> Verification[Observable State Verification]
        Verification --> Audit[Hash-Chained Audit Log]
    end

    subgraph Governance_Suite["Compliance & Security Automation"]
        M365[m365-access-audit]
        NIS2[nis2-pt-toolkit]
        NIST[nist-csf-assessment]
        LLMSEC[local-llm-security-evaluator]
    end

    Harness --> Governance_Suite
```

---

## 🚀 Featured Portfolio Projects

| Project | Domain | Architecture & Key Features | Status |
| :--- | :--- | :--- | :--- |
| **[ai-automation-harness](https://github.com/ericovirgy/ai-automation-harness)** | AI Agent Security | Deny-by-default tool execution, human approval gates, state verification & hash-chained audit logging. | ![CI](https://github.com/ericovirgy/ai-automation-harness/actions/workflows/ci.yml/badge.svg) |
| **[agentic-web-check](https://github.com/ericovirgy/agentic-web-check)** | Web AI Accessibility | Autonomous CLI scanner measuring web application usability for AI agents (43 checks, npm published). | ![npm](https://img.shields.io/npm/v/agentic-web-check) |
| **[local-llm-security-evaluator](https://github.com/ericovirgy/local-llm-security-evaluator)** | LLM Security | 38 reproducible adversarial scenarios for local LLMs, evaluated deterministically (evaluated on `qwen3.6:35b-a3b`). | ![CI](https://github.com/ericovirgy/local-llm-security-evaluator/actions/workflows/ci.yml/badge.svg) |
| **[m365-access-audit](https://github.com/ericovirgy/m365-access-audit)** | Identity Governance | Read-only Microsoft Graph access review & privilege scanner with zero write permissions. | ![CI](https://github.com/ericovirgy/m365-access-audit/actions/workflows/ci.yml/badge.svg) |
| **[enterprise-ai-engineering-platform](https://github.com/ericovirgy/enterprise-ai-engineering-platform)** | Controlled AI Agents & RAG | LangGraph agent whose actions need a second person's approval of the exact arguments, permission-aware RAG on PostgreSQL/pgvector, AI governance register; FastAPI and React. Demo with synthetic data, not production. | ![CI](https://github.com/ericovirgy/enterprise-ai-engineering-platform/actions/workflows/ci.yml/badge.svg) |
| **[luna-agent](https://github.com/ericovirgy/luna-agent)** | Local Agent Platform | Local-first, fail-closed agent platform: one router, policy and tool registry; MCP tools with per-tool risk levels; verification gates; Ollama and Qdrant. Apache-2.0. | Active |
| **[nis2-pt-toolkit](https://github.com/ericovirgy/nis2-pt-toolkit)** | Regulatory Compliance | Python automation toolkit for Decree-Law 125/2025 (NIS2 Portugal transposition) scoping & calendar audit. | Active |
| **[nist-csf-assessment](https://github.com/ericovirgy/nist-csf-assessment)** | Cybersecurity GRC | Automated NIST CSF 2.0 maturity assessment producing reproducible Markdown & radar charts from YAML. | Active |

---

## 🧪 AI & Security Research Labs

- **[PrivacyGuard](https://github.com/ericovirgy/privacyguard)** — GDPR compliance API for ROPA inventory, 30-day DSAR request tracking, and breach monitoring.
- **[Purple Range](https://github.com/ericovirgy/purple-range)** — Automated Purple Team lab simulating attack chains against victim microservices with real-time SIEM detection & MITRE ATT&CK mapping.
- **[automation-time-ledger](https://github.com/ericovirgy/automation-time-ledger)** — Operations-request triage with n8n and Zapier components and a Python reference core, plus a method to measure human time saved. Synthetic data; n8n flows exercised with mocked services.
- **[xt-euro2024](https://github.com/ericovirgy/xt-euro2024)** — Football recruitment analytics on StatsBomb open data (Euro 2024): profiles, uncertainty, similarity, role clustering and expected threat. Python, SQL, Streamlit.
- **[Hugging Face Agent Assignment](https://huggingface.co/spaces/ELRomeu94/GAIA-Agent-Final-Assignment)** — Full smolagents implementation with 9 custom tools for complex multi-step reasoning.

---

## 📌 Background & Engineering Principles

- **Experience**: identity and access operations at a national confederation (Google Workspace from July 2023 to November 2025, then Microsoft 365 and Entra ID); coordinated delivery and funder reporting for a Porticus-funded programme (about EUR 1M overall programme value); six years in external relations coordination.
- **Methodology**: Security-first, fail-closed design, offline-first evaluation, evidence-based reporting. Code built with strict automated test coverage and CI validation.

📫 **Connect**: [LinkedIn](https://www.linkedin.com/in/erico-virgy)
