# Network Domain — Guideline Improvement Tracker
**Domain**: network | **Classification**: PROJECT ACTIVE DIRECTORY

This file tracks all proposed, under review, and promoted changes to the network-related guidelines.

## 🧭 Governance Integration Protocol
1. **Identification**: Gaps or failures identified during audits or executions are recorded here.
2. **Drafting**: Create a new entry using the block template below, set status to `[PENDING]`.
3. **Ratification**: The human reviewer reviews the proposal. If approved, the status is changed to `[PROMOTED]` and the rule is copy-pasted into the target spoke guideline file.

## Guideline Improvement Block Template
```markdown
### [IMP-NET-XXXXX] — [Subject / Category]
* **Tracking ID**: `IMP-NET-XXXXX` (Sequential)
* **Source**: [Audit File / Task Context / ERR-XXX reference]
* **Target Spoke**: [Target guideline file path, e.g., L2-Constitution/NETWORK_SECURITY_GUIDELINES.md]
* **Gap Identified**: Detailed description of the qualitative or performance gap.
* **Proposed Rule**: Exact, copy-pasteable rule statement.
* **Implementation Roadmap**: Step-by-step roadmap to apply the change.
* **Source Error**: `ERR-XXX` (if promoted from ERRORS.md, else N/A)
* **Status**: `[PENDING]` | `[UNDER_REVIEW]` | `[PROMOTED]`
* **Date Added**: YYYY-MM-DD
```

---

## Active & Historical Evolutions

### [IMP-NET-00001] — Gateway Channel Isolation
* **Tracking ID**: `IMP-NET-00001`
* **Source**: `gateway_component_audit.md`
* **Target Spoke**: `L2-Constitution/NETWORK_SECURITY_GUIDELINES.md`
* **Gap Identified**: Cross-account channel data leakage.
* **Proposed Rule**: **Rule GR.20 (Gateway Isolation)** - Gateway runtimes must implement strict rate-limiting and session isolation per channel to prevent cross-account leakage. Use `trusted-proxy` mode for production deployments.
* **Implementation Roadmap**: Configure proxy limits and separate interface networks.
* **Source Error**: N/A
* **Status**: `[PROMOTED]`
* **Date Added**: 2026-05-06
