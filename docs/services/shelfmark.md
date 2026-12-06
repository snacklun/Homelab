# Shelfmark

## Role
Book search and download interface feeding the CWA ingest pipeline.

## Why chosen
The source records a clean search UI, native CWA inbox integration, mirror support, and self-hosted control as the supported reasons. Built-in library search and manual downloading were not selected for this workflow.

## Placement and dependencies
Runs as part of the managed book workflow and is deployed by Komodo. It needs external mirrors and a role-appropriate handoff to the shared inbox. Its downstream dependency is CWA's watched ingest path.

## Integration
Users search by title, author, or ISBN; Shelfmark queries configured external mirrors and writes downloads to the inbox; CWA imports them and Kavita later reads the library. Search availability does not prove download availability.

## Configuration approach
GitOps manages the deployment and pinned image; the mirror list remains application configuration and is not proven versioned here. External mirror names are intentionally omitted because the canonical note records domain instability. Do not store credentials or private output.

## Reliability and recovery
Mirror domains can disappear or change, producing a successful search but no release source. Verify current mirrors through an approved source before changing configuration. Preserve the config and shared book data; do not confuse a mirror outage with a CWA failure.

## Lessons / related docs
- [CWA](cwa.md), [Kavita](kavita.md), [Automation and GitOps](../architecture/automation-and-gitops.md).
