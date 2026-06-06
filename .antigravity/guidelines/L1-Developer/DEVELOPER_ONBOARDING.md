# 🚀 DEVELOPER ONBOARDING — Core

**Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++ | Sovereign-Certified
**Purpose**: Getting-started guide for new human developers and AI coding agents joining the Core ecosystem.

---

## 1. Prerequisites

### 1.1 System Requirements

| Component | Minimum | Recommended |
|:---|:---|:---|
| **OS** | [value] | [value] |
| **RAM** | [value] | [value] |
| **Storage** | [value] | [value] |
| **GPU** | [value] | [value] |
| **Node.js** | [value] | [value] |
| **Rust** | [value] | [value] |
| **pnpm** | [value] | [value] |
| **Docker** | [value] | [value] |
| **Git** | [value] | [value] |

### 1.2 Required Tools

```bash
# Install Rust
$ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Install pnpm
$ npm install -g pnpm@latest

# Install Tauri CLI
$ cargo install tauri-cli

# Install protobuf compiler (for gRPC)
$ choco install protoc        # Windows
$ brew install protobuf        # macOS
$ apt install protobuf-compiler  # Ubuntu

# Verify installations
$ node --version    # ≥ 20.x
$ rustc --version   # ≥ 1.80
$ pnpm --version    # ≥ 9.x
$ docker --version  # ≥ 24.x
```

---

## 2. Repository Setup

### 2.1 Clone & Bootstrap

```bash
# Clone the monorepo
$ git clone [REPO_URL] sovereign-core
$ cd sovereign-core

# Install all dependencies
$ pnpm install

# Set up environment
$ cp .env.example .env.local
# Edit .env.local with your local settings

# Build all packages
$ pnpm build

# Run the development server
$ pnpm dev
```

### 2.2 Monorepo Structure

```
sovereign-core/
├── apps/
│   ├── desktop/           # Tauri desktop app
│   ├── mobile/            # React Native mobile app
│   └── sidecars/          # AI sidecar containers
│   └── sidecars/          # AI sidecar containers
│       ├── text-ocr/
│       ├── audio-transcriber/
│       ├── memory-indexing/
│       └── agent-lightning/
├── packages/
│   ├── core/              # Shared business logic
│   ├── crypto/            # Encryption primitives
│   ├── ipc/               # Inter-process communication
│   ├── storage/           # Database layer (SQLCipher)
│   └── ui/                # Shared UI components
├── tools/
│   ├── core-compliance/   # Compliance CLI
│   └── db-migrate/        # Database migration tool
└── docs/                  # Guidelines (this directory)
```

### 2.3 Required Environment Variables

```env
# .env.local — NEVER commit this file
CORE_ENV=development
CORE_DB_KEY=<generate-with: openssl rand -hex 32>
CORE_LOG_LEVEL=debug
CORE_SIDECAR_PORT_BASE=8001
CORE_IPC_SECRET=<generate-with: openssl rand -hex 32>
```

---

## 3. Pre-Flight Checklist (MANDATORY)

> [!CAUTION]
> Every developer and AI agent MUST complete this checklist before writing a single line of code.

### 3.1 For Human Developers

- [ ] Read `DIRECTORY_MAP.md` (root entry point)
- [ ] Read `L2-Constitution/LEGAL_SECURITY.md` — at minimum §12 (Local Data Isolation)
- [ ] Read `L1-Developer/SE_INDEX.md` — identify which spoke files apply to your task
- [ ] Read the relevant `se/` spoke file(s) for your assigned work
- [ ] Verify your IDE has the required linters/formatters configured
- [ ] Run `pnpm build` successfully at least once
- [ ] Run `pnpm test` successfully at least once

### 3.2 For AI Coding Agents

