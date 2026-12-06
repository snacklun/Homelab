# AdGuard Home

## Role
Documented as the network DNS filtering and sinkhole layer. Two synchronized instances are configured for an active/standby client path while both use the Unbound pair upstream.

## Why chosen
The supported choice was network-wide blocking in a lightweight self-hosted service with query visibility and a web interface. Pi-hole and cloud DNS were recorded as alternatives, rejected for the documented UI, dependency, or feature trade-offs.

## Placement and dependencies
Runs as two equivalent filtering instances with a client-facing failover mechanism. `adguardhome-sync` copies settings between them. Unbound is upstream and the router supplies DHCP DNS settings.

## Integration
Clients query the failover service address. AdGuard evaluates blocklists, then sends allowed queries to both Unbound instances in parallel. Administrative access and name-resolution paths are separate concerns and are not implied to share one route.

## Configuration approach
Keep filtering policy, upstream mode, timeout, and cache policy synchronized. The canonical design disables the AdGuard cache so Unbound remains the cache authority. Keep sync credentials in a secret store and document only placeholders and roles.

## Reliability and recovery
Configured Keepalived failover is not proof that failover is being observed now, and historical checks do not establish universal service or node failover. The secondary must remain independently usable. Sync drift can reintroduce unsafe upstream settings. Validate both instances, VIP ownership, blocklist state, and the fallback policy after recovery.

## Lessons / related docs
- Documented lesson: client failover is active/standby even though upstream resolution is parallel.
- Documented lesson: filtering completeness is traded for availability when public fallback is used.
- [Unbound](unbound.md), [Nginx Proxy Manager](nginx-proxy-manager.md), [Networking and DNS](../architecture/networking-and-dns.md).
