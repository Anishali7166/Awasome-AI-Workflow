# Universal Bootstrap Context — Agent Entry Point
**Version**: v0.0.0 | **Classification**: RUNTIME AGENCY CONFIGURATION

**READ THIS FILE FIRST. BEFORE ANY TASK. NO EXCEPTIONS.**

You are operating within the **Sovereign Guidelines Framework**. This file tells you which guidelines to follow based on your task. Do NOT read all guideline files — read ONLY what this file tells you to read.

**Guidelines Root**: `.antigravity/guidelines/`
**Registry Root**: `.antigravity/registry/`

---

## MANDATORY PRE-FLIGHT CHECKLIST (BEFORE ANY WORK)
Before editing code, running commands, or designing solutions, you MUST execute these steps:
1. Load `.antigravity/guidelines/BOOTSTRAP_CONTEXT.md` (this file) — classify task scope.
2. Load the corresponding guideline spoke file for your scope (see STEP 2).
3. Load `.antigravity/agents/agents.md` — agent behavioral rules.
4. Load `.antigravity/guidelines/MEMORY.md` — read prior session decisions.
5. Load `.antigravity/guidelines/ERRORS.md` — check known failure patterns and anti-patterns.
6. Check the target domain `tracker.md` file in `registry/` for `[PENDING]` rules → present to user.

---

## STEP 1: CLASSIFY YOUR TASK

Read the user's request and classify it into ONE of these types:

| Type | Trigger Keywords | Code |
|:---|:---|:---:|
| **Repository Audit** | "audit", "forensic", "examine repo", "deep audit" | `AUDIT` |
| **Feature Development** | "build", "create", "implement", "add feature" | `FEATURE` |
| **Bug Fix** | "fix", "broken", "error", "debug", "not working" | `BUGFIX` |
| **Refactor** | "refactor", "restructure", "clean up", "reorganize" | `REFACTOR` |
| **Security Review** | "security", "vulnerability", "threat", "pen test" | `SECURITY` |
| **Release / Deploy** | "release", "deploy", "ship", "version bump" | `RELEASE` |
| **Documentation** | "document", "write docs", "update docs", "ADR" | `DOCS` |
| **Guideline Update** | "update guideline", "add rule", "change policy" | `GOVERNANCE` |
| **Investigation** | "explain", "how does", "why", "where is" | `INVESTIGATE` |
| **Testing Loop** | "test", "run test", "coverage", "assert" | `TESTING` |
| **Maintenance Loop** | "maintain", "compact", "purge", "rotate keys", "cache prune" | `MAINTENANCE` |
| **Incident Loop** | "incident", "breach", "lockdown", "recovery", "threat mitigation" | `INCIDENT` |
| **Session Handoff Loop** | "handoff", "end session", "session summary", "next step" | `SESSION_HANDOFF` |

---

## STEP 2: LOAD REQUIRED FILES & FOLLOW CHECKLISTS

Based on your classification, execute the specified loop checklists in order:

### AUDIT — Repository Audit Loop

**Load Instructions**:
1. L2-Constitution/LEGAL_SECURITY.md              → §12 Local Data Isolation
2. L2-Constitution/EXTINCTION_MATRIX_PROTOCOL.md → 20-Phase test requirements
3. _meta/STRATEGIC_DECISIONS_OVERVIEW.md          → Repo classification context
4. _meta/MASTER_AUDIT_TEMPLATE.md                 → Full 40-Point Ledger structure
5. _meta/ZENITH_QUALITY_SPEC.md                   → Non-negotiable quality criteria

*Then based on audit tier:*
- Tier A (DEEP): Full 24-point Zenith ledger
- Tier B (STANDARD+): 19-point fork hardening
- Tier C (CONTAINER): 19-point containerized
- Tier D (REFERENCE): 8-point light audit

