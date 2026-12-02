# Agentic Cloud Starter

**From zero to self-hosted cloud, with your AI agent.**

Build your own cloud infrastructure with AI agents, reusable Agent Skills, provider-native CLI tools, and open-source technologies.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Status](https://img.shields.io/badge/status-early%20development-orange)
![Agent Skills](https://img.shields.io/badge/Agent-Skills-blue)
![AI Agents](https://img.shields.io/badge/AI-Agent%20Agnostic-blue)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Self--Hosted-green)

> [!IMPORTANT]
> **Work in progress — early development.** The project is inspired by Hestia, an existing personal cloud environment built with AI assistance. The reusable bootstrap workflow is under development and has not yet been fully validated. End-to-end infrastructure reproduction and cross-agent compatibility are not yet established. Do not use this project to provision production infrastructure.

---

## Overview

What if, instead of following a traditional infrastructure tutorial, you could ask your AI agent to build the infrastructure with you?

Agentic Cloud Starter is an open-source project designed to help developers build, configure, secure, and operate their own cloud infrastructure through AI-assisted engineering.

It combines:

- AI coding agents.
- Existing provider-specific Agent Skills.
- Architecture and integration skills.
- Official CLI tools and APIs.
- Reusable configuration templates.
- Deterministic automation.
- Human oversight.

The agent is responsible for discovering its dependencies, preparing the environment, proposing an architecture, executing approved operations, and validating the resulting infrastructure.

The initial reference architecture focuses on Oracle Cloud Always Free, Cloudflare, Docker, and Dokploy.

The project prioritizes minimizing recurring infrastructure costs without unnecessarily restricting the technologies or providers that can be supported in the future.

## Motivation

Infrastructure and DevOps are not my primary areas of expertise.

As a software engineer, I wanted a personal cloud environment where I could host applications, experiment with technologies, and build new projects without paying for multiple hosting services.

With the assistance of an AI agent, specialized Oracle Cloud and Cloudflare skills, and their respective CLI tools, I built Hestia: my personal cloud platform.

The agent helped me research alternatives, make architectural decisions, provision resources, configure services, troubleshoot problems, and document the infrastructure.

This experience demonstrated how AI agents can help software engineers operate beyond their primary areas of expertise.

Agentic Cloud Starter is an attempt to make that experience reproducible.

Instead of writing another infrastructure tutorial exclusively for humans, this project provides operational knowledge and instructions that AI agents can use to build infrastructure alongside their users.

## Project Philosophy

- **Agent-agnostic:** Support different AI agents and LLM providers.
- **Self-bootstrapping:** Let the agent prepare its own required tools and skills.
- **Composition over duplication:** Reuse existing specialized knowledge whenever possible.
- **CLI-first:** Prefer provider-native tools and official APIs for infrastructure operations.
- **Cost-conscious:** Prioritize free-tier resources and open-source technologies.
- **Secure by default:** Minimize unnecessary exposure and privileges.
- **Human-in-the-loop:** Keep users in control of critical decisions.
- **Composable:** Install only the components required by the user.
- **Reproducible:** Prefer documented and deterministic procedures.
- **Transparent:** Communicate costs, risks, assumptions, and limitations.

The objective is not to replace infrastructure expertise, but to make that expertise more accessible and actionable.

## Getting Started

### Prerequisites

To get started, you need:

- Git.
- An AI agent with terminal and filesystem access.
- Internet access.
- Permission to install required dependencies.

Depending on your selected architecture, cloud provider accounts, a domain, and additional authentication steps may be required.

You do not need to manually install Oracle Cloud CLI, Cloudflare tooling, Docker, or external Agent Skills before starting.

Preparing these dependencies is part of the agent-assisted workflow.

### 1. Clone the repository

```bash
git clone https://github.com/jandersoncampelo/agentic-cloud-starter.git

cd agentic-cloud-starter
```

### 2. Start your preferred AI agent

**OpenAI Codex**

```bash
codex
```

**Claude Code**

```bash
claude
```

**OpenCode**

```bash
opencode
```

Other agents may also be used if they can read repository instructions, access skills, and execute terminal commands.

### 3. Ask your agent to get started

```text
Read AGENTS.md and help me build my personal cloud
infrastructure using this repository.

Understand my requirements and prepare the necessary
tools and Agent Skills.

Guide me through authentication when required.

Propose an architecture based on my needs, prioritizing
free-tier resources and open-source technologies.

Request approval before installing dependencies,
provisioning resources, changing security configurations,
or performing operations that may generate costs.

Validate and document the resulting infrastructure.
```

### 4. Work with your agent

Your agent should guide you through:

1. Environment discovery.
2. Requirements gathering.
3. Dependency installation.
4. Provider authentication.
5. Architecture design.
6. Implementation planning.
7. Infrastructure provisioning.
8. Security and operational validation.
9. Documentation and handover.

Some operations require human interaction, including account creation, identity verification, browser-based authentication, MFA, and critical approvals.

## How It Works

Agentic Cloud Starter acts as a composition layer between an AI agent, specialized operational knowledge, and infrastructure tools.

```mermaid
flowchart TD
    User["Developer"]
    Agent["AI Agent"]

    subgraph ACS["Agentic Cloud Starter"]
        Instructions["AGENTS.md"]
        Bootstrap["Bootstrap Skill"]
        Integration["Architecture and Integration Skills"]
        Dependencies["Dependency Manifests"]
    end

    subgraph Knowledge["External Knowledge"]
        OCI["Oracle Cloud Skills"]
        CF["Cloudflare Skills"]
        Other["Additional Provider Skills"]
    end

    subgraph Tools["Execution Tools"]
        CLIs["Provider CLIs"]
        APIs["Official APIs"]
        SSH["SSH"]
        Scripts["Scripts and IaC"]
    end

    Infra["Self-Hosted Infrastructure"]

    User <--> Agent
    Agent --> Instructions
    Instructions --> Bootstrap
    Bootstrap --> Dependencies
    Agent --> Integration
    Agent --> Knowledge
    Agent --> Tools
    Tools --> Infra
```

### Instructions

`AGENTS.md` defines the agent's operating rules, workflow, authorization requirements, and quality standards.

### Agent Skills

Skills provide specialized knowledge for specific capabilities.

The project distinguishes between:

- External skills maintained by providers or approved third parties.
- Project-specific skills that encode architectural and integration knowledge.

### Execution Tools

CLI tools, APIs, SSH, scripts, and Infrastructure as Code provide the mechanisms required to inspect and modify infrastructure.

### Human Oversight

The user defines objectives, reviews architectural decisions, authorizes sensitive operations, and retains ownership of the infrastructure.

## Self-Bootstrapping

The project is designed to minimize manual environment preparation.

The bootstrap workflow is responsible for:

- Detecting the operating system and CPU architecture.
- Identifying the current AI agent when possible.
- Inspecting existing tools and skills.
- Resolving required dependencies.
- Installing missing CLI tools.
- Installing or retrieving external Agent Skills.
- Guiding provider authentication.
- Verifying operational readiness.

```mermaid
flowchart TD
    Start["Start"]
    Discovery["Inspect local environment"]
    Resolve["Resolve required dependencies"]
    Check{"Dependencies available?"}
    Plan["Propose installation plan"]
    Approval{"User approval"}
    Install["Install missing dependencies"]
    Auth["Authenticate providers"]
    Verify["Verify tools and skills"]
    Ready{"Ready?"}
    Continue["Continue infrastructure planning"]
    Blocked["Report blockers"]

    Start --> Discovery --> Resolve --> Check
    Check -->|Yes| Auth
    Check -->|No| Plan --> Approval
    Approval -->|Approved| Install --> Auth
    Approval -->|Declined| Blocked
    Auth --> Verify --> Ready
    Ready -->|Yes| Continue
    Ready -->|No| Blocked
```

Existing compatible installations should be reused.

The agent must not install unnecessary dependencies or automatically upgrade existing tools without authorization.

If newly installed skills require restarting the agent, the bootstrap workflow must preserve its state and provide instructions for resuming the session.

## External Skills and Tooling

Agentic Cloud Starter builds upon the same provider-specific skills and CLI tools originally used to build Hestia.

### Oracle Cloud

- [Oracle Skills](https://github.com/oracle/skills) — Specialized operational knowledge for Oracle technologies.
- [OCI CLI](https://github.com/oracle/oci-cli) — Command-line interface for managing Oracle Cloud Infrastructure resources.

### Cloudflare

- [Cloudflare Skills](https://github.com/cloudflare/skills) — Specialized operational knowledge for Cloudflare products and services.
- [Cloudflare CLI](https://github.com/cloudflare/cf) — Agent-oriented command-line interface for the Cloudflare API.

### Skill Management

- [Skills CLI](https://github.com/vercel-labs/skills) — Installation and management of Agent Skills across supported AI agents.

These dependencies are automatically resolved, installed when necessary, and validated by the bootstrap workflow, subject to user approval.

Users are not expected to manually install these dependencies before getting started.

External skills provide provider-specific knowledge, while Agentic Cloud Starter provides architecture, integration, orchestration, and validation knowledge.

Dependency sources are declared in:

- `dependencies/skills.yaml`
- `dependencies/tools.yaml`

External dependencies remain subject to their respective licenses.

## Reference Architecture

The initial reference architecture is based on Hestia, an operational personal cloud environment built with AI assistance.

```mermaid
flowchart TB
    User["User"]
    GitHub["GitHub Actions"]

    subgraph Cloudflare["Cloudflare"]
        Edge["DNS and HTTPS"]
        Access["Zero Trust Access"]
        Tunnel["Cloudflare Tunnel"]

        Edge --> Access --> Tunnel
    end

    subgraph OCI["Oracle Cloud Infrastructure"]
        subgraph VM["Ampere A1 - ARM64"]
            Cloudflared["cloudflared"]

            subgraph Platform["Application Platform"]
                Dokploy["Dokploy"]
                Traefik["Traefik"]
                Apps["Applications"]
                Hermes["Hermes Agent"]
            end

            subgraph Data["Data Services"]
                PostgreSQL[("PostgreSQL + pgvector")]
                RustFS[("RustFS - S3")]
            end

            Cloudflared --> Traefik
            Cloudflared --> Dokploy
            Traefik --> Apps
            Dokploy -. manages .-> Apps
            Dokploy -. manages .-> Hermes
            Apps --> PostgreSQL
            Apps --> RustFS
        end
    end

    LLM["External LLM Provider"]
    Telegram["Telegram"]

    User --> Edge
    GitHub -->|Deployment API| Edge
    Tunnel <-->|Encrypted connection| Cloudflared
    Hermes --> LLM
    Hermes <--> Telegram
```

The reference architecture is intentionally modular.

Users can deploy a minimal application hosting environment or extend it with databases, object storage, automated deployments, and AI services.

## Technology Stack

| Layer | Technology | Scope |
|---|---|---|
| Cloud provider | Oracle Cloud Infrastructure | Foundation |
| Compute | Ampere A1 ARM64 | Foundation |
| Operating system | Ubuntu Server | Foundation |
| Container runtime | Docker | Foundation |
| Application platform | Dokploy | Foundation |
| Reverse proxy | Traefik | Foundation |
| DNS and TLS | Cloudflare | Foundation |
| Remote connectivity | Cloudflare Tunnel | Foundation |
| Access control | Cloudflare Access | Foundation |
| Database | PostgreSQL | Optional |
| Vector extension | pgvector | Optional |
| Object storage | RustFS | Optional |
| CI/CD | GitHub Actions | Optional |
| AI agent hosting | Hermes Agent | Optional |
| LLM inference | External provider | Optional |

The selected architecture should always reflect the user's actual requirements.

## Infrastructure Costs

The original Hestia environment uses the following reference configuration:

| Resource | Configuration |
|---|---|
| CPU | 2 ARM OCPUs |
| Memory | 12 GB |
| Block storage | Up to 200 GB within applicable allowances |
| Compute provider | Oracle Cloud Always Free |
| Network edge | Cloudflare Free plan |
| Application platform | Self-hosted community software |

**Target recurring infrastructure cost: $0/month.**

This target does not include:

- Domain registration.
- AI agent subscriptions.
- External LLM inference.
- Paid cloud features.
- Resource consumption outside free-tier allowances.
- Additional backup or storage services.

Cloud pricing, quotas, eligibility requirements, and regional capacity may change.

The agent must verify current provider conditions and the user's available allowances before provisioning resources.

Zero-cost infrastructure is an objective, not a guarantee.

## AI Agent Compatibility

Agentic Cloud Starter is designed around the open [Agent Skills](https://agentskills.io/) specification.

| Agent | Integration | Validation |
|---|---|---|
| OpenAI Codex | AGENTS.md and Agent Skills | Pending |
| Claude Code | CLAUDE.md and Agent Skills | Pending |
| OpenCode | AGENTS.md and Agent Skills | Pending |
| Other agents | Manual instruction and skill loading | Pending |

Agent-specific installation, skill discovery, permissions, and session behavior may differ.

When automatic skill discovery is unavailable, the agent should explicitly locate and read the relevant skill instructions.

Compatibility must be verified before it is advertised as fully supported.

## Project Skills

Project-specific skills focus on architecture, integration, operational constraints, and reproducible workflows.

The following catalog represents the planned initial scope.

| Skill | Responsibility |
|---|---|
| `cloud-bootstrap` | Prepare the local environment, tools, external skills, and authentication |
| `cloud-architecture` | Design infrastructure according to user requirements |
| `oci-free-tier` | Apply OCI free-tier constraints using specialized provider knowledge |
| `linux-hardening` | Configure and secure the Linux host |
| `docker-setup` | Prepare the container runtime |
| `dokploy-setup` | Configure the application hosting platform |
| `cloudflare-integration` | Integrate DNS, Tunnel, Access, TLS, and application routing |
| `postgresql-setup` | Provision and configure PostgreSQL and optional extensions |
| `rustfs-setup` | Configure S3-compatible object storage |
| `hermes-setup` | Deploy and configure Hermes Agent |
| `github-actions` | Configure application deployment workflows |
| `backup-and-restore` | Configure backup and recovery procedures |
| `infrastructure-validation` | Validate operational readiness and security |

Each skill should be focused, independently understandable, and composable with other skills.

Provider-specific operations should reuse approved external skills rather than unnecessarily duplicating them.

## Repository Structure

The planned repository structure is:

```text
agentic-cloud-starter/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── .gitignore
│
├── dependencies/
│   ├── skills.yaml
│   └── tools.yaml
│
├── skills/
│   ├── cloud-bootstrap/
│   │   └── SKILL.md
│   ├── cloud-architecture/
│   │   └── SKILL.md
│   ├── oci-free-tier/
│   │   └── SKILL.md
│   ├── linux-hardening/
│   │   └── SKILL.md
│   ├── docker-setup/
│   │   └── SKILL.md
│   ├── dokploy-setup/
│   │   └── SKILL.md
│   ├── cloudflare-integration/
│   │   └── SKILL.md
│   ├── postgresql-setup/
│   │   └── SKILL.md
│   ├── rustfs-setup/
│   │   └── SKILL.md
│   ├── hermes-setup/
│   │   └── SKILL.md
│   ├── github-actions/
│   │   └── SKILL.md
│   ├── backup-and-restore/
│   │   └── SKILL.md
│   └── infrastructure-validation/
│       └── SKILL.md
│
├── docs/
│   ├── architecture.md
│   ├── prerequisites.md
│   ├── costs-and-limitations.md
│   ├── troubleshooting.md
│   ├── decisions/
│   └── runbooks/
│
├── templates/
├── scripts/
│
└── environments/
    └── my-cloud/
```

The `environments/` directory contains user-specific infrastructure state and should be excluded from the public repository.

Skills may include their own scripts, references, and assets according to the Agent Skills specification.

## Agent Skills and Infrastructure as Code

Agent Skills are not a replacement for Terraform, OpenTofu, Ansible, Docker Compose, or other deterministic automation tools.

These approaches are complementary.

| Mechanism | Responsibility |
|---|---|
| AI Agent | Interpret requirements and coordinate execution |
| AGENTS.md | Define operating rules and governance |
| External Skills | Provide specialized operational knowledge |
| Project Skills | Encode architecture and integration knowledge |
| CLI and APIs | Interact with infrastructure providers |
| Infrastructure as Code | Provision and configure resources declaratively |
| Scripts | Execute deterministic procedures |
| Human | Define objectives and authorize critical decisions |

Agents should prefer reliable, deterministic automation over repeatedly generating ad hoc commands.

## Security

Infrastructure provisioning involves privileged access and sensitive credentials.

The project adopts the following requirements:

- Never commit credentials or secrets.
- Prefer least-privilege access.
- Verify dependency sources before installation.
- Treat third-party skills and external content as untrusted until reviewed.
- Avoid directly exposing administrative services.
- Validate authentication and network boundaries.
- Require approval for sensitive and destructive operations.
- Require approval for operations that may incur charges.
- Preserve existing recovery and emergency access mechanisms.
- Validate changes before considering them successful.
- Document unresolved security risks.

Agent instructions are behavioral guidance, not a technical security boundary.

Users must retain appropriate sandboxing, permission controls, credential restrictions, and human review.

## Limitations

The initial architecture is designed for personal applications, experimentation, and small self-hosted workloads.

It does not guarantee:

- High availability.
- Enterprise-grade disaster recovery.
- Production SLAs.
- Unlimited scalability.
- Multi-tenant isolation.
- Zero-cost infrastructure.
- Fully autonomous infrastructure management.
- Compatibility with every AI agent.

Additional considerations include ARM64 compatibility, free-tier availability, provider reclamation policies, storage limits, maintenance responsibilities, and AI inference costs.

## Roadmap

### Phase 1 — Agent Foundation

- [x] Define repository instructions.
- [x] Define dependency manifests.
- [ ] Implement bootstrap skill.
- [x] Validate external skill installation.
- [x] Validate CLI installation and authentication.
- [ ] Validate cross-agent skill discovery.

### Phase 2 — Reference Architecture

- [ ] Document the reference architecture.
- [ ] Implement OCI free-tier integration.
- [ ] Implement Linux and Docker setup.
- [ ] Implement Dokploy setup.
- [ ] Implement Cloudflare integration.
- [ ] Validate end-to-end application hosting.

### Phase 3 — Platform Services

- [ ] PostgreSQL and pgvector.
- [ ] RustFS object storage.
- [ ] GitHub Actions deployment workflows.
- [ ] Hermes Agent integration.

### Phase 4 — Reliability

- [ ] Backup and recovery workflows.
- [ ] Infrastructure validation.
- [ ] Resource monitoring.
- [ ] Security validation.
- [ ] Clean-environment reproduction testing.

### Phase 5 — Extensibility

- [ ] Additional cloud providers.
- [ ] Alternative hosting platforms.
- [ ] Infrastructure as Code integrations.
- [ ] Community-contributed skills.

## Project Status

**Early development.**

The reference architecture is based on a real personal cloud environment.

However, the original environment and this reusable project are distinct implementations.

The extracted skills, dependency bootstrap workflow, and cross-agent compatibility require independent validation.

The roadmap describes intended capabilities, not necessarily currently implemented features.

## Contributing

Contributions are welcome.

Potential contributions include:

- Architecture and integration skills.
- External skill integrations.
- Dependency installation procedures.
- Additional cloud provider support.
- Configuration templates.
- Security improvements.
- Troubleshooting knowledge.
- Infrastructure validation.
- Cross-agent compatibility testing.

Contributions should prioritize security, reproducibility, simplicity, maintainability, and interoperability.

Avoid duplicating knowledge already maintained by reliable external sources.

## Acknowledgments

This project builds upon technologies and knowledge provided by the open-source and cloud infrastructure communities.

- [Agent Skills](https://agentskills.io/)
- [Skills CLI](https://github.com/vercel-labs/skills)
- [Oracle Cloud Infrastructure](https://www.oracle.com/cloud/)
- [OCI CLI](https://github.com/oracle/oci-cli)
- [Cloudflare](https://www.cloudflare.com/)
- [Docker](https://www.docker.com/)
- [Dokploy](https://dokploy.com/)
- [Traefik](https://traefik.io/)
- [PostgreSQL](https://www.postgresql.org/)
- [pgvector](https://github.com/pgvector/pgvector)
- [RustFS](https://rustfs.com/)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)

This project is independent and is not affiliated with or endorsed by these organizations.

## Author

Created by [Janderson Campêlo](https://github.com/jandersoncampelo).

Software engineer exploring software architecture, agent-assisted engineering, and the intersection between artificial intelligence and software development.

## License

This project's original Agent Skills, documentation, scripts, and configuration templates are licensed under the MIT License.

External skills, dependencies, and third-party technologies remain subject to their respective licenses.

See the [LICENSE](LICENSE) file for details.

---

**Build with agents. Understand what you build. Stay in control.**