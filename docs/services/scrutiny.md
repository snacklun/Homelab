# Scrutiny

## Role
Disk-focused S.M.A.R.T. monitoring and long-term history for physical infrastructure disks.

## Why chosen
The source records detailed disk history and complementary coverage to Beszel. Collectors remain close to disk-owning environments; broad device exposure and monitoring of non-storage devices were explicitly avoided.

## Placement and dependencies
The Hub and InfluxDB provide the history service. Collectors run close to the physical disks and upload results. Device permissions use a narrow smartctl group/udev boundary rather than broad disk access.

## Integration
Collectors read physical S.M.A.R.T. data, upload to the Hub, and the Hub stores metadata plus time-series metrics. Proxy authentication and backend network protection are separate controls; this doc does not establish that all access paths are protected. Implementation hardening status is private.

## Configuration approach
Keep collector identity, schedule, device type, retention tiers, Hub persistence, and service images explicit in managed configuration. Never publish device names, addresses, raw output, or access rules.

## Reliability and recovery
A successful collector process does not prove a disk was detected or data reached the Hub. Validate both permissions and UI history. Retain tiered history rather than unbounded raw data; exclude non-essential devices from the collection plan.

## Lessons / related docs
- Documented lesson: executable permission and block-device permission are separate controls.
- [Beszel](beszel.md), [Uptime Kuma](uptime-kuma.md), [Backup and recovery](../architecture/backup-and-recovery.md).