**Output Format**:
- File: `audit_repo_<codename>.md` in `Audit Files/Repo Audit/`
- Structure: Zenith v0.0.0 Ledger (see `_meta/MASTER_AUDIT_TEMPLATE.md`)
- Note: No duplicate audit files. Update existing files instead of creating duplicates. Use codenames from `L1-Developer/se/SE_CODENAMES.md`.

**Checklist Tasks**:
- [ ] **Step 1: Classification** — Run pre-audit checks: identify licensing (GPL/MIT/Proprietary), extraction complexity, danger level, and priority.
- [ ] **Step 2: Sandbox & Registry Verification** — Query `_meta/SOVEREIGN_AGENTIC_SANDBOX_REGISTRY.md` to check if the repository requires subprocess sandboxing or library isolation.
- [ ] **Step 3: Core Constitution Load** — Load required files.
- [ ] **Step 4: Zenith Execution** — Perform a forensic audit. Evaluate and write out all 40 points in `MASTER_AUDIT_TEMPLATE.md` without omission, adhering to `ZENITH_QUALITY_SPEC.md`. Forbid placeholders.
- [ ] **Step 5: Report Egress** — Save the output report at `.antigravity/guidelines/Audit Files/Repo Audit/audit_repo_<codename>.md`.
- [ ] **Step 6: Closed-Loop Sync** — Update the setup tracker, planned implementation tracker, and log proposed rules as `[PENDING]` in the appropriate domain `tracker.md` under `.antigravity/registry/`. Extract equations and log them in the patterns registry.

### FEATURE — Feature Development Loop

**Load Instructions**:
1. L2-Constitution/LEGAL_SECURITY.md              → §12 Local Data Isolation
2. L1-Developer/SE_INDEX.md                      → Identify relevant spoke files
3. L1-Developer/se/SE_CODING.md                  → Language standards
4. L1-Developer/se/SE_TESTING.md                 → Test requirements
5. scratch/progress.md                           → Project tracker

*If applicable:*
- Touching crypto/auth/sensitive data → L2-Constitution/LEGAL_SECURITY.md
- Touching AI/models                  → L2-Constitution/AI_GUIDELINES.md
- Touching IPC/sidecars               → L2-Constitution/INFRASTRUCTURE_GUIDELINES.md
- New dependency                      → L1-Developer/se/SE_DEPENDENCIES.md
- UI/UX changes                       → L1-Developer/se/SE_PERFORMANCE.md

**Output Format**:
- Branch: `feature/DEV-XXXX-description`
- Commit: `<type>(<scope>): <description>`
- PR: Must fill SE §5 template

**Checklist Tasks**:
- [ ] **Step 1: Initial Bounds Check** — Load required files.
- [ ] **Step 2: Sandbox Check** — Verify if this feature introduces any third-party libraries, Web Workers, or sidecars. Validate against `_meta/SOVEREIGN_AGENTIC_SANDBOX_REGISTRY.md`.
- [ ] **Step 3: Retrieval** — Query the patterns registry under `registry/` for matching algorithms/schemas and import pre-verified configurations.
- [ ] **Step 4: Design (Phase 1)** — Matrix drafts the system design and file-level plans. Sentry maps the attack surfaces.
- [ ] **Step 5: Adversarial Review (Phase 2)** — Glitch runs prompt injection checks and simulates the 20 Extinction Matrix tests. Lens scores feasibility (requires score >= 9.0/10). Shadow checks stealth and tracking.
- [ ] **Step 6: Synthesis (Phase 3)** — Core and Weaver compile feedback and generate the final 7-Step Implementation Plan.
- [ ] **Step 7: Execution (Phase 4)** — Forge writes source code (Factory methods, ESM syntax, Barrel exports, JSDoc, error types). Vision checks UI overlays.
- [ ] **Step 8: Audit (Phase 5)** — Scribe verifies compliance, runs automated build tests, and writes transaction logs to `audit.db`.

### BUGFIX — Bug Fix Loop

