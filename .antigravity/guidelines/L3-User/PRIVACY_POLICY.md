# 🔒 PRIVACY POLICY — Platform

**Layer**: L3 — User-Facing | **Version**: v0.0.0
**Classification**: ENTERPRISE+++ | Sovereign-Certified
**Effective Date**: [TO BE SET ON LAUNCH]
**Last Updated**: 2026-04-29
**Compliance**: DPDP Act 2023 (India) | GDPR-aligned | CCPA-aligned

---

## 1. Our Privacy Commitment

> [!IMPORTANT]
> **The Platform is built on a fundamental principle: Your data belongs to you. We don't collect it, we don't sell it, we don't monetize it.**

This Privacy Policy explains what data the Platform handles, how it's protected, and what rights you have. We've designed this to be readable by humans, not just lawyers.

---

## 2. Data Controller & Processor

| Role | Entity |
|:---|:---|
| **Data Controller** | You (the User) |
| **Data Processor** | The Platform software running on your device |
| **Data Sub-Processor** | None — no third parties process your data by default |

Unlike most platforms, **you are the data controller**. The Platform is a tool that processes data on your behalf, on your device.

---

## 3. Data We Collect

### 3.1 Data We Collect About You

| Data Type | Collected? | Purpose | Storage |
|:---|:---:|:---|:---|
| Name / Email (account) | ✅ Minimal | Account identification | On-device, encrypted |
| Usage analytics | ❌ **Never** | — | — |
| Crash reports | ❌ **Never** | — | — |
| Behavioral telemetry | ❌ **Never** | — | — |
| Keystroke / input data | ❌ **Never** | — | — |
| Location data | ❌ **Never** | — | — |
| Device fingerprint | ❌ **Never** | — | — |
| Advertising ID | ❌ **Never** | — | — |

### 3.2 Data You Create in the Platform

| Data Type | Controller | Storage | Encryption |
|:---|:---|:---|:---|
| Contact records | You | On-device | AES-256-GCM |
| Enrichment data | You | On-device | AES-256-GCM |
| Notes & tags | You | On-device | AES-256-GCM |
| AI-generated insights | You | On-device | AES-256-GCM |
| Relationship maps | You | On-device | AES-256-GCM |
| Imported data (CSV, vCard) | You | On-device | AES-256-GCM |

### 3.3 Data Collected from Public Sources (OSINT)

When you use the contact enrichment feature, the Platform may collect **publicly available** information from the internet. This includes:

- Public social media profiles (name, bio, profile photo)
- Public business directories
- Public professional networks
- Public domain registration records
- Public government registries (where legally accessible)

**Rules governing OSINT collection:**
- Only **publicly accessible** information is collected
- **No private data** is scraped, purchased, or accessed without authorization
- Users must have a **legitimate purpose** for collection
- Data subjects' rights are respected (see Section 6)
- **Minors' data** (under 18) is **never collected** — automated age detection blocks this

---

## 4. How We Protect Your Data

### 4.1 Encryption Architecture

```
┌─────────────────────────────────────┐
│          AT REST                     │
│  SQLCipher (AES-256-GCM)           │
│  Key derived from user passphrase  │
│  PBKDF2 with 600,000 iterations   │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│          IN TRANSIT                  │
│  TLS 1.3 (device-to-device sync)   │
│  Ed25519 signed IPC messages       │
│  No external server transit        │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│          IN USE                      │
│  Memory-mapped with guard pages    │
│  Secure enclave for key material   │
│  Zero-copy processing where possible│
└─────────────────────────────────────┘
```

### 4.2 Security Measures

| Measure | Implementation |
|:---|:---|
| **Encryption at rest** | SQLCipher with AES-256-GCM |
| **Encryption in transit** | TLS 1.3 for sync, Ed25519 for IPC |
| **Key derivation** | PBKDF2 (600,000 iterations) |
| **Key storage** | OS-level secure enclave / keychain |
| **Key rotation** | Automatic, zero-downtime every 90 days |
| **Access control** | Biometric + passphrase authentication |
| **Integrity verification** | Merkle-diff checksums on all data stores |
| **Model integrity** | SHA-256 verification on every AI model load |

### 4.3 What We Cannot Protect Against

- Physical device theft (mitigated by encryption + remote wipe capability)
- User sharing their passphrase with others
- Screenshots or screen recordings taken by the User
- Operating system-level compromises

---

## 5. Data Sharing & Third Parties

### 5.1 We Do NOT Share Your Data

| Recipient | Shared? | Notes |
|:---|:---:|:---|
| Advertisers | ❌ **Never** | We have no advertising model |
| Data brokers | ❌ **Never** | Fundamental violation of our principles |
| Analytics services | ❌ **Never** | No telemetry = nothing to share |
| AI training providers | ❌ **Never** | Models run locally in inference mode |
| Government agencies | ⚠️ Only with valid court order | See Section 5.2 |
| Business partners | ❌ **Never** | No partnerships involve user data |

