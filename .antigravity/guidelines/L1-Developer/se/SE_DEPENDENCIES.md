# SE §8 — Dependency Management

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 8.1 Policies

| Policy | Standard | Enforcement |
|:---|:---|:---|
| **Version pinning** | [value] | [value] |
| **Lockfiles** | [value] | [value] |
| **Audit frequency** | [value] | [value] |
| **Update strategy** | [value] | [value] |
| **Ban list** | [value] | [value] |
| **SBOM generation** | [value] | [value] |
| **New dependency** | [value] | [value] |

## 8.2 Dependency Evaluation Criteria

Before adding ANY new dependency:

| Criterion | Minimum Threshold |
|:---|:---|
| Weekly downloads | [value] |
| Maintenance status | [value] |
| Open CVEs | [value] |
| License | [value] |
| Transitive deps | [value] |
| Bundle size impact | [value] |
| Alternative exists in-house | [value] |

## 8.3 Air-Gapped Dependency Resolution

> Per Rule Ar.8 — ALL health checks or scans for dependencies MUST be performed against a locally mirrored, air-gapped signature database.

- Local npm registry mirror for offline builds
- Local PyPI mirror for sidecar builds
- `cargo vendor` for Rust dependencies
- All mirrors updated weekly via secure, audited sync job

---
*SE §8 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*