**Load Instructions**:
1. L1-Developer/SE_PROTOCOLS.md                  → §2 Error Handling Protocol
2. L1-Developer/se/SE_CODING.md                  → Style compliance
3. L1-Developer/se/SE_TESTING.md                 → Regression test required
4. ERRORS.md                                     → Check for matching failure patterns

**Output Format**:
- Branch: `fix/DEV-XXXX-description`
- Regression test required. No new tech debt.

**Checklist Tasks**:
- [ ] **Step 1: Diagnostic Ingest** — Load required files.
- [ ] **Step 2: Replication** — Forge writes a regression unit test replicating the reported bug.
- [ ] **Step 3: Remediation** — Forge implements the fix utilizing localized error boundaries (`CoreError` hierarchy).
- [ ] **Step 4: Verification** — Run the test suite and verify the build compiles cleanly with no code quality regressions.

### REFACTOR — Refactor Loop

**Load Instructions**:
1. L1-Developer/se/SE_CODING.md                  → Style compliance
2. L1-Developer/se/SE_TECH_DEBT.md               → Debt classification
3. L1-Developer/se/SE_STRUCTURE.md                → Canonical layout
4. L1-Developer/SE_PROTOCOLS.md                   → §1 Clean Code Protocol

**Output Format**:
- Branch: `refactor/DEV-XXXX-description`
- ADR required if architectural change.

**Checklist Tasks**:
- [ ] **Step 1: Standards Review** — Load required files.
- [ ] **Step 2: Minimum Delta Edit** — Forge modifies code using tight scopes to preserve developer styling.
- [ ] **Step 3: Architectural Audit** — Matrix drafts an ADR if there are schema or module relationship changes.
- [ ] **Step 4: Validation** — Execute the test suite and verify build integrity.

### SECURITY — Security Review Loop

**Load Instructions**:
1. L2-Constitution/LEGAL_SECURITY.md               → §12 Local Data Isolation
2. L2-Constitution/LEGAL_SECURITY.md              → Full file
3. L2-Constitution/NETWORK_SECURITY_GUIDELINES.md
4. L1-Developer/se/SE_SECURITY.md
5. L2-Constitution/EXTINCTION_MATRIX_PROTOCOL.md  → Security tests (T07, T10-T14, T16-T18)

**Output Format**:
- STRIDE threat model for new attack surfaces.
- Severity classification: 🔴 CRITICAL / 🟠 HIGH / 🟡 MEDIUM / 🔵 LOW

**Checklist Tasks**:
- [ ] **Step 1: Security Frame Ingest** — Load required files.
- [ ] **Step 2: Threat Modeling** — Sentry drafts a STRIDE threat model and classifies severities.
- [ ] **Step 3: Scan Execution** — Glitch runs automated vulnerability sweeps in the CI pipeline.
- [ ] **Step 4: Sanitization Audit** — Scribe checks that all sensitive data arrays pass through `pii-redactor` and credentials reside in secure keyrings.

### RELEASE — Release / Deploy Loop

**Load Instructions**:
1. L1-Developer/RELEASE_MANAGEMENT.md             → Full file
2. L2-Constitution/EXTINCTION_MATRIX_PROTOCOL.md   → ALL 20 tests must pass
3. L1-Developer/OPERATIONS_RUNBOOK.md              → §1 Deployment Procedures

**Output Format**:
- Unified Release Checklist (RELEASE_MANAGEMENT §3)
- Changelog entry (RELEASE_MANAGEMENT §4)

**Checklist Tasks**:
- [ ] **Step 1: Release Bounds Check** — Load required files.
- [ ] **Step 2: Automated Audit** — Scribe executes the automated check suite `compliance-linter --full`.
- [ ] **Step 3: Verification** — Confirm that all 20 Extinction Matrix tests pass.
- [ ] **Step 4: Packaging** — Scribe compiles and cryptographically signs the Software Bill of Materials (SBOM), updates version tags, and outputs the Changelog.

### DOCS — Documentation Loop

