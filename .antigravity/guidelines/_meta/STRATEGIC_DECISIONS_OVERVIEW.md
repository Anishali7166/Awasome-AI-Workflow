# Strategic Decisions: Data Collection & Repository Architecture Template

This document provides a template and architectural guide for defining a platform's user data collection strategy and multi-tier repository integration strategy. Use this to classify data sensitivities and manage multi-repository dependencies systematically.

---

## PART 1: User Data Collection Strategy Template

### Core Principle

All data collection must follow the **Consent Pyramid** — the more sensitive the data, the more explicit the consent required:

```
          ▲ T0: NEVER COLLECTED
         ▲▲▲ (credentials, passwords, master keys)
        ▲▲▲▲▲
       T1: EXPLICIT OPT-IN
      ▲▲▲▲▲▲▲ (PII, contacts, communications)
     ▲▲▲▲▲▲▲▲▲
    T2: OPT-IN (default OFF)
   ▲▲▲▲▲▲▲▲▲▲▲ (usage patterns, system logs)
  ▲▲▲▲▲▲▲▲▲▲▲▲▲
 T3: OPT-OUT (default ON, easy disable)
▲▲▲▲▲▲▲▲▲▲▲▲▲▲▲ (anonymous performance metrics)
▲▲▲▲▲▲▲▲▲▲▲▲▲▲▲▲▲
T4: ALWAYS (no PII, purely technical)
  (app version, OS, screen size)
```

> [!IMPORTANT]
> All data collection should remain local to the user's environment by default. Remote synchronization or telemetry must only occur if the user explicitly enables it.

---

### Category Templates

#### Category 1: Technical & Performance Metrics *(T4 — Always Collected, Local Only)*

**Description**: Non-personally identifiable technical metrics used to optimize application responsiveness and stability.

| Data Point | Purpose | Storage Location |
|:---|:---|:---|
| `[Metric Name, e.g., cold_start_ms]` | [value] | [value] |
| `[Metric Name, e.g., render_time_ms]` | [value] | [value] |

---

#### Category 2: Diagnostics & Error Reporting *(T3 — Opt-Out, Default ON)*

**Description**: System stack traces and contextual error details gathered during failures.

| Data Point | Purpose | PII Risk mitigation |
|:---|:---|:---|
| `[Diagnostic Data, e.g., stack_trace]` | [value] | [value] |

---

#### Category 3: Feature Usage Analytics *(T3 — Opt-Out, Default ON)*

**Description**: Aggregated frequency metrics of feature invocations (counts only, no content).

| Data Point | Purpose | PII Risk |
|:---|:---|:---|
| `[Feature Counter, e.g., feature_clicks]` | [value] | [value] |

---

#### Category 4: Sensitive Data Patterns *(T2 — Opt-In, Default OFF)*

**Description**: Anonymized statistical patterns of sensitive data usage (requires explicit consent).

| Data Point | Purpose | PII Risk |
|:---|:---|:---|
| `[Pattern, e.g., average_record_count]` | [value] | [value] |

---

### Data Collection Summary Table

| Category | Consent Tier | Default State | Cloud Sync | Consent Mechanism |
|:---|:---:|:---:|:---:|:---|
| Technical Metrics | [value] | [value] | [value] | [value] |
| Error/Crash Reports | [value] | [value] | [value] | [value] |
| Feature Usage | [value] | [value] | [value] | [value] |
| Sensitive Patterns | [value] | [value] | [value] | [value] |

---

### Consent Dialog Blueprint

```
┌─────────────────────────────────────────────────┐
│          [Application Onboarding]               │
│                                                  │
│  Help improve your experience:                │
│                                                  │
│  [x] Share anonymous crash reports                │
│     (no personal data, helps fix bugs)           │
│                                                  │
│  [x] Share feature usage statistics               │
│     (which features are popular)                 │
│                                                  │
│  [ ] Help improve AI model quality               │
│     (thumbs up/down feedback on outputs)         │
│                                                  │
│  All data stays on your device by default.      │
│  You control these settings at any time.        │
│                                                  │
│  [Continue]                    [Skip All]        │
└─────────────────────────────────────────────────┘
```

---
---

## PART 2: Repository Integration Architecture Template

### The 4-Tier Integration Model

To manage multiple external libraries, repositories, and dependencies sustainably, organize them into four distinct architectural tiers:

