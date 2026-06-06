# 🗂️ UNIVERSAL SOVEREIGN — DIRECTORY MAP
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++ | Sovereign-Certified
**Purpose**: Root navigation guide for the Governance Framework.

---

## Layer Architecture

All paths are relative to the workspace root:

```
.antigravity/
│
├── agents/
│   └── agents.md                            # 🤖 AI Agent behavior constitution
│
├── guidelines/
│   ├── DIRECTORY_MAP.md                     # 🗺️ You are here — navigation index
│   ├── BOOTSTRAP_CONTEXT.md                 # 🧠 AI AGENT ENTRY POINT — read before any task
│   ├── MEMORY.md                            # 💾 Session Decision Log (qualitative)
│   ├── ERRORS.md                            # ⚠️ Failure Log & Anti-Patterns
│   ├── Audit Files/                         # 🔍 Prior Repository Audit Reports
│   │   └── Repo Audit/                      #   130+ sequential audit markdown files
│   │
│   ├── L1-Developer/                        # 👩‍💻 Technical standards for human developers
│   │   ├── SE_INDEX.md                      # Hub: navigation into 15 SE spoke files
│   │   ├── SOFTWARE_ENGINEERING_GUIDELINES.md # Full monolith (reference)
│   │   ├── SE_PROTOCOLS.md                  # Advanced: clean code, errors, API protocols
│   │   ├── OPERATIONS_RUNBOOK.md            # Deployment, monitoring, DR runs
│   │   ├── RELEASE_MANAGEMENT.md            # Semver, channels, staged rollout, changelog
│   │   ├── DEVELOPER_ONBOARDING.md          # Setup, pre-flight checklist
│   │   └── se/                              # 15 modular SE spoke files
│   │       ├── SE_CODING.md                 #   §1: Language matrix, style rules
│   │       ├── SE_STRUCTURE.md              #   §2: Canonical project layout
│   │       ├── SE_NAMING.md                 #   §3: Code identifiers, sovereign names
│   │       ├── SE_VERSION_CONTROL.md        #   §4: Branch strategy, commits, tags
│   │       ├── SE_PR_PROTOCOL.md            #   §5: PR template, review, merge gates
│   │       ├── SE_CICD.md                   #   §6: Pipeline stages, secrets
│   │       ├── SE_TESTING.md                #   §7: Test pyramid, 20-Phase Matrix
│   │       ├── SE_DEPENDENCIES.md           #   §8: SBOM, deny list
│   │       ├── SE_MAINTENANCE.md            #   §9: Preventive/corrective, SLAs
│   │       ├── SE_TECH_DEBT.md              #   §10: Debt budget, classification
│   │       ├── SE_DOCUMENTATION.md          #   §11: ADRs, inline comments
│   │       ├── SE_CODENAMES.md              #   §12: Codename registry
│   │       ├── SE_SECURITY.md               #   §13: Secure coding, review triggers
│   │       ├── SE_PERFORMANCE.md            #   §14: Performance budgets, profiling
│   │       └── SE_RELEASE.md                #   §15: Release process, rollback
│   │
│   ├── L2-Constitution/                     # 🏛️ Project constitution & compliance
│   │   ├── AI_GUIDELINES.md                 # prompt compilers, agent architectures
│   │   ├── EXTINCTION_MATRIX_PROTOCOL.md    # 20-Phase test execution manual
│   │   ├── LEGAL_SECURITY.md                # DPDP, crypto-shredding, breach response
│   │   ├── DATA_SOVEREIGNTY_GUIDELINES.md   # Residency, consent, encryption at rest
...
│   │   ├── supply_chain_guidelines.md       # SBOM, mirrors, model chain
│   │   ├── incident_response_guidelines.md  # P0-P4 detection, containment
...
│   │   └── GUIDELINE_GOVERNANCE.md          # Versioning, lifecycle, proposals
│   │
│   ├── L3-User/                             # 👤 End-user contracts & compliance
│   │   ├── TERMS_OF_SERVICE.md              # Acceptance, data ownership, liability
│   │   ├── PRIVACY_POLICY.md                # DPDP Act, zero-telemetry, encryption
│   │   └── LICENSE_ATTRIBUTIONS.md           # open-source deps, attribution
│   │
│   ├── agentic/                             # 🤖 AI Swarm Governance Domain
│   │   ├── ONE_COUNCIL_GOVERNANCE.md        # Architecture overview & summary links
│   │   ├── engines/                         # September Engines (Cognitive Planners)
│   │   │   ├── mind.md                      #   Core Mind: synthesis rules
│   │   │   ├── go.md                        #   Performance Engine: performance rules
│   │   │   ├── edge.md                      #   Isolation Engine: intensity & crisis rules
│   │   │   ├── loop.md                      #   Restoration Engine: restoration & rollback
│   │   │   ├── pulse.md                     #   Interface Engine: consistency rules
│   │   │   ├── flow.md                      #   Resource Engine: resource & budget rules
│   │   │   ├── atlas.md                     #   Preservation Engine: data preservation rules
│   │   │   └── equis.md                     #   Compliance Engine: compliance rules
│   │   └── personas/                        # Prism Council Personas (Executors)
│   │       ├── forge.md                     #   Forge: build/execution rules
│   │       ├── vision.md                    #   Vision: UI/product rules
...
│   │
│   └── _meta/                               # 📊 Strategy & audit tracking files
│       ├── STRATEGIC_DECISIONS_OVERVIEW.md
│       ├── One_Council_Guidelines_Tracker.md# Active engines/personas rule tracker
│       ├── ZENITH_QUALITY_SPEC.md           # Deep audit quality spec
│       ├── SOVEREIGN_AGENTIC_SANDBOX_REGISTRY.md # Sandbox configuration registry
│       └── MASTER_AUDIT_TEMPLATE.md         # The 40-point structure required for audits
│
└── registry/                                # 🛠️ Extensible Domain-Sharded Registry
    ├── domains.json                         # Dynamic domains configuration schema
    ├── [domain]/                            # Domain folder (e.g., security, data, ops)
    │   ├── rules.md                         # Active technical rules for this domain
    │   ├── tracker.md                       # Pending rule improvements tracker
    │   └── patterns/                        # Granular code snippets and math blueprints
```

## Reading Priority (for AI Agents)

| Task Type | Start Here | Then Drill Into |
|:---|:---|:---|
| **Any task** | `BOOTSTRAP_CONTEXT.md` | Task-specific guidelines |
| **Write code** | `L1-Developer/SE_INDEX.md` | Relevant `se/` spoke file |
| **Adversarial test** | `L2-Constitution/EXTINCTION_MATRIX_PROTOCOL.md` | `L1-Developer/se/SE_TESTING.md` §7.5 |
| **Persona activation** | `agentic/ONE_COUNCIL_GOVERNANCE.md` | Target `personas/*.md` and `engines/*.md` |
| **Security review** | `L2-Constitution/LEGAL_SECURITY.md` | `NETWORK_SECURITY_GUIDELINES.md` |
| **User-facing docs** | `L3-User/` | `LEGAL_SECURITY.md` |

---
*Universal Sovereign — Directory Map v0.0.0*