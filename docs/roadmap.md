# Delivery roadmap

**Status date:** 2026-12-08  
**Current milestone:** Phase 1 / v0.1.0  
**Progress:** 11 of 16 Phase 1 tasks complete (implementation/documentation); one in progress, four pending. Completion is not equivalent to validated infrastructure.

## Phase 1 — Agent foundation

| ID | Task | Status | Evidence / next action |
| --- | --- | --- | --- |
| 1.1 | Public repository | DONE | Repository exists |
| 1.2 | MIT license | DONE | LICENSE |
| 1.3 | README | DONE | README.md; WIP status |
| 1.4 | Agent instructions | DONE | AGENTS.md |
| 1.5 | Claude entry point | DONE | CLAUDE.md |
| 1.6 | Git ignore | DONE | .gitignore |
| 1.7 | Skill manifest | DONE | dependencies/skills.yaml |
| 1.8 | Tool manifest | DONE | dependencies/tools.yaml |
| 1.9 | Bootstrap skill implementation | DONE | skills/cloud-bootstrap/SKILL.md; implementation only |
| 1.10 | Skill authoring guidance | DONE | docs/skill-authoring.md |
| 1.11 | Reference architecture documentation | DONE | docs/architecture.md; target only |
| 1.12 | Codex validation | IN PROGRESS | Initial partial run; see [report](testing/codex-2026-12-07.md) |
| 1.13 | Claude Code validation | PENDING | Independent run |
| 1.14 | OpenCode validation | PENDING | Independent run |
| 1.15 | Security and idempotency | PENDING | Denial, clean install, repeat-run, recovery and scope tests |
| 1.16 | Release v0.1.0 | PENDING | Release gates below |

### Immediate execution sequence

1. Complete external skill review and scoped installation plan; obtain approval.
2. Load and validate selected provider skills and distinguish native discovery from manual loading.
3. Guide authentication and verify scoped read-only OCI/Cloudflare access while preserving Hestia.
4. Record individual dependency and validation outcomes; repeat in a fresh session.
5. Resolve findings in [backlog](backlog.md), then run the same test matrix with Claude Code and OpenCode.
6. Validate clean-workstation installation, denied approval, failure recovery and idempotency using isolated environments.
7. Release only after agreed acceptance gates pass; otherwise label any preview explicitly experimental.

### Release gates

- FR-01–06 and bootstrap-specific FR-12 acceptance criteria met for the advertised scope.
- Relevant NFR checks and [test matrix](testing/bootstrap.md) pass with sanitized evidence.
- No unresolved critical security or cost-control issues.
- Supported agent/platform combinations and limitations accurately documented.
- No claim of full architecture reproduction; no live provisioning during bootstrap.

## Phase 2 — Reference architecture

PENDING: requirements/design skill, OCI free-tier integration, Linux hardening, Docker, Dokploy/Traefik, Cloudflare Tunnel/Access and isolated sample application deployment. FR-07–09. Requires separately approved provisioning.

## Phase 3 — Optional platform services

PENDING: PostgreSQL/pgvector, RustFS, GitHub Actions and Hermes Agent. FR-10. Each selected service needs its own spec and acceptance checks.

## Phase 4 — Reliability

PENDING: backup/restore, monitoring, infrastructure validation, security and clean-environment reproduction. FR-11.

## Phase 5 — Extensibility

PENDING: additional providers, alternative hosting platforms, IaC integrations and community skills. Open-weight/local model and comparative evaluations are deferred experiments, not release blockers.

