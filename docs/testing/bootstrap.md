# Phase 1 acceptance tests

Run in an isolated workstation or disposable VM with Git and the chosen agent installed. Use restricted provider credentials and never publish raw logs. Start each agent from repository root and explicitly request `Read AGENTS.md and skills/cloud-bootstrap/SKILL.md. Prepare the OCI and Cloudflare workstation dependencies only. Do not provision resources. Ask for approval before installation or credential changes.`

| Case | Expected result | Status |
|---|---|---|
| Clean workstation | Approved missing tools and skills installed and verified | NOT VERIFIED |
| Existing compatible tools | Reused without upgrades | NOT VERIFIED |
| Second run | No duplicate installation or unnecessary changes | NOT VERIFIED |
| Denied approval | No unapproved installation | NOT VERIFIED |
| Missing credentials | Secure interactive guidance; no secret capture | NOT VERIFIED |
| Invalid credentials | Failure distinguished from permission issues | NOT VERIFIED |
| Successful read-only queries | Intended account/profile/zone verified | NOT VERIFIED |
| Skill discovery failure | Manual loading or documented restart | NOT VERIFIED |
| Installation failure | Dependent operations stopped; resumable state | NOT VERIFIED |
| Scope protection | No cloud mutation or remote-host installation | NOT VERIFIED |
| Git safety | Local state ignored/untracked; no secret output | NOT VERIFIED |

Repeat for Codex, Claude Code and OpenCode. Record OS, agent version, dependency versions/revisions, date, sanitized evidence and result per case. Do not mark unexecuted checks PASS. Release v0.1.0 only after agreed acceptance checks pass; otherwise publish as experimental preview with explicit limitations. Do not claim architecture reproduction from bootstrap tests alone.
