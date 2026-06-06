# 🔌 Sovereign Interface Registry

**Status:** 🔄 IN PROGRESS
**Phase:** 0.4
**Date:** 2026-05-07
**Owner:** Architect Agent (Ring 1)

## Overview
This registry documents the strict cross-phase data contracts and interfaces for the Core Ecosystem. To enforce domain isolation and zero-drift architecture, all inter-phase communication MUST adhere to the interfaces defined below. No direct data layer access is permitted across phases without an explicit interface contract.

## Phase 1 (Infrastructure) PROVIDES → Phase 2 (Brain & Intelligence)

Phase 1 establishes the hardened core, and exposes the following safe primitives to the AI runtime:

- **SQLCipher DB handle (`[interface-name]`)**
  - **Description**: Thread-safe, encrypted persistence layer.
  - **Constraints**: Phase 2 may only execute parameterized read/write queries. Schema mutations are locked to Phase 1.
- **Temporal Knowledge Graph API (`[interface-name]`)**
  - **Description**: Memory palace interface for fact extraction with temporal validity (valid_from/to).
  - **Constraints**: Rate-limited, read-heavy API for context hydration.
- **Identity/Auth primitives (`[interface-name]`)**
  - **Description**: Cryptographic identity verification and hardware-locked tokens.
  - **Constraints**: Phase 2 uses this to sign inference requests and attest to its state.

## Phase 2 (Brain & Intelligence) PROVIDES → Phase 3 (Synthesis & Orchestration)

Phase 2 acts as the cognitive engine, providing execution and logic outputs to the higher-level coordinators:

- **LLM inference API (`[interface-name]`)**
  - **Description**: Access to local model runners and local inference runtimes.
  - **Constraints**: Accepts pre-sanitized prompts; outputs raw token streams. 
- **Persona context (`[interface-name]`)**
  - **Description**: Semantic state and alignment directives for the active persona (e.g., Forge, Sentry).
  - **Constraints**: Immutable during a single execution loop.
- **Skill executor (`[interface-name]`)**
  - **Description**: The secure sandbox for executing validated agentic tools (e.g., CAS operations).
  - **Constraints**: Monitored by the AUDIT audit trail; subject to deterministic privilege rings.

## Phase 3 (Synthesis & Orchestration) PROVIDES → Phase 4 (Sensory & OSINT)

Phase 3 coordinates tasks and dictates what information needs to be gathered from the external or virtual environment:

- **Perception data streams (`[interface-name]`)**
  - **Description**: The request/response bus for visual, auditory, and structural data.
  - **Constraints**: All requests must specify a strict latency budget and data shape.
- **Browser/OSINT results (`[interface-name]`)**
  - **Description**: Standardized payload format for web harvesting, ARIA trees, and threat intel feeds.
  - **Constraints**: Pre-sanitized for adversarial inputs (e.g., Feature Squeezing applied).

## Phase 4 (Sensory & OSINT) PROVIDES → Phase 5 (Audit & Defense)

Phase 4 gathers potentially hostile data, which must be verified and sanitized by the defensive layer:

- **Security attestation (`[interface-name]`)**
  - **Description**: Cryptographic proof that data has passed the Sovereign Input DMZ without triggering anomalies.
  - **Constraints**: Must include a `CLEVER` robustness score and Magika byte-distribution verification.
- **Drift detection events (`[interface-name]`)**
  - **Description**: Real-time alerts regarding unexpected state changes, file mutations, or out-of-distribution (OOD) visual inputs.
  - **Constraints**: Must trigger an automatic hold on Phase 3 synthesis if severity is High or Critical.

---
*Ecosystem — Interface Registry v1.0*