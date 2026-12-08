# Backlog

Priorities: P0 = current milestone work; P1 = subsequent milestone work; P2 = deferred experiments. Status reflects the latest observed test, not a claim of implementation.

| ID | Priority | Status | Work item | Done when |
| --- | --- | --- | --- | --- |
| BL-01 | P0 | OPEN | Complete provider skill review before installation approval | Reviewed exact revisions, selected files, scope and license documented (FR-03). |
| BL-02 | P0 | OPEN | Improve Cloudflare command discovery | Use reviewed cf-cli guidance/current help; avoid guessed commands and handle unsuccessful discovery (FR-03/04). |
| BL-03 | P0 | OPEN | Document Windows compatibility | PowerShell executable resolution and supported OCI CLI/Python installation alternatives verified (NFR-05). |
| BL-04 | P0 | OPEN | Handle pending or failed tool calls | Bounded execution, completion/cancellation checks and recovery evidence (NFR-06). |
| BL-05 | P0 | OPEN | Granular bootstrap inventory | Distinct CLI, npm/npx, Skills CLI package, external skills, remote-host and authentication statuses (FR-02/06). |
| BL-06 | P0 | OPEN | Finish Codex bootstrap and fresh-session resume | Remaining checks in initial report resolved; no duplicate installs (FR-04–06). |
| BL-07 | P0 | OPEN | Reconcile README roadmap with evidence | Implemented versus tested capabilities and release scope agree with roadmap. |
| BL-08 | P1 | OPEN | Cross-agent validation | Claude Code and OpenCode reports with same acceptance matrix (FR-12). |
| BL-09 | P1 | OPEN | Security, clean-install and idempotency tests | Isolated run, denial, failure recovery and second-run evidence (NFR-01–06). |
| BL-10 | P1 | OPEN | Implement reference foundation | Phase 2 specifications, approved deployment and end-to-end evidence (FR-07–09). |
| BL-11 | P2 | DEFERRED | Comparative agent experiment | Compare baseline prompt, AGENTS-only, full repository in equivalent isolated environments; record time, interventions, failures, safety and resume quality. |
| BL-12 | P2 | DEFERRED | Open-weight model evaluation via hosted inference | Test tool-capable models through OpenCode, using safe audit-only scenarios first. |
| BL-13 | P2 | DEFERRED | Local open-weight model evaluation | Test OpenCode + local inference on constrained hardware; record model, quantization, context, memory, tool adherence and outcomes. |

BL-11–13 are research and potential article topics; they do not block v0.1.0. Do not expose live credentials to experimental models or allow cloud mutations in baseline tests.
