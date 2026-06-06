# 🏛️ DATA SOVEREIGNTY GUIDELINES — Core

**Version**: v0.0.0 (Post-Audit Merger)
**Classification**: ENTERPRISE+++ | Sovereign Constitution
**Created**: 2026-04-15 | **Updated**: 2026-04-22
**Post-Audit Status**: Forensic improvements from Batch 1-5 audits merged

---

## 1. Purpose

This guideline ensures that ALL data within the Core ecosystem — personal, operational, investigative, and generated — remains under sovereign control. Data sovereignty means: the user (Data Principal) has full, verifiable control over where their data resides, how it's processed, who can access it, and when it's destroyed.

> [!IMPORTANT]
> Data sovereignty is NOT optional. It is a constitutional requirement. Every data operation MUST comply with this guideline.

---

## 2. Data Classification Framework

### 2.1 Classification Tiers

| Tier | Classification | Examples | Storage Rule | Encryption | TTL |
|:---|:---|:---|:---|:---|:---|
| **T0 — Sovereign** | [value] | [value] | [value] | [value] | [value] |
| **T1 — Critical** | [value] | [value] | [value] | [value] | [value] |
| **T2 — Sensitive** | [value] | [value] | [value] | [value] | [value] |
| **T3 — Internal** | [value] | [value] | [value] | [value] | [value] |
| **T4 — Public** | [value] | [value] | [value] | [value] | [value] |

### 2.2 Auto-Classification

- **Rule**: ALL data entering the Core system MUST be auto-classified by `core-classifier` before storage.
- **Rule**: Classification is based on content analysis (PII patterns, sensitivity keywords) + context (source tool, destination).
- **Rule**: Unknown/unclassifiable data defaults to **T2 — Sensitive** (conservative default).
- **Rule**: Classification can be manually upgraded (T4→T1) but NEVER downgraded without Council approval.

---

## 3. Data Residency Requirements

### 3.1 Primary Residency

