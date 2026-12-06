# Compute and storage

> **Status:** Sanitized documented architecture, reviewed 2026-12-06. No live infrastructure checks were performed for this publication.

The lab uses a two-node virtualization cluster, an external quorum voter, lightweight application roles, and a separate learning VM environment. These are conceptual roles; this page does not publish physical placement.

Start with the [architecture overview](overview.md). Service roles are covered in the [service catalog](../services/README.md).

## Compute model

LXC provides low-overhead Linux service isolation while sharing a host kernel. VMs provide independent guest kernels for learning. A two-node cluster and external voter improve quorum decisions, but do not imply application failover, shared storage, or seamless migration.

```mermaid
flowchart TB
    Q["External quorum voter"] --- Cluster["Two-node virtualization cluster"]
    Cluster --> LXC["Application and platform LXC roles"]
    Cluster --> DNS["Paired DNS roles"]
    Cluster --> Lab["Separate Debian learning VM roles"]
```

The learning VMs share one physical host, so their planned orchestration exercises are educational rather than physically highly available. Docker and k3s installation and readiness are not verified.

## Storage concepts

Thin provisioning is useful education about virtual capacity, metadata, snapshots, and competing workloads. It is not a publication of deployed capacity or a promise that virtual capacity is backed by sufficient physical free space. Actual consumption and failure domains require separate verification.

Boot ordering can reduce dependency races between recursive DNS, filtering, access layers, and applications. Ordering is not a health check or recovery guarantee.

## Choices and trade-offs

| Choice | Benefit | Limit |
|---|---|---|
| LXC for many services | Low overhead | Shared kernel and host failure domain |
| VMs for learning | Independent guest kernels | Resource overhead and shared placement |
| Two nodes plus voter | Better quorum behavior | No application HA or storage mirroring |
| Thin provisioning | Efficient capacity education | Consumption and metadata need monitoring |
| Staggered boot | Fewer dependency races | Does not prove readiness |

## Boundaries

No live placement, capacity, or recovery verification was performed. Physical redundancy does not protect against site loss or prove backup independence. Exact hardware, identifiers, addresses, and paths are omitted.

Related pages: [backup and recovery](backup-and-recovery.md), [networking and DNS](networking-and-dns.md), and [access and security](access-and-security.md).
