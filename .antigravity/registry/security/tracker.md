# Security Domain — Guideline Improvement Tracker
**Domain**: security | **Classification**: PROJECT ACTIVE DIRECTORY

This file tracks all proposed, under review, and promoted changes to the security-related guidelines.

## 🧭 Governance Integration Protocol
1. **Identification**: Gaps or failures identified during audits or executions are recorded here.
2. **Drafting**: Create a new entry using the block template below, set status to `[PENDING]`.
3. **Ratification**: The human reviewer reviews the proposal. If approved, the status is changed to `[PROMOTED]` and the rule is copy-pasted into the target spoke guideline file.

## Guideline Improvement Block Template
```markdown
### [IMP-SEC-XXXXX] — [Subject / Category]
* **Tracking ID**: `IMP-SEC-XXXXX` (Sequential)
* **Source**: [Audit File / Task Context / ERR-XXX reference]
* **Target Spoke**: [Target guideline file path, e.g., L2-Constitution/LEGAL_SECURITY.md]
* **Gap Identified**: Detailed description of the qualitative or performance gap.
* **Proposed Rule**: Exact, copy-pasteable rule statement.
* **Implementation Roadmap**: Step-by-step roadmap to apply the change.
* **Source Error**: `ERR-XXX` (if promoted from ERRORS.md, else N/A)
* **Status**: `[PENDING]` | `[UNDER_REVIEW]` | `[PROMOTED]`
* **Date Added**: YYYY-MM-DD
```

---

## Active & Historical Evolutions

### [IMP-SEC-00001] — Agentic Sandboxing
* **Tracking ID**: `IMP-SEC-00001`
* **Source**: `text_editor_audit.md`
* **Target Spoke**: `L2-Constitution/INFRASTRUCTURE_GUIDELINES.md`
* **Gap Identified**: Unprivileged sandbox escapes during tool execution.
* **Proposed Rule**: **Rule INF.1 (Agentic Sandboxing)** - All unprivileged agent tool execution MUST be performed within a verified `ISandboxRuntime` enclave.
* **Implementation Roadmap**: Route command-line execution tools through containerized sandbox wrappers.
* **Source Error**: N/A
* **Status**: `[PROMOTED]`
* **Date Added**: 2026-05-06

### [IMP-SEC-00002] — Telemetry Excision Manifest
* **Tracking ID**: `IMP-SEC-00002`
* **Source**: `text_editor_audit.md`
* **Target Spoke**: `L2-Constitution/DATA_SOVEREIGNTY_GUIDELINES.md`
* **Gap Identified**: Telemetry hooks/Identity data bleed to external diagnostic channels.
* **Proposed Rule**: **Rule DS.1 (Telemetry Excise)** - All build processes MUST explicitly strip known telemetry hooks from the production manifest.
* **Implementation Roadmap**: Implement build-time AST scrubbers to remove telemetry imports.
* **Source Error**: N/A
* **Status**: `[PROMOTED]`
* **Date Added**: 2026-05-06

### [IMP-SEC-00003] — Token Identity Binding
* **Tracking ID**: `IMP-SEC-00003`
* **Source**: `text_editor_audit.md`
* **Target Spoke**: `L2-Constitution/DATA_SOVEREIGNTY_GUIDELINES.md`
* **Gap Identified**: Session hijack vulnerability on plain token storage.
* **Proposed Rule**: **Rule DS.2 (Token Identity Binding)** - All identity hooks MUST be replaced with hardware-locked tokens.
* **Implementation Roadmap**: Bind authorization cookies to device hardware UUIDs.
* **Source Error**: N/A
* **Status**: `[PROMOTED]`
* **Date Added**: 2026-05-06

### [IMP-SEC-00004] — Agent Credential Vaulting
* **Tracking ID**: `IMP-SEC-00004`
* **Source**: `agent_runtime_audit.md`
* **Target Spoke**: `L2-Constitution/LEGAL_SECURITY.md`
* **Gap Identified**: Plaintext storage of local credentials.
* **Proposed Rule**: **Rule LS.15 (Agent Auth)** - All local agent credential stores MUST be wrapped in secure AES-256-GCM encrypted storage.
* **Implementation Roadmap**: Encrypt the credentials store using physical biometric-derived key.
* **Source Error**: N/A
* **Status**: `[PROMOTED]`
* **Date Added**: 2026-05-06
