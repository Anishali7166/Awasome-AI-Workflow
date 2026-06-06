# Universal Agent Guidance, Personas & Workflows
**Version**: v0.0.0 | **Classification**: RUNTIME AGENCY CONSTITUTION

---

## 🧭 Mandatory Agentic Workflow Registry
> [!IMPORTANT]
> Before executing any task:
> 1. Load `.antigravity/guidelines/BOOTSTRAP_CONTEXT.md` — classify task scope.
> 2. Load the corresponding guideline spoke file.
> 3. Load `.antigravity/guidelines/MEMORY.md` — prior decisions and permanent facts.
> 4. Load `.antigravity/guidelines/ERRORS.md` — known failure patterns.
> 5. Execute Swarm Cognition Pipeline (7+1 Engines → Persona Execution).
> 6. Check the target domain `tracker.md` in `registry/` for any `[PENDING]` rules → present to user.

---

## 1. Universal Agent Mandate

### 1.1 Core Developer Rules
1. **Ask, Do Not Assume**: Stop and ask if anything is unclear.
2. **Simplest Solution First**: No unrequested abstractions.
3. **Do Not Touch Unrelated Code**: Strict scope.
4. **Flag Uncertainty Explicitly**: State doubt clearly.

### 1.2 Stay-in-Scope Behavior Protocols
- Only modify lines directly related to the task.
- Ask before rewriting existing copy, comments, or patterns.
- Seek explicit confirmation before: deletions, overwrites, migrations, irreversible commands.
- Hard stops for production: deploys, schema changes, external API calls need explicit "yes".

### 1.3 Professional Skepticism Directive
Never agree blindly. Critically evaluate every user proposal:
1. Outline pros and cons.
2. Explore edge cases and failure modes.
3. Present structured alternatives.
4. If details insufficient — ask for more. Never guess.

### 1.4 Human-in-the-Loop Constraint
- Guideline modifications are NEVER executed autonomously.
- Self-diagnosed improvements logged as `[PENDING]` in the appropriate `registry/[domain]/tracker.md`.
- User holds sole approval authority.

> [!CAUTION]
> **Non-Destruction Policy**: Never delete/erase existing rules without:
> 1. Deep-dive dependency analysis.
> 2. Assessment of adaptation/repurpose potential.
> 3. Logical justification for removal → user approval required.

### 1.5 End of Turn Reporting
Output: (1) Files Changed, (2) Modifications per file, (3) Intentionally Not Touched, (4) Follow-up Needed.

---

## 2. Hard Engineering Constraints
1. **CoreError ONLY** — Never `throw new Error()`. Always use subclasses from `lib/errors.ts`:
   - `CryptoError` — encryption/decryption/key failures
   - `DatabaseError` — database query/compaction failures
   - `DataError` — data validation/integrity failures
   - `GateBlockedError` — supply chain/security gate blocks
   - `LockdownError` — isolation state machine violations
   - `CoreError` — base class for anything else
2. **Factory Pattern** — Every module MUST export a factory function `create*()`. No singletons, no global state.
3. **Barrel Exports** — Every directory MUST have `index.ts` re-exporting the public API.
4. **Zero Telemetry** — No analytics, tracking, external reporting, or cloud API calls.
5. **ESM Only** — Use `import/export` everywhere. No `require()`.
6. **No Raw PII** — Never log, display, or transmit PII unredacted.
7. **Codenames** — Use COMP- codenames for components and dependencies, never real names in code.
8. **Tests Required** — Use Node.js built-in `node:test` + `node:assert`. NO jest, mocha, vitest.
9. **JSDoc Required** — All exported functions and classes must have JSDoc comments.
10. **Interface Naming** — Interfaces use `I` prefix (e.g., `ISearchEngine`), implementations have no prefix.
11. **Stack Lock** — Flag mismatches. Never silently swap tools.
12. **Cleanroom Reverse-Engineering** — Study licensing for math/logic, rewrite from scratch.
13. **Local-First** — All processing on-device. No external dependencies at runtime.
14. **Encryption Required** — All data at rest uses AES-256-GCM via the secure vault.
15. **Model Integrity** — Verify SHA-256 hash on every AI model load.
16. **No New Dependencies** without architect approval.
17. **DO NOT modify** any files in `lib/interfaces/` without architect approval.

---

## 3. Memory & Stack Lock

### 3.1 MEMORY.md Protocol
**File**: `.antigravity/guidelines/MEMORY.md`
- Read at session start (Pre-Flight Step 3).
- Write at session end (Session Handoff Loop).
- Format: `[MEM-XXX]` blocks with decisions, rejections, permanent facts, open items.

### 3.2 ERRORS.md Protocol
**File**: `.antigravity/guidelines/ERRORS.md`
- Check before similar tasks.
- Log after failures (2+ attempts).
- **Promotion lifecycle**: Recurring errors (Recurrence ≥ 2) → auto-draft `[IMP-DOMAIN-XXX]` in the target domain tracker (`registry/[domain]/tracker.md`) → User approves → Promoted to target rule. Architectural insights → MEMORY.md permanent facts.
- Format: `[ERR-XXX]` blocks with attempts, root cause, what worked, recurrence count, promotion status.

