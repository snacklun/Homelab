# Uptime Kuma

## Role
Endpoint availability monitoring with historical checks, notifications, and status pages.

## Why chosen
The source records unlimited self-hosted monitors, multiple check types, and a lightweight footprint as the supported reasons. Cloud monitoring, Healthchecks, and custom scripts were not selected.

## Placement and dependencies
Runs as an isolated application with SQLite. Isolation prevents an application failure from removing the monitoring engine, although an infrastructure or network failure can still affect it.

## Integration
HTTP, TCP, ping, DNS, and push monitors cover applications and infrastructure. The access layer exposes the UI according to policy. DNS health is part of the observed path, so a resolver failure can make healthy backends appear unavailable.

## Configuration approach
Treat the Uptime Kuma database/UI as the canonical monitor inventory. Keep intervals, notification destinations, and monitor names out of public docs unless explicitly non-sensitive. Verify enabled state separately from current UP state.

## Reliability and recovery
Monitor the monitor separately where useful. Avoid sharing a container network namespace with a Tailscale sidecar when local DNS is required; that documented failure mode can resolve names incorrectly. Back up the SQLite state and validate notifications independently.

## Lessons / related docs
- Documented lesson: TLS checks need the intended hostname/SNI, not merely an IP.
- [AdGuard Home](adguard-home.md), [Beszel](beszel.md), [Networking and DNS](../architecture/networking-and-dns.md).
