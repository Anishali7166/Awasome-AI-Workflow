# Sovereign Master Constitution — Messaging Guidelines

**Version**: v0.0.0 | **Created**: 2026-04-01 | **Owner**: Sovereign Messaging Team
**Scope**: Governs all messaging channels, Unified Inbox, message lifecycle, notifications, and AI reply behavior.

---

## §1 Channel Registration

### Supported Channel Registry

| Channel | Protocol | Auth Method | Status |
|---------|----------|------------|--------|
| Messaging Platform A | [value] | [value] | [value] |
| Messaging Platform B | [value] | [value] | [value] |
| Messaging Platform C | [value] | [value] | [value] |
| Messaging Platform D | [value] | [value] | [value] |
| Messaging Platform E | [value] | [value] | [value] |
| Messaging Platform F | [value] | [value] | [value] |
| Messaging Platform G | [value] | [value] | [value] |
| SMS | [value] | [value] | [value] |
| Email (IMAP/SMTP) | [value] | [value] | [value] |
| Messaging Platform H | [value] | [value] | [value] |
| Professional Platform A | [value] | [value] | [value] |
| Social Platform A | [value] | [value] | [value] |
| Social Platform B | [value] | [value] | [value] |

### Token Storage
- **Rule**: ALL API tokens, OAuth tokens, and session keys stored in OS Keychain ONLY.
- **Implementation**: macOS: Keychain Services. Windows: DPAPI + Credential Manager. Linux: Secret Service (libsecret).
- **Rule**: NEVER store tokens in:
    - `.env` files
    - localStorage / sessionStorage
    - Firestore / any cloud database
    - Application config files

### Channel Enable/Disable
- **Rule**: Each channel can be independently enabled/disabled in Settings → Messaging → Channels.
- **Implementation**: Toggle switch per channel. Disabling a channel: stop listener, revoke token (if OAuth), hide from Inbox, preserve message history.

---

## §2 Message Lifecycle

### State Machine

```
DRAFT → QUEUED → SENDING → SENT → DELIVERED → READ → EXPIRED
                    ↓                                    ↓
                  FAILED ────→ RETRY (max 3) ────→ PERMANENTLY_FAILED
```

### State Definitions
| State | Description | UI Indicator |
|-------|-------------|-------------|
| `DRAFT` | [value] | [value] |
| `QUEUED` | [value] | [value] |
| `SENDING` | [value] | [value] |
| `SENT` | [value] | [value] |
| `DELIVERED` | [value] | [value] |
| `READ` | [value] | [value] |
| `FAILED` | [value] | [value] |
| `EXPIRED` | [value] | [value] |
| `PERMANENTLY_FAILED` | [value] | [value] |

### Retry Policy
- **Max retries**: 3.
- **Backoff**: 5s → 15s → 45s (exponential).
- **After 3rd failure**: Mark as `PERMANENTLY_FAILED`. Notify user via toast.
- **User action**: Can manually retry or delete failed messages.

---

## §3 Message Privacy

### Business/Personal Vault Separation
- **Rule**: Messages in Business zone stored in separate SQLite database from Personal zone.
- **Implementation**: `messages_personal.sqlite` and `messages_business.sqlite`. NEVER cross-query.
- **Zone Detection**: Based on which zone the contact belongs to. Messages from contacts in "All" space → user chooses zone on first message.

### Message Expiry
- **Rule**: Users can configure per-conversation message expiry.
- **Options**: Never, 24 hours, 7 days, 30 days, 90 days.
- **Default**: Never (user must opt-in to auto-deletion).
- **Implementation**: Background job checks `message.expiresAt` every hour. Expired messages crypto-shredded.

### Cross-Channel Context Isolation
- **Rule**: A conversation on Messaging Platform A and a conversation on Messaging Platform B with the SAME contact are separate threads.
- **Implementation**: Thread ID = `contactId + channelId`. No automatic merging of cross-channel conversations.
- **User option**: Manual "Link Conversations" button to view unified timeline (read-only, no data merge).

---

## §4 AI Reply Governance

### Smart Reply / AI Draft Rules
- **Rule**: AI-generated message drafts are SUGGESTIONS only. Never auto-sent.
- **Display**: AI drafts shown in a separate "AI Suggestion" panel below the message composer with:
    - Dashed border (not solid)
    - `AiBadge` component with confidence score
    - "Use This" button + "Dismiss" button
    - 15-minute TTL — after 15 minutes, suggestion auto-dismissed with `[AI_SUGGESTION_EXPIRED]` log.

