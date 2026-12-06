# Vaultwarden

## Role
Self-hosted Bitwarden-compatible password vault for browser extensions, mobile clients, and web access.

## Why chosen
The documented choice was compatibility with existing Bitwarden clients, local control of encrypted vault data, low resource use, and no subscription. Bitwarden Cloud, KeePass, and 1Password were recorded as alternatives with different control or synchronization trade-offs.

## Placement and dependencies
Runs as a managed service with durable vault data. Clients require an HTTPS-compatible access path; browser routing is a separate option and requires compatibility validation before adoption.

## Integration
Bitwarden-compatible clients connect over HTTPS, authenticate, and synchronize encrypted vault contents. The selected transport and proxy layers must preserve client compatibility; this page does not establish that all access restrictions are verified.

## Configuration approach
Keep registrations disabled, use a pinned image, preserve the data directory, and inject the administrative token as a secret. Distinguish the server admin token from users' master passwords. Never publish domains, hashes, tokens, or client URLs.

## Reliability and recovery
The vault data is the recovery boundary; do not remove its volume during redeployments. HTTPS hostname/SNI is mandatory for clients. Restore tests must prove both service state and client synchronization, not only that a web page loads.

## Lessons / related docs
- Documented lesson: changing the server admin token does not change vault master passwords.
- [Nginx Proxy Manager](nginx-proxy-manager.md), [Access and security](../architecture/access-and-security.md), [Backup and recovery](../architecture/backup-and-recovery.md).