- [ ] Read `DIRECTORY_MAP.md` → identify the correct layer
- [ ] Read `L2-Constitution/LEGAL_SECURITY.md` §12 and `L1-Developer/se/SE_TESTING.md` §7.5
- [ ] Read `L1-Developer/SE_INDEX.md` → Reading Priority matrix → load relevant spoke files
- [ ] Load task-specific context (see `.core-context.md` spec below)
- [ ] Verify: Am I using codenames? (SE §12) — never reference external repo names
- [ ] Verify: Am I following the branching strategy? (SE §4)

---

## 4. .core-context.md Specification

Every major module/package should contain a `.core-context.md` file that provides structured context for AI agents.

### 4.1 Template

```markdown
# Module: [module-name]

## Purpose
[One-line description of what this module does]

## Key Files
- `src/index.ts` — Entry point
- `src/types.ts` — Type definitions
- [other key files]

## Dependencies
- Internal: [packages/core, packages/crypto, ...]
- External: [zod, drizzle-orm, ...]

## Architecture Notes
[Any critical architectural decisions or constraints]

## Common Pitfalls
- [Pitfall 1: Description + how to avoid]
- [Pitfall 2: Description + how to avoid]

## Testing Notes
- Unit tests in `__tests__/`
- Integration tests require [setup]
- Coverage minimum: [X%]
```

### 4.2 Placement Rules

| Location | When Required |
|:---|:---|
| `packages/*/` | [value] |
| `apps/*/src/features/*/` | [value] |
| `apps/sidecars/*/` | [value] |

---

## 5. Development Workflow

### 5.1 Daily Workflow

```
1. Pull latest:     $ git pull origin develop
2. Create branch:   $ git checkout -b feature/COMP-XXXX-short-description
3. Code:            Follow SE §1 coding standards
4. Test:            $ pnpm test --filter=<package>
5. Commit:          Follow SE §4 commit conventions
6. Push:            $ git push origin feature/COMP-XXXX-short-description
7. Open PR:         Follow SE §5 PR template
```

### 5.2 Commit Convention

```
<type>(<scope>): <short description>

Types: feat | fix | refactor | docs | test | ci | perf | security
Scope: core | crypto | ipc | storage | ui | desktop | mobile | sidecar

Examples:
  feat(core): add contact enrichment pipeline
  fix(crypto): resolve key rotation race condition
  security(storage): patch SQLCipher version to 4.6.1
```

### 5.3 PR Requirements

| Requirement | Minimum |
|:---|:---|
| Code review approvals | [value] |
| CI pipeline pass | [value] |
| Test coverage | [value] |
| Documentation | [value] |
| Codenames | [value] |

---

## 6. Sidecar Development

### 6.1 Local Sidecar Setup

```bash
# Start all sidecars
$ docker compose -f docker-compose.dev.yml up -d

# Start specific sidecar
$ docker compose -f docker-compose.dev.yml up text-ocr -d

# View sidecar logs
$ docker compose -f docker-compose.dev.yml logs -f text-ocr

# Rebuild after changes
$ docker compose -f docker-compose.dev.yml build text-ocr
```

### 6.2 Sidecar Development Rules

- MUST use the canonical IPC interface (`packages/ipc`)
- MUST implement the `/health` endpoint
- MUST handle OOM-kill gracefully (WAL replay)
- MUST not exceed assigned memory limits
- MUST verify model integrity on startup (SHA-256)

---

## 7. Troubleshooting

### 7.1 Common Issues

| Problem | Solution |
|:---|:---|
| `pnpm install` fails | [value] |
| Tauri build fails | [value] |
| Sidecar won't start | [value] |
| Tests fail on fresh clone | [value] |
| SQLCipher "not authorized" | [value] |
| gRPC connection refused | [value] |

### 7.2 Getting Help

1. Check `.core-context.md` in the relevant package
2. Search existing ADRs in `docs/adrs/`
3. Check the `L1-Developer/se/` spoke file for your domain
4. Ask in the development channel

---
*Core — DEVELOPER ONBOARDING v0.0.0 — Layer 1 — Developer Bible*
*Created: 2026-04-29 | Next Review: 2026-07-29 (Quarterly)*