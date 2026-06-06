# SE §9 — Maintenance Lifecycle

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 9.1 Maintenance Types

| Type | Description | Trigger | Cadence |
|:---|:---|:---|:---|
| **Preventive** | [value] | [value] | [value] |
| **Corrective** | [value] | [value] | [value] |
| **Adaptive** | [value] | [value] | [value] |
| **Perfective** | [value] | [value] | [value] |

## 9.2 Preventive Maintenance Schedule

| Task | Frequency | Owner | Verification |
|:---|:---|:---|:---|
| Dependency audit (`npm audit` + `pip-audit` + `cargo audit`) | [value] | [value] | [value] |
| Certificate expiry check | [value] | [value] | [value] |
| Database integrity check (PRAGMA integrity_check) | [value] | [value] | [value] |
| Performance baseline comparison (p50/p90/p99) | [value] | [value] | [value] |
| Architecture review (ADR audit) | [value] | [value] | [value] |
| Backup restoration test | [value] | [value] | [value] |
| Full Extinction Matrix execution | [value] | [value] | [value] |
| SBOM audit (license + vulnerability) | [value] | [value] | [value] |
| Model integrity verification (SHA-256) | [value] | [value] | [value] |

## 9.3 Corrective Maintenance SLAs

| Severity | Response Time | Resolution Time | Escalation |
|:---|:---|:---|:---|
| **P0 — Sovereign Threat** | [value] | [value] | [value] |
| **P1 — Critical** | [value] | [value] | [value] |
| **P2 — High** | [value] | [value] | [value] |
| **P3 — Medium** | [value] | [value] | [value] |
| **P4 — Low** | [value] | [value] | [value] |

## 9.4 Deprecation Runbook

When deprecating a feature, API, or component:

1. **Announce**: Add `@deprecated` JSDoc/Rust `#[deprecated]` annotation with removal version
2. **Document**: Create ADR explaining why, what replaces it, and migration path
3. **Warn**: Emit runtime deprecation warnings for 2 releases before removal
4. **Migrate**: Provide automated migration scripts where possible
5. **Remove**: Delete deprecated code in the announced version
6. **Verify**: Extinction Matrix must pass after removal

---
*SE §9 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*