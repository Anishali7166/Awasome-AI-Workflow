# SE §4 — Version Control Strategy

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 4.1 Branching Model

```
main ─────────────────────────────────────────────── (production-ready)
  │
  ├─ release/v1.2.0 ──────────── (release candidate)
  │     │
  │     ├─ hotfix/COMP-1234 ─── (critical fix)
  │     │
  │ develop ─────────────────────────────────────── (integration branch)
  │   │
  │   ├─ feature/COMP-567-enrichment ──── (feature work)
  │   ├─ feature/COMP-890-voice-stt ──── (feature work)
  │   └─ fix/COMP-432-crash-on-boot ──── (bug fix)
```

## 4.2 Branch Rules

| Branch | Protection | Merge Strategy | Who Can Merge |
|:---|:---|:---|:---|
| `main` | [value] | [value] | [value] |
| `develop` | [value] | [value] | [value] |
| `release/*` | [value] | [value] | [value] |
| `hotfix/*` | [value] | [value] | [value] |
| `feature/*` | [value] | [value] | [value] |

## 4.3 Commit Message Format

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]

Ticket: COMP-1234
Signed-off-by: Developer Name <email>
```

| Type | When To Use |
|:---|:---|
| `feat` | [value] |
| `fix` | [value] |
| `refactor` | [value] |
| `perf` | [value] |
| `test` | [value] |
| `docs` | [value] |
| `chore` | [value] |
| `security` | [value] |

## 4.4 Tagging & Versioning

- **Semantic Versioning**: `MAJOR.MINOR.PATCH` (e.g., `v1.2.3`)
- **MAJOR**: Breaking API changes, data migration required
- **MINOR**: New features, backward-compatible
- **PATCH**: Bug fixes, security patches
- **Pre-release**: `v1.2.3-beta.1`, `v1.2.3-rc.1`
- **Tags**: Annotated tags with release notes, signed with Ed25519

---
*SE §4 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*