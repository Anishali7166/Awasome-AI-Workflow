# Universal — Failure Log & Anti-Patterns
**Version**: v0.0.0 | **Classification**: RUNTIME AGENCY ERRORS

This file logs failure modes, anti-patterns, and unsuccessful approaches. It connects to the guideline improvement lifecycle: recurring failures (Recurrence ≥ 2) are proposed as improvements in the target domain tracker (`registry/[domain]/tracker.md`) and eventually promoted to target guidelines files.

---

## Promotion Lifecycle
All failures must follow this path to be integrated as rules:
1. Log failure in ERRORS.md on the second failed attempt for a specific task.
2. If the failure recurs (Recurrence Count >= 2), the agent drafts a new guideline proposal `[IMP-DOMAIN-XXX]` in the target domain tracker (`registry/[domain]/tracker.md`) with status `[PENDING]`.
3. The user reviews and approves the proposal.
4. The rule is added to the target spoke file (e.g. `L1-Developer/se/SE_CODING.md`, etc.).
5. The ERRORS.md entry is updated: `Promotion Status` becomes `[PROMOTED_TO_IMP]` pointing to `IMP-DOMAIN-XXX`, and `Promoted To` points to the target spoke file and rule ID.

---

## Logged Failures

No failures logged yet in this session.

---

## Failure Log Template

### [ERR-XXX] — YYYY-MM-DD — [Failure Summary]
* **What Was Attempted**: Description of the failed approach.
* **Attempts Made**: Number of attempts and variations tried.
* **Why It Failed**: Root cause analysis.
* **What Worked Instead**: The successful alternative approach.
* **Note for Next Time**: Key insight to avoid repeating this mistake.
* **Recurrence Count**: Number of times this pattern has been observed.
* **Promotion Status**: `[LOGGED]` | `[PROMOTED_TO_IMP]` → IMP-DOMAIN-XXX | `[ARCHIVED]`
* **Promoted To**: Target spoke file path and rule ID (if promoted).