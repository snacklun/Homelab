# Paperless-ngx

## Role
Document management and OCR platform for document ingestion, with documented OCR targets.

## Why chosen
The source records a dedicated service boundary, Compose grouping with PostgreSQL and Valkey, durable application state, and staged validation before broader integrations. No alternative evaluation was recorded.

## Placement and dependencies
Runs as a Komodo-managed application stack. Paperless uses PostgreSQL for metadata and Valkey for supporting state. Front-gate authentication and backend network protection are separate controls; this doc does not establish that all access paths are protected. Implementation hardening status is private.

## Integration
A client uploads a scan, Paperless processes OCR, stores metadata, and exposes searchable documents. Monitoring agents are documented as live-verified, while monitor state and application-level checks retain their source qualifiers.

## Configuration approach
Preserve the application data boundary and public-origin settings while keeping all secrets in GitOps variables. Validate OCR with disposable representative documents before importing irreplaceable material. Keep the stack under one deployment owner.

## Reliability and recovery
Backup-job inclusion does not prove successful task completion or document-data coverage. A brief proxy 502 after recreation was user-reported and may be startup timing, not a proxy defect. Verify health, persistence, OCR, and isolated restore separately.

## Lessons / related docs
- [Komodo](komodo.md), [Nginx Proxy Manager](nginx-proxy-manager.md), [Backup and recovery](../architecture/backup-and-recovery.md).
