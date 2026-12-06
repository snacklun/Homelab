# Linkding

## Role
Self-hosted bookmark manager with tags, search, browser extensions, API access, and optional page archives.

## Why chosen
The source records cross-browser operation, lightweight Docker deployment, search quality, and active development as the supported reasons. Shiori, Wallabag, and LinkAce were alternatives with different scope or maturity trade-offs.

## Placement and dependencies
Runs as a managed application with PostgreSQL. The access layer provides a browser path and may apply forward authentication according to policy. The browser extension uses the Linkding API.

## Integration
An extension submits bookmark metadata to the application; PostgreSQL stores it; tags and full-text search make it available across clients. Preserve the original Host and forwarded headers when custom proxy authentication configuration is used.

## Configuration approach
Use a published, explicitly pinned image and an absolute durable data mount. Keep database credentials and API tokens in secret storage. Configure CSRF/trusted-origin behavior through the correct proxy headers rather than weakening application checks.

## Reliability and recovery
PostgreSQL and the application data are separate recovery concerns. Proxy Host and origin mismatches can break Django login. Validate extension login through the intended access path after proxy changes.

## Lessons / related docs
- Documented/user-reported: preserving standard Host and forwarded context corrected domain-login behavior.
- [Nginx Proxy Manager](nginx-proxy-manager.md), [Authelia](authelia.md), [Backup and recovery](../architecture/backup-and-recovery.md).
