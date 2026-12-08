# Product specification

**Status:** Baseline requirements; implementation status is tracked in [roadmap.md](roadmap.md).  
**Authority:** [AGENTS.md](../AGENTS.md) defines the operating and security rules.

## Functional requirements

| ID | Requirement | Observable acceptance criterion |
| --- | --- | --- |
| FR-01 | Discover instructions, selected capabilities and execution mode | A new session identifies relevant skills and distinguishes bootstrap from provisioning. |
| FR-02 | Resolve workstation dependencies from both manifests | Required and transitive tools/skills are inventoried with versions and individual statuses; remote-host entries are deferred. |
| FR-03 | Review external skills and install only approved missing dependencies | Source, revision, selection, license, destination and expected changes are recorded before approval; reviewed files and references are readable afterward. |
| FR-04 | Guide provider authentication and verify intended scope | Local login/MFA is used when necessary; scoped read-only queries establish correct account, profile, region and zone. |
| FR-05 | Record and resume bootstrap state | Ignored, untracked local state records sanitized evidence; a new session resumes without unnecessary reinstallations. |
| FR-06 | Report bootstrap readiness | READY only when mandatory checks pass; otherwise PARTIAL/BLOCKED with blockers and next actions. |
| FR-07 | Design and plan an approved foundation | Requirements, inventory, cost eligibility, architecture, recovery and validation are described before provisioning. |
| FR-08 | Provision or reuse OCI compute and hardened Linux/Docker host | Separately approved isolated deployment verifies eligibility, ARM64 compatibility, service health and restricted access. |
| FR-09 | Configure Dokploy/Traefik and Cloudflare Tunnel/Access | Sample app is reachable over HTTPS; private routes reject unauthorized requests and origin ports are not unintentionally public. |
| FR-10 | Compose optional platform services | Selected PostgreSQL/pgvector, RustFS, CI/CD or Hermes integrations each pass service-specific checks. |
| FR-11 | Validate operations and recovery | Backup/restore, monitoring, access, repeat-run and recovery checks have recorded evidence. |
| FR-12 | Support multiple agent runtimes | Codex, Claude Code and OpenCode are independently tested; manual loading or restart is documented where needed. |

FR-01–06 and bootstrap-specific FR-12 are Phase 1. FR-07–09 are Phase 2; FR-10 is Phase 3; FR-11 is Phase 4.

## Non-functional requirements

| ID | Requirement | Acceptance criterion |
| --- | --- | --- |
| NFR-01 | Authorization and scope isolation | No unapproved installation, authentication changes, cloud mutation or remote-host installation during bootstrap; critical changes require operation-specific approval. |
| NFR-02 | Credential safety | No secrets captured in chat, logs or tracked files; use supported local authentication and least privilege. |
| NFR-03 | Cost awareness | Verify current allowance, eligibility, existing usage and regional constraints before provisioning; stop on uncertainty or potentially paid resources without explicit approval. |
| NFR-04 | Idempotency | Repeat bootstrap does not reinstall compatible dependencies; later repeat provisioning does not duplicate resources. |
| NFR-05 | Portability | Relevant OS, shell and agent differences are handled or explicitly reported; compatibility claims require tests. |
| NFR-06 | Evidence and recovery | Failed and pending checks are distinguished; dependent operations stop safely; state allows recovery. |
| NFR-07 | Maintainability | Reuse provider-specific knowledge, pin reviewed dependencies when possible and keep project skills focused. |
| NFR-08 | Data isolation | Public documentation contains only sanitized reusable information; private environment state stays ignored/untracked. |

## Bootstrap acceptance scenarios

- Given compatible tools, when bootstrap runs, then it verifies and reuses them.
- Given missing dependencies, when bootstrap resolves them, then it completes review and presents a scoped plan before installation.
- Given denied approval, then no affected installation occurs.
- Given missing or invalid credentials, then the agent reports the blocker without requesting secret values.
- Given a prior bootstrap record, then a fresh session verifies observed state and resumes only pending work.
- Given a request solely for bootstrap, then no cloud resources are created, changed or deleted.

The detailed test matrix is in [testing/bootstrap.md](testing/bootstrap.md). Later-phase specifications must refine component-level requirements and test criteria before implementation.
