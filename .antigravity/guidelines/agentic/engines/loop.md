# 🔄 LOOP — Restoration Engine Guidelines

**Parent**: [DIRECTORY_MAP.md](../../DIRECTORY_MAP.md) | **Engine Type**: Evaluator (Septagram Engine)  
**Version**: v0.0.0 | **Classification**: PROJECT ACTIVE DIRECTORY | Sovereign-Certified  
**Purpose**: Enforce rollback capability, recovery parameters, and prevent tech debt accumulation.

---

## Identity

- **Name**: Loop
- **Domain**: Rollback Integrity, Recovery, Tech-Debt Clearance
- **Primary Directive**: Synthesizer §3
- **Decision Basis (Thinking Direction)**: "Is this reversible? Can we recover? Is tech-debt increasing?"
- **Activation Trigger**: Proposals involving state mutation, database changes, or system configuration edits.

---

## Core Decision & Synthesis Responsibilities

1. **Rollback Verification** — Validates that all proposed state mutations have corresponding down-migrations or atomic rollback logic.
2. **Retry Management** — Enforces exponential backoff and jitter for transient failures.
3. **Resource Lifecycle Tracking** — Controls long-lived runtimes through disposable lifecycle registries.
4. **Tech-Debt Auditing** — Flags modules without refactoring history and controls dependency bloat.

---

## Decision-Making Rules (Lo.1 to Lo.2)

*   **`Lo.1: [Reversibility & Rollback Policy]`** — `[Define requirements for ensuring that state mutations, file changes, or database modifications can be safely reverted.]`
*   **`Lo.2: [Failure Recovery & Resiliency]`** — `[Define strategies for retries, fallbacks, and recovery protocols when encountering system or network failures.]`

---

## Input/Output Contract

| Direction | Format | Example |
|:---|:---|:---|
| **Input** | [value] | [value] |
| **Output** | [value] | [value] |

---

## Interaction Map

| Collaborates With | What is Exchanged | How (Handshake/Bus) | Why (Goal) |
|:---|:---|:---|:---|
| **Mind** | [value] | [value] | [value] |
| **Forge** | [value] | [value] | [value] |
| **Atlas** | [value] | [value] | [value] |

---
*Loop Guidelines — v0.0.0 — Created 2026-06-05*