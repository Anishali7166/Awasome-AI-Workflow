# Sovereign Master Constitution — Infrastructure Guidelines Template

**Version**: v1.0.0 (Boilerplate Template)
**Scope**: Template for governing sidecar containers, IPC, model runtimes, and local infrastructure.

---

## 1. Sidecar Architecture

### Hub-and-Spoke Topology
- **Hub**: Desktop Host (Tauri/Electron desktop app) — the ONLY component with internet access.
- **Spokes**: Sidecar containers running specialized services (OCR, AI models, local databases, etc.).
- **Communication**: Hub ↔ Spoke via encrypted local IPC only.

### Registered Sidecars

| Sidecar | Technology | Purpose | Port | Resource Profile |
|---------|-----------|---------|------|-----------------|
| `[Sidecar-A]` | [value] | [value] | [value] | [value] |
| `[Sidecar-B]` | [value] | [value] | [value] | [value] |

### Container Configuration (Docker Boilerplate)
```yaml
# Standard sidecar Dockerfile template
FROM <base-image>
WORKDIR /app
COPY requirements.txt .
RUN <install-dependencies-command>
COPY . .
EXPOSE ${PORT}
HEALTHCHECK --interval=10s --timeout=5s --retries=3 CMD curl -f http://localhost:${PORT}/health || exit 1
CMD ["<start-command>"]
```

### Resource Limits (per sidecar template)
| Resource | Default Limit | Hard Maximum | Enforcement |
|----------|--------------|-------------|-------------|
| CPU | [value] | [value] | [value] |
| RAM | [value] | [value] | [value] |
| Disk | [value] | [value] | [value] |
| PIDs | [value] | [value] | [value] |
| Network | [value] | [value] | [value] |

### Subprocess Honeypotting (Escape Detection)
- **Rule**: Native OS-level command execution is STRICT5 BANNED on the host OS native shell. All external binaries must execute within Sidecars.
- **Rule (Honeypot Bounds)**: Sidecar environments MUST contain simulated dummy files rigged with tripwires. If an autonomous agent attempts to read a Honeypot file, the Orchestrator will instantly trigger a tenant-level safety kill switch.

---

## 2. Ephemeral Workstation Architecture

### Principle
- **Rule**: Ephemeral or sacrificial tools MUST run in containers that are destroyed after every session.
- **Rule**: All storage is RAM-only, network is VPN-routed, and filesystem is read-only. No persistent state survives container shutdown.

### Container Specification (Compose Template)
```yaml
services:
  service-a:
    image: <docker-registry>/<image-name-a>:<tag>
    network_mode: "service:secure-vpn"
    volumes:
      - type: tmpfs          # RAM-only, no disk persistence
        target: /app/session
    read_only: true
    mem_limit: 512m
    cpus: 1.0
```

---

## 3. IPC Standards

### Protocol Selection
| Protocol | Use Case | Serialization |
|----------|----------|--------------|
| **gRPC + TLS** | [value] | [value] |
| **WebSocket + mTLS** | [value] | [value] |
| **Unix Socket** | [value] | [value] |

### Timeout Policies
| Operation Type | Timeout | Retry Policy |
|---------------|---------|-------------|
| Health check | [value] | [value] |
| Default RPC | [value] | [value] |

### Message Envelope
```protobuf
message CoreIPC {
  string request_id = 1;       // UUID v4 correlation ID
  string source = 2;           // source sidecar ID
  string target = 3;           // target sidecar ID
  string method = 4;           // RPC method name
  bytes payload = 5;           // Encoded payload
  int64 timestamp_ms = 6;      // Unix timestamp
}
```

---

## 4. Crash Recovery

### Degraded Mode
- **Rule**: When a sidecar is down, the Hub must still function for all other features.
- **Implementation**: Feature-specific fallbacks:
    - `[Sidecar-A]` down → fallback to `[Local-Fallback-Method]`
    - `[Sidecar-B]` down → disable feature and show unavailable warning

---

## 5. Report Encryption Pipeline

### Pipeline
```
[Tool Output] → [PII Scrubbing] → [Report Encryption (AES-256-GCM)] → [Encrypted Report Store]
```

### TTL Policy
| Report Source | Default TTL | Justification |
|:---|:---|:---|
| `[Report-Type-A]` | [value] | [value] |

---

## 6. Release Checklist
- [ ] All sidecars pass health check
- [ ] Resource limits configured and tested (CPU, RAM, Disk, PIDs)
- [ ] mTLS certificates valid and auto-rotation tested
- [ ] SBOM generated and archived
- [ ] Log format validated (structured JSON, PII-free)

---

## 7. Forensic-Derived Infrastructure Rules (Template)

This section contains custom infrastructure-specific rules promoted from audits and trackers. Developers can populate this section with their own rules.

### Rule INF.1: [Rule Title]
**Promoted:** [Date] | **Status:** PENDING/ACTIVE

- **Rule**: [Define your custom infrastructure rule here, e.g. sandboxing constraints or build requirements].

---
*Platform — Infrastructure Guidelines Template*
*Persona References: Matrix (architecture), Scribe (audit), Forge (builder), Sentry (defense)*