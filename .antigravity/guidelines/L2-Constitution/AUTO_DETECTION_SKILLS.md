# 🤖 AUTO-DETECTION & SKILL INTEGRATION — Core

**Version**: v0.0.0 (Post-Audit Merger)
**Classification**: ENTERPRISE+++ | Sovereign Constitution
**Created**: 2026-04-15
**Purpose**: Define rules that enable AI agents and skills to auto-detect guideline requirements and self-enforce compliance without manual instruction every time.

---

## 1. Purpose

Currently, every guideline rule must be manually invoked or referenced. This document establishes a **Constitutional Auto-Detection Framework** that allows AI agents, skills, and tooling to automatically:

1. Detect what type of operation is being performed
2. Look up applicable guideline rules
3. Apply those rules without being told
4. Log compliance actions to AUDIT

> [!IMPORTANT]
> This document turns our guidelines from "documents humans read" into "policies machines enforce."

---

## 2. Operation Classification — Auto-Detection Triggers

### 2.1 Data Operation Triggers

| Trigger Pattern | Auto-Detected As | Guidelines Auto-Applied |
|:---|:---|:---|
| Any function writing to `contacts.db` | [value] | [value] |
| Any function reading PII fields | [value] | [value] |
| Any function deleting T0/T1 data | [value] | [value] |
| Data export to file | [value] | [value] |
| Data crossing network boundary | [value] | [value] |

### 2.2 AI Operation Triggers

| Trigger Pattern | Auto-Detected As | Guidelines Auto-Applied |
|:---|:---|:---|
| Prompt sent to ANY LLM | [value] | [value] |
| AI response received | [value] | [value] |
| New persona activated | [value] | [value] |
| Agent-to-agent message | [value] | [value] |
| Model loaded into memory | [value] | [value] |

### 2.3 Network Operation Triggers

| Trigger Pattern | Auto-Detected As | Guidelines Auto-Applied |
|:---|:---|:---|
| Outbound HTTP/HTTPS request | [value] | [value] |
| DNS resolution | [value] | [value] |
| New process binding to port | [value] | [value] |
| WebSocket connection | [value] | [value] |

### 2.4 Security Operation Triggers

| Trigger Pattern | Auto-Detected As | Guidelines Auto-Applied |
|:---|:---|:---|
| Authentication attempt | [value] | [value] |
| Permission elevation | [value] | [value] |
| New dependency installed | [value] | [value] |
| Encryption key operation | [value] | [value] |
| Incident detected | [value] | [value] |

---

## 3. Auto-Enforcement Engine — `core-constitutional-engine`

### 3.1 Architecture

```
┌───────────────────────────────────────────────────┐
│                ANY CORE COMPONENT                 │
│  (app, sidecar, agent, skill, container)           │
│                                                    │
│  operation() ──► core-constitutional-engine.check()│
│                        │                            │
│                        ▼                            │
│              ┌───────────────────┐                 │
│              │  Rule Lookup      │                 │
│              │  (operation type  │                 │
│              │   → guideline     │                 │
│              │   → rules[])      │                 │
│              └────────│──────────┘                 │
│                       │                            │
│              ┌────────▼──────────┐                 │
│              │  Auto-Enforce     │                 │
│              │  1. PII redact    │                 │
│              │  2. Encrypt       │                 │
│              │  3. Log to AUDIT   │                 │
│              │  4. Ring check    │                 │
│              │  5. Consent check │                 │
│              └────────┬──────────┘                 │
│                       │                            │
│              ┌────────▼──────────┐                 │
│              │  RESULT           │                 │
│              │  ✅ ALLOWED       │                 │
│              │  ❌ BLOCKED       │                 │
│              │  ⚠️ WARN + LOG    │                 │
│              └───────────────────┘                 │
└───────────────────────────────────────────────────┘
```

### 3.2 Rule Lookup Table (Machine-Readable)

