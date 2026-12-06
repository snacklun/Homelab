# Backups Are a Recovery Design

**Historical arc:** 2026-07-25 → 2026-09-06

The backup work began as an architecture exercise: protect selected application workloads, preserve recovery options, and understand what each layer can actually restore. It revealed that copies in the same physical environment are not an independent failure domain.

## Layers need different questions

The useful model separated a primary backup layer, additional copies, an offsite layer, transfer integrity, isolated restore, and application assessment. More layers do not automatically mean independent failure domains or complete coverage. A readable export can aid access to selected documents but is not a full application backup.

## The restore test found the real system

On 2026-09-06, an offsite restore test exposed assumptions about permissions, layout, and application readiness. The correction was to treat restored material as its own environment and validate the application rather than infer success from copied bytes or a running process.

The recorded test evidence applies to the dated scope only. It is not a blanket claim that every backup or application is restorable today.

## Lessons

- Describe what can be restored, from which layer, and after which failure.
- Independent failure domains matter more than the number of copies.
- Transfer integrity is not application correctness or complete coverage.
- Restore validation must use the restored environment's actual behavior.
- Readiness is an application property, not merely a process state.

See [backup and recovery](../architecture/backup-and-recovery.md), [compute and storage](../architecture/compute-and-storage.md), and [architecture overview](../architecture/overview.md).
