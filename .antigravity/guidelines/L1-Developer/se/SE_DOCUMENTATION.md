# SE §11 — Documentation Standards

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 11.1 Required Documentation

| Document | When Required | Where |
|:---|:---|:---|
| **ADR (Architecture Decision Record)** | [value] | [value] |
| **API docs** | [value] | [value] |
| **Runbook** | [value] | [value] |
| **Inline comments** | [value] | [value] |
| **README** | [value] | [value] |
| **Changelog** | [value] | [value] |

## 11.2 ADR Format

```markdown
# ADR-NNN: [Title]

**Status**: Proposed | Accepted | Deprecated | Superseded by ADR-XXX
**Date**: YYYY-MM-DD
**Ticket**: COMP-XXXX

## Context
[Why is this decision needed?]

## Decision
[What was decided?]

## Consequences
[What are the trade-offs?]

## Alternatives Considered
[What other options were evaluated and why they were rejected?]
```

## 11.3 Comment Philosophy

- **DO** comment WHY, not WHAT
- **DO** document non-obvious business rules
- **DO** add `// SAFETY:` comments for all unsafe Rust blocks
- **DO** add `// SECURITY:` comments for security-critical paths
- **DON'T** comment obvious code (`// increment counter` on `i++`)
- **DON'T** leave commented-out code — delete it (git has history)
- **DON'T** write novels — if a function needs > 5 lines of comments, refactor it

---
*SE §11 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*