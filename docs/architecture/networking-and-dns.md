# Networking and DNS

> **Status:** Sanitized documented architecture, reviewed 2026-12-06. No live infrastructure checks were performed for this publication.

The documented network separates client-facing DNS failover from upstream recursive resolution. Paired filtering roles use paired recursive roles; a fallback resolver can favor availability over filtering visibility.

See the [architecture overview](overview.md) and [access and security](access-and-security.md).

## DNS flow

```mermaid
flowchart LR
    Clients["Clients"] --> Address["Client-facing DNS address"]
    Address --> Filters["Paired filtering roles"]
    Filters --> Resolvers["Paired recursive roles"]
    Resolvers --> Authority["Authoritative DNS hierarchy"]
```

Filtering, recursion, and client address ownership are distinct mechanisms. Failover success requires dated evidence. A fallback resolver may bypass local filtering, so query visibility is not guaranteed.

## Remote transport boundary

Private remote transport and proxy routing are separate from general LAN routing. This page intentionally does not document a specific remote DNS, proxy, or tailnet routing pattern, and does not claim alternate routes.

The local network's exact ranges, domains, hostnames, device identities, and assignments are omitted. No live DNS, gateway, wireless, or remote-peer check was performed.

## Choices and trade-offs

| Choice | Benefit | Limit |
|---|---|---|
| Client-facing failover address | Stable resolver target | Depends on failover behavior and gateway |
| Paired recursive roles | Avoids dependence on a single resolver instance | Still depends on network and DNS hierarchy |
| Fallback resolver | Preserves basic connectivity | Can bypass filtering and reduce visibility |
| Private transport plus proxy | Limits direct backend exposure | Does not provide general LAN routing |

Related pages: [compute and storage](compute-and-storage.md), [access and security](access-and-security.md), and [backup and recovery](backup-and-recovery.md).
