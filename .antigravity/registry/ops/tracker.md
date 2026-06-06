# Operations Domain — Guideline Improvement Tracker
**Domain**: ops | **Classification**: PROJECT ACTIVE DIRECTORY

This file tracks all proposed, under review, and promoted changes to the operations-related guidelines.

## 🧭 Governance Integration Protocol
1. **Identification**: Gaps or failures identified during audits or executions are recorded here.
2. **Drafting**: Create a new entry using the block template below, set status to `[PENDING]`.
3. **Ratification**: The human reviewer reviews the proposal. If approved, the status is changed to `[PROMOTED]` and the rule is copy-pasted into the target spoke guideline file.

## Guideline Improvement Block Template
```markdown
### [IMP-OPS-XXXXX] — [Subject / Category]
* **Tracking ID**: `IMP-OPS-XXXXX` (Sequential)
* **Source**: [Audit File / Task Context / ERR-XXX reference]
* **Target Spoke**: [Target guideline file path, e.g., L1-Developer/se/SE_CICD.md]
* **Gap Identified**: Detailed description of the qualitative or performance gap.
* **Proposed Rule**: Exact, copy-pasteable rule statement.
* **Implementation Roadmap**: Step-by-step roadmap to apply the change.
* **Source Error**: `ERR-XXX` (if promoted from ERRORS.md, else N/A)
* **Status**: `[PENDING]` | `[UNDER_REVIEW]` | `[PROMOTED]`
* **Date Added**: YYYY-MM-DD
```

---

## Active & Historical Evolutions

### [IMP-OPS-00001] — Audio Worklet DSP Separation
* **Tracking ID**: `IMP-OPS-00001`
* **Source**: `swarm_runtime_audit.md`
* **Target Spoke**: `L1-Developer/se/SE_PERFORMANCE.md`
* **Gap Identified**: Main-thread freezing during heavy audio processing or model inference.
* **Proposed Rule**: **Rule SE.4 (Audio Worklet Isolation)** - All real-time audio processing MUST utilize the `AudioWorklet` API (or equivalent off-main-thread API: Web Workers, OffscreenCanvas) to move heavy DSP/Inference tasks off the main browser thread.
* **Implementation Roadmap**: Spawn dedicated off-main-thread processing workers or AudioWorkletProcessor threads.
* **Source Error**: N/A
* **Status**: `[PROMOTED]`
* **Date Added**: 2026-05-06
