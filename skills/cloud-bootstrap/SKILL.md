---
name: cloud-bootstrap
description: Prepare a workstation and AI agent for Oracle Cloud and Cloudflare infrastructure workflows. Use for first-time setup, dependency discovery, approved CLI and skill installation, authentication checks, and resuming interrupted bootstrap sessions. Never provisions cloud resources.
---
# Cloud Bootstrap

Follow the root AGENTS.md. Run from the repository root. This is a workstation-only workflow; no SSH changes, remote installation, DNS mutation, or cloud provisioning is allowed.

## Workflow

1. Determine selected capabilities (default reference foundation: `oci-free-tier` and `cloudflare-integration`; confirm scope with user). For audit-only requests, do not install or authenticate.
2. Detect OS, architecture, shell, PATH, agent and execution permissions. Do not guess the agent if detection is ambiguous.
3. Read both dependency manifests and [dependency resolution](references/dependency-resolution.md). Resolve transitive requirements and defer remote-host entries. Inspect existing executables and skill files without invoking installers.
4. Present missing/incompatible dependencies, source, version or revision, destination, privileges, expected changes and any cost. Request explicit approval for the installation batch. Never interpret silence as approval.
5. Install only approved missing tools using [tool installation](references/tool-installation.md), then load selected skills using [skill installation](references/skill-installation.md). Reuse compatible installations. Stop dependent steps on failure.
6. Follow [authentication](references/authentication.md). Ask the user to complete interactive login locally if necessary. Never capture secrets.
7. Run [validation](references/validation.md), including approved read-only provider queries. Distinguish CLI presence, skill readability, authentication and scope.
8. Record redacted results in `environments/<name>/bootstrap.md` only after verifying that path is ignored and untracked, or keep results outside the checkout. Record date, agent, OS, versions/revisions, statuses and next actions. If restart is needed, record it and provide resume instructions.
9. Return a summary of installed/reused/deferred/blocked dependencies and readiness. Do not start provisioning automatically.

## Completion

READY only when all selected workstation dependencies, skills and required read-only provider checks PASS. Otherwise report PARTIAL or BLOCKED, with the exact missing prerequisites. A second run must not reinstall compatible tools. Never report a skipped check as PASS.
