# Proxmox Backup Server

## Role
Deduplicated backup storage for Proxmox workloads, with centralized prune and garbage-collection ownership.

## Why chosen
The documented reasons are native Proxmox integration, chunk deduplication across nodes, centralized retention, and suitability for low-power infrastructure. Plain VZDump and manually operated Borg/Restic were recorded as rejected alternatives.

## Placement and dependencies
Provides a datastore with separate operating-system and backup-data boundaries. Proxmox workloads send scheduled backups to the datastore. Off-site copies are a separate recovery layer.

## Integration
Proxmox connects to PBS through its native integration and sends workload snapshots. PBS stores deduplicated chunks and exposes administration through its normal secure management interface. The service is also included in the wider monitoring and backup architecture where coverage is explicitly verified.

## Configuration approach
Keep the datastore boundary separate from service configuration. Configure schedules and retention in PBS/PVE according to the canonical backup owner. Never publish datastore credentials, certificate fingerprints, mount details, or raw task output.

## Reliability and recovery
Prune marks unneeded snapshots; garbage collection reclaims unreferenced chunks. One does not replace the other. Local and separate-location copies reduce dependence on a single datastore, but successful job scope does not by itself prove application-consistent restore coverage.

## Lessons / related docs
- Documented lesson: do not add conflicting PVE-side PBS retention.
- Documented lesson: self-backup and datastore coverage are different concerns.
- [Backup and recovery](../architecture/backup-and-recovery.md), [Komodo](komodo.md).
