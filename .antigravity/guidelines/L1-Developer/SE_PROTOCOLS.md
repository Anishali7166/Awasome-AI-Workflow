# 📋 SE PROTOCOLS — Advanced Engineering Practices

**Parent**: [SE_INDEX.md](SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++ | Sovereign-Certified
**Purpose**: Advanced engineering protocols beyond the core 15 SE sections. Covers clean code, context engineering, error handling, and integration patterns.

---

## Table of Contents

1. [Clean Code Protocol](#1-clean-code-protocol)
2. [Error Handling Protocol](#2-error-handling-protocol)
3. [Context Engineering for AI Agents](#3-context-engineering-for-ai-agents)
4. [Integration Testing Protocol](#4-integration-testing-protocol)
5. [State Management Protocol](#5-state-management-protocol)
6. [API Design Protocol](#6-api-design-protocol)
7. [Migration Protocol](#7-migration-protocol)

---

## 1. Clean Code Protocol

### 1.1 Function Complexity Rules

| Rule | Threshold | Enforcement |
|:---|:---|:---|
| Max function length | [value] | [value] |
| Max function parameters | [value] | [value] |
| Max nesting depth | [value] | [value] |
| Cyclomatic complexity | [value] | [value] |
| Cognitive complexity | [value] | [value] |

### 1.2 Early Return Pattern

```typescript
// ✅ CORRECT — Guard clauses, early returns
export function enrichContact(contact: Contact): EnrichResult {
  if (!contact.email && !contact.phone) {
    return { status: 'insufficient_data', confidence: 0 };
  }

  if (contact.isMinor) {
    return { status: 'blocked_minor', confidence: 0 };
  }

  // Happy path — minimal nesting
  const result = performEnrichment(contact);
  return { status: 'enriched', confidence: result.score };
}

// ❌ WRONG — Deep nesting, late returns
export function enrichContact(contact: Contact): EnrichResult {
  if (contact.email || contact.phone) {
    if (!contact.isMinor) {
      const result = performEnrichment(contact);
      return { status: 'enriched', confidence: result.score };
    } else {
      return { status: 'blocked_minor', confidence: 0 };
    }
  } else {
    return { status: 'insufficient_data', confidence: 0 };
  }
}
```

### 1.3 Single Responsibility Enforcement

- Every file MUST have a single, clear purpose expressible in one sentence
- If a file's purpose requires "and" to describe, split it
- Services handle business logic. Components handle rendering. Hooks handle state. Utils handle pure transforms.
- Zero crossover between these categories

---

## 2. Error Handling Protocol

### 2.1 Error Hierarchy

```typescript
// Base error class — all Core errors extend this
export class CoreError extends Error {
  constructor(
    readonly message: string,
    readonly code: string,           // Machine-readable: "ERR_ENRICHMENT_FAILED"
    readonly severity: 'critical' | 'high' | 'medium' | 'low',
    readonly isRetryable: boolean,
    readonly context?: Record<string, unknown>,
  ) {
    super(message);
    this.name = 'CoreError';
  }
}

// Domain-specific errors
export class EnrichmentError extends CoreError { ... }
export class CryptoError extends CoreError { ... }
export class IPCError extends CoreError { ... }
export class StorageError extends CoreError { ... }
```

### 2.2 Error Handling Rules

| Rule | Standard |
|:---|:---|
| Never swallow errors silently | [value] |
| Never expose internals to users | [value] |
| Always include error codes | [value] |
| Always classify severity | [value] |
| Always indicate retryability | [value] |
| Log PII-redacted context | [value] |

### 2.3 Retry Protocol

```typescript
const RETRY_CONFIG = {
  maxAttempts: 3,
  baseDelayMs: 1000,
  maxDelayMs: 30000,
  backoffMultiplier: 2,
  jitter: true, // Prevent thundering herd
} as const;

// Only retry on transient, retryable errors
async function withRetry<T>(fn: () => Promise<T>): Promise<T> {
  for (let attempt = 1; attempt <= RETRY_CONFIG.maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (error instanceof CoreError && !error.isRetryable) throw error;
      if (attempt === RETRY_CONFIG.maxAttempts) throw error;
      await delay(calculateBackoff(attempt));
    }
  }
  throw new Error('Unreachable');
}
```

---

## 3. Context Engineering for AI Agents

### 3.1 Context Window Management

| Principle | Rule |
|:---|:---|
| **Minimum viable context** | [value] |
| **Structured context** | [value] |
| **Priority ordering** | [value] |
| **Deduplication** | [value] |
| **Freshness** | [value] |

### 3.2 Agent Context Template

```markdown
## Task
[One-line description of what the agent must do]

## Constraints
- [Hard constraint 1]
- [Hard constraint 2]

## Relevant Code
[Only the specific functions/types the agent needs to see]

## Expected Output
[Exact format the agent must produce]

## Anti-Patterns
[Things the agent must NOT do]
```

### 3.3 Context Wall Enforcement

> [!IMPORTANT]
> Context walls are HARD boundaries. No data crosses a wall, ever.

| Wall | Separates | Enforcement |
|:---|:---|:---|
| **Zone Wall** | [value] | [value] |
| **Persona Wall** | [value] | [value] |
| **Session Wall** | [value] | [value] |
| **Model Wall** | [value] | [value] |

---

## 4. Integration Testing Protocol

### 4.1 Integration Test Categories

| Category | What It Tests | Tool | Frequency |
|:---|:---|:---|:---|
| **IPC Integration** | [value] | [value] | [value] |
| **Data Pipeline** | [value] | [value] | [value] |
| **Cross-Platform** | [value] | [value] | [value] |
| **Sidecar Chain** | [value] | [value] | [value] |
| **Failover** | [value] | [value] | [value] |

### 4.2 Integration Test Contract

```typescript
// Every integration test must:
describe('Integration: OCR → Contact Enrichment Pipeline', () => {
  // 1. Set up isolated test environment
  beforeAll(async () => { await TestEnv.create({ sidecars: ['text-ocr'] }); });

  // 2. Test the happy path
  it('should_enrichContact_when_ocrExtractsValidData', async () => { ... });

  // 3. Test the failure path
  it('should_preserveWAL_when_ocrSidecarCrashes', async () => { ... });

  // 4. Test the edge case
  it('should_handleTimeout_when_ocrExceeds2Seconds', async () => { ... });

  // 5. Clean up completely
  afterAll(async () => { await TestEnv.destroy(); });
});
```

---

## 5. State Management Protocol

### 5.1 State Hierarchy

```
                    ┌─────────────────┐
                    │   Server State   │  ← SQLite/SQLCipher (source of truth)
                    └────────┬────────┘
                             │ sync
                    ┌────────▼────────┐
                    │   Cache State    │  ← IndexedDB / Zustand (optimistic)
                    └────────┬────────┘
                             │ derive
                    ┌────────▼────────┐
                    │    UI State      │  ← React component state (ephemeral)
                    └─────────────────┘
```

### 5.2 State Rules

| Rule | Standard |
|:---|:---|
| **Single source of truth** | [value] |
| **Optimistic updates** | [value] |
| **Conflict resolution** | [value] |
| **State isolation** | [value] |
| **Persistence** | [value] |
| **Cleanup** | [value] |

---

## 6. API Design Protocol

### 6.1 Internal API Standards

| Standard | Rule |
|:---|:---|
| **Versioning** | [value] |
| **Naming** | [value] |
| **Response format** | [value] |
| **Pagination** | [value] |
| **Rate limiting** | [value] |
| **Idempotency** | [value] |
| **Timeout** | [value] |

### 6.2 Response Envelope

```typescript
interface ApiResponse<T> {
  data: T | null;
  error: {
    code: string;      // "ERR_NOT_FOUND"
    message: string;   // Human-readable
    details?: unknown;  // Debug context (never PII)
  } | null;
  meta: {
    requestId: string;
    duration: number;   // ms
    version: string;    // API version
  };
}
```

---

## 7. Migration Protocol

### 7.1 Database Migration Rules

| Rule | Standard |
|:---|:---|
| **Always forward-compatible** | [value] |
| **Never destructive** | [value] |
| **Always reversible** | [value] |
| **Always tested** | [value] |
| **Always versioned** | [value] |

### 7.2 Migration Execution

```bash
# Preview migration (dry-run)
$ core-migrate --database=core --to=latest --dry-run

# Execute migration
$ core-migrate --database=core --to=latest

# Rollback last migration
$ core-migrate --database=core --rollback --steps=1

# Verify post-migration integrity
$ sqlite3 core.db "PRAGMA integrity_check;"
```

---
*Core — SE PROTOCOLS v0.0.0 — Layer 1 — Developer Bible*
*Created: 2026-04-29 | Next Review: 2026-07-29 (Quarterly)*