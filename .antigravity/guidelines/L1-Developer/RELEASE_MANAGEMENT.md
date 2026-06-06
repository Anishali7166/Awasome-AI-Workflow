# 📦 RELEASE MANAGEMENT — Core

**Layer**: L1 — Developer Bible | **Version**: v0.0.0
**Purpose**: Unified release process, versioning, changelog, staged rollout, and app store submission.

---

## 1. Semantic Versioning

### Format: `MAJOR.MINOR.PATCH[-prerelease]`

| Component | When to Increment | Example |
|:---|:---|:---|
| **MAJOR** | [value] | [value] |
| **MINOR** | [value] | [value] |
| **PATCH** | [value] | [value] |
| **Pre-release** | [value] | [value] |

### Model Versioning (AI Components)
`MODEL_NAME-vMAJOR.MINOR` — e.g., `ocr-v4.1`, `speech-to-text-v0.0.0`

---

## 2. Release Channels

| Channel | Audience | Stability | Update Frequency |
|:---|:---|:---|:---|
| **stable** | [value] | [value] | [value] |
| **beta** | [value] | [value] | [value] |
| **canary** | [value] | [value] | [value] |
| **hotfix** | [value] | [value] | [value] |

---

## 3. Unified Release Checklist

> [!CAUTION]
> NO release ships without ALL items checked. Zero exceptions.

### Pre-Release
- [ ] All CI/CD gates pass (SE §6)
- [ ] Test coverage meets minimums (SE §7)
- [ ] 20-Phase Extinction Matrix: ALL PASS (`core-compliance-audit --full`)
- [ ] No HIGH/CRITICAL dependency vulnerabilities
- [ ] SBOM generated and verified
- [ ] All PRs merged, no pending reviews
- [ ] Feature flags cleaned up (no stale flags shipping)

### Documentation
- [ ] Changelog updated (see §4)
- [ ] ADRs written for architectural changes
- [ ] API docs updated if endpoints changed
- [ ] User-facing docs updated if UX changed

### Security
- [ ] TruffleHog scan: zero secrets in codebase
- [ ] Trivy scan: zero critical container vulnerabilities
- [ ] Dependency audit: all packages on approved list
- [ ] Model integrity: SHA-256 hashes verified

### Deployment
- [ ] Version number bumped (semver)
- [ ] Git tag created and signed
- [ ] Build artifacts signed (cosign)
- [ ] Staged rollout plan confirmed (§5)

### Post-Release
- [ ] Production monitoring active (48h watch period)
- [ ] Rollback plan verified and ready
- [ ] Release announcement prepared

---

## 4. Changelog Format

### Template: `CHANGELOG.md`

```markdown
# Changelog

## [vX.Y.Z] — YYYY-MM-DD

### 🆕 Added
- Feature description ([COMP-XXXX])

### 🔄 Changed
- Change description ([COMP-XXXX])

### 🐛 Fixed
- Bug fix description ([COMP-XXXX])

### 🔒 Security
- Security fix description ([COMP-XXXX])

### ⚠️ Deprecated
- Deprecated feature with migration path

### 💥 Breaking
- Breaking change with migration guide link
```

### Rules
- Every entry links to an issue/ticket number `[COMP-XXXX]`
- Security entries MUST NOT include exploit details
- Breaking changes MUST include migration instructions
- Changelog is user-readable — no internal jargon

---

## 5. Staged Rollout Protocol

```
Phase 1: Internal (canary)     → 0% public, team-only
Phase 2: Beta channel          → Opt-in testers
Phase 3: Canary production     → 5% of stable users
Phase 4: Gradual rollout       → 25% → 50% → 75%
Phase 5: Full release          → 100%

Abort Criteria (any phase):
  - Error rate > 5% above baseline
  - P0/P1 incident triggered
  - Extinction Matrix regression
```

### Rollout Timeline

| Phase | Duration | Gate |
|:---|:---|:---|
| Internal canary | [value] | [value] |
| Beta | [value] | [value] |
| 5% canary | [value] | [value] |
| 25% → 100% | [value] | [value] |

---

## 6. Breaking Change Protocol

### Communication Timeline

| Step | When | What |
|:---|:---|:---|
| **Announce** | [value] | [value] |
| **Migrate** | [value] | [value] |
| **Remove** | [value] | [value] |

### Breaking Change Requirements
- MUST provide migration guide
- MUST support old + new behavior for at least 1 release cycle
- MUST announce in changelog with `💥 Breaking` tag
- MUST bump MAJOR version

---

## 7. App Store Submission (Future)

### Desktop (Tauri)
- [ ] Windows: MSIX signed package
- [ ] macOS: Notarized .dmg
- [ ] Linux: AppImage + Flatpak

### Mobile (React Native)
- [ ] iOS: App Store Connect submission
- [ ] Android: Google Play Console submission
- [ ] Privacy nutrition labels updated
- [ ] Screenshot assets current

---
*Core — RELEASE MANAGEMENT v0.0.0 — L1 Developer Bible*