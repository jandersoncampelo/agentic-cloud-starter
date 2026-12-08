# Project vision

**Status:** Early development  
**Initial milestone:** v0.1.0 — agent foundation

## Problem

Developers who are not infrastructure or DevOps specialists often face a fragmented set of installation guides, provider APIs, security decisions and operational procedures before they can host even a small application.

Hestia is the motivating example: a personal cloud environment built with AI assistance, OCI Always Free and Cloudflare. Agentic Cloud Starter extracts reusable operational knowledge from that experience; Hestia itself is not a proof that this repository reproduces it.

## Goal

Enable a developer to work alongside a tool-capable AI agent to design, prepare, provision, secure, validate and maintain a personal cloud infrastructure with minimal manual setup and verified cost awareness.

## Users

- Developers building personal projects, prototypes and small self-hosted applications.
- Engineers exploring infrastructure outside their primary specialty.
- Contributors who want to extend repeatable agent workflows across providers and agent runtimes.

## Product principles

- Agent-agnostic instructions and composable skills; no required vendor-model subscription.
- Self-bootstrap of required tools and approved external skills.
- Official provider tools and documentation; reusable deterministic automation where appropriate.
- Explicit human oversight, least privilege, evidence, resumability and idempotency.
- Modular infrastructure; select components according to the user's needs.
- Target $0 recurring hosting infrastructure when verified eligible; never promise free capacity or exclude ancillary costs from disclosure.

## Scope

The first release targets a verified workstation bootstrap, not complete infrastructure replication. Subsequent phases implement the OCI/Cloudflare foundation, optional services, reliability and extensibility. See [roadmap](roadmap.md) and [architecture](architecture.md).

## Non-goals

- Fully autonomous production operations or guaranteed zero cost.
- Reproducing private Hestia configuration or credentials.
- High availability on a single VM.
- Mandatory deployment of all reference services.
- Benchmarking all available models before the initial release.

## Measures of success

- A fresh user can start from the repository without Hestia context.
- Supported agents discover instructions and dependencies, preserve approved boundaries and report evidence.
- Missing dependencies and authentication blockers are handled safely.
- A second run reuses compatible dependencies and resumes from observed state.
- Later phases demonstrate independent application deployment and security validation.

