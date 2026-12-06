# Seafile CE

## Role
File libraries, sharing, and document storage for the office pilot.

## Why chosen
The documented choice favors focused file management and ONLYOFFICE integration over a broader collaboration suite. Deployment began standalone and was later adopted by Komodo as the office stack; this history is user-reported.

## Placement and dependencies
Seafile uses MariaDB and Redis for supporting state; Seafile owns library access and metadata, while ONLYOFFICE is the editor. Resource planning, access controls, and application-consistent recovery are separate design responsibilities.

## Integration
Users select documents in Seafile, open them in ONLYOFFICE, and save edits back through the integration. The source reports this working after correcting an access configuration issue. Front-gate authentication is not complete backend protection. File exports are not full application backups: they do not replace database-aware recovery, complete coverage, or restore testing.

## Configuration approach
Manage the Compose project through Komodo while preserving initialized database, library, and rollback state. Keep JWT and database credentials secret. Public architecture should describe data roles and recovery boundaries, not paths, hostnames, or raw output.

## Reliability and recovery
A listed backup does not prove database consistency or isolated restore. Both database and block/library data matter. Keep rollback resources until separately approved and test application-consistent restore; file-level recovery and full application recovery remain distinct.

## Lessons / related docs
- [ONLYOFFICE Docs](onlyoffice.md), [Komodo](komodo.md), [Backup and recovery](../architecture/backup-and-recovery.md).
