# Documentation Map

These reference pages explain the homelab's logical architecture, service roles, and engineering lessons. They are not production deployment instructions or a live status page.

## Architecture

| Page | Scope |
|---|---|
| [Overview](architecture/overview.md) | Logical components, dependencies, and design limits |
| [Compute and storage](architecture/compute-and-storage.md) | Virtualization roles, quorum, learning VMs, and storage concepts |
| [Networking and DNS](architecture/networking-and-dns.md) | Filtering, recursive resolution, failover, and fallback |
| [Access and security](architecture/access-and-security.md) | Transport, HTTPS routing, authentication, and security principles |
| [Backup and recovery](architecture/backup-and-recovery.md) | Recovery layers, integrity, isolation, and limits |
| [Automation and GitOps](architecture/automation-and-gitops.md) | Desired state, deployment workflow, updates, and durable data |

## Services and journey

- [Service catalog](services/README.md) — grouped references for the documented workload catalog.
- [Journey](journey/README.md) — historical stories about DNS resilience, stateful GitOps, and recovery.
- [Roadmap](roadmap.md) — future guides and learning documentation.

Architecture owns system-wide relationships; service pages own service roles; journey articles are historical accounts, not procedures. Planned work and unknowns retain their qualifications.

Return to the [repository introduction](../README.md).
