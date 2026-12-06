# A PostgreSQL Major-Version Migration Needs a Data Boundary

**Historical date:** 2026-11-07

This is a sanitized account of a PostgreSQL 17-to-18 migration supporting a self-hosted application. It records the evidence available from that historical session; it does not declare current deployment versions or live health.

## Goal

The goal was to move the application's database to a fresh PostgreSQL 18 cluster without replacing application state or combining the work with an application upgrade. The source cluster had to remain available as a rollback boundary until recovery decisions were made.

The migration needed to preserve more than rows: the application's filesystem data, matching encryption state, deployment configuration, and a clear separation between the old physical cluster and the new target.

## Problem and impact

A PostgreSQL major-version image change is not a physical data conversion. PostgreSQL 18 cannot simply open PostgreSQL 17 files, and placing a logical archive in a data directory does not restore it. An image-only rollout could therefore leave the application without a usable database.

The target also used a changed PostgreSQL container layout: a parent storage mount and a version-specific data directory selected by configuration. Those layout requirements were separate from the logical format migration.

The impact was a maintenance window with the application stopped while a compatible target was initialized and checked. Starting the application before those checks would have made rollback and source/target comparison less reliable.

## Investigation and attempts

The first inventory compared running evidence with local desired state. It established the historical source and application versions, available capacity, database size, installed extensions, ownership, mounts, and encryption-state agreement without publishing secret values.

The direct-upgrade danger was known, not an attempted failed upgrade. A separate rehearsal was attempted and stopped at a mount-permission failure; the user then approved a checkpointed direct migration using the preserved source and final backups.

The new target initially exited during startup with a permission-denied error while creating or traversing its mount parent. This was diagnosed as an ownership and mode problem in the migration preparation, not as a restore or database-format problem.

Inspection showed the new parent was root-owned and restrictive, while the PostgreSQL process used the image's non-root identity after entrypoint setup. The target image identity was verified rather than guessed, and the existing source directory was not recursively changed.

```mermaid
flowchart TD
    A[Major-version image change] --> B[PostgreSQL physical format differs]
    B --> C[Preserve source and make final consistent backups]
    C --> D[Initialize isolated fresh target]
    D --> E{Mount parent traversable by database user?}
    E -->|No| F[Inspect ownership and runtime identity]
    F --> G[Correct only the new parent]
    G --> D
    E -->|Yes| H[Logical restore into target]
    H --> I[Compare schema, rows, extensions, and collation]
    I --> J[Historical cutover through approved deployment path]
    J --> K[Application validation remains a separate claim]
```

## Solution

The application was stopped before final backups. A logical dump was taken from the PostgreSQL 17 source, while application filesystem data and the original encryption state were retained. The old physical data directory stayed outside the new target boundary.

A fresh PostgreSQL 18 cluster was initialized in isolation, without launching a duplicate application or exposing a second production database listener. After the narrow ownership correction, initialization reached readiness and the final dump restored successfully with error-stop and transaction safeguards.

The target's public schema matched the source in the reported table inventory and row-count comparison. Expected extensions were present, invalid-index checks were clear, and database collation metadata—including stored versus actual collation version—matched the historical source checks.

The deployment definition was adjusted to the PostgreSQL 18 image and mount layout while preserving the application version observed before the migration. The old source and recovery material were intentionally retained pending separate cleanup and retention decisions.

## Historical validation

Database validation was successful in the supplied evidence: initialization, logical restore, schema/table inventory, row-count comparison, extension checks, and collation checks all completed as reported.

The user subsequently reported that the application worked after cutover. That is owner-reported application behavior, not an independently captured readiness, credential-use, workflow, or complete end-to-end test result.

The historical record does not prove every workflow, credential-backed integration, scheduled trigger, file-dependent operation, backup-coverage change, or rollback path. It also does not establish the current versions or current health of the public homelab.

## Lessons and uncertainties

- Treat a major PostgreSQL update as a planned data migration, not an image or directory rename. Logical dump/restore was the method chosen for this incident, not the only possible upgrade method.
- Keep source and target physically separate; never run two servers against one data directory.
- Validate the target image's runtime identity and mount-parent ownership before initialization; do not weaken permissions broadly.
- Stop writers before final backup and source/target comparison.
- A restored database is not the whole application: preserve matching encryption state and required filesystem data.
- Equal row counts and matching collation are strong migration evidence, but not semantic or application-level proof.
- Git records deployment intent; reverting it does not undo database writes or merge state back into an older cluster.
- Database major-version changes belong in manual review with a recovery plan, not routine unattended update handling.

Remaining uncertainty is deliberately bounded to the historical evidence: detailed post-cutover application tests, backup/recovery verification, missed-trigger assessment, and final rollback-material disposition were not supplied.

**Sources and boundaries:** private lesson note dated 2026-11-07, owner-supplied terminal evidence summarized there, and the public architecture context. This derivative omits names, counts, paths, endpoints, privileges, credentials, and operational commands.

See [automation and GitOps](../architecture/automation-and-gitops.md), [backup and recovery](../architecture/backup-and-recovery.md), and the [journey index](README.md).
