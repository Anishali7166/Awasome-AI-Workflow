# Sovereign Master Constitution — OSINT Guidelines Template

**Version**: v1.0.0 (Boilerplate Template)
**Scope**: Template for governing OSINT enrichment, social profile discovery, web scraping, and external research.

---

## 1. Enrichment Consent

### Opt-In Requirement
- **Rule**: OSINT enrichment is NEVER automatic. User must explicitly trigger enrichment per-contact.
- **Implementation**: Confirm with the user before performing any external network lookup on their contacts.

### Labeling
- **Rule**: All enriched data carries `[ENRICHED_BY_OSINT]` metadata tag.
- **Implementation**: Display a visual indicator (e.g., search icon) next to any field populated by external lookups.

---

## 2. Source Legality

### Allowed Sources Template

| Source | API | Legality | Rate Limit |
|--------|-----|---------|------------|
| `[Search-Engine-API]` | [value] | [value] | [value] |
| `[Developer-Platform-API]` | [value] | [value] | [value] |
| `[Public-Registry]` | [value] | [value] | [value] |

### Banned Sources
- ❌ **Scraping social media profiles behind login walls** (platform ToS violations)
- ❌ **Dark web sources** (high risk)
- ❌ **Data brokers** without data origin transparency
- ❌ **Leaked databases** (obtained through data breaches)

---

## 3. Verification Thresholds

### Confidence Tier System
| Confidence Range | Badge | Color | Action |
|-----------------|-------|-------|--------|
| **High** | [value] | [value] | [value] |
| **Medium** | [value] | [value] | [value] |
| **Low** | [value] | [value] | [value] |

### Verification Methods
| Method | Confidence Boost | Description |
|--------|-----------------|-------------|
| Exact match | [value] | [value] |
| Multiple source corroboration | [value] | [value] |

---

## 4. Rate & Depth Limits

### Per-User Enrichment Limits
- **Rule**: Limit the frequency of external queries per user.
- **Implementation**: Enforce hourly and daily caps to prevent abuse.

### Recursive Depth Restraints
- **Rule (Max-Depth Circuit Breaker)**: Autonomous research agents naturally enter loops on infinite-scroll or redirect pages.
- **Implementation**: Any automated research agent MUST respect a hard execution limit of `Max Hops: 3` and voluntarily terminate to prevent resource exhaust.

---

## 5. Privacy & Data Treatment

### Data Anonymization
- **Rule**: Queries sent to external APIs must be anonymized.
- **Implementation**: Scrub PII (names, emails, phones) from raw URL paths and headers before transmitting.

---
*Platform — OSINT Guidelines Template*