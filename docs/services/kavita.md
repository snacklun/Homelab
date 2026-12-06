# Kavita

## Role
Book and comic reader with scroll/webtoon mode, themes, formats, collections, and reading progress.

## Why chosen
The supported choice was a richer reading UI and vertical scroll mode absent from CWA's reader, while sharing the managed library. CWA's reader, Komga, and desktop readers were recorded as complementary or rejected options.

## Placement and dependencies
Runs as part of the managed book workflow under Komodo. It reads the CWA-managed library without writing to it and stores its own configuration and reading state separately.

## Integration
CWA imports and organizes books; Kavita scans the shared library and presents them to users. The access layer provides the documented web path according to policy. A library scan may be required after an import.

## Configuration approach
Use a pinned image, a non-writing library data role, and durable application data. Keep user state and configuration protected; omit private paths and access names from public references.

## Reliability and recovery
Read-only access protects the library from accidental reader writes. Missing books usually indicate a scan or mount issue, not data loss. Preserve Kavita state separately from the library and validate permissions after stack replacement.

## Lessons / related docs
- [CWA](cwa.md), [Shelfmark](shelfmark.md), [Backup and recovery](../architecture/backup-and-recovery.md).