### 5.2 Legal Disclosure

We will disclose User data **only** when:
1. Required by a **valid court order** or legal process under applicable Indian law
2. Necessary to prevent **imminent physical harm** to any person
3. Required to protect the **legal rights** of the Company

In any such case:
- Users will be **notified** unless legally prohibited from doing so
- Only the **minimum necessary data** will be disclosed
- Disclosure will be **documented** in the Company's transparency report

### 5.3 Optional AI Fallback Providers

If the User **explicitly enables** a cloud AI fallback:
- Data sent to the provider is **minimized** (only the specific query, never full context)
- Provider outputs are **scrubbed** of watermarks and tracking signatures
- The fallback can be **disabled at any time**
- Users are informed **which provider** is being used and **what data** is sent

---

## 6. Your Rights

### 6.1 Under the DPDP Act 2023 (India)

| Right | Description | How to Exercise |
|:---|:---|:---|
| **Right to Access** | View all data the Platform holds about you | Settings → Data → Export All |
| **Right to Correction** | Correct inaccurate personal data | Edit directly in the Platform |
| **Right to Erasure** | Permanently delete all your data | Settings → Data → Delete All (crypto-shred) |
| **Right to Portability** | Export data in standard formats | Settings → Data → Export (JSON/CSV/vCard) |
| **Right to Withdraw Consent** | Revoke any previously given consent | Settings → Privacy → Manage Consent |
| **Right to Grievance Redressal** | File complaints about data handling | Contact support or Data Protection Officer |
| **Right to Nominate** | Nominate a person to exercise rights on your behalf | Settings → Account → Nominee |

### 6.2 Additional Rights (GDPR-Aligned)

For users in jurisdictions with GDPR-equivalent protections:

| Right | Supported |
|:---|:---:|
| Right to be Forgotten | ✅ |
| Right to Restrict Processing | ✅ |
| Right to Object | ✅ |
| Right to Not Be Subject to Automated Decision-Making | ✅ |
| Right to Lodge Complaint with Supervisory Authority | ✅ |

### 6.3 Response Times

| Request Type | Response Time |
|:---|:---|
| Data export | Immediate (self-service) |
| Data deletion | Immediate (self-service) |
| Consent withdrawal | Immediate (self-service) |
| Formal grievance | Within 72 hours |
| Complex requests | Within 30 days |

---

## 7. Children's Privacy

> [!CAUTION]
> **The Platform is NOT intended for use by individuals under 18 years of age.**

- We do not knowingly collect personal data from minors
- The OSINT enrichment engine includes **automated age detection** that blocks collection of data appearing to belong to minors
- If we discover that minor data has been collected, it will be **immediately and permanently deleted**
- Parents or guardians who believe their child's data has been collected may contact us for immediate removal

---

## 8. Data Retention

| Data Category | Retention Period | Deletion Method |
|:---|:---|:---|
| Account credentials | Until account deletion | Crypto-shred |
| Contact data | Until User deletes | Crypto-shred |
| Enrichment cache | 90 days (refreshable) | Automatic purge |
| AI model cache | Until model update | Overwrite |
| Sync state | Until sync complete | Automatic purge |
| Backup copies | Per User-configured retention | Crypto-shred |

**After deletion**: All encrypted data is destroyed by shredding the encryption key. Recovery is mathematically impossible.

---

## 9. International Data Transfers

- **Primary storage**: User's device (India or User's jurisdiction)
- **Cross-border transfers**: Only if User syncs between devices in different jurisdictions
- **Adequacy**: No assessment needed — data never leaves User-controlled devices
- **Standard Contractual Clauses**: Not applicable — no third-party processors

---

## 10. Cookie & Tracking Policy

| Technology | Used? | Purpose |
|:---|:---:|:---|
| Cookies | ❌ | Not a web application |
| Web beacons | ❌ | Not applicable |
| Pixel trackers | ❌ | Not applicable |
| Device fingerprinting | ❌ | Explicitly prohibited |
| Session recording | ❌ | Explicitly prohibited |

---

## 11. Changes to This Policy

- Material changes will be communicated **30 days** before taking effect
- Users will be notified via **in-app notification**
- Previous versions of this policy are maintained in version history
- Continued use after the effective date constitutes acceptance

---

## 12. Data Protection Officer

| | |
|:---|:---|
| **Name** | [DPO NAME] |
| **Email** | [DPO EMAIL] |
| **Response Time** | Within 72 hours |
| **Authority** | Empowered to investigate and resolve data protection concerns |

---

## 13. Grievance Redressal

Under the DPDP Act 2023, Users have the right to file grievances:

1. **Internal**: Contact the Data Protection Officer (Section 12)
2. **External**: File a complaint with the **Data Protection Board of India**
3. **Timeline**: Internal grievances addressed within **30 days**

---
*Platform — Privacy Policy v0.0.0 — Layer 3 — User-Facing*
*Created: 2026-04-29 | Next Review: 2026-07-29 (Quarterly)*