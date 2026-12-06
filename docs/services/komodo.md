# Komodo

## Role
Central Docker management, multi-host orchestration, stack deployment, and GitOps drift detection.

## Why chosen
The supported reasons are self-hosting, multi-host control, a lightweight dashboard, and stack synchronization. Portainer, Docker CLI, and update-only tooling were recorded as alternatives but not selected.

## Placement and dependencies
Komodo Core, its database, and Periphery agents form a management boundary for application stacks. MongoDB and durable Core identity are dependencies; recovery should account for the management service's own desired-state boundary.

## Integration
ResourceSync reads stack definitions from the Git repository, refreshes and compares desired state, then an explicit execution/deploy action applies changes. Dozzle, Beszel, and application stacks use the same logical management boundary. Access and recovery follow the shared [access and security](../architecture/access-and-security.md) design principle for circular dependencies.

## Configuration approach
Keep stack definitions and secrets separate. Persist Core identity and database state; map secret variables through the GitOps stack without publishing values. Treat a stack-definition change and a Compose change as different reconciliation actions.

## Reliability and recovery
A lost Core identity can make agents reject the recreated Core even when the database survives. Preserve both identity and database state. Revert Git desired state rather than manually fighting a deployment; apply the shared [access and security](../architecture/access-and-security.md) design principle to circular-dependency recovery.

## Lessons / related docs
- Documented lesson: refresh is not deployment, and a synced hash is not proof that code was pulled.
- Documented lesson: apply the shared access and security design principle for circular-dependency repair.
- [Automation and GitOps](../architecture/automation-and-gitops.md), [Authelia](authelia.md), [Dozzle](dozzle.md).
