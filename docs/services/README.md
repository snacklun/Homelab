# Homelab services

> Documentation review date: 2026-12-06

> Public architecture and reference catalog. This is a documentation view, not proof of current live state. Statements retain `documented`, `user-reported`, and `live-verified` qualifiers from the canonical notes.

## Platform and access

- [Unbound](unbound.md) — recursive DNS pair and DNSSEC validation.
- [AdGuard Home](adguard-home.md) — filtering layer and client failover.
- [Proxmox Backup Server](proxmox-backup-server.md) — deduplicated backup target.
- [Nginx Proxy Manager](nginx-proxy-manager.md) — reverse proxy and TLS boundary.
- [Authelia](authelia.md) — selected-application forward authentication.
- [Vaultwarden](vaultwarden.md) — Bitwarden-compatible password service.

## Management and observability

- [Komodo](komodo.md) — Docker management and GitOps reconciliation.
- [Dozzle](dozzle.md) — centralized Docker log viewing.
- [Beszel](beszel.md) — host, container, and resource metrics.
- [Homepage](homepage.md) — service and infrastructure dashboard.
- [Uptime Kuma](uptime-kuma.md) — endpoint availability monitoring.
- [Scrutiny](scrutiny.md) — physical-disk S.M.A.R.T. history.
- [Turing Screen](turing-screen.md) — USB dashboard reference; operational source remains a runbook.

## Personal applications

- [Miniflux and RSSHub](miniflux-rsshub.md) — feed reading and feed generation.
- [Linkding](linkding.md) — bookmark management.
- [Wallos](wallos.md) — subscription tracking.
- [n8n](n8n.md) — experimental workflow automation.
- [Home Assistant](home-assistant.md) — home automation and device integration.
- [Paperless-ngx](paperless-ngx.md) — document management and OCR.

## Books and office

- [CWA](cwa.md) — book library management and ingest.
- [Shelfmark](shelfmark.md) — book search and download.
- [Kavita](kavita.md) — book and comic reading.
- [Seafile CE](seafile.md) — office-pilot file libraries.
- [ONLYOFFICE Docs](onlyoffice.md) — browser office editor.

## Architecture references

- [Compute and storage](../architecture/compute-and-storage.md)
- [Networking and DNS](../architecture/networking-and-dns.md)
- [Access and security](../architecture/access-and-security.md)
- [Backup and recovery](../architecture/backup-and-recovery.md)
- [Automation and GitOps](../architecture/automation-and-gitops.md)

## Review notes

Public pages intentionally omit addresses, hostnames, VM identifiers, private paths, credentials, certificate fingerprints, commands, and raw evidence.

Conflicts and verification flags are preserved on the relevant pages. In particular, Paperless-ngx, Seafile, ONLYOFFICE, n8n, Home Assistant, Wallos, Scrutiny, and several monitoring integrations contain user-reported or pending-validation state. Architecture references above point to the public architecture documents.