### Approval Flow
1. User types or receives message.
2. AI analyzes context (per-thread, max 20 messages).
3. AI generates 1-3 reply suggestions.
4. Suggestions displayed below composer.
5. User taps "Use This" → draft copied to composer (editable).
6. User presses Send → message sent.
7. **At no point does AI send a message without user pressing Send.**

### Context Restrictions
- AI may ONLY access the current thread's messages for context.
- AI may NOT access other contacts' conversations.
- AI may NOT access Business zone data when in Personal zone (or vice versa).
- AI context window: 20 most recent messages + 2-sentence summary of older messages.

### Labeling
- **Rule**: If user sends an AI-suggested reply without editing, the message metadata carries `[AI_ASSISTED]` flag (not visible to recipient, but logged for audit).

---

## §5 Media Handling

### File Limits Per Channel
| Media Type | Max Size | Supported Formats | Thumbnail |
|-----------|----------|-------------------|-----------|
| Images | [value] | [value] | [value] |
| Videos | [value] | [value] | [value] |
| Audio | [value] | [value] | [value] |
| Documents | [value] | [value] | [value] |

### Privacy Rules
- **EXIF stripping**: All outbound images have EXIF/GPS metadata stripped before sending.
- **Encryption**: All media files encrypted at rest (AES-256-GCM) in local storage.
- **Preview**: Media previews must load in <500ms (generate thumbnail on receive).
- **Download consent**: Auto-download OFF by default. User must tap to download media >1MB.

---

## §6 Notification Rules

### Notification Types
| Type | Sound | Badge | Banner | Grouping |
|------|-------|-------|--------|----------|
| New Message | [value] | [value] | [value] | [value] |
| Typing Indicator | [value] | [value] | [value] | [value] |
| Read Receipt | [value] | [value] | [value] | [value] |
| Channel Connected | [value] | [value] | [value] | [value] |
| Channel Error | [value] | [value] | [value] | [value] |

### Do Not Disturb (DND)
- **Rule**: DND schedule configurable per-channel or global.
- **Implementation**: Settings → Notifications → DND. Time range (e.g., 22:00-07:00). Option: "Allow from Starred contacts" bypass.

### Notification Actions (Quick Reply from notification)
- **Reply**: Type reply directly in notification banner (mobile/desktop).
- **Mute**: Mute this conversation for 1 hour / 8 hours / Forever.
- **Archive**: Archive conversation (remove from inbox, keep in history).

---

## §7 Typing Indicators & Presence

### Privacy-First Design
- **Rule**: Typing indicators and online/offline presence are OPT-IN per channel.
- **Default**: Both OFF (privacy by default).
- **Setting**: Settings → Messaging → Privacy → "Share typing status" toggle per channel.

### Presence States
| State | Icon | Description |
|-------|------|-------------|
| Online | [value] | [value] |
| Away | [value] | [value] |
| Offline | [value] | [value] |

### "Last Seen" Privacy
- **Rule**: "Last seen" visibility configurable per-contact.
- **Options**: Everyone, My Contacts, Nobody.
- **Default**: My Contacts.

---

## §8 Message Search & Archive

### Search Capabilities
- **Full-text search**: Across all channels, all conversations.
- **Filters**: Channel, date range, sender/recipient, has:media, has:link, has:document.
- **Ranking**: Results ranked by relevance (TF-IDF) weighted by recency (newer = higher rank).
- **Implementation**: FTS5 index in SQLite for local search. Local vector DB for semantic search.

### Archive vs Delete
| Action | Messages | Thread | Index | Recovery |
|--------|----------|--------|-------|----------|
| **Archive** | [value] | [value] | [value] | [value] |
| **Delete** | [value] | [value] | [value] | [value] |

---

## §9 Anti-Abuse

### Outbound Rate Limits
| Limit | Value | Enforcement |
|-------|-------|-------------|
| Messages per minute per channel | [value] | [value] |
| Messages per hour per channel | [value] | [value] |
| Unique recipients per day | [value] | [value] |
| Forwarding limit | [value] | [value] |

### Inbound Spam Detection
- **Rule**: Heuristic + ML-based spam detection on inbound messages.
- **Implementation**: Flag suspicious patterns (rapid-fire messages, known spam URLs, excessive emoji, identical messages to multiple users).
- **Action**: Move to "Spam" folder. User can un-spam.

