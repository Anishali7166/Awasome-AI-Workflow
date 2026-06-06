# CORE CM: FINANCE & MONETIZATION GUIDELINES (v1.0)
**Last Updated:** 2026-03-25
**Review Cycle:** Quarterly
**Applicable Laws:** Consumer Protection Act 2019, RBI Digital Lending Guidelines 2022, GST Act

---

## 1. PRICING ARCHITECTURE

### Tiered Model
| Tier | Price | Limits |
|------|-------|--------|
| **Free** | [value] | [value] |
| **Pro** | [value] | [value] |
| **Business** | [value] | [value] |

### Billing Rules
- **Rule**: All prices must be displayed in INR with GST included (MRP model).
- **Rule**: No hidden charges. The price on the checkout page is the final price.
- **Rule**: Free tier users must NEVER see a paywall for core contact management features.
- **Local-First Feature Gating (0ms UX)**: Feature access must be determined by a securely cached local state (SQLite/IndexedDB) synced from `userProfile.tier`. The UI must NEVER block rendering to wait for a network check of the subscription status.

---

## 2. PAYMENT INTEGRATION

### Preferred Stack
- **Gateway**: Payment Gateway A (UPI + Cards + Wallets).
- **Fallback**: Payment Gateway B (for international expansion).
- **Webhooks**: Payment status updates via `/api/payments/webhook`.

### Security
- **Rule**: Never store card details. Use tokenized payments via the gateway's hosted checkout.
- **Rule**: All payment API routes must use server-side validation. Never trust client-side payment status.
- **PCI Compliance**: The gateway handles PCI DSS; the platform only stores transaction IDs and status.

---

## 3. SUBSCRIPTION MANAGEMENT

### Lifecycle
```
FREE → TRIAL (14 days) → PRO/BUSINESS → EXPIRED → FREE (downgrade)
```

### Grace Period
- **Rule**: After payment failure, user gets a 7-day grace period before downgrade.
- **Implementation**: Show a warning banner during grace period.
- **Data**: Contact data is NEVER deleted on downgrade. Only features are restricted.

### Cancellation
- **Rule**: Users can cancel anytime. Subscription remains active until end of billing period.
- **Rule**: No "dark patterns" — cancel button must be easy to find in Settings.
- **DPDP Compliance (Right to Erasure)**: On cancellation, offer "Export All Data" and the "Nuke" (Delete All Data) option before downgrade. If they choose Nuke, all subscription payment metadata must be anonymized (retain transaction IDs for 7-year tax compliance, but shred PII).

---

## 4. COST TRACKING (INTERNAL)

### AI API Costs
- **Rule**: Track per-user AI costs to ensure profitability per tier.
- **Local-First AI Priority**: To aggressively minimize cloud AI costs, default to on-device C.L.A.W. agents (WASM/Local LLMs) wherever possible.
- **Metrics**: `[value]`, `[value]`, `[value]`.
- **Alert**: If monthly AI costs exceed 30% of tier revenue, trigger optimization review.

### Cloud Database Costs
- **Rule**: Monitor database reads/writes per user.
- **Optimization**: Enforce strict Local-First architecture (local DB as primary read layer) to dramatically reduce cloud read operations.
- **Budget Alert**: Set up cloud budget alerts at standard tiers.

---

## Sovereignty Infrastructure Cost Model

### Cost Attribution Matrix

| Component | Category | Monthly Estimate | Billing Model |
|:---|:---|:---|:---|
| **secure-dns** (Unbound) | [value] | [value] | [value] |
| **secure-vpn** (WireGuard) | [value] | [value] | [value] |
| **secure-proxy** (SearXNG) | [value] | [value] | [value] |
| **secure-tor** (Tor relay) | [value] | [value] | [value] |
| **Verdaccio** (npm mirror) | [value] | [value] | [value] |
| **devpi** (pip mirror) | [value] | [value] | [value] |
| **Sacrificial Containers** | [value] | [value] | [value] |
| **SQLCipher** (encrypted DB) | [value] | [value] | [value] |
| **AUDIT Backup** (USB) | [value] | [value] | [value] |
| **Trivy/Grype** (image scan) | [value] | [value] | [value] |
| **cosign** (signing) | [value] | [value] | [value] |

