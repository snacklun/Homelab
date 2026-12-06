# Homelab Journey

These are curated stories about decisions, failures, and recovery work in the lab. They are historical accounts, not installation procedures or claims about live health. Dates identify when the source work occurred; the current documented design is summarized in the [architecture overview](../architecture/overview.md). Reviewed 2026-12-06; this is not a live infrastructure check.

## Stories

1. [From fragile DNS to a resilient service](2026-07-21-homelab-dns-active-active.md) — how an outage, independent resolver paths, and later VIP failover changed the DNS design.
2. [GitOps is a state boundary, not just a deployment button](2026-06-24-komodo-gitops-stateful-data.md) — what Komodo, persistent application data, and narrowly scoped updates taught us about desired state.
3. [Backups are a recovery design](2026-07-25-backup-recovery-lessons.md) — why backup layers, separated data, and restore testing matter more than a successful backup job.

## Read alongside

- [Architecture overview](../architecture/overview.md)
- [Compute and storage](../architecture/compute-and-storage.md)
- [Networking and DNS](../architecture/networking-and-dns.md)
- [Access and security](../architecture/access-and-security.md)
- [Backup and recovery](../architecture/backup-and-recovery.md)
- [Automation and GitOps](../architecture/automation-and-gitops.md)
- [Service references](../services/README.md)

The public pages are editorial derivatives of private notes. They omit operational identifiers, credentials, raw logs, and private paths.
