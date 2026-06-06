# SE §1 — Coding Standards

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 1.1 Language Matrix

| Layer | Language | Runtime | Style Guide | Formatter | Linter |
|:---|:---|:---|:---|:---|:---|
| **Frontend (Desktop)** | [value] | [value] | [value] | [value] | [value] |
| **Frontend (Mobile)** | [value] | [value] | [value] | [value] | [value] |
| **Backend (Core)** | [value] | [value] | [value] | [value] | [value] |
| **Sidecars (AI/ML)** | [value] | [value] | [value] | [value] | [value] |
| **Sidecars (Storage)** | [value] | [value] | [value] | [value] | [value] |
| **Scripts/Tooling** | [value] | [value] | [value] | [value] | [value] |

## 1.2 Universal Rules

| Rule | Standard | Enforcement |
|:---|:---|:---|
| **Max line length** | [value] | [value] |
| **Indentation** | [value] | [value] |
| **Semicolons** | [value] | [value] |
| **String quotes** | [value] | [value] |
| **Trailing commas** | [value] | [value] |
| **Unused imports** | [value] | [value] |
| **`any` type** | [value] | [value] |
| **`console.log`** | [value] | [value] |
| **Magic numbers** | [value] | [value] |
| **TODO comments** | [value] | [value] |
| **Dead code** | [value] | [value] |

## 1.3 TypeScript-Specific

```typescript
// ✅ CORRECT — Explicit return types, readonly where possible
export function calculateConfidence(
  contact: Readonly<Contact>,
  result: Readonly<SearchResult>,
): number {
  const EXACT_MATCH_SCORE = 40;
  // ...
}

// ❌ WRONG — Implicit return, mutable params, magic numbers
export function calculateConfidence(contact, result) {
  if (levenshtein(contact.name, result.title) === 0) return 40;
}
```

**Rules**:
- All exported functions MUST have explicit return types
- All function parameters MUST be typed (no `any`)
- Prefer `readonly` and `Readonly<T>` for immutable data
- Use `type` for simple shapes, `interface` for extensible contracts
- Barrel exports (`index.ts`) ONLY at package boundaries
- No default exports — use named exports exclusively

## 1.4 Rust-Specific

- All `unwrap()` calls are **banned** in production — use `?` operator or explicit error handling
- All public APIs MUST have `#[doc]` comments
- All unsafe blocks MUST have a `// SAFETY:` comment explaining the invariant
- Prefer `thiserror` for library errors, `anyhow` for application errors
- All FFI boundaries MUST be wrapped in safe abstractions

## 1.5 Python-Specific

- Type hints REQUIRED on all function signatures (`def foo(x: int) -> str:`)
- No bare `except:` — always catch specific exceptions
- Use `pathlib.Path` over `os.path` for all file operations
- Use `dataclasses` or `pydantic` for structured data — no raw dicts in APIs
- Virtual environments MUST use `uv` (not pip/poetry) for speed and reproducibility
## 1.6 UI & UX Standards

### Button Consistency
*   **Rule**: All interactive buttons must follow a unified layout matching `[Icon] [Text]`.
    *   **Implementation**: 
        - The icon must come **first** (left side).
        - The text must come **second** (right side).
        - Use consistent spacing (e.g., `mr-2` on the icon or a flex gap).
        - All primary and secondary actions should feel like substantial, well-defined "boxes" with consistent height and padding.

### Action Feedback & State Guardrails
*   **Rule**: All async operations (saving, updating, deleting) must provide clear feedback.
    *   **Implementation**: 
        - Use `try/catch` blocks.
        - Show success (`toast.success`) and error (`toast.error`) notifications.
        - Implement an `isSaving` or `isLoading` disabled state on action buttons to prevent rage-clicking and race conditions.
        - Modals or editors with form inputs must track an `isDirty` state to prevent accidental data loss when closing.
        - Use themed `AlertDialog` (not `window.confirm`) for destructive/critical actions to maintain visual consistency across all app themes.

### Label & Typography Consistency
*   **Rule**: All form labels must use **Title Case** (e.g., "Full Name", not "FULL NAME").
    *   **Implementation**: Never use `uppercase tracking-wider` on form labels — reserve uppercase only for section micro-headings (e.g., "MAIN MENU").

### Empty State Standards
*   **Rule**: Every list, table, grid, and panel must have a designed empty state.
    *   **Implementation**: Empty states must include:
        1. A relevant icon (muted, 48px)
        2. A descriptive message (max 2 lines)
        3. A primary CTA button (if applicable, e.g., "Add Contact", "Connect Channel")
        4. Never display a blank white space or just "No data"

### Loading State Architecture
*   **Rule**: All async operations must follow the three-state pattern: Loading, Empty, and Populated.
    *   **Implementation**: Use `isLoading`, `isEmpty`, and `data` pattern in all data-driven components. Never render a spinner inside a card/table row. Skeletons/shimmers are used for loading.

### Accessibility Standards (WCAG 2.1 AA)
*   **Rule**: All interactive elements (buttons, inputs, links, dialogs, menus) must have descriptive ARIA labels.
    *   **Implementation**: Use `aria-label` for icon-only buttons, `aria-describedby` for complex interactions, `role` attributes for custom components.
*   **Rule**: All UI surfaces must be fully navigable via keyboard.
    *   **Implementation**: Tab order must follow visual layout. Focus indicators must be visible (2px solid ring, primary color). Escape key dismisses modals/sheets. Enter/Space activates buttons.
*   **Rule**: Minimum contrast ratio 4.5:1 for normal text, 3:1 for large text (18px+ bold or 24px+).
    *   **Implementation**: Verify with axe-core in CI/CD. All themes (including custom) must pass contrast check.
*   **Rule**: Visual presentation and speech output must remain fully accessible.
    *   **Implementation**: Test with NVDA (Windows) and VoiceOver (macOS) quarterly. All images must have `alt` text. Dynamic content updates use `aria-live="polite"`. Form errors announced via `aria-invalid` + `aria-errormessage`.
*   **Rule**: Respect user motion preferences.
    *   **Implementation**: Respect `prefers-reduced-motion` media query. When enabled, disable all CSS transitions/animations. Skeleton loaders fall back to static placeholders.

### Animation & Motion Standards
*   **Rule**: UI transitions must not exceed 300ms. Micro-interactions (hover, focus) must not exceed 150ms.
    *   **Implementation**: Use `cubic-bezier(0.4, 0, 0.2, 1)` (Material Design standard) as default easing.
*   **Rule**: Skeletons must match the approximate shape and size of the loaded content.
    *   **Implementation**: All async-loaded content displays skeleton loaders with CSS shimmer animation (left-to-right gradient sweep), not spinners.
*   **Rule**: Staggered list rendering must be limited to prevent performance lag.
    *   **Implementation**: When list items load, use staggered fade-in (50ms delay between items, max 10 items animated, rest appear instantly).

---
*SE §1 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*