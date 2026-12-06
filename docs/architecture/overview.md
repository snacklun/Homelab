# Architecture Overview

> **Status:** Sanitized documented design, reviewed 2026-12-06. No live infrastructure checks were performed for this publication.

The homelab combines self-hosted applications with a place to learn Linux infrastructure, networking, automation, and recovery. This page describes logical relationships, not exact production configuration.

## Hosting model

Two-node virtualization with an external quorum voter supports lightweight application workloads and separate learning VMs. The voter contributes quorum only; quorum is not application high availability, shared storage, or automatic workload recovery. Learning guests share a physical host and are not a highly available cluster.

```mermaid
flowchart TB
    Q["External quorum voter"] --- Cluster["Two-node virtualization cluster"]
    Cluster --> Workloads["Application and platform workload roles"]
    Cluster --> Lab["Separate learning VM roles"]
```

## DNS roles

Paired filtering roles, paired recursive resolvers, and a client-facing failover address separate filtering, recursion, and address ownership. A fallback resolver can trade filtering visibility for availability. Failover is a design claim unless supported by dated evidence.

```mermaid
flowchart LR
    Clients["Clients"] --> VIP["Client-facing DNS address"]
    VIP --> Filter["Paired filtering roles"]
    Filter --> Resolve["Paired recursive roles"]
    Resolve --> Hierarchy["Authoritative DNS hierarchy"]
```

## Access principles

Private transport, HTTPS proxying, and authentication on selected routes are separate layers. A proxy route does not prove reachability or protect direct backend paths; application-native authentication remains distinct. Common security principles are layered controls, least privilege, strong authentication, and an independently considered recovery path.

## Automation and GitOps

Git describes desired deployment state, a reconciliation controller applies approved definitions, and workload validation remains a separate claim. Durable application data must not be confused with disposable deployment state. Reverting desired state does not reverse data migrations.

## Observability

Availability checks, infrastructure metrics, container logs, disk-health history, and human-facing dashboards provide different signals. Their presence is not proof of complete alert coverage or successful delivery.

## Backup and recovery

The conceptual recovery flow is:

```mermaid
flowchart LR
    Selected["Selected workloads"] --> Primary["Primary backup layer"]
    Primary --> Copies["Additional recovery copies"]
    Copies --> Offsite["Offsite layer"]
    Offsite --> Integrity["Transfer integrity"]
    Integrity --> Restore["Isolated restore"]
    Restore --> Assess["Application assessment"]
```

Independent failure domains matter: local redundancy and copies do not prove site independence, scope, freshness, or complete recovery. In general, a file export is not a full application backup. Restore testing needs dated evidence and isolation; no completion is asserted here.

## Learning and evidence

The documented learning environment has user-supplied SSH and initial Ansible connectivity evidence, but its baseline remains incomplete. Docker and k3s are **planned learning work, not verified installations**. This repository does not claim a running or highly available Kubernetes cluster.

## Detailed references

- [Compute and storage](compute-and-storage.md)
- [Networking and DNS](networking-and-dns.md)
- [Access and security](access-and-security.md)
- [Backup and recovery](backup-and-recovery.md)
- [Automation and GitOps](automation-and-gitops.md)
- [Service catalog](../services/README.md)

Return to the [documentation map](../README.md).
