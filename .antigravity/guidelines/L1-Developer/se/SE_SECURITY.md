# SE §13 — Security Engineering

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 13.1 Secure Coding Rules

| Rule | Standard | Check |
|:---|:---|:---|
| Input validation | [value] | [value] |
| Output encoding | [value] | [value] |
| SQL injection | [value] | [value] |
| XSS prevention | [value] | [value] |
| Secret management | [value] | [value] |
| Crypto standards | [value] | [value] |
| Error handling | [value] | [value] |
| PII handling | [value] | [value] |

## 13.2 Security Review Triggers

An automatic security review is required when a PR touches:

- Any file in `packages/crypto/`
- Any IPC protocol definition (`.proto` files)
- Any authentication/authorization logic
- Any database schema changes
- Any new external API integration
- Any Docker/container configuration
- Any file containing the words: `password`, `secret`, `key`, `token`, `auth`
## 13.3 Strict Output Sanitization

*   **Rule**: The usage of `dangerouslySetInnerHTML` is STRICTLY BANNED. Raw AST/Markdown string interpolation allows direct XSS from poisoned Unified Inbox channels or malicious Model inputs.
    *   **Implementation**: All payloads must be explicitly wrapped and sanitized by an authorized DOMPurify boundary before being set.

---
*SE §13 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*