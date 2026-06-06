# SE §5 — Pull Request & Merge Protocol

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 5.1 PR Template

```markdown
## Summary
[One-line description of what this PR does]

## Ticket
COMP-[number]

## Type
- [ ] Feature
- [ ] Bug Fix
- [ ] Refactor
- [ ] Security Fix
- [ ] Performance

## Changes
- [Bullet list of changes]

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Extinction Matrix items checked (if applicable)

## Security Impact
- [ ] No PII changes
- [ ] No new external API calls
- [ ] No dependency additions
- [ ] No crypto changes

## Screenshots (if UI change)
[Before/After]
```

## 5.2 Review Requirements

| Change Type | Reviewers Required | Special Review |
|:---|:---:|:---|
| Feature (standard) | [value] | [value] |
| Security-related | [value] | [value] |
| Crypto/key management | [value] | [value] |
| Database schema change | [value] | [value] |
| Dependency addition | [value] | [value] |
| AI model change | [value] | [value] |
| IPC protocol change | [value] | [value] |

## 5.3 Merge Gates (Automated)

All PRs MUST pass before merge:

- [ ] All linters pass (ESLint, Clippy, Ruff)
- [ ] All formatters pass (Prettier, rustfmt, Black)
- [ ] All unit tests pass
- [ ] Coverage ≥ 80% on changed files
- [ ] No HIGH/CRITICAL vulnerabilities (`npm audit` / `pip-audit` / `cargo audit`)
- [ ] No banned packages in `core-deny-list.json`
- [ ] Commit messages follow conventional format
- [ ] Branch is rebased on latest `develop`
- [ ] SBOM diff generated (if deps changed)

---
*SE §5 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*