- **Rule**: ALL Core data MUST reside on the sovereign device (user's local machine).
- **Rule**: Cloud storage (Firebase, Google Drive, etc.) is permitted ONLY for encrypted backups and sync.
- **Rule**: Cloud region MUST be `asia-south1` (Mumbai) for all India-based data principals.

### 3.2 Residency Enforcement

| Data Type | Permitted Locations | Prohibited Locations |
|:---|:---|:---|
| T0 (Sovereign keys) | [value] | [value] |
| T1 (PII) | [value] | [value] |
| T2 (Reports) | [value] | [value] |
| T3 (Logs) | [value] | [value] |
| T4 (Public) | [value] | [value] |

### 3.3 Cross-Border Transfer Rules

| Destination | T0 | T1 | T2 | T3 | T4 |
|:---|:---:|:---:|:---:|:---:|:---:|
| India (domestic) | [value] | [value] | [value] | [value] | [value] |
| EU/EEA | [value] | [value] | [value] | [value] | [value] |
| USA | [value] | [value] | [value] | [value] | [value] |
| Other | [value] | [value] | [value] | [value] | [value] |

- **Rule**: `process-firewall` enforces cross-border rules by geo-tagging all outbound connections.
- **Rule**: Transfer attempts to blocked destinations logged to AUDIT as `DATA_RESIDENCY_VIOLATION`.

---

## 4. Data Lifecycle Management

### 4.1 Lifecycle Stages

```
Collection → Classification → Encryption → Storage → Access → Processing → Retention → Destruction
```

### 4.2 Collection Rules

- **Rule**: Data collection MUST have a documented purpose (logged to AUDIT).
- **Rule**: Only MINIMUM necessary data collected (data minimization per DPDP Act).
- **Rule**: Collection event logged: `{data_type, classification, purpose, consent_status, timestamp}`.

### 4.3 Encryption Standards

| At Rest | In Transit | In Processing |
|:---|:---|:---|
| AES-256-GCM (via SQLCipher for DBs) | [value] | [value] |
| PBKDF2 key derivation (600K iterations) | [value] | [value] |
| Hardware-bound keys where available | [value] | [value] |

### 4.4 Retention Policy

| Data Type | Default Retention | Override Permitted | Destruction Method |
|:---|:---|:---|:---|
| Contacts | [value] | [value] | [value] |
| Messages | [value] | [value] | [value] |
| AI conversations | [value] | [value] | [value] |
| OSINT reports | [value] | [value] | [value] |
| Audit logs (AUDIT) | [value] | [value] | [value] |
| Voice recordings | [value] | [value] | [value] |
| Biometric data | [value] | [value] | [value] |
| Backups | [value] | [value] | [value] |

### 4.5 Destruction Verification

- **Rule**: ALL data destruction MUST follow the 3-pass crypto-shredding protocol (see LEGAL_SECURITY §Crypto-Shredding).
- **Rule**: Destruction events logged to AUDIT: `{data_id, type, classification, destruction_method, verified}`.
- **Rule**: Ghost State scan runs automatically after any T0/T1 data destruction to verify zero residual PII.

---

## 5. Access Control

### 5.1 Data Access Matrix

| Accessor | T0 | T1 | T2 | T3 | T4 |
|:---|:---:|:---:|:---:|:---:|:---:|
| User (Physical Gate) | [value] | [value] | [value] | [value] | [value] |
| Ring-1 Agents (Local) | [value] | [value] | [value] | [value] | [value] |
| Ring-2 Agents (Web) | [value] | [value] | [value] | [value] | [value] |
| Ring-3 Agents (Admin) | [value] | [value] | [value] | [value] | [value] |
| External APIs | [value] | [value] | [value] | [value] | [value] |

### 5.2 Access Logging

- **Rule**: EVERY data access event for T0-T2 data is logged to AUDIT.
- **Rule**: Log format: `{data_id, classification, accessor_id, access_type, timestamp, duration_ms}`.
- **Rule**: Anomalous access patterns (frequency, time-of-day, bulk access) trigger `ACCESS_ANOMALY_ALERT`.

---

## 6. Consent Management

### 6.1 Consent Records

- **Rule**: ALL PII processing MUST have an associated consent record in AUDIT.
- **Rule**: Consent record schema:

```json
{
  "consent_id": "uuid-v7",
  "data_principal": "user_id",
  "purpose": "[value]",
  "data_types": ["name", "phone", "email"],
  "granted_at": "[value]",
  "expires_at": "[value]",
  "revocable": true,
  "source": "[value]",
  "version": "[value]"
}
```

### 6.2 Consent Lifecycle

- **Rule**: Consent MUST be re-confirmed every 90 days for biometric data.
- **Rule**: Consent MUST be re-confirmed when purpose changes (new feature using existing data).
- **Rule**: Consent revocation → immediate crypto-shredding of associated data (within 72 hours per DPDP Act).
- **Rule**: Consent withdrawal MUST NOT affect previously processed data where legal basis exists.

---

## 7. Data Portability

### 7.1 Export Formats

- **Rule**: User MUST be able to export ALL their data in standard, machine-readable formats.
- **Rule**: Supported export formats:

| Data Type | Export Format |
|:---|:---|
| Contacts | [value] |
| Messages | [value] |
| AI conversations | [value] |
| OSINT reports | [value] |
| Audit logs | [value] |
| Settings | [value] |

### 7.2 Export Process

- **Rule**: Data export requires Physical Gate authentication.
- **Rule**: Export MUST include all data associated with the requesting data principal.
- **Rule**: Export files MUST be encrypted with a user-chosen password (PBKDF2 + AES-256-GCM).
- **Rule**: Export event logged to AUDIT: `{export_id, data_types, format, size_bytes, timestamp}`.
- **Rule**: Export MUST be available within 72 hours of request (DPDP Act requirement).

---

## 8. Right to Erasure (Right to be Forgotten)

### 8.1 Erasure Scope

- **Rule**: Upon erasure request, ALL data associated with the data principal MUST be destroyed.
- **Rule**: Erasure includes: primary storage, backups, caches, logs, AUDIT entries, derived data.
- **Rule**: Exception: data required for legal compliance (audit trail) MAY be retained but MUST be anonymized.

### 8.2 Erasure Verification

```bash
$ core-erasure --verify --principal user_123

Scanning primary storage... 0 records found ✅
Scanning backups... 0 records found ✅
Scanning cache... 0 records found ✅
Scanning AUDIT... 3 anonymized records (legal retention) ⚠️
Ghost State scan... PASS ✅

ERASURE VERIFICATION: COMPLETE
```

- **Rule**: Erasure MUST be completed within 72 hours of request.
- **Rule**: Erasure verification logged to AUDIT: `{erasure_id, principal, records_destroyed, exceptions, verified}`.

---

## Release Checklist — Data Sovereignty

- [ ] All data stores classified (T0-T4)
- [ ] Auto-classification engine configured and tested
- [ ] Encryption at rest verified for all T0-T2 data
- [ ] Data residency enforcement verified (process-firewall geo-tagging)
- [ ] Cross-border transfer rules enforced
- [ ] Retention policies configured with auto-purge
- [ ] Consent management system functional
- [ ] Data export tested for all data types
- [ ] Right to erasure flow verified
- [ ] Ghost State scan passes after erasure
- [ ] Release successfully passed the **20-Phase Extinction Matrix v0.0.0**

---

---

## 9. Forensic-Derived Sovereignty Rules (Post-Audit Promotions)

> [!IMPORTANT]
> This section is reserved for data sovereignty rules promoted from audit logs and security assessments. Below is the structural template format for documenting promoted rules.

### Rule DS.[ID]: [Rule Name]
**Promoted:** `[Date]` | **Status:** `[ACTIVE/DRAFT]`

- **Rule**: `[Clear statement of the rule]`
- **Implementation**: `[Specific technical implementation instructions and requirements for developers and agents to follow]`

---

*Constitution v0.0.0 — Data Sovereignty — Template Format*