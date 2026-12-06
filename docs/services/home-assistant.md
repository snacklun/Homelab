# Home Assistant

## Role
Home-automation and device-integration platform for documented device integrations, dashboards, and future integrations.

## Why chosen
The source chose Home Assistant Container for its existing container pattern and UI integrations. Home Assistant OS was not selected for this deployment; supported cloud authentication was preferred over an unsuccessful password flow.

## Placement and dependencies
Runs as a containerized service with persistent configuration. The reverse-proxy layer can forward HTTP and WebSockets. External cloud integrations and local device protocols are dependencies. Front-gate authentication and backend network protection are separate controls; this doc does not establish that all access paths are protected. Implementation hardening status is private.

## Integration
The documented custom integration and cloud-authentication state remain in persistent configuration. Proxy headers and local access are separate controls from the HTTPS domain path.

## Configuration approach
Protect the persistent configuration and OAuth state. Review network and capability boundaries before changing them. Configure reverse-proxy trust in the current HA UI rather than restoring obsolete YAML. No tokens or client mappings are public.

## Reliability and recovery
The container is replaceable; configuration is not. A proxy 400 can indicate missing trusted-proxy settings, while an OAuth callback failure can be client DNS rather than HA failure. Recovery planning should preserve configuration and integration state, then validate application behavior in an isolated restore.

## Lessons / related docs
- [Nginx Proxy Manager](nginx-proxy-manager.md), [Backup and recovery](../architecture/backup-and-recovery.md), [Access and security](../architecture/access-and-security.md).
