# UI & UX Domain — Guideline Improvement Tracker
**Domain**: ui_ux | **Classification**: PROJECT ACTIVE DIRECTORY

This file tracks all proposed, under review, and promoted changes to the UI/UX-related guidelines.

## 🧭 Governance Integration Protocol
1. **Identification**: Gaps or failures identified during audits or executions are recorded here.
2. **Drafting**: Create a new entry using the block template below, set status to `[PENDING]`.
3. **Ratification**: The human reviewer reviews the proposal. If approved, the status is changed to `[PROMOTED]` and the rule is copy-pasted into the target spoke guideline file.

## Guideline Improvement Block Template
```markdown
### [IMP-UI-XXXXX] — [Subject / Category]
* **Tracking ID**: `IMP-UI-XXXXX` (Sequential)
* **Source**: [Audit File / Task Context / ERR-XXX reference]
* **Target Spoke**: [Target guideline file path, e.g., L1-Developer/se/SE_CODING.md]
* **Gap Identified**: Detailed description of the qualitative or performance gap.
* **Proposed Rule**: Exact, copy-pasteable rule statement.
* **Implementation Roadmap**: Step-by-step roadmap to apply the change.
* **Source Error**: `ERR-XXX` (if promoted from ERRORS.md, else N/A)
* **Status**: `[PENDING]` | `[UNDER_REVIEW]` | `[PROMOTED]`
* **Date Added**: YYYY-MM-DD
```

---

## Active & Historical Evolutions

### [IMP-UI-00001] — Branding Neutralization
* **Tracking ID**: `IMP-UI-00001`
* **Source**: `text_editor_audit.md`
* **Target Spoke**: `L1-Developer/se/SE_CODING.md`
* **Gap Identified**: Inclusion of non-sovereign telemetry-associated brand names in UI.
* **Proposed Rule**: **Rule BR.1 (Branding Neutralization)** - All user-facing UI elements MUST NOT display non-sovereign brand names. Debug/developer logs MAY retain original identifiers with `[UPSTREAM]` prefix for traceability.
* **Implementation Roadmap**: Run asset search-and-replace on UI static strings.
* **Source Error**: N/A
* **Status**: `[PROMOTED]`
* **Date Added**: 2026-05-06