### AI Operations Cost Tracking

| Provider | Cost/1K Tokens (Input) | Cost/1K Tokens (Output) | Monthly Budget Cap |
|:---|:---|:---|:---|
| Local (ONNX/Local Model) | [value] | [value] | [value] |
| Cloud Provider A API | [value] | [value] | [value] |
| Cloud Provider B API | [value] | [value] | [value] |
| Static Fallback | [value] | [value] | [value] |

- **Rule**: AI cost tracked per-persona: `{persona, provider, tokens_in, tokens_out, cost_inr, timestamp}`.
- **Rule**: When any provider reaches 80% of monthly budget → auto-switch to local model.
- **Rule**: Monthly cost report generated automatically and logged to AUDIT.

## Compliance Audit Budgeting

### Audit Cost Categories

| Audit Type | Frequency | Estimated Cost | Budgeted |
|:---|:---|:---|:---|
| `core-compliance-audit --full` | [value] | [value] | [value] |
| Quarterly Sovereignty Review | [value] | [value] | [value] |
| External Penetration Test | [value] | [value] | [value] |
| DPDP Compliance Assessment | [value] | [value] | [value] |
| SBOM audit (vulnerability-scanners) | [value] | [value] | [value] |

- **Rule**: Annual compliance budget MUST be allocated: minimum ₹100,000 for external audits.
- **Rule**: Internal automated audits MUST NOT incur any per-run cost (all tools self-hosted).

## 5. INVOICING & TAX

### GST Rules
- **Rule**: Generate tax-compliant invoices for all paid subscriptions.
- **Implementation**: Use the payment gateway's invoice API or a dedicated invoicing service.
- **Fields**: Tax identifiers, SAC code, taxable amount, applicable taxes.

### Record Keeping
- **Rule**: Store all transaction records for the legally required period.
- **Implementation**: Transaction history stored in user profiles.

---

## 6. RELEASE CHECKLIST (FINANCE-SPECIFIC)
- [ ] Pricing page shows INR with GST included
- [ ] Free tier core features are not behind a paywall
- [ ] Cancel subscription & "Export All Data" buttons are easily accessible
- [ ] Payment webhook validates signatures server-side
- [ ] Grace period banner shows during failed payment window
- [ ] AI cost per user is tracked and within budget
- [ ] Local-First feature gating is implemented (0ms UI blocking on paywalls)
- [ ] Financial architecture changes successfully passed the **20-Phase Extinction Matrix v0.0.0**

---
*This document governs all monetization decisions. Any pricing changes require stakeholder review.*

---

## 7. OSINT Enrichment Cost Management

### Search API Pricing
- **Rate**: Standard Search API pricing.
- **Strategy**: Enrichments are a **Pro/Business tier feature**, never free.

### Per-Enrichment Metering
- **Rule**: Every enrichment API call is logged with cost attribution.
- **Implementation**: Enrichment costs table tracking timestamp, user, contact, API provider, cost, and cache status.
- **Caching**: Previously enriched data is cached. Cached responses cost $0.

### Tier-Based Limits
| Tier | Enrichments/Month | Cost Allocation |
|------|-------------------|----------------|
| Free | [value] | [value] |
| Pro | [value] | [value] |
| Business | [value] | [value] |
| Enterprise | [value] | [value] |

---

## 8. Sidecar Resource Cost Tracking

### Local Compute Monitoring
- **Rule**: Track CPU-hours, RAM-hours, and disk usage per sidecar per day.
- **Implementation**: `resource_metrics.sqlite` table: `{ date, sidecarId, cpu_hours, ram_mb_avg, disk_mb, inference_count }`.

### User Dashboard
- **Rule**: Settings → System → "Resource Usage" shows per-sidecar resource consumption graph (7-day rolling).
- **Alert**: If any sidecar exceeds 80% of allocated resources for >10 minutes, show amber warning. If >95%, auto-throttle.

### Energy Cost Estimation
- **Rule**: Estimate local energy cost for ONNX inference operations.
- **Implementation**: Track inference count × average inference duration × estimated watts. Display as "Estimated energy cost: ~₹X/month" in resource dashboard.

---

## 9. Channel-Specific Cost Allocation

