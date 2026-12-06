# Miniflux and RSSHub

## Role
Combined feed-reading service: Miniflux stores and presents feeds, while RSSHub generates feeds for sources without native RSS.

## Why chosen
The supported choice was a lightweight reader plus self-hosted feed conversion while retaining separate roles. FreshRSS, Tiny Tiny RSS, and cloud Feedly were recorded as alternatives not selected for this use case.

## Placement and dependencies
Both services are managed as one logical feed stack. Miniflux is GitOps-managed with PostgreSQL; RSSHub is a separate service. Their internal connection uses the stack's service networking rather than assuming loopback.

## Integration
Miniflux polls direct feeds and RSSHub-generated feeds, stores articles in PostgreSQL, and exposes its UI through the access layer according to policy. RSSHub fetches external websites and writes no canonical reading database. Private-network fetch permissions are a deliberate security boundary.

## Configuration approach
Use pinned images, explicit resource sizing, SSRF policy, and an external persistent database volume. Keep feed credentials and admin values in secret variables. Treat upstream scraping routes as changeable external dependencies.

## Reliability and recovery
RSSHub can be memory-sensitive and upstream sites can change or block scraping. External database volumes protect subscriptions and history across stack replacement. Major PostgreSQL changes require migration planning; a successful container restart is not a migration test.

## Lessons / related docs
- Documented lesson: stack-managed volumes can delete state during GitOps removal.
- [Nginx Proxy Manager](nginx-proxy-manager.md), [Komodo](komodo.md), [Backup and recovery](../architecture/backup-and-recovery.md).