**Load Instructions**:
1. L1-Developer/se/SE_DOCUMENTATION.md
2. L1-Developer/se/SE_CODENAMES.md                → Use codenames, not dependency names

**Output Format**:
- ADR format for architectural decisions.
- Inline doc format per SE §11.

**Checklist Tasks**:
- [ ] **Step 1: Standards Ingest** — Load required files.
- [ ] **Step 2: Code Auditing** — Scribe updates markdown files and inline documentation, replacing real dependency names with secure codenames.

### GOVERNANCE — Guideline Update Loop

**Load Instructions**:
1. L2-Constitution/GUIDELINE_GOVERNANCE.md         → Full lifecycle + proposal process (specifically §4.3 for routing)
2. L1-Developer/SE_INDEX.md                        → Spoke files index to ensure no conflicts
3. Target domain tracker (`registry/[domain]/tracker.md`) → Read existing PENDING proposals (or create new domain if none matches)

**Output Format**:
- Guideline Proposal template (GUIDELINE_GOVERNANCE §4) in the target domain `tracker.md`

**Checklist Tasks**:
- [ ] **Step 1: Governance Framework Ingest** — Load required files.
- [ ] **Step 2: Proposal Drafting** — Draft the rule proposal template and register it in the appropriate domain `tracker.md` as `[PENDING]` (routing per §4.3).

### INVESTIGATE — Investigation Loop

**Load Instructions**:
1. DIRECTORY_MAP.md to navigate as needed.

**Output Format**:
- Explanations structured using direct, objective Pros/Cons comparison format.

**Checklist Tasks**:
- [ ] **Step 1: Navigation** — Load required file.
- [ ] **Step 2: Reporting** — Structure the explanation using a direct, objective Pros/Cons comparison format.

### TESTING — Testing Loop

**Load Instructions**:
1. L1-Developer/se/SE_TESTING.md (§7.5 Day Zero & Automated Compliance)
2. L2-Constitution/EXTINCTION_MATRIX_PROTOCOL.md
3. L1-Developer/se/SE_TESTING.md

**Output Format**:
- Test logs and coverage indicators.

**Checklist Tasks**:
- [ ] **Step 1: Framework Ingest** — Load required files.
- [ ] **Step 2: Automated Unit Runs** — Execute the test suite via `node:test` + `node:assert` checking for regression flags.
- [ ] **Step 3: Extinction Simulation** — Run simulated tests for the Day Zero Extinction subset: Latency checks, Offline degradation, Race conditions, Ghost State clearing, Schema corruption handling, and Hostile quota checks.
- [ ] **Step 4: Audit & Log** — Compile test coverage maps, log errors, and display the health indicators.

### MAINTENANCE — Maintenance Loop

**Load Instructions**:
1. L1-Developer/se/SE_MAINTENANCE.md
2. L1-Developer/se/SE_TECH_DEBT.md
3. L2-Constitution/AI_GUIDELINES.md

**Output Format**:
- Maintenance log and Sovereignty Health Score (SHS) status update.

**Checklist Tasks**:
- [ ] **Step 1: Ingest Protocols** — Load required files.
- [ ] **Step 2: Database Compaction** — Run database optimizations, rebuilding indexes and reclaiming unused sectors.
- [ ] **Step 3: Secrets & Token Audit** — Check and rotate API keys and session keys. Purge expired keys.
- [ ] **Step 4: Cache Pruning** — Flush transient tool output tokens from the cache. Delete expired files in temp directories.
- [ ] **Step 5: Sovereignty Health Check** — Run `compliance-linter --full` and update the SHS (Sovereignty Health Score) orb.

### INCIDENT — Incident Loop

**Load Instructions**:
1. L2-Constitution/INCIDENT_RESPONSE_GUIDELINES.md
2. L2-Constitution/LEGAL_SECURITY.md

**Output Format**:
- Incident root-cause report and resolution signature in audit log.

