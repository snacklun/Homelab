# Backups Are a Recovery Design

**Historical arc:** backup architecture work began on 2026-07-25, with restore-test lessons recorded on 2026-09-06. The motivation and trade-offs below also reflect the owner's later explanation. This is documented design, not a fresh backup or restore check.

## The question: what happens if a machine dies?

Self-hosting makes me responsible for the data, not just the applications. I wanted a machine failure to mean rebuilding a system and restoring data, rather than losing everything that existed only on that machine.

The more useful question became: **what can I recover if the normal backup system is also unavailable?** I did not want a circular recovery dependency, where recovering the backup system depended entirely on that same system.

That led to layers with different purposes: daily PBS recovery points, larger weekly local archives, and offsite copies for the worst case.

## Layer 1: daily PBS backups for frequent recovery points

Daily backups to Proxmox Backup Server (PBS) provide recent recovery points for covered workloads. The goal is easier rollback or restoration after an application problem, accidental data loss, or another failure affecting the running workload.

PBS saves storage by deduplicating backup data. Snapshot indexes reference chunks, and identical chunks can be shared across snapshots rather than stored repeatedly. That makes frequent backups practical without requiring another complete standalone archive for every recovery point.

The trade-off is a recovery dependency on usable datastore contents and the appropriate recovery tooling. A PBS service outage does not automatically destroy the backups: intact chunks, snapshot indexes, and metadata can still support recovery. Encrypted backups also require the corresponding key.

Keeping a backup of the PBS system itself helps with rebuilding that service, but it does not automatically create an independent duplicate of all application backup data. Backing up the backup server and preserving another recovery copy are different tasks.

## Layer 2: weekly local archives outside the PBS datastore

Weekly local backup archives give me another recovery path if the PBS datastore is unavailable, damaged, or lost. I am not relying on only one backup representation or one recovery system.

The storage trade-off is deliberate. Standalone archives do not share PBS's cross-snapshot chunk deduplication. They can be much larger than the additional space consumed by another deduplicated PBS snapshot, even when the archives themselves are compressed. The exact difference depends on the workload and how much data changes.

I accept that larger footprint for another way to recover. Weekly copies may also be older than the most recent successful daily backup, so using this fallback can mean losing more recent changes.

These archives are separate from the PBS datastore, but **local does not automatically mean independent hardware**. Copies can still share a machine, disk, power supply, or site-level risk. This layer does not replace offsite protection.

## Layer 3: Koofr for losing both machines and local copies

Koofr provides the offsite layer for selected backup material. Its purpose is the worst case: both machines and their local storage are lost, and I need to start again on replacement hardware.

The recovery goal is to rebuild the platform, retrieve the available offsite backups, and restore the covered workloads. It is not instant failover. Replacement hardware, downloads, any required decryption material, application restoration, and validation all take time.

Cloud storage cannot recover changes that were never successfully backed up. This is a recovery option for covered data, not a claim that every application, mounted directory, or latest file is protected.

```mermaid
flowchart TB
    Scope["Covered workloads"] --> PBS["Daily PBS recovery points"]
    Scope --> Local["Weekly local archives"]
    Scope --> Offsite["Selected Koofr offsite copies"]
    PBS --> Routine["Routine rollback or restoration"]
    Local --> Alternative["Alternative to PBS datastore recovery"]
    Offsite --> Rebuild["Rebuild after losing local copies"]
```

The branches describe recovery purposes, not identical coverage, physical storage placement, or the exact transfer pipeline.

## The trade-offs I chose

| Layer | Benefit | Cost or limitation |
|---|---|---|
| Daily PBS | Frequent, space-efficient recovery points | Requires usable datastore contents and recovery tooling |
| Weekly local archives | Alternative recovery path outside PBS | Larger storage footprint and potentially older data |
| Koofr offsite copies | A way to rebuild after losing local copies | Transfer and rebuild time; limited to available covered backups |

## Restore testing turns copies into evidence

On 2026-09-06, a recorded offsite restore test exposed assumptions about permissions, layout, and application readiness. The lesson was to validate the restored application rather than infer success from copied bytes or a running process.

That evidence belongs to the dated test scope. It is not proof that every backup is restorable today, and the design described here is not a new verification of job completion, coverage, or recovery.

## What I learned

- Redundancy helps keep services available; backups help recover data.
- A backup of the backup server is not automatically another copy of its datastore.
- Deduplication efficiency and independent recovery paths solve different problems.
- Larger local archives can be worth the cost when they provide another recovery option.
- Offsite copies address loss of local storage, but recovery still depends on scope, access, and usable backup contents.
- The goal is not to make failure impossible; it is to avoid having only one way to recover.

See [backup and recovery](../architecture/backup-and-recovery.md), [Proxmox Backup Server](../services/proxmox-backup-server.md), [the DNS journey](2026-07-21-homelab-dns-active-active.md), and [architecture overview](../architecture/overview.md).