```yaml
# ~/.core/config/constitutional-rules.yaml
# This file is the machine-readable version of our guidelines

rules:
  DATA_WRITE_PII:
    pre_actions:
      - action: classify
        engine: core-data-classifier
        assign: [tier, pii_flag, biometric_flag]
      - action: encrypt
        engine: sqlcipher
        required_for: [T0, T1, T2]
      - action: consent_check
        engine: core-consent-manager
        required_for: [T1]
    post_actions:
      - action: log
        engine: audit
        fields: [data_type, classification, operation, timestamp]

  AI_PROMPT:
    pre_actions:
      - action: pii_redact
        engine: pii-redactor
        mode: aggressive
      - action: sign_prompt
        engine: core-cpc
        verify: signed_hash
    post_actions:
      - action: log
        engine: audit
        fields: [provider, persona, tokens, latency_ms]
      - action: pii_scrub_response
        engine: pii-redactor
        mode: standard

  NET_OUTBOUND:
    pre_actions:
      - action: ring_check
        engine: process-firewall
        block_if: [ring-0, ring-1]  # Ring 0/1 = NO network
      - action: vpn_check
        engine: secure-vpn
        required_for: [ring-2, ring-3]
      - action: sanitize_headers
        engine: core-proxy
        strip: [Referer, X-Forwarded-For, Sec-CH-UA]
    post_actions:
      - action: log
        engine: audit
        fields: [destination, ring, vpn_status, bytes]

  SEC_SUPPLY_CHAIN:
    pre_actions:
      - action: mirror_check
        engine: core-mirror
        block_if: direct_registry
      - action: vulnerability_scan
        engine: [npm-audit, pip-audit, trivy]
        block_if: [HIGH, CRITICAL]
      - action: yara_scan
        engine: yara
        rules: supply-chain-backdoors.yar
    post_actions:
      - action: sbom_generate
        engine: cyclonedx
      - action: lockfile_integrity
        engine: core-lockfile-verify
        check_against: audit_hash
      - action: log
        engine: audit
        fields: [package, version, risk_score, scan_result]
```

### 3.3 Skill Integration

For AI skills/personas to auto-detect and apply rules:

```typescript
// EVERY skill wrapper includes this
import { constitutionalCheck } from '@core/constitutional-engine';

async function executeSkill(skillName: string, params: any) {
  // Auto-detect operation type from skill metadata
  const operationType = detectOperationType(skillName, params);
  
  // Run constitutional pre-checks
  const preResult = await constitutionalCheck.pre(operationType, params);
  if (preResult.blocked) {
    await audit.log('SKILL_BLOCKED', { skillName, reason: preResult.reason });
    return { error: preResult.reason, blocked: true };
  }
  
  // Execute the actual skill
  const result = await skill.execute(params);
  
  // Run constitutional post-checks
  await constitutionalCheck.post(operationType, result);
  
  return result;
}
```

---

## 4. Guideline-to-Skill Mapping

### 4.1 Skills That Auto-Enforce Guidelines

| Skill Name | Auto-Enforces | Guideline Source |
|:---|:---|:---|
| `[skill-name]` | [value] | [value] |

### 4.2 How to Add New Auto-Detection Rules

When creating a new guideline rule:

1. Add the rule to the relevant guideline document (human-readable)
2. Add a corresponding entry to `constitutional-rules.yaml` (machine-readable)
3. Map the rule to a trigger pattern in §2 above
4. Implement the enforcement in the relevant `core-*` skill
5. Add AUDIT logging for compliance verification
6. Test via Extinction Matrix

---

## 5. Persona Auto-Awareness

### 5.1 What Each Persona Auto-Checks

When invoked, each AI persona AUTOMATICALLY references these guidelines without needing to be told:

| Persona | Auto-Checks On Every Invocation |
|:---|:---|
| **Matrix** | [value] |
| **Scribe** | [value] |
| **Glitch** | [value] |
| **Forge** | [value] |
| **Lens** | [value] |
| **Core** | [value] |
| **Vision** | [value] |
| **Sentry** | [value] |
| **Weaver** | [value] |
| **Shadow** | [value] |

### 5.2 How This Works in Practice