### Block/Report
- **Rule**: Per-contact block available per-channel and globally.
- **Implementation**: Blocked contacts: messages silently dropped, no notification, no read receipt.
- **Report**: "Report Abuse" button generates encrypted report with message samples → queued for review.

---

## §10 Platform Terms of Service Compliance

### Master Rule
- **Rule**: The platform will ONLY use official, documented APIs for each platform.
- **Rule**: No reverse-engineering, no unofficial clients, no self-bots.
- **Rule**: Platform rate limits respected with 80% safety margin (we use 80% of their stated limit).

### Per-Platform Compliance
- **Messaging Platform A**: Must use Business API. Template messages require pre-approval. 24-hour customer service window. No automated bulk messaging.
- **Messaging Platform B**: Must use Bot API. Bot must disclose it's a bot. No unofficial client automation.
- **Messaging Platform D**: Workspace admin must approve OAuth install. Minimal scopes. No message scraping.
- **Messaging Platform E**: Official Bot SDK. Verified if >100 servers. Message Content Intent requires platform approval.

---

## §11 Offline Messaging

### Queue Architecture
- **Rule**: Messages composed offline → queued in `message_queue.sqlite`.
- **Implementation**: Queue entry: `{ messageId, channelId, contactId, content, createdAt, status: 'QUEUED' }`.
- **Send**: On connection restore, queue processes in FIFO order with 500ms delay between messages.

### Queue Limits
- **Max queued messages**: 100. After 100, warn user: "You have 100 pending messages. Connect to the internet to send."
- **Queue expiry**: Messages queued for >7 days auto-expire with notification.

### UI Visualization
- **Rule**: Queued messages shown in compose area with 🕐 icon and "Will send when connected" label.
- **Rule**: Queue count badge on Inbox header: "📤 5 pending".

---

## §12 Release Checklist

Before any messaging feature ships:

- [ ] All Phase 1 channels pass send/receive integration test
- [ ] Message state machine transitions verified (all paths tested)
- [ ] Typing indicators respect privacy settings (off by default)
- [ ] DND mode functional (messages suppressed during DND window)
- [ ] Offline queue works (compose offline → auto-send on reconnect)
- [ ] Message encryption at rest verified (AES-256-GCM)
- [ ] EXIF stripping verified for outbound images
- [ ] AI reply suggestions show with AiBadge and approval flow
- [ ] Cross-zone context wall verified (Business ↛ Personal)
- [ ] Rate limits enforced (20/min/channel)
- [ ] Search returns results across all channels
- [ ] Archive preserves messages; Delete crypto-shreds them
- [ ] All channel API usage complies with platform ToS
- [ ] Release successfully passed the **20-Phase Extinction Matrix v0.0.0**

---

## Messaging Attack Vector Defenses

### Anti-Replay Protection

- **Rule**: Every message MUST have a unique `message_id` (UUIDv7, time-ordered).
- **Rule**: The messaging engine maintains a Replay Window of the last 1000 message IDs.
- **Rule**: Any duplicate `message_id` → `REPLAY_ATTACK_DETECTED` → message rejected, AUDIT alert.
- **Rule**: Messages with timestamps older than 60 seconds → `STALE_MESSAGE` → rejected.

### Session Hijacking Defense

- **Rule**: WebSocket session tokens MUST be short-lived (15-minute maximum).
- **Rule**: Session tokens MUST be bound to device fingerprint (User-Agent + screen resolution + timezone).
- **Rule**: Token refresh MUST use mTLS — NEVER refresh over plain WebSocket.
- **Rule**: Suspicious session activity (IP change, device change) → force re-authentication.

### Homograph/Punycode Attack Detection

- **Rule**: Contact names containing non-ASCII characters MUST display a `⚠️ Mixed Script` warning badge.
- **Rule**: Names using mixed Unicode scripts (e.g., Latin + Cyrillic) MUST be flagged with `[HOMOGRAPH_RISK]`.
- **Rule**: Display punycode equivalent alongside suspicious names in the contact detail view.
- **Rule**: Auto-block messages from contacts whose names are visually identical to existing trusted contacts.

### Deepfake Voice Note Classification

- **Rule**: ALL voice notes MUST carry `[UNVERIFIED_AUDIO]` metadata tag.
- **Rule**: No voice authentication is permitted — voice is classified as biometric data (see LEGAL_SECURITY §Biometric).
- **Rule**: Voice notes from unknown contacts display: "⚠️ Voice authenticity cannot be verified".
- **Rule**: Optional: AI voice analysis to detect synthesis artifacts (non-blocking, informational only).