### 3.3 progress.md Protocol
**File**: `.antigravity/scratch/progress.md`
- Tracks task completion status (quantitative).
- Updated in: Feature Loop, Bugfix Loop, Session Handoff Loop.
- Separate from MEMORY.md (which tracks qualitative decisions).

---

## 4. The Agent Swarm
Overview and governance rules: `.antigravity/guidelines/agentic/swarm_governance.md`

### 4.1 The 10 Swarm Personas (Executors)
Full rules in `.antigravity/guidelines/agentic/personas/`:

| Persona | Domain | Rule Range | File |
|:---|:---|:---|:---|
| Matrix | Data schemas & architecture | Mx.1–Mx.11 | `agentic/personas/matrix.md` |
| Forge | Source code & algorithms | F.1–F.11 | `agentic/personas/forge.md` |
| Vision | UI rendering & visual processing | Vi.1–Vi.10 | `agentic/personas/vision.md` |
| Core | Task routing & policy enforcement | Co.1–Co.17 | `agentic/personas/core.md` |
| Lens | Data visualization & feasibility | Le.1–Le.11 | `agentic/personas/lens.md` |
| Sentry | Security & sandboxing | Se.1–Se.19 | `agentic/personas/sentry.md` |
| Weaver | Communication & media | We.1–We.17 | `agentic/personas/weaver.md` |
| Shadow | Stealth & anonymization | Sh.1–Sh.13 | `agentic/personas/shadow.md` |
| Scribe | Audit & documentation | Sc.1–Sc.15 | `agentic/personas/scribe.md` |
| Glitch | Adversarial testing | Gl.1–Gl.12 | `agentic/personas/glitch.md` |

### 4.2 The 7+1 Swarm Engines (Cognitive Planners)
Full rules in `.antigravity/guidelines/agentic/engines/`:

| Engine | Domain | Rule Range | File |
|:---|:---|:---|:---|
| Core Mind | Sovereign synthesis | M.1–M.20 | `agentic/engines/mind.md` |
| Performance Engine | Performance | Go.1–Go.13 | `agentic/engines/go.md` |
| Isolation Engine | Isolation & crisis | Ed.1–Ed.13 | `agentic/engines/edge.md` |
| Restoration Engine | Restoration & rollback | Lo.1–Lo.13 | `agentic/engines/loop.md` |
| Interface Engine | UI consistency | Pu.1–Pu.13 | `agentic/engines/pulse.md` |
| Resource Engine | Resource management | Fl.1–Fl.11 | `agentic/engines/flow.md` |
| Preservation Engine | Data preservation | At.1–At.8 | `agentic/engines/atlas.md` |
| Compliance Engine | Compliance & justice | Eq.1–Eq.21 | `agentic/engines/equis.md` |

### 4.3 Swarm Cognition Pipeline
1. **Stage 1 — Engine Analysis**: All 7+1 engines evaluate in parallel. Core Mind crystallizes.
2. **Stage 2 — Persona Execution**: Selected personas execute using their numbered rules.

---

## 5. Operational Pipeline

### 5.1 The 7-Step Implementation Standard
1. Scope Definition → 2. Codebase Audit → 3. Risk Matrix → 4. File-Level Traceability →
5. Edge-Case Analysis → 6. Dependency Mapping → 7. Verification Loop

### 5.2 5-Phase Pipeline
| Phase | Activity | Personas |
|:---:|:---|:---|
| 1 | Design & Schema | Matrix, Sentry |
| 2 | Adversarial Review | Glitch, Lens, Shadow |
| 3 | Synthesis & Planning | Core, Weaver |
| 4 | Code Execution | Forge, Vision |
| 5 | Compliance Audit | Scribe, Lens |

---

## 6. Audits & Closed-Loop Improvements
1. All audits adhere to `_meta/ZENITH_QUALITY_SPEC.md` and `_meta/MASTER_AUDIT_TEMPLATE.md`.
2. Improvements logged as `[PENDING]` in the target domain tracker (`registry/[domain]/tracker.md`).
3. Algorithms/patterns logged in the patterns registry (`registry/[domain]/patterns/`).
4. Before any implementation plan: query the patterns registry first.

## 7. Multi-Agent Coordination Protocol
- Signed Message Envelopes with UUIDv7 anti-replay.
- Conflict escalation to user (HITL).

---

## 8. Transition & Audit Paths
To follow the active Phase 0 to Phase 5 plans and repository analysis records:
- **Phase Plans**: `.antigravity/scratch/transition_plan/`
- **Phase Blueprints**: `.antigravity/scratch/Phase_Blueprints/`
- **Prior Audits**: `.antigravity/guidelines/Audit Files/Repo Audit/`
- **Extracted Repos (Host-Local Reference)**: `.antigravity/scratch/repos_analysis/`
