# Unbound

## Role
Documented as the recursive, validating DNS foundation. A pair of resolver instances serves the filtering layer in parallel.

## Why chosen
The canonical note records privacy, local caching, DNSSEC validation, and independence from a forwarding provider as the supported reasons. A simple native service model was chosen because DNS is boot-critical; BIND, Stubby, and a forwarding container were recorded as rejected alternatives.

## Placement and dependencies
Placed as separate resolver instances for resilience. AdGuard Home is the only documented client of this layer. Each resolver needs network access to authoritative DNS and an independent system resolver for updates and root-hints maintenance.

## Integration
AdGuard sends clean queries to both instances in parallel; the first successful response is used. Unbound recursively follows the DNS hierarchy, validates DNSSEC, and returns the result to AdGuard. Boot ordering places the resolvers before the filtering layer.

## Configuration approach
Keep the pair equivalent: local-subnet access control, IPv4 DNS, DNSSEC trust-anchor handling supplied by the distribution, root hints, bounded EDNS buffers, and prefetching. Do not publish addresses or resolver credentials in public documentation.

## Reliability and recovery
Parallel upstreams tolerate one resolver failing, but caches are independent. If both are unavailable, AdGuard's documented upstream fallback may provide availability; it changes the recursive-resolver and privacy dependency but retains AdGuard filtering. A public secondary resolver supplied directly by DHCP bypasses local filtering. Verify resolver health and DNSSEC after changes; avoid duplicate trust-anchor configuration.

## Lessons / related docs
- Documented lesson: system DNS for maintenance must not form a query loop with the service DNS.
- Documented lesson: `SERVFAIL` from a known-broken DNSSEC test is stronger evidence than a cosmetic response flag.
- [AdGuard Home](adguard-home.md), [Networking and DNS](../architecture/networking-and-dns.md), [Backup and recovery](../architecture/backup-and-recovery.md).
