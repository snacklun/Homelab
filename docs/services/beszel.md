# Beszel

## Role
Lightweight infrastructure monitoring for hosts, containers, filesystems, and disk health.

## Why chosen
The source describes a small self-hosted hub with multi-host agents, automatic registration, alerts, and PocketBase/SQLite storage. It complements Uptime Kuma rather than replacing endpoint checks.

## Placement and dependencies
The Hub coordinates agents associated with application and infrastructure environments. Host S.M.A.R.T. access requires controlled `smartctl` permissions and is separate from logical filesystem usage.

## Integration
Agents use a Hub public key, universal registration token, and Hub URL. Metrics stream over WebSockets into PocketBase/SQLite. The access layer exposes the UI with WebSocket support according to policy. Scrutiny provides a second, disk-focused history view.

## Configuration approach
Inject tokens through a secret manager and preserve a unique agent identity for each monitored environment. Use narrow S.M.A.R.T. access and explicit device type where the source documents it. Public docs contain no token or disk identifiers.

## Reliability and recovery
Duplicate machine identity can cause registration loops; preserving per-environment identity is essential. Hub data and alert configuration need their own backup decision. Monitoring presence is not proof that every target or alert is healthy.

## Lessons / related docs
- Documented lesson: logical LVM usage and physical-disk S.M.A.R.T. health are different signals.
- [Scrutiny](scrutiny.md), [Uptime Kuma](uptime-kuma.md), [Automation and GitOps](../architecture/automation-and-gitops.md).
