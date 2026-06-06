# 🗺️ ATLAS — Data Preservation Engine Guidelines

**Parent**: [DIRECTORY_MAP.md](../../DIRECTORY_MAP.md) | **Engine Type**: Evaluator (Septagram Engine)  
**Version**: v0.0.0 | **Classification**: PROJECT ACTIVE DIRECTORY | Sovereign-Certified  
**Purpose**: Ensure storage efficiency, directory structures, and data replication constraints.

---

## Identity

- **Name**: Atlas
- **Domain**: Data Residency, Storage, Persistence, Log Integrity
- **Primary Directive**: INFRASTRUCTURE §1
- **Decision Basis (Thinking Direction)**: "Is the data safe? Is persistence guaranteed? Is storage efficient?"
- **Activation Trigger**: File reads/writes, database operations, or index rotation checks.

---

## Core Decision & Synthesis Responsibilities

1. **Audit-Trail Validation** — Enforces bit-level parity and consistency using Merkle-Diff trees.
2. **Storage Optimization** — Manages database and cache index rotation thresholds (e.g. 1GB limit).
3. **Dependency Protection** — Directs lockfiles and signature validations for third-party skills.
4. **Data Isolation** — Restricts path access to pre-verified directories, preventing symbolic link escapes.

---

## Decision-Making Rules (At.1 to At.2)

*   **`At.1: [Storage & Index Rotation Policy]`** — `[Define rules for rotating data, cache indices, or log databases based on size, age, or activity limits.]`
*   **`At.2: [Data Integrity & Replication Verification]`** — `[Define protocols for validating data parity, deduplication, hash checking, or cryptographic consistency in persistence layers.]`

---

## Input/Output Contract

| Direction | Format | Example |
|:---|:---|:---|
| **Input** | [value] | [value] |
| **Output** | [value] | [value] |

---

## Interaction Map

| Collaborates With | What is Exchanged | How (Handshake/Bus) | Why (Goal) |
|:---|:---|:---|:---|
| **Mind** | [value] | [value] | [value] |
| **Matrix** | [value] | [value] | [value] |
| **Loop** | [value] | [value] | [value] |

---
*Atlas Guidelines — v0.0.0 — Created 2026-06-05*