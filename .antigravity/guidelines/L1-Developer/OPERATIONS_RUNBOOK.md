# 🔧 OPERATIONS RUNBOOK — Core

**Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++ | Sovereign-Certified
**Purpose**: Step-by-step operational procedures for deployment, monitoring, incident response, and disaster recovery.
**Audience**: DevOps, SRE, on-call engineers

---

## Table of Contents

1. [Deployment Procedures](#1-deployment-procedures)
2. [Monitoring & Alerting](#2-monitoring--alerting)
3. [Incident Response Playbooks](#3-incident-response-playbooks)
4. [Disaster Recovery](#4-disaster-recovery)
5. [Sidecar Operations](#5-sidecar-operations)
6. [Database Operations](#6-database-operations)
7. [Key & Certificate Management](#7-key--certificate-management)

---

## 1. Deployment Procedures

### 1.1 Standard Release Deployment

```bash
# Step 1: Verify Extinction Matrix passed
$ core-compliance-audit --full --mode=parallel
# Expected: "20/20 PASSED ✅"

# Step 2: Create release branch
$ git checkout develop
$ git pull origin develop
$ git checkout -b release/vX.Y.Z

# Step 3: Build production artifacts
$ pnpm run build:prod
$ cargo build --release
$ docker build --tag sovereign-core:vX.Y.Z .

# Step 4: Sign artifacts
$ cosign sign --key release.key sovereign-core:vX.Y.Z

# Step 5: Deploy to staging
$ core-deploy --env=staging --version=vX.Y.Z

# Step 6: Smoke test staging
$ core-smoke-test --env=staging --suite=critical

# Step 7: Canary deployment (5% traffic)
$ core-deploy --env=production --version=vX.Y.Z --canary=5

# Step 8: Monitor canary (minimum 1 hour)
$ core-monitor --env=production --duration=1h --alert-threshold=5%

# Step 9: Full rollout
$ core-deploy --env=production --version=vX.Y.Z --canary=100

# Step 10: Post-deployment monitoring (48h watch period)
$ core-monitor --env=production --duration=48h --alert-threshold=2%
```

### 1.2 Hotfix Deployment

```bash
# Emergency path — bypasses feature freeze
$ git checkout main
$ git checkout -b hotfix/COMP-XXXX-description
# ... fix ...
$ git push origin hotfix/COMP-XXXX-description
# PR requires 1 approval + CI pass
# After merge: cherry-pick to develop
$ git checkout develop
$ git cherry-pick <commit-hash>
```

### 1.3 Rollback Procedure

```bash
# Automated rollback triggers if error rate > 5% within 1 hour
# Manual rollback:
$ core-deploy --env=production --rollback --to=vX.Y.Z-previous

# Verify rollback
$ core-smoke-test --env=production --suite=critical

# Post-mortem required within 48 hours
$ core-postmortem --incident=INC-XXXX --template=rollback
```

---

## 2. Monitoring & Alerting

### 2.1 Monitoring Stack

| Component | Tool | Dashboard |
|:---|:---|:---|
| Application metrics | [value] | [value] |
| Error tracking | [value] | [value] |
| Performance | [value] | [value] |
| Infrastructure | [value] | [value] |
| Security | [value] | [value] |

### 2.2 Alert Severity Matrix

| Alert Level | Condition | Response Time | Notification |
|:---|:---|:---|:---|
| 🔴 **P0 — Sovereign Threat** | [value] | [value] | [value] |
| 🟠 **P1 — Critical** | [value] | [value] | [value] |
| 🟡 **P2 — High** | [value] | [value] | [value] |
| 🔵 **P3 — Medium** | [value] | [value] | [value] |
| ⚪ **P4 — Low** | [value] | [value] | [value] |

### 2.3 Health Check Endpoints

```bash
# Application health
$ curl localhost:3000/health
# Expected: {"status":"healthy","version":"vX.Y.Z","uptime":"..."}

# Sidecar health (OCR)
$ curl localhost:8001/health
# Expected: {"status":"healthy","model":"ocr-v4","gpu":"available"}

# Database integrity
$ sqlite3 audit.db "PRAGMA integrity_check;"
# Expected: "ok"
```

---

## 3. Incident Response Playbooks

### 3.1 Data Breach Response

```
1. DETECT: Alert triggered by PII scan or anomaly detection
2. CONTAIN: Immediately revoke affected API keys/tokens
3. ISOLATE: Quarantine affected containers/sidecars
4. ASSESS: Determine scope — what data, how many users, what duration
5. NOTIFY: Sovereign (user) within 15 minutes
6. REMEDIATE: Patch vulnerability, rotate all keys
7. VERIFY: Run full Extinction Matrix (T04, T10, T18 priority)
8. DOCUMENT: Post-mortem within 48 hours
```

### 3.2 Sidecar OOM-Kill Response

```
1. DETECT: Container runtime reports OOM-kill
2. VERIFY: Check WAL for pending operations
3. RESTART: Sidecar auto-restarts (3 retries with exponential backoff)
4. RECOVER: WAL replays pending operations
5. INVESTIGATE: Check memory limits, payload size, model requirements
6. ADJUST: Increase memory limits or optimize model if recurring
7. DOCUMENT: Log to AUDIT ledger
```

### 3.3 Supply Chain Compromise Response

```
1. DETECT: npm audit / pip-audit / cargo audit reports CRITICAL CVE
2. FREEZE: Immediately block all deployments
3. ASSESS: Check SBOM — which components use the affected package?
4. ISOLATE: Disable network for affected sidecars
5. PATCH: Update to patched version or remove dependency
6. VERIFY: Run T07 (Supply Chain Attack) test
7. SCAN: Full TruffleHog + Trivy sweep
8. DEPLOY: Emergency hotfix deployment
```

---

## 4. Disaster Recovery

### 4.1 Backup Schedule

| Data | Frequency | Retention | Location |
|:---|:---|:---|:---|
| audit.db (ledger) | [value] | [value] | [value] |
| Contact database | [value] | [value] | [value] |
| Configuration | [value] | [value] | [value] |
| Model weights | [value] | [value] | [value] |
| Encryption keys | [value] | [value] | [value] |

### 4.2 Full Recovery Procedure

```bash
# Step 1: Verify backup integrity
$ core-backup --verify --latest
# Expected: "Merkle-diff: MATCH ✅"

# Step 2: Stop all services
$ core-service --stop-all

# Step 3: Restore from backup
$ core-backup --restore --from=<backup-id>

# Step 4: Verify data integrity
$ core-backup --integrity-check --post-restore

# Step 5: Restart services
$ core-service --start-all

# Step 6: Run T19 (Backup-Restore Integrity) test
$ core-compliance-audit --test=T19
```

---

## 5. Sidecar Operations

### 5.1 Sidecar Lifecycle

| Sidecar | Port | Health Check | Restart Policy |
|:---|:---:|:---|:---|
| OCR Engine | [value] | [value] | [value] |
| Speech-to-Text | [value] | [value] | [value] |
| Vector Memory | [value] | [value] | [value] |
| RL Training | [value] | [value] | [value] |

### 5.2 Common Operations

```bash
# Check sidecar status
$ core-sidecar --status --all

# Restart specific sidecar
$ core-sidecar --restart ocr-engine

# View sidecar logs (last 100 lines)
$ core-sidecar --logs ocr-engine --tail=100

# Update sidecar model
$ core-sidecar --update-model ocr-engine --version=v4.1
# Automatically verifies SHA-256 hash (T17 compliance)
```

---

## 6. Database Operations

### 6.1 SQLite/SQLCipher Operations

```bash
# Integrity check
$ sqlite3 core.db "PRAGMA integrity_check;"

# Vacuum (reclaim space)
$ sqlite3 core.db "VACUUM;"

# Export for debugging (NEVER on production PII data)
$ sqlite3 core.db ".dump" > debug_export.sql

# Schema migration
$ core-migrate --database=core --to=vX.Y.Z
# Migrations are always backward-compatible (SE §15.3)
```

### 6.2 Key Rotation

```bash
# Rotate database encryption key
$ core-crypto --rotate-key --database=core
# Zero-downtime rotation (T16 compliance)

# Verify encryption post-rotation
$ core-crypto --verify-encryption --database=core
```

---

## 7. Key & Certificate Management

### 7.1 Rotation Schedule

| Key Type | Rotation Frequency | Automated | Alert Before Expiry |
|:---|:---|:---:|:---|
| JWT signing secret | [value] | [value] | [value] |
| Database encryption key | [value] | [value] | [value] |
| TLS certificates | [value] | [value] | [value] |
| API keys (external) | [value] | [value] | [value] |
| Model signing keys | [value] | [value] | [value] |
| Ed25519 agent signing | [value] | [value] | [value] |

### 7.2 Emergency Key Rotation

```bash
# Rotate ALL keys immediately (post-breach)
$ core-crypto --rotate-all --emergency --reason="INC-XXXX"
# This triggers T16 (Key Rotation Continuity) validation
# Zero downtime required — sessions re-authenticate seamlessly
```

---
*Core — OPERATIONS RUNBOOK v0.0.0 — Layer 1 — Developer Bible*
*Created: 2026-04-29 | Next Review: 2026-07-29 (Quarterly)*