# Homelab Journey

These are curated stories about decisions, failures, and recovery work in the lab. They are historical accounts, not installation procedures or claims about live health. Dates identify when the source work occurred; the current documented design is summarized in the [architecture overview](../architecture/overview.md). Reviewed 2026-12-06; this is not a live infrastructure check.

## Stories

1. [From one DNS machine to a more resilient home network](2026-07-21-homelab-dns-active-active.md) — why a single-machine outage motivated a second DNS path, and how resolver redundancy differs from client-address failover.
2. [GitOps is a state boundary, not just a deployment button](2026-06-24-komodo-gitops-stateful-data.md) — what Komodo, persistent application data, and narrowly scoped updates taught us about desired state.
3. [Backups are a recovery design](2026-07-25-backup-recovery-lessons.md) — daily PBS efficiency, larger weekly local archives, and Koofr offsite copies for rebuilding after losing local storage.
4. [Accessing my homelab away from home](2026-06-16-tailscale-friendly-service-names.md) — how Tailscale and hostname-based reverse proxying made selected home services easier to reach.
5. [When a reverse proxy looked up but was unreachable](2026-06-28-reverse-proxy-reboot-failure.md) — tracing a post-reboot listener conflict instead of trusting container status alone.
6. [A PostgreSQL major-version migration needs a data boundary](2026-11-07-database-major-version-migration.md) — preserving the source, migrating data into a fresh target, and separating database checks from application validation.
7. [When a workflow response replaced the event context](2026-09-13-workflow-context-and-idempotency.md) — preserving event identity, handling late runs, and understanding the gap between delivery and durable sent-state recording.

## Read alongside

- [Architecture overview](../architecture/overview.md)
- [Compute and storage](../architecture/compute-and-storage.md)
- [Networking and DNS](../architecture/networking-and-dns.md)
- [Access and security](../architecture/access-and-security.md)
- [Backup and recovery](../architecture/backup-and-recovery.md)
- [Automation and GitOps](../architecture/automation-and-gitops.md)
- [Service references](../services/README.md)

The public pages are editorial derivatives of private notes. They omit operational identifiers, credentials, raw logs, and private paths.
