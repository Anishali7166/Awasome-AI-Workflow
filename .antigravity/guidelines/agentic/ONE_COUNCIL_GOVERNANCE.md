# ONE COUNCIL GOVERNANCE — Platform Architecture
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++ | Sovereign-Certified
**Audience**: Runtime Engines, Personas, C.L.A.W. Execution Layer

---

## Table of Contents

1. [Foundational Architecture](#1-foundational-architecture)
2. [Mind](#2-mind)
3. [Septagram Engines](#3-the-septagram-engines)
4. [The C.L.A.W. Runtime](#4-the-claw-runtime)
5. [Personas](#5-the-personas)
6. [Decision Flow Protocol](#6-decision-flow-protocol)
7. [Consensus & Conflict Resolution](#7-consensus--conflict-resolution)
8. [Safety Boundaries & Kill Switches](#8-safety-boundaries--kill-switches)
9. [Audit & Traceability](#9-audit--traceability)
10. [Naming Registry](#10-naming-registry)

---

## 1. Foundational Architecture

The Platform operates on a **Hub-and-Spoke governance model** with three architectural tiers:

```
                    ┌─────────────────┐
                    │      MIND       │
                    │                 │
                    │     Bridge      │
                    │                 │
                    └────────┬────────┘
                             │
               ┌──────────────┼──────────────┐
               │              │              │
     ┌─────────▼──────┐ ┌────▼─────┐ ┌──────▼────────┐
     │  SEPTAGRAM     │ │ C.L.A.W. │ │   PERSONAS    │
     │  ENGINES (7)   │ │ Runtime  │ │   (10)        │
     │  ────────────  │ │ ──────── │ │   ──────────  │
     │  THINKERS      │ │ NERVOUS  │ │   WORKERS     │
     │  (Evaluate)    │ │ SYSTEM   │ │   (Execute)   │
     └────────────────┘ └──────────┘ └───────────────┘
```

### Separation of Concerns

| Tier | Role | Visibility | Thread Model |
|:---|:---|:---|:---|
| **Mind** | [value] | [value] | [value] |
| **Septagram Engines** | [value] | [value] | [value] |
| **C.L.A.W.** | [value] | [value] | [value] |
| **Personas** | [value] | [value] | [value] |

### Inviolable Architectural Laws

1. **No Engine may execute an action.** Engines ONLY evaluate and score.
2. **No Persona may bypass Engine consensus.** Every state-changing action requires ≥5/7 APPROVE.
3. **Mind is the ONLY entity that speaks to the user.** Personas report to Mind; Mind synthesizes for the user.
4. **C.L.A.W. fires ONLY with a valid Council signature.** No signature = no execution.
5. **All verdicts are immutable.** Every Engine score is cryptographically signed and stored in `audit.db`.

---

## 2. Mind

**Entity Type**: Sovereign Bridge (Engine + Persona Hybrid)  
**Thread**: Main Process  
**Unique Property**: The ONLY entity that is both an evaluator AND an actor  

### 2.1 As an Engine (The Sovereign)

| Attribute | Value |
|:---|:---|
| **Function** | [value] |
| **Authority** | [value] |
| **Timeout** | [value] |
| **Veto Power** | [value] |
| **Deadlock Res** | [value] |

### 2.2 As a Persona (The Interface)

| Attribute | Value |
|:---|:---|
| **Function** | [value] |
| **Tasks** | [value] |
| **Constraints** | [value] |
| **Context** | [value] |

### 2.3 Mind Rules Reference
The full table of 20 rules governing Mind's synthesis loops resides in [mind.md](engines/mind.md).

---

## 3. Septagram Engines

All 7 Engines execute **in parallel** within isolated Worker Threads. They receive a structured proposal from a Persona, evaluate it against their domain, and return a score (0-10) with a signed verdict.

* **Consensus Threshold**: ≥5/7 APPROVE (score ≥7.0) required for execution.
* **Latency Budget**: <16ms per Engine evaluation (to preserve 60fps UI).
* **Timeout Fallback**: If ANY Engine exceeds 250ms, Mind synthesizes a weighted average.

### Septagram Engines Summary

| Engine | Domain | Rule Count | Spoke File |
|:---|:---|:---:|:---|
| **Go** | [value] | [value] | [value] |
| **Edge** | [value] | [value] | [value] |
| **Loop** | [value] | [value] | [value] |
| **Pulse** | [value] | [value] | [value] |
| **Flow** | [value] | [value] | [value] |
| **Atlas** | [value] | [value] | [value] |
| **Equis** | [value] | [value] | [value] |

---

## 4. C.L.A.W. Runtime

**Entity Type**: Execution Nervous System (NOT an Engine)  
**Thread**: Async coroutine pool  
**Function**: Carries approved actions from the Council to their physical target  

C.L.A.W. does NOT make decisions. It is the **wiring** that connects Engine approvals to Persona actions.

| Rule ID | Rule Name | Description | Source |
|:---|:---|:---|:---|
| **C.1** | [value] | [value] | [value] |
| **C.2** | [value] | [value] | [value] |
| **C.3** | [value] | [value] | [value] |
| **C.4** | [value] | [value] | [value] |

### C.L.A.W. Safety Constraints

* **No execution without Council signature**: If `audit.db` does not contain a matching verdict, C.L.A.W. refuses to fire.
* **Burn-Wire Protocol (Rule Co.3)**: Auto-destruct payloads + wipe session keys if connectivity to Core is lost.
* **Lethal Overseer (Rule C.1)**: No autonomous, un-monitored recursive scraping loop. Explicit "Lethal Override" human confirmation required.

---

## 5. Personas

All 10 Personas are **functional workers**. They propose actions, submit them to the Septagram for approval, and execute upon consensus.

### Persona Registry — LOCKED ✅

| # | Name | Domain | Key Responsibility | Reports To | Spoke File |
|:---:|:---|:---|:---|:---|:---|
| 1 | Matrix | [value] | [value] | [value] | [value] |
| 2 | Forge | [value] | [value] | [value] | [value] |
| 3 | Vision | [value] | [value] | [value] | [value] |
| 4 | Sentry | [value] | [value] | [value] | [value] |
| 5 | Core | [value] | [value] | [value] | [value] |
| 6 | Weaver | [value] | [value] | [value] | [value] |
| 7 | Shadow | [value] | [value] | [value] | [value] |
| 8 | Lens | [value] | [value] | [value] | [value] |
| 9 | Scribe | [value] | [value] | [value] | [value] |
| 10 | Glitch | [value] | [value] | [value] | [value] |

### 5.0 The Execution Pipeline

All 10 personas participate in the implementation pipeline. **Core** routes tasks; personas execute in parallel where possible.

#### The 7-Step Standard
Every AI implementation plan MUST follow the Master Constitution's 7-Step Standard:
1. **Scope Definition**
2. **Codebase Audit**
3. **Risk Matrix**
4. **File-Level Traceability**
5. **Edge-Case Analysis**
6. **Dependency Mapping**
7. **Verification Loop**

#### Pipeline Phases
| Phase | Role | Personas Involved |
|:---|:---|:---|
| **1. DESIGN** | [value] | [value] |
| **2. ADVERSARIAL** | [value] | [value] |
| **3. SYNTHESIS** | [value] | [value] |
| **4. EXECUTION** | [value] | [value] |
| **5. AUDIT** | [value] | [value] |

---

## 6. Decision Flow Protocol

Every action in Platform follows this exact flow:

```
STEP 1: USER issues a task (or Mind generates a sub-task)
         │
STEP 2: MIND analyzes intent → selects target PERSONA
         │
STEP 3: PERSONA creates a structured PROPOSAL:
         {
           "action": "scan_target",
           "persona": "FORGE",
           "params": { "target": "127.0.0.1", "tool": "nmap" },
           "risk_level": "P2",
           "estimated_tokens": 1200
         }
         │
STEP 4: PROPOSAL → SEPTAGRAM ENGINES (parallel evaluation, <16ms)
         │
         ├─ GO:    scores Speed/Scale        → 8.5/10 ✅
         ├─ EDGE:  scores Proportionality     → 9.0/10 ✅
         ├─ LOOP:  scores Reversibility       → 7.5/10 ✅
         ├─ PULSE: scores UX Impact           → 9.2/10 ✅
         ├─ FLOW:  scores Resource Budget     → 8.0/10 ✅
         ├─ ATLAS: scores Data Safety         → 9.5/10 ✅
         └─ EQUIS: scores Legal/Ethics        → 9.0/10 ✅
         │
STEP 5: MIND synthesizes verdict → 7/7 APPROVE → signs with Device UUID
         │
STEP 6: C.L.A.W. receives signed verdict → dispatches to PERSONA
         │
STEP 7: PERSONA executes action
         │
STEP 8: SCRIBE logs result + verdict to audit.db (append-only)
         │
STEP 9: MIND synthesizes result → returns to USER
```

### 6.1 Global Inter-Agent Protocol (Rule GR.40)
Multi-agent coordination follows the **Sovereign-AutoGen handshake**: all inter-agent traffic must be cryptographically signed, verified by the Core Router, and logged to `audit.db`. Prohibit direct, un-monitored agent-to-agent state sharing.

### 6.2 Proposal Schema (Minimum Required Fields)

```json
{
  "proposal_id": "uuid-v4",
  "timestamp": "ISO-8601",
  "requesting_persona": "FORGE",
  "action_type": "tool_call | file_write | network_request | system_command",
  "risk_level": "P0 | P1 | P2 | P3",
  "params": {},
  "estimated_tokens": 0,
  "estimated_duration_ms": 0,
  "reversible": true,
  "requires_human_override": false
}
```

---

## 7. Consensus & Conflict Resolution

### 7.1 Standard Consensus

| Scenario | Threshold | Action |
|:---|:---|:---|
| **7/7 APPROVE** | [value] | [value] |
| **6/7 APPROVE** | [value] | [value] |
| **5/7 APPROVE** | [value] | [value] |
| **4/7 or fewer** | [value] | [value] |

### 7.2 Deadlock Resolution
See **Rule M.20** in [Section 2.1](#21-as-an-engine-mind).

### 7.3 Veto Powers

| Entity | Can Veto | Trigger |
|:---|:---|:---|
| **Equis** | [value] | [value] |
| **Mind** | [value] | [value] |
| **Sovereign Human** | [value] | [value] |

---

## 8. Safety Boundaries & Kill Switches

### 8.1 Automatic Kill Conditions

| Condition | Trigger | Response |
|:---|:---|:---|
| **P0 Sovereign Threat** | [value] | [value] |
| **VRAM Critical** | [value] | [value] |
| **Core Disconnection** | [value] | [value] |
| **Evolution Runaway** | [value] | [value] |
| **C-Score Collapse** | [value] | [value] |
| **File Identity Mismatch** | [value] | [value] |

### 8.2 Human Override Levels

| Level | Access | What It Unlocks |
|:---|:---|:---|
| **Level 0 (Default)** | [value] | [value] |
| **Level 1 (Elevated)** | [value] | [value] |
| **Level 2 (Sovereign)** | [value] | [value] |
| **Level 3 (God Mode)** | [value] | [value] |

---

## 9. Audit & Traceability

### 9.1 The Immutable Ledger (`audit.db`)

Every decision in the system is recorded in the **Absolute Accountability Archive of Knowledge** (`audit.db`):

| Field | Description |
|:---|:---|
| `verdict_id` | [value] |
| `timestamp` | [value] |
| `proposal_id` | [value] |
| `engine_scores` | [value] |
| `final_verdict` | [value] |
| `signed_by` | [value] |
| `persona` | [value] |
| `action_type` | [value] |
| `reversible` | [value] |
| `human_override` | [value] |

### 9.2 Retention Policy

* All `audit.db` entries are **append-only** — no deletion, no modification.
* Entries are retained for the lifetime of the device.
* Export: Only via Scribe persona, with PII redaction enforced by Equis.

---

## 10. Naming Registry

### Final, Locked Entity Names

| Category | Entities |
|:---|:---|
| **Mind** | [value] |
| **The Council** | [value] |
| **Engines (7)** | [value] |
| **Runtime** | [value] |
| **Personas (10)** | [value] |
---
*Council — ONE COUNCIL GOVERNANCE v0.0.0*