```
┌───────────────────────────────────────────────────────────┐
│                     MONOREPO / CODEBASE                    │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  TIER A: DIRECT INTEGRATION (Absorb into codebase)  │  │
│  │  • Extract core algorithms or specific functions    │  │
│  │  • Rewrite to conform with local codebase standards │  │
│  │  • Remove external dependency entirely             │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  TIER B: LOCAL FORK (Maintain custom copy)          │  │
│  │  • Fork external repositories to strip telemetry    │  │
│  │  • Package separately inside local monorepo          │  │
│  │  • Manual upstream security updates only            │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  TIER C: ISOLATED SIDECAR (Run as services)         │  │
│  │  • Keep complex/untrusted tools in sandboxes       │  │
│  │  • Communicate via secure IPC / loopback network    │  │
│  │  • Deploy sacrificial/stateless runtime sessions    │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  TIER D: REFERENCE ONLY (Incorporate concepts)      │  │
│  │  • Study implementation patterns or architecture    │  │
│  │  • Do not import code; document learnings instead   │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
```

---

### Tier Classifications

#### TIER A: DIRECT INTEGRATION — Extract & Rewrite

*Take only the specific algorithm files or helper functions, rewrite them in the main codebase's language/conventions, and remove the external repo reference.*

| Target Functionality | Source Inspiration | Integration Target Directory |
|:---|:---|:---|
| `[e.g., Contact parsing]` | [value] | [value] |
| `[e.g., Markdown renderer]` | [value] | [value] |

---

#### TIER B: LOCAL FORK — Hardened Monorepo Packages

*Fork the code into the local monorepo workspaces, audit and remove telemetry, rebrand or generalize, and maintain version pins.*

| Target Package | Source Repository | Local Package Path | Hardening Action Required |
|:---|:---|:---|:---|
| `[e.g., gateway-service]` | [value] | [value] | [value] |
| `[e.g., local-runner]` | [value] | [value] | [value] |

---

#### TIER C: ISOLATED SIDECAR — Service Sandboxes

*Package complex, multi-dependency, or untrusted tools into separate sandbox environments (e.g., containers). Communicate via secure loopback ports/IPC.*

| Service Name | Isolation Type | Communication Interface | Sandbox Profile |
|:---|:---|:---|:---|
| `[e.g., ocr-engine]` | [value] | [value] | [value] |
| `[e.g., vulnerability-scanner]` | [value] | [value] | [value] |

---

#### TIER D: REFERENCE ONLY — Conceptual Integration

*No code from these repositories enters the codebase. Their patterns, security considerations, or prompt designs are studied and documented in architectural guidelines.*

| Target Concept | Source Inspiration | Documentation Target |
|:---|:---|:---|
| `[e.g., Multi-agent coordination]`| [value] | [value] |
| `[e.g., Cryptographic verification]`| [value] | [value] |

---

### Recommended Directory Structure Template

This layout demonstrates how to structure a monorepo implementing the 4-tier model:

```
core-project/
├── app/                          # Main application codebase
│   └── lib/                      # ← TIER A (Direct Integration code)
│       ├── contacts/             # (extracted contact parsing)
│       └── rendering/            # (extracted markdown parsing)
│
├── packages/                     # ← TIER B (Local Forks / Monorepo workspaces)
│   ├── local-gateway/            # (forked gateway service)
│   └── local-runner/             # (forked model runtime)
│
├── containers/                   # ← TIER C (Containerized sidecars)
│   ├── persistent/               # Long-running local services
│   └── sacrificial/              # Short-lived execution sandboxes
│
└── docs/                         # ← TIER D (Reference designs and guidelines)
    └── reference/                # Captured learnings and ADRs
```

---

### Decision Flowchart: Classifying New Repositories

Use this logic tree to classify any new repository or dependency:

```
Is it a full application or platform?
├── YES → Is it too complex/large to extract?
│         ├── YES → Is it dangerous or multi-dependency (e.g., scanners)?
│         │         ├── YES → TIER C (Isolated Sidecar)
│         │         └── NO  → TIER B (Local Fork)
│         └── NO  → TIER A (Direct Integration — extract core logic)
└── NO (utility / pattern / document) → Do we need the source code directly?
          ├── YES → TIER A (Direct Integration)
          └── NO  → TIER D (Reference Only)
```