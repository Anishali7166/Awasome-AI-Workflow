# 📐 GUIDELINE GOVERNANCE — Core

**Layer**: L2 — Constitution | **Version**: v0.0.0
**Purpose**: How guidelines themselves are versioned, reviewed, proposed, and evolved.

---

## 1. Guideline Versioning

### Version Format: `vMAJOR.MINOR`

| Increment | When | Example |
|:---|:---|:---|
| **MAJOR** | [value] | [value] |
| **MINOR** | [value] | [value] |

### Version Synchronization Rule
> All guideline files MUST share the same MAJOR version. A file at v0.0.0 when the ecosystem is at v0.0.0 is a compliance violation.

---

## 2. Guideline Lifecycle

```
PROPOSED → DRAFT → REVIEW → APPROVED → ACTIVE → DEPRECATED → ARCHIVED
```

| Stage | Meaning | Who Decides |
|:---|:---|:---|
| **PROPOSED** | [value] | [value] |
| **DRAFT** | [value] | [value] |
| **REVIEW** | [value] | [value] |
| **APPROVED** | [value] | [value] |
| **ACTIVE** | [value] | [value] |
| **DEPRECATED** | [value] | [value] |
| **ARCHIVED** | [value] | [value] |

---

## 3. Review Protocol

### 3.1 Review Cadence

| Review Type | Frequency | Scope |
|:---|:---|:---|
| **Quarterly Review** | [value] | [value] |
| **Incident-Triggered** | [value] | [value] |
| **Audit-Triggered** | [value] | [value] |
| **Major Version** | [value] | [value] |

### 3.2 Review Checklist

- [ ] Are all references accurate? (file paths, section numbers, persona names)
- [ ] Are version labels consistent? (no v0.0.0 remnants in a v0.0.0 file)
- [ ] Are all rules measurable? (Quality Gate Protocol — 6-point check)
- [ ] Are code examples current? (no deprecated APIs or patterns)
- [ ] Are cross-references valid? (no broken links)
- [ ] Is the file in the correct layer directory?

---

## 4. Proposal Process

### 4.1 Proposing a New Guideline

```markdown
## Guideline Proposal: [TITLE]

**Proposed By**: [Persona/Developer name]
**Date**: [YYYY-MM-DD]
**Target Layer**: [L1/L2/L3]
**Target Directory**: [path]

### Problem Statement
[What gap does this guideline fill?]

### Proposed Solution
[Summary of what the guideline will contain]

### Affected Files
[Which existing guidelines need cross-reference updates?]

### Priority
[P0/P1/P2/P3] — [Justification]
```

### 4.2 Proposing a Rule Change

```markdown
## Rule Change Proposal: [RULE ID]

**File**: [Which guideline file]
**Section**: [Which section]
**Current Rule**: [Exact current text]
**Proposed Change**: [What should it say instead]
**Justification**: [Why this change is needed]
**Impact**: [What breaks if we change this?]
```

### 4.3 Domain Registry Routing & Extension Protocol

To scale guidelines and technical learnings across multiple teams and repositories, rules and patterns are organized by **technical domains** rather than individual files.

#### Concern-Based Routing
- Registry trackers (`registry/[domain]/tracker.md`) and pattern registries do **not** map 1:1 to guideline files.
- The `Target Spoke` field in the proposal block defines which specific guideline spoke file (Layer 1, Layer 2, Layer 3, or Agentic Personas/Engines) will be updated once the rule is ratified and promoted.
- Route proposals using these guidelines:
  - **AI / Agentic / Swarm** rules $\rightarrow$ `registry/ai/tracker.md` (Target: `agentic/personas/*.md` or `agentic/engines/*.md` or `L2-Constitution/AI_GUIDELINES.md`).
  - **Security / Legal / Privacy** rules $\rightarrow$ `registry/security/tracker.md` (Target: `L2-Constitution/LEGAL_SECURITY.md` or `L1-Developer/se/SE_SECURITY.md`).
  - **Database / Cache / State** rules $\rightarrow$ `registry/data/tracker.md` (Target: `L2-Constitution/DATA_SOVEREIGNTY_GUIDELINES.md` or `L1-Developer/se/SE_PERFORMANCE.md`).
  - **API / Network / IPC** rules $\rightarrow$ `registry/network/tracker.md` (Target: `L2-Constitution/NETWORK_SECURITY_GUIDELINES.md` or `L2-Constitution/MESSAGING_GUIDELINES.md`).
  - **CI/CD / Builds / Ops** rules $\rightarrow$ `registry/ops/tracker.md` (Target: `L1-Developer/se/SE_CICD.md` or `L1-Developer/OPERATIONS_RUNBOOK.md`).
  - **Visuals / Layout / UX** rules $\rightarrow$ `registry/ui_ux/tracker.md` (Target: `L1-Developer/se/SE_CODING.md`).
  - **Math / Vector Algorithms** rules $\rightarrow$ `registry/math/tracker.md` (Target: `L1-Developer/se/SE_CODING.md` or `L1-Developer/se/SE_PERFORMANCE.md`).

#### Dynamic Domain Creation Protocol
If a proposed rule or learning does not fit into any existing domain:
1. Open [registry/domains.json](../../registry/domains.json) and add a new domain key with its name, description, and path.
2. Create the directory `.antigravity/registry/[new_domain]/`.
3. In that directory, initialize `rules.md` (active rules), `tracker.md` (pending proposal log), and a `patterns/` subfolder.

---

## 5. Anti-Drift Mechanisms

### 5.1 Automated Checks

| Check | Frequency | Tool |
|:---|:---|:---|
| Version label consistency | [value] | [value] |
| Cross-reference validation | [value] | [value] |
| Persona name validation | [value] | [value] |
| Layer assignment audit | [value] | [value] |

### 5.2 Drift Detection Triggers

| Signal | Action |
|:---|:---|
| File header says v0.0.0 but ecosystem is v0.0.0 | [value] |
| Cross-reference points to non-existent file | [value] |
| Rule references deprecated persona name | [value] |
| New file created without Layer header | [value] |
| Guideline added without SE_INDEX/DIRECTORY_MAP update | [value] |

---

## 6. Archival Protocol

### When to Archive
- Guideline has been fully superseded by a newer version
- Content has been merged into another guideline
- Persona/engine has been decommissioned

### Archival Process
1. Add `⚠️ ARCHIVED` header banner with supersession link
2. Move to `_meta/archive/` directory
3. Update DIRECTORY_MAP.md
4. Update all cross-references pointing to archived file
5. Log archival in AUDIT ledger

---

## 7. Naming Conventions

| Type | Pattern | Example |
|:---|:---|:---|
| Layer guideline | [value] | [value] |
| SE spoke file | [value] | [value] |
| Persona file | [value] | [value] |
| Tracker file | [value] | [value] |
| Protocol file | [value] | [value] |
## 8. Vulnerability Feedback Loop (VFL)

*   **Rule**: ANY vulnerability, bug, or security gap found during a repository audit or code simulation MUST be codified into a specific guideline rule.
    *   **Implementation**: 
        - Add the finding to the appropriate guideline document.
        - The rule must be permanently updated to prevent similar vulnerabilities from ever being implemented by Matrix or Forge personas in the future.
        - This ensures our guidelines are a living, actively enforced, zero-leakage framework.

---
*Core — GUIDELINE GOVERNANCE v0.0.0 — L2 Constitution*