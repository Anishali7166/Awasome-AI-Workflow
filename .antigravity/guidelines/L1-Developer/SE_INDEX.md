# 📚 SOFTWARE ENGINEERING INDEX — Universal Sovereign

**Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++ | Sovereign-Certified
**Purpose**: Central navigation hub for all SE guidelines. Agents read this first, then drill into specific sections as needed.

---

## Quick Navigation

| # | Topic | File | Key Scope |
|:---:|:---|:---|:---|
| 1 | Coding Standards | [SE_CODING.md](se/SE_CODING.md) | Language matrix, style guides, TS/Rust/Python rules |
| 2 | Project Structure | [SE_STRUCTURE.md](se/SE_STRUCTURE.md) | Canonical layout, feature modules, file naming |
| 3 | Naming Conventions | [SE_NAMING.md](se/SE_NAMING.md) | Code identifiers, API naming, database naming |
| 4 | Version Control | [SE_VERSION_CONTROL.md](se/SE_VERSION_CONTROL.md) | Branch strategy, commit conventions, tagging |
| 5 | PR & Merge Protocol | [SE_PR_PROTOCOL.md](se/SE_PR_PROTOCOL.md) | PR template, merge rules, review checklist |
| 6 | CI/CD Pipeline | [SE_CICD.md](se/SE_CICD.md) | Pipeline stages, gates, deployment rules |
| 7 | Testing Strategy | [SE_TESTING.md](se/SE_TESTING.md) | Unit/integration/E2E, coverage targets, Extinction Matrix |
| 8 | Dependency Management | [SE_DEPENDENCIES.md](se/SE_DEPENDENCIES.md) | SBOM, deny list, mirror policy, vulnerability gates |
| 9 | Maintenance Lifecycle | [SE_MAINTENANCE.md](se/SE_MAINTENANCE.md) | Tiered maintenance, deprecation, EOL protocol |
| 10 | Tech-Debt Governance | [SE_TECH_DEBT.md](se/SE_TECH_DEBT.md) | Debt tracking, 15% sprint allocation, zero-debt targets |
| 11 | Documentation Standards | [SE_DOCUMENTATION.md](se/SE_DOCUMENTATION.md) | ADRs, API docs, inline doc requirements |
| 12 | Codename Registry | [SE_CODENAMES.md](se/SE_CODENAMES.md) | Repository-to-codename mapping, naming rules |
| 13 | Security Engineering | [SE_SECURITY.md](se/SE_SECURITY.md) | Secure coding, review triggers, SAST/DAST |
| 14 | Performance Engineering | [SE_PERFORMANCE.md](se/SE_PERFORMANCE.md) | Performance budgets, profiling, load testing |
| 15 | Release Management | [SE_RELEASE.md](se/SE_RELEASE.md) | Release process, channels, rollback protocol |
| — | **Advanced Protocols** | [SE_PROTOCOLS.md](SE_PROTOCOLS.md) | Clean code, error handling, context engineering, API design |
| — | **Operations Runbook** | [OPERATIONS_RUNBOOK.md](OPERATIONS_RUNBOOK.md) | Deployment, monitoring, incident response, disaster recovery |

---

## Reading Priority (for AI Agents)

When an AI agent is assigned a task, it should read sections based on task type:

| Task Type | Read These First | Then If Needed |
|:---|:---|:---|
| **New Feature** | §1 Coding, §2 Structure, §7 Testing, §13 Security | §5 PR, §8 Dependencies |
| **Bug Fix** | §1 Coding, §7 Testing, §4 Version Control | §5 PR |
| **Refactor** | §1 Coding, §10 Tech-Debt, §2 Structure | §7 Testing, §11 Docs |
| **Dependency Update** | §8 Dependencies, §6 CI/CD, §13 Security | §15 Release |
| **New Integration** | §12 Codenames, §8 Dependencies, §13 Security | §2 Structure, §9 Maintenance |
| **Release** | §15 Release, §6 CI/CD, §7 Testing | ALL (final checklist) |
| **Documentation** | §11 Documentation, §12 Codenames | §2 Structure |
| **Performance Issue** | §14 Performance, §7 Testing | §6 CI/CD |

---

## Cross-References

| Related Guideline | Relationship |
|:---|:---|
| [LEGAL_SECURITY.md](../L2-Constitution/LEGAL_SECURITY.md) | Data protection, DPDP compliance, and keyring security |
| [AI_GUIDELINES.md](../L2-Constitution/AI_GUIDELINES.md) | prompt compilers, agent architectures |
| [SUPPLY_CHAIN_GUIDELINES.md](../L2-Constitution/SUPPLY_CHAIN_GUIDELINES.md) | Deep-dive on §8 dependency management |
| [EXTINCTION_MATRIX_PROTOCOL.md](../L2-Constitution/EXTINCTION_MATRIX_PROTOCOL.md) | 20-Phase test matrix referenced in §7 and §15 |
| [INCIDENT_RESPONSE_GUIDELINES.md](../L2-Constitution/INCIDENT_RESPONSE_GUIDELINES.md) | Post-release incident handling |
| [ONE_COUNCIL_GOVERNANCE.md](../agentic/ONE_COUNCIL_GOVERNANCE.md) | Swarm council that enforces these guidelines |

---

## Release Checklist — Developer Bible

- [ ] All coding standards followed (linters pass)
- [ ] Project structure matches canonical layout
- [ ] Naming conventions consistent
- [ ] PR template filled completely
- [ ] All CI/CD gates pass
- [ ] Test coverage meets minimums
- [ ] No new HIGH/CRITICAL dependency vulnerabilities
- [ ] Documentation updated (ADR if architectural change)
- [ ] Codename registry used (no external repo names in production code)
- [ ] Performance budgets met
- [ ] Security review completed (if applicable)
- [ ] Changelog updated
- [ ] SBOM generated
- [ ] Release passed **20-Phase Extinction Matrix v0.0.0**

---
*Universal Sovereign — SE_INDEX v0.0.0 — Hub-and-Spoke Navigation*
*Layer 1 — Developer Bible — Ratified by Swarm Council*