**Checklist Tasks**:
- [ ] **Step 1: Incident Assessment** — Load required files.
- [ ] **Step 2: Isolation Sequence** — If security breach is P0/P1 or SHS falls below 50, execute Sovereign Lockdown (ESL): kill external threads, flush RAM secrets, block networks, write final audit log.
- [ ] **Step 3: Recovery & Attestation** — Authenticate via physical gate, rebuild session keys, run compliance check, and restore services.
- [ ] **Step 4: Patching** — Run hotfix loops to patch vulnerabilities, updating the target domain tracker.

### SESSION_HANDOFF — Session Handoff Loop

**Load Instructions**:
1. MEMORY.md
2. Target domain trackers

**Output Format**:
- Session summary report added to MEMORY.md.

**Checklist Tasks**:
- [ ] **Step 1: Context Capture** — Load `MEMORY.md` and read the final status of all active tasks.
- [ ] **Step 2: Progress Auditing** — Compare current workspace files against target progress items listed in `.antigravity/scratch/progress.md`.
- [ ] **Step 3: Pending Decisions Identification** — Compile list of pending guideline updates (`[PENDING]`) and any unresolved architectural trade-offs.
- [ ] **Step 4: Memory Serialization** — Format and write the end-of-session summary, including: Files Changed, Details of Modifications, Intentionally Left Untouched, and Follow-up Needed.
- [ ] **Step 5: State Commit** — Commit summary details to `MEMORY.md` under a new timestamped header to bootstrap the next agent.

---

## STEP 3: HARD CONSTRAINTS (ALWAYS APPLY)

These rules apply to EVERY task type, no exceptions:

| # | Constraint | Enforcement |
|:---:|:---|:---|
| HC-1 | **Zero Telemetry** — Never add analytics, tracking, or external reporting | Blocked by Extinction T05 |
| HC-2 | **Codenames Only** — Use COMP- codenames for dependencies, never real names in code | L1-Developer/se/SE_CODENAMES.md registry |
| HC-3 | **Encryption Required** - All data at rest uses AES-256-GCM minimum | L2-Constitution/LEGAL_SECURITY.md §12 |
| HC-4 | **No PII Leakage** — Never log, display, or transmit personally identifiable information | L2-Constitution/LEGAL_SECURITY.md §3 |
| HC-5 | **Model Integrity** — Verify SHA-256 hash on every AI model load | L2-Constitution/AI_GUIDELINES.md |
| HC-6 | **Sovereign First** - All processing local-first, cloud only as explicit user opt-in fallback | L2-Constitution/LEGAL_SECURITY.md §12 |
| HC-7 | **Test Before Ship** — 20-Phase Extinction Matrix must pass for any production release | L2-Constitution/EXTINCTION_MATRIX_PROTOCOL.md |

---

## §QUICK REFERENCE: File Locations

All paths are relative to the workspace root:

```
Root Entry:    .antigravity/guidelines/BOOTSTRAP_CONTEXT.md
Memory Log:    .antigravity/guidelines/MEMORY.md
Failure Log:   .antigravity/guidelines/ERRORS.md
L1 (Dev):      .antigravity/guidelines/L1-Developer/SE_INDEX.md → se/*.md + 4 files
L2 (Gov):      .antigravity/guidelines/L2-Constitution/ (16 guideline files)
L3 (User):     .antigravity/guidelines/L3-User/TERMS_OF_SERVICE.md, PRIVACY_POLICY.md, LICENSE_ATTRIBUTIONS.md
Agentic:       .antigravity/guidelines/agentic/ONE_COUNCIL_GOVERNANCE.md (architecture overview)
Engines:       .antigravity/guidelines/agentic/engines/*.md (8 engines)
Personas:      .antigravity/guidelines/agentic/personas/*.md (10 active personas)
Registry:      .antigravity/registry/ (domains.json + sharded trackers & patterns)
Scratch:       .antigravity/scratch/ (implementation_plan.md, progress.md)
```

---
*Universal Sovereign — Agent Context v0.0.0 — READ FIRST, ALWAYS*