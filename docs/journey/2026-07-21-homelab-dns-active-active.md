# From One DNS Machine to a More Resilient Home Network

**Historical context:** DNS expansion recorded on 2026-07-21, followed by client-address failover work on 2026-08-04. The initial single-machine outage is the owner's later recollection; no exact date or hardware diagnosis is asserted here.

## One machine made the whole household depend on my lab

I started with one machine running the homelab DNS services. That was simple to understand and maintain, but it also made that machine a dependency for everyday internet use.

When it became unavailable, the household experience was that the Wi-Fi or internet had stopped working. The important technical distinction is that losing DNS can prevent ordinary websites and applications from finding their destinations even while devices remain connected to Wi-Fi. This account does not establish that the wireless radio itself failed.

The outage changed my goal. I did not only want useful services on a server; I wanted the home network to remain usable while a server was unavailable or being repaired.

## A second machine reduced the single-host dependency

I added a second machine so DNS would have another operating path. Running two DNS instances on the original machine would not have addressed the same problem: both would still disappear with that one host.

The July design paired AdGuard Home filtering with Unbound recursive resolution across two machines. Both filtering instances could use both recursive resolvers, rather than making the second filtering instance depend only on the first machine's resolver.

The intended benefit was less DNS downtime during a single-machine outage or maintenance window, not a promise that the entire homelab would automatically fail over.

## Active/active and active/standby solve different parts

The DNS journey was originally described as active/active, but that label needs a layer attached to it:

| Layer | Documented design | What it addresses |
|---|---|---|
| Recursive resolution | Both Unbound resolvers receive parallel upstream queries | Avoids depending on one resolver instance |
| Client-facing virtual address, added later | Keepalived gives one filtering instance ownership at a time | Lets clients retain a stable resolver address while ownership changes |

The first is **active/active upstream resolution**. The later client-facing virtual-address design is **active/standby**. Two physical machines do not make every part of the system active/active.

```mermaid
flowchart LR
    Clients["Clients"] --> Address["Stable client-facing resolver address"]
    Address -->|"Active owner"| FilterA["Filtering role A"]
    Address -. "Standby; takes over on failover" .-> FilterB["Filtering role B"]
    FilterA --> ResolverA["Recursive resolver A"]
    FilterA --> ResolverB["Recursive resolver B"]
    FilterB --> ResolverA
    FilterB --> ResolverB
```

This shows logical roles, not addresses, physical guest placement, or a tested current failure state. The August notes record a failover/failback exercise; that historical result is not a guarantee of present-day service health or complete host-failure coverage.

## What redundancy does not solve

A second machine reduces one failure dependency. Shared power, networking, gateway failures, or a configuration mistake affecting both DNS paths can still interrupt service. The separate historical gateway-configuration incident is not presented as the same event as the recalled machine outage.

A public fallback resolver can improve availability, but clients using it may bypass local filtering. That is an availability-versus-filtering trade-off, not equivalent protection through every path.

## What I learned

- A home DNS service can affect everyone using the network, not just the person maintaining the server.
- Redundancy should survive the failure that motivated it: a second process is not a second physical machine.
- Both filtering and upstream resolution need independent usable paths.
- Stable client addressing and parallel resolver queries are different mechanisms.
- The goal is reduced downtime, not an unsupported claim of zero downtime.
- Redundancy keeps a service available; backups provide a way to recover its data and configuration.

See [networking and DNS](../architecture/networking-and-dns.md), [the backup journey](2026-07-25-backup-recovery-lessons.md), and [architecture overview](../architecture/overview.md).
