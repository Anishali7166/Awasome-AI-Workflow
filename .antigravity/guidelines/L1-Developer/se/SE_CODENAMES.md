# SE §12 — Codename Registry

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

> [!IMPORTANT]
> All references to external audit sources in guidelines and documentation MUST use internal codenames. This prevents leaking the identity of intelligence sources into production codebase.

| Codename | Domain | Category | Audit Reference |
|:---|:---|:---|:---|
| `COMP-[CATEGORY]-[ID]` | [value] | [value] | [value] |

## 12.2 Usage in Code & Docs

```typescript
// ✅ CORRECT — Use codename in comments
// Tradecraft extracted from COMP-[CATEGORY]-[ID] (algorithm/logic description)
const TIMEOUT_FACTOR = 0.875;

// ❌ WRONG — Leaks external repo name
// Based on network scanner's implementation
const TIMEOUT_FACTOR = 0.875;
```

---
*SE §12 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*