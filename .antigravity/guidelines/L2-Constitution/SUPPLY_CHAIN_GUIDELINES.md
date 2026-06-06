# 🔗 SUPPLY CHAIN SECURITY GUIDELINES — Platform

**Version**: v0.0.0 (Post-Audit Merger)
**Classification**: ENTERPRISE+++ | Sovereign Constitution
**Created**: 2026-04-15

---

## 1. Purpose

This guideline governs ALL external software dependencies within the Platform ecosystem — from npm/pip packages to container base images, AI models, and browser extensions. It ensures that no compromised, malicious, or unverified code enters the sovereign perimeter.

> [!CAUTION]
> A single compromised dependency can exfiltrate ALL sovereign data. Supply chain security is P0 priority.

---

## 2. Dependency Governance

### 2.1 Approved Package Sources

| Ecosystem | Approved Source | Direct Registry Access |
|:---|:---|:---|
| npm (Node.js) | [value] | [value] |
| pip (Python) | [value] | [value] |
| Go modules | [value] | [value] |
| Container images | [value] | [value] |
| AI Models | [value] | [value] |

- **Rule**: ALL package installations MUST route through sovereign mirrors.
- **Rule**: Direct access to `registry.npmjs.org`, `pypi.org`, `hub.docker.com` is BLOCKED by `process-firewall`.
- **Rule**: New packages are first downloaded to the mirror, scanned, and then made available locally.

### 2.2 Package Approval Workflow

```
Developer requests package → Mirror downloads from upstream → Automated scan (audit + YARA + SBOM) →
  IF clean → cached in mirror → available for install
  IF flagged → quarantined → manual review required → AUDIT alert
```

### 2.3 Prohibited Patterns

- **Rule**: NEVER use `*` or `latest` in dependency versions. ALL versions MUST be pinned.
- **Rule**: NEVER use `postinstall` scripts from untrusted packages. Use `--ignore-scripts` by default.
- **Rule**: NEVER import from CDNs in production code. ALL assets bundled locally.
- **Rule**: NEVER use `eval()`, `new Function()`, or dynamic `require()` with user-controlled input.

---

## 3. Software Bill of Materials (SBOM)

### 3.1 Generation

- **Rule**: SBOM MUST be generated for every deployable unit on every build.
- **Rule**: Format: CycloneDX (preferred) or SPDX.
- **Rule**: SBOM includes: package name, version, license, integrity hash (SHA-256), source URL.

```bash
# npm SBOM generation
npx @cyclonedx/cyclonedx-npm --output-file sbom.json --output-format json

# pip SBOM generation
pip-audit --format cyclonedx-json --output sbom.json

# Container SBOM generation
syft sovereign/image:latest -o cyclonedx-json > container-sbom.json
```

### 3.2 Signing

- **Rule**: ALL SBOMs MUST be cryptographically signed using `cosign` (Sigstore).
- **Rule**: SBOM signature verified on every deployment.
- **Rule**: Unsigned SBOMs → deployment BLOCKED.

```bash
cosign sign-blob --key vault/keyring/council.key sbom.json --output-signature sbom.sig
cosign verify-blob --key vault/keyring/council.pub sbom.json --signature sbom.sig
```

### 3.3 Archival

- **Rule**: SBOMs archived in `vault/compliance/sbom/` with timestamp.
- **Rule**: SBOM history retained for 2 years for audit trail.
- **Rule**: SBOM diff between releases generated automatically to highlight new/removed/changed dependencies.

---

## 4. Vulnerability Scanning

### 4.1 Automated Scanning Pipeline

| Scanner | Ecosystem | Integration Point | Blocking Policy |
|:---|:---|:---|:---|
| `npm audit` | [value] | [value] | [value] |
| `pip-audit` | [value] | [value] | [value] |
| `retire.js` | [value] | [value] | [value] |
| `Trivy` | [value] | [value] | [value] |
| `Grype` | [value] | [value] | [value] |
| `YARA` | [value] | [value] | [value] |

### 4.2 Scanning Schedule

| Scan Type | Frequency | Scope |
|:---|:---|:---|
| Pre-install scan | [value] | [value] |
| CI pipeline scan | [value] | [value] |
| Scheduled full scan | [value] | [value] |
| Upstream monitor | [value] | [value] |

### 4.3 Vulnerability Response SLA