### Per-Channel Cost Tracking
| Channel | Cost Model | Tracking |
|---------|-----------|----------|
| Messaging Platform A | [value] | [value] |
| Messaging Platform B | [value] | [value] |
| Messaging Platform C | [value] | [value] |
| SMS | [value] | [value] |
| Email | [value] | [value] |

### User Cost Visibility
- **Rule**: If a channel has per-message costs, show cost estimate before sending.
- **Implementation**: Message composer shows cost estimate badge for paid channels.

---

## 10. Model Inference Cost Tracking

### ONNX Inference Metering
- **Rule**: Track every OCR/ASR/NLP inference with execution time and resource consumption.
- **Implementation**: `inference_log.sqlite`: `{ timestamp, modelId, inputSize, durationMs, cpuPercent, result_quality }`.

### Cost Attribution
- **Rule**: Map inference costs to features for pricing decisions.
- **Implementation**:
    - OCR (card scan): ~50ms/inference → map to "Card Scanner" feature cost
    - ASR (voice transcription): ~200ms/sec audio → map to "Voice Notes" feature cost
    - NLP (enrichment): ~100ms/query → map to "OSINT" feature cost

---

## 11. UNAC Freemium Feature Matrix

### Feature Tier Allocation

| Feature | Free | Pro [value] | Business [value] | Enterprise |
|---------|------|-------------|------------------|------------|
| Contact Management (CRUD) | [value] | [value] | [value] | [value] |
| Deep-Link Connectors | [value] | [value] | [value] | [value] |
| Business Card Scanner | [value] | [value] | [value] | [value] |
| Duplicate Detection | [value] | [value] | [value] | [value] |
| Intelligence Hub | [value] | [value] | [value] | [value] |
| Unified Inbox | [value] | [value] | [value] | [value] |
| **OSINT Enrichment** | [value] | [value] | [value] | [value] |
| **Voice Transcription** | [value] | [value] | [value] | [value] |
| **Primary OCR Engine** | [value] | [value] | [value] | [value] |
| **RL Agent Training** | [value] | [value] | [value] | [value] |
| **Custom Workflows** | [value] | [value] | [value] | [value] |
| **Priority Support** | [value] | [value] | [value] | [value] |
| **SLA Guarantee** | [value] | [value] | [value] | [value] |

### Upgrade Prompt Rules
- **Rule**: Never block existing features suddenly. Show upgrade prompt as a gentle, dismissible banner at bottom of screen.
- **Rule**: Free tier must always be fully functional for core contact management (never cripple).
- **Rule**: Feature walls show a preview of what the feature looks like (glass blur + lock icon + "Unlock with Pro" CTA).

---

---

---

---

---
*Constitution v0.0.0 — Finance Updated 2026-04-29 — Post-Audit Merger Complete*

## 12. Legal Penalty & Liability Mitigation

## Insurance & Liability Framework

### Penalty Risk Matrix

| Violation | DPDP Penalty | Core Mitigation |
|:---|:---|:---|
| Failure to notify breach | [value] | [value] |
| Processing without consent | [value] | [value] |
| Failure to protect children's data | [value] | [value] |
| Non-compliance with DPB directions | [value] | [value] |

### Risk Mitigation Budget

- **Rule**: Allocate 5% of annual revenue towards cyber insurance covering:
  - Data breach liability
  - Regulatory fine coverage
  - Legal defense costs
  - Notification and remediation costs
- **Rule**: Insurance policy MUST cover DPDP Act penalties specifically.
- **Rule**: Review insurance coverage annually against updated penalty schedules.

## Penalty Escalation Protocol

### Internal Compliance Violations

| Violation Level | Example | Penalty |
|:---|:---|:---|
| **L1 — Warning** | [value] | [value] |
| **L2 — Suspension** | [value] | [value] |
| **L3 — Lockdown** | [value] | [value] |
| **L4 — Sovereign Breach** | [value] | [value] |

### Escalation Flow

```
Detection → Classification (L1-L4) → Automated Response → Human Review → Remediation → Verification → Close
```

- **Rule**: L3 and L4 violations trigger automatic AUDIT permanent retention.
- **Rule**: L4 violations require external legal counsel notification within 24 hours.
- **Rule**: All violation history maintained indefinitely for audit purposes.
