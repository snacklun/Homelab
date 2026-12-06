# Thanh's Homelab

A personal infrastructure lab for self-hosting useful applications and learning how to design, operate, and recover Linux-based systems.

This repository shares architecture decisions and lessons. It is a public reference, not a production configuration repository or live status page.

## What I am building

- **Virtualization:** a two-node Proxmox VE cluster with an external quorum device, hosting LXC workloads and separate learning VMs.
- **Resilient DNS:** paired filtering and recursive-resolution roles with a client-facing failover address.
- **Layered access:** private remote transport, HTTPS routing, and authentication on selected application routes.
- **Declarative deployments:** Git-managed Docker stack definitions reconciled through Komodo, with a documented risk-tiered update policy.
- **Observability:** availability checks, infrastructure metrics, container logs, and disk-health monitoring.
- **Layered backups:** a primary backup layer, additional copies, and selected offsite recovery material.

These describe the documented design. They do not certify current health, successful failover, or complete backup coverage. See the [architecture overview](docs/architecture/overview.md) for boundaries and evidence qualifications.

## Architecture at a glance

```mermaid
flowchart TB
    Clients["Local and remote users"] --> Access["Access roles: private transport, proxy, selected authentication"]
    Access --> Apps["Self-hosted applications"]
    Platform["Two-node virtualization cluster and external voter"] -. "hosts logical workload roles" .-> Apps
    DNS["Paired filtering and recursive DNS roles"] -. "name resolution" .-> Apps
    Git["Deployment definitions in Git"] --> Komodo["Reconciliation controller"]
    Komodo --> Apps
    Apps -. "selected recovery scope" .-> Backup["Primary backup, additional copies, offsite layer"]
```

This is a conceptual relationship map, not a physical topology or proof of protection.

## Explore

| Start here | What you will find |
|---|---|
| [Architecture overview](docs/architecture/overview.md) | Logical components, constraints, and evidence limits |
| [Service catalog](docs/services/README.md) | Grouped service references |
| [Journey](docs/journey/README.md) | Historical DNS, GitOps, and recovery lessons |
| [Documentation map](docs/README.md) | Public reference areas |
| [Low-effort application updates](docs/architecture/automation-and-gitops.md) | GitHub, Renovate, risk-based PR review, and Komodo |

## Documentation direction

The repository focuses on what exists conceptually, why it was chosen, and how it fits together. It is not a copy-and-paste deployment tutorial.

The learning environment includes Debian VMs with user-supplied SSH and initial Ansible connectivity evidence. Baseline validation remains incomplete. Docker and k3s remain **planned learning work, not verified installations**; no running or highly available Kubernetes cluster is claimed.

## Public documentation boundary

Pages are manually curated, sanitized explanations. Real addresses, endpoints, credentials, inventories, administrative paths, and operational identifiers are intentionally omitted.

**Documentation review date:** 2026-12-06. This records a source review, not a live infrastructure check.