| Severity | Response Time | Action |
|:---|:---|:---|
| CRITICAL (CVSS ≥ 9.0) | [value] | [value] |
| HIGH (CVSS 7.0-8.9) | [value] | [value] |
| MEDIUM (CVSS 4.0-6.9) | [value] | [value] |
| LOW (CVSS < 4.0) | [value] | [value] |

---

## 5. Lockfile Integrity

### 5.1 Integrity Verification

- **Rule**: `package-lock.json` MUST have `integrity` field (SHA-512) for EVERY entry.
- **Rule**: Lockfile hash is computed and stored in AUDIT on every successful install.
- **Rule**: On next install, if lockfile hash doesn't match AUDIT record → `LOCKFILE_TAMPERED` → block install.

### 5.2 Lockfile Review

- **Rule**: Any lockfile change without a corresponding `package.json` change is flagged as `SUPPLY_CHAIN_ALERT`.
- **Rule**: Lockfile diffs MUST be human-reviewed for unexpected dependency additions.
- **Rule**: Lockfile committed to version control with signed commits (Ed25519).

---

## 6. AI Model Supply Chain

### 6.1 Model Verification

- **Rule**: ALL AI models MUST have SHA-256 hash verification on boot.
- **Rule**: Model hashes stored in `vault/compliance/model_hashes.json`.
- **Rule**: Hash mismatch → `MODEL_INTEGRITY_VIOLATION` → model NOT loaded → fallback to static responses.

```json
{
  "local-model-q4": {
    "sha256": "a1b2c3d4...",
    "source": "https://example-model-registry/path/to/model",
    "downloaded_at": "2026-04-01T00:00:00Z",
    "verified_by": "council.key"
  }
}
```

### 6.2 Model Isolation

- **Rule**: AI models run in Ring-1 (local only, no network access).
- **Rule**: Models MUST NOT have write access to any storage outside `~/.sovereign/cache/`.
- **Rule**: Model outputs pass through PII redaction middleware BEFORE reaching any storage or UI.

### 6.3 Model Update Protocol

```
New model available → Download to quarantine directory → SHA-256 verification against publisher hash →
  YARA scan for backdoors → Performance benchmark (must match baseline ±10%) →
  Council approval (signed verdict) → Move to production model directory → Update hash registry
```

---

## 7. Container Image Supply Chain

### 7.1 Base Image Policy

- **Rule**: ALL container images MUST use approved base images:
  - `alpine:3.x` (pinned to digest)
  - `gcr.io/distroless/static-debian12` (pinned to digest)
  - `scratch` (for Go binaries)
- **Rule**: `:latest` tag is NEVER permitted. ALL images pinned to SHA-256 digest.

### 7.2 Build Pipeline

```
Dockerfile → Hadolint lint → Build → Trivy scan → cosign sign → Push to local registry
```

- **Rule**: No image enters local registry without passing lint + scan + sign pipeline.
- **Rule**: Build requires reproducible builds where possible (same source → same image hash).

### 7.3 Runtime Verification

- **Rule**: On container start, verify image signature against `vault/keyring/council.key`.
- **Rule**: Unverified images → `CONTAINER_UNTRUSTED` → refuse to start.

---

## 8. Third-Party Integration Risk Assessment

### 8.1 Risk Scoring

Before integrating ANY third-party library or service, compute a risk score:

| Factor | Weight | Scoring |
|:---|:---|:---|
| Network access required? | [value] | [value] |
| PII processing? | [value] | [value] |
| Execution privilege? | [value] | [value] |
| Telemetry/analytics? | [value] | [value] |
| Maintenance activity? | [value] | [value] |

**Score = Σ(Factor × Weight)**

| Score | Risk Level | Action |
|:---|:---|:---|
| 0-25 | [value] | [value] |
| 26-50 | [value] | [value] |
| 51-75 | [value] | [value] |
| 76-100 | [value] | [value] |

---

## Release Checklist — Supply Chain

- [ ] All dependencies pinned (no `*`, `latest`, or ranges)
- [ ] Sovereign mirrors configured and tested
- [ ] SBOM generated and signed
- [ ] `npm audit` / `pip-audit` returns zero HIGH/CRITICAL
- [ ] Lockfile integrity verified against AUDIT
- [ ] All AI model hashes verified
- [ ] All container images signed and verified
- [ ] Third-party risk assessments completed for new integrations
- [ ] YARA scan passed on all binary dependencies
- [ ] Release successfully passed the **20-Phase Extinction Matrix v0.0.0**

---
*Constitution v0.0.0 — Supply Chain Security Guidelines — Template Format*