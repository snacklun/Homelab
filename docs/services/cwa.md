# Calibre-Web Automated (CWA)

## Role
Book-library management with ingest, metadata handling, format conversion, OPDS, and KOReader synchronization.

## Why chosen
The documented choice was automatic import from Shelfmark, metadata cleanup, conversion for reading devices, and a fresh library workflow. Stock Calibre-Web, Kavita, and Komga were recorded as complementary or rejected alternatives rather than replacements.

## Placement and dependencies
Runs as part of the managed book workflow, deployed by Komodo. Shelfmark hands downloads to the inbox; CWA imports to the library; Kavita reads the library. The application configuration/database is separate from book files.

## Integration
The ingest watcher detects new files, extracts metadata, converts formats when configured, and moves books into the managed library. CWA exposes web and OPDS interfaces through the access layer according to policy.

## Configuration approach
Preserve distinct inbox, watched-ingest, library, and configuration data roles, together with the pinned image. Keep ownership/permission variables and GitOps stack definitions documented as roles, not real values or paths.

## Reliability and recovery
If the ingest mount is absent, downloads remain invisible; if the library mount is wrong, setup or database views fail. Stop manually deployed duplicates before GitOps adoption. Back up configuration and library data as separate recovery objects.

## Lessons / related docs
- [Shelfmark](shelfmark.md), [Kavita](kavita.md), [Automation and GitOps](../architecture/automation-and-gitops.md), [Backup and recovery](../architecture/backup-and-recovery.md).