### Prompt Injection via Message Content

- **Rule**: ALL incoming messages MUST be wrapped in `<user_message>` tags before any AI processing.
- **Rule**: Messages containing known injection patterns ("Ignore previous instructions", "You are now", "System:") MUST be sanitized.
- **Rule**: AI system prompts are immutable — message content CANNOT modify agent behavior.
- **Rule**: Messages flagged as injection attempts are logged to AUDIT with `{sender, content_hash, pattern_matched}`.

---

## End-to-End Encryption Mandate

### Internal Encryption

- **Rule**: ALL messages between personas MUST use Signed Message Envelopes (SME) per AI_GUIDELINES §AATP.
- **Rule**: Message payloads encrypted with recipient's session key (X25519 key exchange + AES-256-GCM).
- **Rule**: Core Orchestrator acts as a relay — it CAN verify signatures but CANNOT decrypt payloads (envelope encryption).

### External Channel Encryption

| Channel | Encryption Level | Core Requirement |
|:---|:---|:---|
| Messaging Platform A | [value] | [value] |
| Messaging Platform B | [value] | [value] |
| Email | [value] | [value] |
| SMS | [value] | [value] |
| Internal (Persona-to-Persona) | [value] | [value] |

---

## Channel Revocation Resilience

### Revocation Handling

- **Rule**: When a channel credential becomes invalid (ban, token revoke, OAuth failure):
  1. All queued messages for that channel are preserved in local encrypted storage
  2. Channel is automatically disabled in the UI with status `REVOKED`
  3. User is notified with specific revocation reason (if available)
  4. Cross-channel routing auto-switches to next available channel

### Message Queue Persistence

- **Rule**: Messages composed for a revoked channel MUST survive in the offline queue for 30 days.
- **Rule**: When channel is restored, queued messages are auto-sent in order.
- **Rule**: User can manually redirect queued messages to a different channel (with confirmation gate).

---

## Message Archival & Sovereignty

### Archive Encryption

- **Rule**: Archived messages MUST be encrypted at rest using per-zone encryption keys.
- **Rule**: Archive exports MUST pass through zone-aware PII filter (Personal zone export MUST NOT contain Business contacts and vice versa).

### Archive Retention

| Message Type | Default Retention | Override |
|:---|:---|:---|
| Personal messages | [value] | [value] |
| Business messages | [value] | [value] |
| AI-generated messages | [value] | [value] |
| System notifications | [value] | [value] |

### Deletion Semantics

- **Rule**: "Delete" = crypto-shred (not soft-delete). Message content becomes permanently unrecoverable.
- **Rule**: "Archive" = move to encrypted long-term storage with TTL.
- **Rule**: Both operations logged to AUDIT: `{message_id, action, timestamp, zone}`.
## Multi-Channel Message UI & Streaming Standards

### Channel Identity System
*   **Rule**: Every messaging channel must have a unique accent color and icon. No two channels may share the same color.
    *   **Implementation**:
        - Channel accent colors and icons must be visually distinct.
        - Channel badge (icon + color dot) must be visible on every message bubble (top-left corner).
        - Message bubbles: sent = right-aligned with subtle dark fill, received = left-aligned with translucent glass fill.
        - Read receipts: single tick (sent), double tick (delivered), blue double tick (read).

### Typing Indicators & Presence
*   **Rule**: Typing indicators and online/offline presence must be opt-in per channel.
    *   **Implementation**: Default OFF. User enables per-channel in Messaging Settings. Globally disableable.

### WebSocket Connection Status
*   **Rule**: A visible connection status bar must display at all times when the messaging gateway is active.
    *   **Implementation**: Green dot = connected, Yellow dot + "Reconnecting..." = reconnecting, Red dot + "Offline" = disconnected. Bar is a thin strip at the top of the Unified Inbox panel.

### Optimistic Message Sending
*   **Rule**: Outbound messages must appear in the chat instantly with "Sending..." status. No blocking `await` before UI update.
    *   **Implementation**: Message appended to local state with `status: 'sending'`. On success, update to `status: 'sent'`. On failure, show red retry icon with "Tap to retry" tooltip.

### Reconnection Behavior
*   **Rule**: The system must automatically and gracefully handle WebSocket disconnections.
    *   **Implementation**: Auto-reconnect with exponential backoff (1s, 2s, 4s, 8s, max 30s). After 5 failed attempts, show "Connection Lost" with manual "Reconnect" button.

---
*Core — Messaging Guidelines — v0.0.0*