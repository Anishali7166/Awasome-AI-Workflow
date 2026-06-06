# SE §6 — CI/CD Pipeline

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 6.1 Pipeline Stages

```
[Push/PR] → [Lint] → [Build] → [Test] → [Security] → [Package] → [Deploy]
              │         │         │          │            │           │
              ├ ESLint  ├ TS      ├ Unit     ├ npm audit  ├ Docker    ├ Staging
              ├ Clippy  ├ Rust    ├ Integ    ├ Trivy      ├ SBOM      ├ Canary
              ├ Ruff    ├ Python  ├ E2E      ├ Secrets    ├ Cosign    └ Production
              └ shfmt   └ Docker  └ Extinct  └ SAST       └ Notarize
```

## 6.2 Stage Details

| Stage | Tool | Failure = | Timeout |
|:---|:---|:---|:---|
| **Lint** | [value] | [value] | [value] |
| **Build** | [value] | [value] | [value] |
| **Unit Test** | [value] | [value] | [value] |
| **Integration** | [value] | [value] | [value] |
| **Security Scan** | [value] | [value] | [value] |
| **SAST** | [value] | [value] | [value] |
| **Package** | [value] | [value] | [value] |
| **Extinction** | [value] | [value] | [value] |

## 6.3 Secrets Management

- **Rule**: NO secrets in source code — ever
- **Scanning**: TruffleHog runs on every commit, blocks PR if secret found
- **Rotation**: All CI secrets rotated every 90 days
- **Access**: Secrets injected via CI environment, never written to disk

---
*SE §6 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*