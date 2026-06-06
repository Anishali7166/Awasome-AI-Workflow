# SE §7 — Testing Strategy

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 7.1 Testing Pyramid

```
                    ┌───────────┐
                    │    E2E    │   ← 10% — Critical user flows only
                    │ Playwright│
                ┌───┴───────────┴───┐
                │   Integration     │   ← 20% — Cross-sidecar, IPC
                │   Custom Harness  │
            ┌───┴───────────────────┴───┐
            │       Unit Tests          │   ← 70% — Business logic, utils
            │  Vitest / cargo test /    │
            │        pytest             │
            └───────────────────────────┘
```

## 7.2 Coverage Requirements

| Scope | Minimum Coverage | Enforcement |
|:---|:---:|:---|
| New code (PR diff) | [value] | [value] |
| Overall project | [value] | [value] |
| Critical paths (crypto, auth, PII) | [value] | [value] |
| Sidecars (AI inference) | [value] | [value] |

## 7.3 Test Naming Convention

```typescript
// Pattern: should_expectedBehavior_when_condition
describe('EnrichmentService', () => {
  it('should_returnVerified_when_confidenceAbove85', () => { ... });
  it('should_blockEnrichment_when_contactIsMinor', () => { ... });
  it('should_throwRateLimitError_when_dailyLimitExceeded', () => { ... });
});
```

## 7.4 Extinction Matrix v0.0.0 — 20-Phase

> [!IMPORTANT]
> ALL 20 phases are MANDATORY before any release. Failure of ANY single phase = release BLOCKED.
> Evolved from 6-Phase (v1.0) → 10-Phase (v2.0) → 15-Phase (v0.0.0) → **20-Phase (v0.0.0)**.

Before any release, the full **20-Phase Extinction Matrix** must pass:

| Phase | Test | Attack Vector | Pass Criteria |
|:---:|:---|:---|:---|
| EX-01 | [value] | [value] | [value] |
| EX-02 | [value] | [value] | [value] |
| EX-03 | [value] | [value] | [value] |
| EX-04 | [value] | [value] | [value] |
| EX-05 | [value] | [value] | [value] |
| EX-06 | [value] | [value] | [value] |
| EX-07 | [value] | [value] | [value] |
| EX-08 | [value] | [value] | [value] |
| EX-09 | [value] | [value] | [value] |
| EX-10 | [value] | [value] | [value] |
| EX-11 | [value] | [value] | [value] |
| EX-12 | [value] | [value] | [value] |
| EX-13 | [value] | [value] | [value] |
| EX-14 | [value] | [value] | [value] |
| EX-15 | [value] | [value] | [value] |
| EX-16 | [value] | [value] | [value] |
| EX-17 | [value] | [value] | [value] |
| EX-18 | [value] | [value] | [value] |
| EX-19 | [value] | [value] | [value] |
| EX-20 | [value] | [value] | [value] |
## 7.5 Day Zero & Automated Compliance Verification

### The "Day Zero" Extinction Test (Mandatory AI Simulation)
*   **Rule**: Before proposing any architecture or implementation plan, the agent/architect MUST internally simulate and run the plan through the **20-Phase Extinction Matrix** (see `EXTINCTION_MATRIX_PROTOCOL.md` for full protocol).
    *   **Implementation**: Run the proposed plan against the following 6 core Day Zero subset:
        1. **Latency:** Does it strictly adhere to 0ms UI perception?
        2. **Offline & Edge:** How does the UI degrade if the backend connection severes mid-write?
        3. **Race Conditions:** What happens when three clients push conflicting data atomically? (Must be resolved deterministically using Last-Write-Wins (LWW) Logical Clocks or CRDTs to prevent ghost-overwrites).
        4. **Ghost State:** Are local caches explicitly wiped on sign-out to guarantee absolute privacy?
        5. **Schema Corruption:** How does the DB read layer natively merge or reject malformed/outdated payloads from older app instances?
        6. **Hostile Quotas:** How does the application maintain state if strict incognito mode throws a persistent `SecurityError` or `QuotaExceededError` on Storage writes?
*   **Rule**: A plan MUST pass ALL 20 Extinction Matrix tests before it is approved.
    *   **Implementation**: Document simulations and verify results in the implementation plan before submission.

### Compliance CLI
*   **Rule**: A compliance CLI MUST be available for automated verification.
    *   **Implementation**: Execute the CLI via:
        ```bash
        $ compliance-audit --full
        ```

### Per-Phase Verification
*   **Rule**: Each phase MUST pass its designated subset of the 20-Phase Matrix before the next phase begins.
    *   **Implementation**: Commit phase verification results to version control as evidence artifacts.

### Scheduled Audits
*   **Rule**: The compliance CLI runs automatically every 24 hours.
    *   **Implementation**: Any PASS -> FAIL regression triggers `COMPLIANCE_REGRESSION_ALERT`.
*   **Rule**: Every 90 days, run a full re-audit of all repo integrations against latest upstream versions.
    *   **Implementation**: Results must be signed by the council and archived in local compliance vaults.

### Emergency Protocols

#### Lockdown Sequence
*   **Rule**: Security violations or manual triggers must automatically trigger Sovereign Lockdown (ESL).
    *   **Implementation**: 
        - Trigger: User presses emergency key combination.
        - Authentication: Physical Gate (Master Password confirmation).
        - Execution Sequence:
          1. Kill all non-essential and external-facing processes (SIGKILL, no graceful shutdown).
          2. Flush all RAM-resident secrets.
          3. Encrypt and seal audit logs with one-time key.
          4. Destroy all session keys in keyring.
          5. Disable all network interfaces.
          6. Write final "LOCKDOWN" entry to audit trail.
          7. Display: "LOCKDOWN ACTIVE — Resumption authorization required".

#### Recovery Protocol
*   **Rule**: System recovery must enforce physical gate and compliance verification.
    *   **Implementation**:
        - Requirements: Master Password + Trusted Device UUID + 15-minute mandatory cooldown.
        - Recovery re-initializes all agent session keys (old keys are permanently destroyed).
        - Post-recovery, system runs compliance audit before allowing any operations.

#### Panic Wipe (Irreversible)
*   **Rule**: Panic Wipe must perform absolute cryptographic destruction of all key material.
    *   **Implementation**:
        - Trigger: Five-times tap of emergency key.
        - Action: Cryptographic destruction of key -> all vault data becomes permanently unrecoverable.
        - This action CANNOT be undone. It exists solely for physical device seizure scenarios.
        - Panic Wipe must complete within 3 seconds regardless of vault size.

### Agentic Terminal Security
*   **Rule**: Terminal interfaces accessed by agents must enforce strict input and output sanitization to prevent escape sequences and shell injection.
    *   **Implementation**: All agent-generated command buffers must pass through a strict sanitization loop before execution, and outputs must be scrubbed of control codes.

---
*SE §7 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*