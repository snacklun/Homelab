# Automation and GitOps

> **Status:** Sanitized documented architecture, reviewed 2026-12-06. No live infrastructure checks were performed for this publication.

Git is the desired-state boundary for managed Docker stacks. A reconciliation controller applies approved definitions, while validation determines whether a workload actually behaves as intended.

Start with the [architecture overview](overview.md). State recovery is described in [backup and recovery](backup-and-recovery.md).

## Desired-state flow

```mermaid
flowchart LR
    Change["Reviewed change"] --> Git["Git desired state"]
    Git --> Controller["Reconciliation controller"]
    Controller --> Stack["Managed stack"]
    Stack --> Validate["Workload validation"]
```

The public lesson is to change desired state in Git rather than manually fighting the controller. Update automation should remain narrow and reviewable; patch or digest scope does not eliminate regressions.

## Stateful boundary

Deployment definitions and mutable application data have different owners and failure modes. Durable data must remain distinct from disposable deployment context. Reverting a definition does not reverse a schema migration or guarantee data compatibility.

## Validation and recovery

Validation should distinguish repository review, controller reconciliation, process health, user-facing behavior, and data compatibility. Git alone is not a backup of application data. Recovery planning should avoid circular dependencies between access control and the components being repaired.

Exact repository paths, webhooks, credentials, tokens, private paths, and raw deployment output are excluded. No live Git, controller, or workload verification was performed.

## Choices and trade-offs

| Choice | Benefit | Limit |
|---|---|---|
| Git as desired state | Reviewable history and intent | Still requires deployment validation |
| Dependency update proposals | Visible maintenance work | Updates can regress behavior |
| Narrow automation | Limits blast radius | Narrow scope is not zero risk |
| Reconciliation controller | Consistent deployment path | Depends on controller availability |
| Revert desired state | Auditable rollback intent | Does not undo irreversible data changes |

Related pages: [access and security](access-and-security.md), [backup and recovery](backup-and-recovery.md), and [compute and storage](compute-and-storage.md).
