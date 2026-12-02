# Reference architecture

Inspired by Hestia, a personal single-VM environment. This document describes the target, not a verified deployment of Agentic Cloud Starter.

```mermaid
flowchart TD
  User --> Edge[Cloudflare DNS / HTTPS / Access]
  Edge --> Tunnel[Cloudflare Tunnel]
  subgraph OCI[OCI ARM64 VM]
    Tunnel --> CFD[cloudflared]
    CFD --> Dokploy
    CFD --> Traefik
    Traefik --> Apps
    Dokploy -. manages .-> Apps
    Apps --> DB[(PostgreSQL)]
    Apps --> S3[(RustFS)]
  end
  Agent[Optional Hermes Agent] --> LLM[External LLM API]
```

Foundation: Ubuntu, Docker, Dokploy/Traefik, Cloudflare Tunnel and Access. Data services and Hermes are optional later phases; Hermes runs on the VM when selected. Target no direct public HTTP/database/admin ports; retain restricted emergency SSH. Apply Access before publishing protected DNS hostnames; verify origin isolation. TLS terminates at Cloudflare; avoid incompatible HTTP-01 challenges and redirect loops in the tunneled routing design. ARM64 image compatibility must be verified. The original environment used 2 ARM OCPUs and 12 GB RAM; verify current free-tier quotas, account eligibility, capacity and reclamation policies before provisioning. Domain registration, AI APIs and paid services are excluded from the zero recurring hosting cost target. No HA; backup, restoration, monitoring and hardening require separate validation. Phase 1 only prepares workstation tools and skills; no VM is provisioned by bootstrap.
