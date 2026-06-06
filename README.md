# 🗺️ Awasome AI Workflow — Swarm Governance Framework

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Swarm Certified](https://img.shields.io/badge/Swarm-Certified-success.svg)](#)
[![Compliance: DPDP Act](https://img.shields.io/badge/Compliance-DPDP%20Act-blue.svg)](#)

Awasome AI Workflow is a **local-first, privacy-by-default, and audit-certified multi-agent governance framework**. It governs how human developers and AI swarms collaborate, write code, run compliance simulations, and maintain data sovereignty under strict regulatory requirements (such as the DPDP Act).

---

## 🧬 Framework Architecture

All resources are organized hierarchically:

*   **Layer 1: Developer Bible (`L1-Developer/`)** — Modular technical coding, structure, naming, testing, CI/CD, and release standards for developers and agents.
*   **Layer 2: Sovereign Constitution (`L2-Constitution/`)** — Constitutional security, data sovereignty, prompt compilers, and the 20-Phase Extinction Matrix protocol.
*   **Layer 3: User-Facing (`L3-User/`)** — Attributions, privacy policies, and terms of service.
*   **Agentic Swarm Governance (`agentic/`)** — Directives and behaviors for Septagram Engines (Cognitive Planners) and Prism Council Personas (Executors).
*   **Domain-Sharded Registry (`registry/`)** — Locally sharded trackers and patterns for technical concerns.

---

## 🤝 How to Fork & Contribute (Governance Alignment)

This repository enforces its own governance rules. All contributions and custom rule additions MUST follow the **Guideline Governance Protocol** (see `L2-Constitution/GUIDELINE_GOVERNANCE.md`):

### 1. Proposing a Rule/Guideline Change
1. Pick the corresponding **Technical Domain** (e.g. `security`, `ui_ux`, `ops`, `ai`, `data`, `testing`).
2. Add a new `[IMP-DOMAIN-XXXXX]` entry (using sequential tracking IDs) in the domain's tracker file: `registry/[domain]/tracker.md`.
3. Follow the templates defined in `GUIDELINE_GOVERNANCE.md` (§4.1 & §4.2), specifying:
   - **Target Spoke**: The file path relative to the guidelines folder (e.g., `L1-Developer/se/SE_CODING.md`).
   - **Proposed Rule**: The exact markdown addition.
   - **Implementation Roadmap**: Concrete developer actions.

### 2. Swarm Naming Consistency
When writing proposals or code, you must use the standard swarm identifiers (e.g. `Mind`, `Forge`, `Glitch`, `Scribe`, `Sentry`, `Shadow`). No custom prefixes are permitted.

---

## 📄 License
This framework is open-source and licensed under the [MIT License](LICENSE).
