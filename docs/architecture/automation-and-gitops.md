# Low-Effort Application Updates with GitHub, Renovate, and Komodo

> **Status:** Sanitized documented design and owner-reported workflow, reviewed 2026-12-06. No live repository, PR automation, or deployment checks were performed for this publication.

Keeping self-hosted applications current should not require checking every image release, editing every Compose file by hand, and repeating deployment commands for each application. My GitOps workflow separates update discovery, risk-based review, and deployment so routine maintenance takes less effort while consequential changes still receive human attention.

**The idea:** GitHub stores deployment intent, Renovate proposes updates, PR review automation handles eligible lower-risk changes, and Komodo manages deployment of approved definitions.

## 1. The components and their responsibilities

| Component | Role in the workflow |
|---|---|
| GitHub repository | Stores Docker Compose files and stack definitions with reviewable change history |
| Docker Compose files | Describe application containers, image references, and service relationships |
| Renovate | Watches supported dependency references and opens update pull requests |
| PR review automation | Handles eligible lower-risk PRs according to the merge policy; leaves higher-risk changes for me |
| `main` branch | Records the merged desired deployment state |
| `stacks.toml` | Describes the stacks managed through Komodo and connects them to their Compose definitions |
| Komodo | Synchronizes managed stack definitions and provides stack deployment and lifecycle control |
| Deployment agents | Carry out management actions for the deployment controller; they are distinct from PR review automation |

The PR review agent's identity and implementation are intentionally unspecified here. The table describes responsibility, not an assertion that deployment agents review or merge GitHub PRs.

## 2. From available update to application deployment

```mermaid
flowchart TB
    Repo["GitHub: Compose files and stack definitions"] --> Renovate["Renovate detects image updates"]
    Renovate --> PR["Update pull request"]
    PR --> Risk{"Eligible for lower-risk automation?"}
    Risk -->|"Yes"| Auto["PR review automation and permitted merge"]
    Risk -->|"No or uncertain"| Human["Owner reviews compatibility and impact"]
    Auto --> Main["Approved change merged to main"]
    Human -->|"Approve and merge"| Main
    Main --> Sync["Komodo synchronizes relevant definitions"]
    Sync --> Deploy["Pull and deploy eligible managed stacks"]
    Deploy --> Validate["Check application behavior and data compatibility"]

    style Risk fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#111827
```

A merged PR changes the desired state in Git. It is not, by itself, proof that the running application changed. Deployment follows the configured policy for each managed stack, and application validation is a separate step.

## 3. Automate by risk, not by priority

I want automation to remove repetitive work, not to approve every available version. An urgent update can still be risky; a low-priority update can still require a migration. The useful distinction is **lower-risk automation eligibility versus changes requiring review**.

| Change category | Intended handling | Reason |
|---|---|---|
| Explicitly permitted patch or digest updates | Candidate for automated review and merge under the configured policy | Smaller scope can reduce routine review effort, but does not eliminate risk |
| Database-version changes | Human review | Compatibility, schema changes, and recovery requirements can affect durable data |
| Major application-version jumps | Human review | Breaking configuration, API, or storage changes may be involved |
| Changes outside the permitted scope, or uncertain changes | Human review | Automation should not infer safety from version numbering alone |

The documented policy is manual review by default, with narrow opt-ins for automated merges. This does not mean all patch updates, digest changes, or non-database applications are automatically safe. Review rules and repository checks should constrain what may merge; their effective enforcement was not tested for this publication.

For changes requiring my review, I consider release notes, compatibility, migration requirements, and a recovery plan before approving the PR. A PR left for review is a deliberate safety boundary, not a failure of automation.

## 4. How Compose and `stacks.toml` fit together

The two types of definition answer different questions:

- **Docker Compose:** What containers and image references make up the application?
- **`stacks.toml`:** How is that application represented as a Komodo-managed stack?

Komodo's ResourceSync imports resource definitions. Stack deployment then uses the managed stack configuration and its Compose files. A resource-definition change and a Compose-only image update are therefore not interchangeable operations: changed stack definitions need synchronization, while a Compose update needs the appropriate pull and deployment action.

Komodo also provides lifecycle controls such as restarting a managed application. **Restarting an existing container alone does not fetch and deploy a newer image.** Updating an application version requires applying the new image reference through deployment, not merely restarting the old container.

This page describes the logical workflow, not a universal automatic trigger. It does not claim every stack deploys on every merge or that every merged update reaches production without a configured deployment action.

## 5. Why this reduces maintenance effort

- **Less release checking:** Renovate brings available updates into the repository as PRs.
- **Less manual version editing:** Proposed image-reference changes are visible in the Compose diff.
- **Less repetitive review:** Narrow automation handles eligible routine changes while I focus on consequential ones.
- **A consistent deployment path:** Komodo manages approved stack definitions instead of requiring a separate manual workflow for every application.
- **Reviewable history:** Git records what changed and why it was accepted.

The result is lower-effort maintenance, not unattended trust. Update detection, merge approval, deployment completion, and application health remain different responsibilities.

## 6. Durable data and rollback limits

Git stores deployment definitions, not mutable application data or a complete backup. Persistent state must remain separate from disposable deployment context, and credentials must remain outside published configuration.

Reverting a Git change restores the declared deployment intent. It does not automatically undo a database migration, make older software compatible with newer data, or prove recovery succeeded. Stateful changes require separate compatibility and recovery assessment.

The public description deliberately omits repository URLs, workflow permissions, agent placement, administrative routes, secrets, and production configuration values. The additional PR review automation is owner-reported; this document does not independently verify its implementation, enforcement, or execution history.

Related pages: [Komodo](../services/komodo.md), [architecture overview](overview.md), [access and security](access-and-security.md), and [backup and recovery](backup-and-recovery.md).
