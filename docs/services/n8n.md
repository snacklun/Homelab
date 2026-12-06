# n8n

## Role
Experimental workflow automation for scheduled discovery and notifications.

## Why chosen
The supported decision was visual workflow construction, a test notification use case, external event sources, and notification delivery. The service is explicitly not documented as a general production automation platform.

## Placement and dependencies
Runs as a Docker Compose stack with PostgreSQL. Manual deployment is documented; automatic deployment is not established as current live behavior. The access layer provides browser access according to policy; external event and notification providers are dependencies. Front-gate authentication is not complete backend protection, and this doc does not establish that all access paths are protected.

## Integration
Discovery stores validated events in n8n Data Tables. The alert workflow re-fetches event details, checks an idempotency key, optionally checks a secondary source, sends a notification, then records success. Beszel and Dozzle are documented monitoring integrations; any user-confirmed metrics retain their source qualifiers and are not evidence of complete application health.

## Configuration approach
Keep encryption keys, database credentials, and webhook URLs in secret variables. Preserve persistent n8n and database data during GitOps adoption. Use explicit time windows and stable event/idempotency keys; never publish provider identifiers or webhook values unnecessarily.

## Reliability and recovery
Provider coverage may be incomplete, so zero results can be valid. A real scheduled notification and catch-up behavior were not verified in the source. Recovery planning should preserve application data, database state, and the existing encryption key, then validate credential decryption and workflow behavior in an isolated restore. Never replace an existing encryption key; verify stack health beyond management display when secret redaction is involved.

## Lessons / related docs
- [Komodo](komodo.md), [Uptime Kuma](uptime-kuma.md), [Automation and GitOps](../architecture/automation-and-gitops.md).