```
User: "Add a new contact enrichment feature"

→ Architect auto-detects:
  - DATA operation (DATA_SOVEREIGNTY: T1/T2 classification needed)
  - NETWORK operation (NETWORK_SECURITY: VPN routing, Ring-2)
  - OSINT operation (OSINT_GUIDELINES: consent required, PII scrubbing)
  - AI operation (AI_GUIDELINES: PII redaction on OSINT results)
  - SUPPLY_CHAIN impact (any new dependencies?)
  
→ Blueprint AUTOMATICALLY includes:
  - Data classification section (from DATA_SOVEREIGNTY auto-detect)
  - Network perimeter section (from NETWORK_SECURITY auto-detect)
  - Consent flow (from OSINT_GUIDELINES auto-detect)
  - PII redaction pipeline (from AI_GUIDELINES auto-detect)
  - Dependency impact (from SUPPLY_CHAIN auto-detect)

→ User does NOT need to say:
  "make sure you check PII" or "remember to add VPN routing"
  — it happens automatically because constitutional-engine detected the operation types.
```

---

## 6. Integration with Sovereign Guidelines Index

### 6.1 Complete Guidelines Index (for auto-reference)

```yaml
# All guideline files — auto-loaded by constitutional engine
guidelines:
  core:
    - Sovereign Guidelines              # Master constitution, Extinction Matrix, SHS
    - AI_GUIDELINES.md             # C.L.A.W., AATP, CPC, PII middleware
    - LEGAL_SECURITY.md            # DPDP, crypto-shredding, breach response
    - INFRASTRUCTURE_GUIDELINES.md # Sidecars, containers, network, backup
  
  security:
    - NETWORK_SECURITY_GUIDELINES.md    # Perimeter, DNS, VPN, firewall, TLS
    - SUPPLY_CHAIN_GUIDELINES.md        # SBOM, mirrors, model chain, risk scoring
    - INCIDENT_RESPONSE_GUIDELINES.md   # P0-P4, detection, containment, forensics
  
  data:
    - DATA_SOVEREIGNTY_GUIDELINES.md    # T0-T4, residency, consent, erasure
    - DATA_COLLECTION_STRATEGY.md       # Taxonomy, collection rules, processing
  
  domain:
    - MESSAGING_GUIDELINES.md           # Attack vectors, E2E, channels
    - OSINT_GUIDELINES.md               # Anonymization, legal, PII scrubbing
    - FINANCE_GUIDELINES.md             # Cost model, budgeting, insurance
  
  operations:
    - REPOSITORY_INTEGRATION_STRATEGY.md  # Tier A/B/C/D, licensing, maintenance
    - AUTO_DETECTION_SKILLS.md            # This file — auto-enforcement rules
  
  personas:
    active:
      - personas/active/matrix.md       # Architecture & Design
      - personas/active/glitch.md       # Adversarial Testing
      - personas/active/lens.md         # Feasibility Scoring & Visualization
      - personas/active/core.md         # Synthesis & Orchestration
      - personas/active/forge.md        # Execution (Code Only)
      - personas/active/scribe.md       # Audit & Compliance
      - personas/active/vision.md       # UI/UX Validation
      - personas/active/sentry.md       # Security Operations
      - personas/active/weaver.md       # Communications & Messaging
      - personas/active/shadow.md       # Stealth & Anonymization
```

---

## Release Checklist — Auto-Detection

- [ ] All operation triggers defined in §2
- [ ] `constitutional-rules.yaml` contains machine-readable rules for all triggers
- [ ] All `core-*` skills implement their enforcement logic
- [ ] AUDIT logging configured for all auto-enforced rules
- [ ] Persona auto-awareness verified (each persona references correct guidelines)
- [ ] New guideline rules have corresponding machine-readable entries
- [ ] Auto-detection tested via Extinction Matrix scenarios
- [ ] Release passed **20-Phase Extinction Matrix v0.0.0**

---
*Constitution v0.0.0 — Auto-Detection & Skill Integration Updated 2026-04-29 — Post-Audit Merger Complete*