# Backup and recovery

> **Status:** Sanitized documented architecture, reviewed 2026-12-06. No live infrastructure checks were performed for this publication.

Backup design is a recovery design, not a claim that every workload is protected. Independent failure domains, scope, integrity, isolation, and application assessment all matter.

See the [architecture overview](overview.md), [compute and storage](compute-and-storage.md), and [service catalog](../services/README.md).

## Conceptual flow

```mermaid
flowchart LR
    Workloads["Selected workloads"] --> Primary["Primary backup layer"]
    Primary --> Copies["Additional copies"]
    Copies --> Offsite["Offsite layer"]
    Offsite --> Integrity["Transfer integrity"]
    Integrity --> Restore["Isolated restore"]
    Restore --> Assessment["Application assessment"]
```

The layers can have different scope and ownership. A copy is not proof of a restorable application; transfer integrity is not proof of freshness, compatibility, or complete coverage. A readable export can help access selected documents, but it is not a full application backup and does not preserve all application state.

## Recovery limits

- Copies in one failure domain can be lost together; public documentation is not proof of independence.
- Additional or offsite material may cover selected workloads only.
- Learning VM coverage is not implied by application backup design.
- Stateful recovery needs compatibility review, isolated testing, and dated evidence.
- Operational validation and cleanup procedures remain private; this diagram describes recovery principles only.

Exact schedules, retention values, providers, paths, ports, identifiers, and credentials are intentionally excluded. No restore or retention verification was performed for this publication.

## Choices and trade-offs

| Choice | Benefit | Limit |
|---|---|---|
| Primary deduplicated layer | Efficient repeated recovery copies | Still depends on its failure domain |
| Additional copies | More recovery options | Scope and independence require evidence |
| Offsite layer | Can address site-loss risk | Requires transfer and restore assessment |
| Readable export | Human access to selected files | Not equivalent to full application protection |
| Isolated restore | Tests more than copied bytes | Does not prove every workload |

Related pages: [compute and storage](compute-and-storage.md), [automation and GitOps](automation-and-gitops.md), and [access and security](access-and-security.md).
