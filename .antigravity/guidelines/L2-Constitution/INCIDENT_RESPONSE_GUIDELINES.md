# 🚨 INCIDENT RESPONSE GUIDELINES — Core

**Version**: v0.0.0 (Post-Audit Merger)
**Classification**: ENTERPRISE+++ | Sovereign Constitution
**Created**: 2026-04-15

---

## 1. Purpose

This guideline defines the mandatory incident response procedures for ALL security events within the Core ecosystem. It ensures that every incident — from minor PII exposure to full system compromise — is handled with structured, auditable precision.

> [!IMPORTANT]
> This is the ONLY authoritative document for incident handling. All personas, agents, and operators MUST follow this procedure without deviation.

---

## 2. Incident Classification Matrix

| Severity | Code | Definition | Response Time | Escalation |
|:---|:---|:---|:---|:---|
| **P0 — Critical** | [value] | [value] | [value] | [value] |
| **P1 — High** | [value] | [value] | [value] | [value] |
| **P2 — Medium** | [value] | [value] | [value] | [value] |
| **P3 — Low** | [value] | [value] | [value] | [value] |
| **P4 — Informational** | [value] | [value] | [value] | [value] |

---

## 3. Detection Sources

### 3.1 Automated Detection

| Source | What It Detects | Alert Level |
|:---|:---|:---|
| `core-compliance-audit` | [value] | [value] |
| `core-pii-redact` | [value] | [value] |
| `process-firewall` | [value] | [value] |
| Honeypot Skills | [value] | [value] |
| AATP Verification | [value] | [value] |
| SHS Monitor | [value] | [value] |
| Replay Window | [value] | [value] |
| WAL Monitor | [value] | [value] |

### 3.2 Manual Detection

- User-reported suspicious behavior
- External vulnerability disclosure
- Third-party audit findings
- Platform notifications (e.g., messaging gateway revocation, API key compromise)

---

## 4. Response Procedure

### Phase 1: DETECT & CLASSIFY (< 5 minutes)

```
1. Receive alert from detection source
2. Classify severity (P0-P4) using matrix above
3. Log initial incident to AUDIT: {incident_id, severity, source, timestamp, description}
4. If P0: AUTO-TRIGGER Emergency Sovereign Lockdown (see L1-Developer/se/SE_TESTING.md §Emergency Protocols)
5. If P1: Notify sovereign (desktop notification + optional messaging notification)
```

### Phase 2: CONTAIN (< 15 minutes for P0/P1)

| Severity | Containment Action |
|:---|:---|
| P0 | [value] |
| P1 | [value] |
| P2 | [value] |
| P3-P4 | [value] |

**Evidence Preservation Rules**:
- **Rule**: NEVER destroy logs or modify state during containment.
- **Rule**: Take AUDIT snapshot BEFORE any containment action.
- **Rule**: Capture full process memory dump for P0/P1 incidents.

### Phase 3: INVESTIGATE (< 4 hours for P0/P1)

**Forensic Analysis Checklist**:
- [ ] Review AUDIT entries ±30 minutes around incident timestamp
- [ ] Check `process-firewall` logs for unauthorized connections
- [ ] Check `core-pii-redact` logs for failed redactions
- [ ] Review agent handover chain (SME provenance trail)
- [ ] Check vault integrity (all keys verified against hashes)
- [ ] Scan all storage layers for residual PII (Ghost State protocol)
- [ ] Review supply chain locks (any modified `core-lock.json`?)

**Root Cause Categories**:

| Category | Example | Remediation Path |
|:---|:---|:---|
| **Configuration** | [value] | [value] |
| **Software** | [value] | [value] |
| **Agent/AI** | [value] | [value] |
| **Human** | [value] | [value] |
| **Infrastructure** | [value] | [value] |
| **Supply Chain** | [value] | [value] |

### Phase 4: REMEDIATE (timeline varies by severity)

- **Rule**: Fix MUST be deployed with a corresponding Extinction Matrix test proving the fix works.
- **Rule**: All remediation changes MUST be reviewed by at least the Sentry persona before deployment.
- **Rule**: Feature flags MUST be used for any remediation that changes user-facing behavior.

### Phase 5: VERIFY (< 24 hours post-remediation)

```bash
# Run targeted compliance audit
$ core-compliance-audit --incident {incident_id}

# Verify Ghost State (no residual PII)
$ core-compliance-audit --test ghost-state

# Verify network isolation
$ core-compliance-audit --test network-perimeter

# Full sovereignty check
$ core-compliance-audit --full
```

- **Rule**: Incident is NOT closed until `core-compliance-audit` returns `ALL PASS`.

### Phase 6: POST-INCIDENT REVIEW (< 14 days)

**Post-Incident Report Template**:

```markdown
# Incident Report: {incident_id}

## Summary
- **Severity**: P{X}
- **Detection time**: {timestamp}
- **Containment time**: {timestamp}
- **Resolution time**: {timestamp}
- **Total duration**: {X hours/minutes}

## Root Cause
{Detailed technical explanation}

## Impact Assessment
- Data affected: {description}
- Systems affected: {list}
- Users affected: {count}

## Timeline
{Minute-by-minute chronology}

## Remediation
{What was fixed and how}

## Lessons Learned
1. {What went well}
2. {What could be improved}
3. {Process changes needed}

## Guideline Updates
- {List of guideline sections updated as a result}
```

- **Rule**: Every P0/P1 incident MUST produce a Post-Incident Report.
- **Rule**: Report is signed by the Prism Council and archived in `vault/compliance/incidents/`.
- **Rule**: Guideline updates triggered by incidents MUST be implemented within 7 days.

---

## 5. Communication Protocol

### Internal Notifications

| Severity | Notification Channel | Recipient |
|:---|:---|:---|
| P0 | [value] | [value] |
| P1 | [value] | [value] |
| P2 | [value] | [value] |
| P3-P4 | [value] | [value] |

### External Notifications (DPDP Act)

- **P0/P1 with PII**: Data Protection Board notified within 72 hours (see LEGAL_SECURITY §Breach Response).
- **P0/P1 with PII**: Affected data principals notified within 72 hours.
- **Rule**: External notifications MUST be reviewed by legal counsel before dispatch.

---

## 6. Incident Response Metrics

Track and report these KPIs monthly:

| Metric | Target | Measurement |
|:---|:---|:---|
| Mean Time to Detect (MTTD) | [value] | [value] |
| Mean Time to Contain (MTTC) | [value] | [value] |
| Mean Time to Resolve (MTTR) | [value] | [value] |
| Incident Recurrence Rate | [value] | [value] |
| False Positive Rate | [value] | [value] |

---

## 7. Annual Tabletop Exercise

- **Rule**: Conduct a simulated P0 incident response exercise every 6 months.
- **Rule**: Exercise must cover: detection, ESL activation, forensic analysis, remediation, and recovery.
- **Rule**: Exercise results documented and used to update this guideline.
- **Rule**: All personas participate in the exercise through simulated handover protocol.

---

## Release Checklist — Incident Response

- [ ] All detection sources configured and tested
- [ ] AUDIT incident logging verified
- [ ] ESL trigger tested (non-destructive simulation)
- [ ] Communication channels verified
- [ ] Post-incident report template available
- [ ] Compliance audit CLI incident mode tested
- [ ] Quarterly tabletop exercise scheduled
- [ ] Release successfully passed the **20-Phase Extinction Matrix v0.0.0**

---
*Constitution v0.0.0 — Incident Response Guidelines — Template Format*