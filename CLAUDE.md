# CLAUDE.md — Universal Agent Context & Defaults
**Version**: v0.0.0 | **Classification**: SOVEREIGN ENGINE CONFIGURATION

## 🧭 AGENTIC WORKFLOW REGISTRY (Mandatory Pre-Flight)
> [!IMPORTANT]
> **BEFORE ANY WORK**:
> 1. Load `.antigravity/guidelines/BOOTSTRAP_CONTEXT.md` — classify task scope.
> 2. Load the corresponding guideline spoke file for your scope.
> 3. Load `.antigravity/agents/agents.md` — agent behavioral rules.
> 4. Load `.antigravity/guidelines/MEMORY.md` — read prior decisions.
> 5. Load `.antigravity/guidelines/ERRORS.md` — check known anti-patterns.
> 6. Check the appropriate domain `tracker.md` file for `[PENDING]` rules → present to user.

## 1. Stack Lock
- **Stack**: Next.js · TypeScript · SQLCipher · Ed25519 · AES-256-GCM
- **Testing**: `node:test` + `node:assert` — No jest/mocha/vitest
- **Modules**: ESM only (`import/export`) — No `require()`
- **Phase**: Phase 3 — Perception Web
- ⚠️ Stack is LOCKED. Flag mismatches. Never silently swap tools.

## 2. Core Developer Rules
1. Ask, Do Not Assume. 2. Simplest Solution First.
3. Do Not Touch Unrelated Code. 4. Flag Uncertainty Explicitly.

## 3. Professional Skepticism
Never agree blindly. Critically evaluate every proposal: pros/cons, edge cases, alternatives. If details insufficient — ask.

## 4. 🧭 Transition & Audit Paths
- **Phase Plans**: `.antigravity/scratch/transition_plan/`
- **Phase Blueprints**: `.antigravity/scratch/Phase_Blueprints/`
- **Prior Audits**: `.antigravity/guidelines/Audit Files/Repo Audit/`
- **Extracted Repos (Host-Local Reference)**: `.antigravity/scratch/repos_analysis/`

## 5. Commands
`npm install` · `npm run build` · `npm run dev` · `compliance-linter --full`

## 6. End of Turn
Output: (1) Files Changed, (2) Modifications per file, (3) Intentionally Untouched, (4) Follow-up Needed.

## 7. Session Handoff
Before ending: update MEMORY.md and ERRORS.md with session learnings.
