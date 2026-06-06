# Universal — Session Decision Log
**Version**: v0.0.0 | **Classification**: RUNTIME AGENCY MEMORY

This file tracks architectural decisions, design rejections, permanent facts, and deferred items across agent sessions to maintain long-term continuity.

---

## Active Session Memory

### [MEM-000] — 2026-06-05 — Guidelines Migration and Consolidation
* **Decision Made**: Migrated all 60+ Guidelines from the temporary scratch folder to `.antigravity/guidelines/` inside the workspace using Option 1 (Copy-then-modify) to ensure 0% data/transcription loss. Established the `agentic/` domain to group swarm engines and personas rules. Extracted all engine and persona rules to dedicated spoke files under `agentic/engines/` and `agentic/personas/`. Rewrote CLAUDE.md to <2KB bootstrap and created agent behavior constitution at `.antigravity/agents/agents.md`.
* **Why**: Placing guidelines in `.antigravity/guidelines/` enables direct discovery and version control within the repository. Extracted engine/persona rule files provide structured, single-purpose contexts for specific swarm agents rather than keeping them bloated inside a single file.
* **What Was Rejected**: Option 2 (recreating all 60+ files from scratch).
* **Rejection Reason**: Option 2 carried high risk of transcription errors, omissions, and would exceed API token limits during generation.
* **Permanent Facts**: CLAUDE.md is the bootstrap-only root entry point. All agentic governance must live inside `.antigravity/agents/agents.md` or `.antigravity/guidelines/`. All versions are reset to `v0.0.0` to establish a fresh creation baseline.
* **Open Items**: Integration of the newly defined 13 workflow loops into actual developer execution once code updates begin.

---

## Memory Template

### [MEM-XXX] — YYYY-MM-DD — [Session Summary Title]
* **Decision Made**: What was decided and implemented.
* **Why**: Rationale for this approach.
* **What Was Rejected**: Alternatives evaluated and ruled out.
* **Rejection Reason**: Why each was rejected.
* **Permanent Facts**: Architectural constraints discovered (always apply).
* **Open Items**: Decisions deferred to future sessions.