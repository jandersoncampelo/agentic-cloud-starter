# Project documentation

This documentation follows a lightweight Spec-Driven Development (SDD) approach. It separates product intent, expected behavior, delivery plans and observed evidence.

| Document | Purpose |
| --- | --- |
| [Vision](vision.md) | Why the project exists, target users, objectives and boundaries |
| [Specification](specification.md) | Stable requirement IDs and acceptance criteria |
| [Roadmap](roadmap.md) | Delivery phases, current status, release gates and next actions |
| [Backlog](backlog.md) | Prioritized improvements and deferred experiments |
| [Bootstrap test protocol](testing/bootstrap.md) | Existing acceptance scenarios |
| [Codex initial validation](testing/codex-2026-12-07.md) | Sanitized evidence from the initial test |
| [Reference architecture](architecture.md) | Target platform topology |
| [Skill authoring](skill-authoring.md) | Guidance for implementing skills |

## Working with these documents

1. Read the vision and relevant specification before implementing a capability.
2. Identify requirement IDs, dependencies, risks and acceptance criteria.
3. Implement the smallest change consistent with [AGENTS.md](../AGENTS.md).
4. Run applicable tests and record sanitized evidence.
5. Update the roadmap and backlog only when evidence supports the change.

The specification describes intended behavior; the roadmap describes delivery status. The architecture is a target, not evidence of deployment. When status summaries disagree, use the evidence-backed roadmap and test reports and reconcile stale summaries in subsequent documentation changes. Never include credentials, account identifiers, private environment details or raw session logs.
