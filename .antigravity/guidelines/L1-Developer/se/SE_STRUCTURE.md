# SE §2 — Project Structure

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 2.1 Canonical Layout

```
[project-root]/
├── apps/
│   ├── [app-name-1]/          # [app-description-1]
│   │   ├── src/               # [backend/core logic]
│   │   ├── ui/                # [frontend ui components]
│   │   └── [app-config-file]
│   └── [app-name-2]/          # [app-description-2]
├── sidecars/
│   ├── [sidecar-name-1]/      # [sidecar-description-1]
│   └── [sidecar-name-2]/      # [sidecar-description-2]
├── packages/
│   ├── [package-name-1]/      # [package-description-1]
│   └── [package-name-2]/      # [package-description-2]
├── tools/
│   ├── [tool-name-1]/         # [tool-description-1]
│   └── [tool-name-2]/         # [tool-description-2]
├── docs/
│   └── [doc-name-1]/          # [doc-description-1]
├── tests/
│   └── [test-suite-1]/        # [test-suite-description-1]
└── configs/
    └── [config-file-1]        # [config-description-1]
```

## 2.2 Feature Module Structure

Every feature follows a self-contained module pattern:

```
features/
└── contact-enrichment/
    ├── index.ts               # Public API (barrel export)
    ├── types.ts               # Feature-specific types
    ├── hooks/                 # Feature-specific hooks
    │   └── useEnrichment.ts
    ├── components/            # Feature-specific UI
    │   ├── EnrichButton.tsx
    │   └── ConfidenceBadge.tsx
    ├── services/              # Business logic
    │   └── enrichmentService.ts
    ├── utils/                 # Feature-specific helpers
    └── __tests__/             # Co-located tests
        ├── enrichmentService.test.ts
        └── EnrichButton.test.tsx
```

## 2.3 File Naming

| Context | Convention | Example |
|:---|:---|:---|
| React components | [value] | [value] |
| Hooks | [value] | [value] |
| Services/utils | [value] | [value] |
| Types/interfaces | [value] | [value] |
| Constants | [value] | [value] |
| Test files | [value] | [value] |
| CSS modules | [value] | [value] |
| Rust modules | [value] | [value] |
| Python modules | [value] | [value] |
| Config files | [value] | [value] |

---
*SE §2 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*