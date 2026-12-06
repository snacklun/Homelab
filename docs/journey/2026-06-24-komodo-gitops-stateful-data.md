# GitOps Is a State Boundary, Not Just a Deployment Button

**Historical arc:** 2026-06-24 → 2026-07-31 → 2026-10-21

The first Komodo work addressed the difficulty of inventorying and updating Docker stacks consistently. Git offered a durable description of desired deployment state, while a controller could reconcile that description. Early failures clarified that each kind of state needs an explicit owner.

## Desired state has a scope

The useful boundary was to keep Git focused on application deployment definitions rather than treating it as the authority for every runtime concern. Public definitions can remain reviewable when secrets are injected rather than embedded. A repository makes intent visible; it does not make deployment safe by itself.

## Containers are disposable; data is not

Stateful-stack work showed that a container is not continuity. Relative storage assumptions can make an application start with empty data when deployment context changes. Durable storage therefore needs an explicit, independently considered boundary. Removing a container and removing durable data are different actions.

## Automation must follow risk

The 2026-10-21 update policy kept broad automerge disabled and limited automation to narrowly scoped candidates. Databases, volatile application channels, and other changes remained manual-review work. The source note records policy, not successful checks, reconciliation, or live health.

## Lessons

- Define what Git owns before adding declarations to it.
- Keep deployment state and application data conceptually separate.
- Prefer explicit durable storage for stateful workloads.
- Patch and digest describe update scope, not zero risk.
- A locked deployment action can mean no drift, not that the tool is broken.

See [automation and GitOps](../architecture/automation-and-gitops.md), [compute and storage](../architecture/compute-and-storage.md), and [service references](../services/README.md).
