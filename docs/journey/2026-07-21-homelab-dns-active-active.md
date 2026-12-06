# From Fragile DNS to a Resilient Service

**Historical arc:** 2026-07-17 → 2026-07-21 → 2026-08-04

DNS became the first homelab service that could affect everything else. A historical configuration mistake in a consumer gateway disrupted client connectivity and made remote recovery difficult. The lasting lesson was operational: fragile control-plane interfaces need conservative changes, and recovery access must not depend on the service being repaired.

## Two kinds of redundancy

The 2026-07-21 design used paired filtering and recursive-resolution roles. Both filtering roles could use both resolvers, separating upstream redundancy from client-facing address ownership. This avoided recreating a hidden dependency when one resolver disappeared.

## A stable address came later

On 2026-08-04, the design added a stable client-facing resolver address whose ownership could move between the filtering roles. The recorded failover and failback test was evidence for that dated design exercise, not a current health claim. A fallback resolver can preserve connectivity while bypassing local filtering and reducing query visibility.

## What changed in the mental model

- Redundancy belongs at distinct layers: filtering, recursion, client addressing, and recovery access.
- Synchronized state must remain safe after one role disappears.
- A failover mechanism is a design claim until failover and failback are tested.
- Fallback behavior is part of the DNS architecture and has privacy trade-offs.

See [networking and DNS](../architecture/networking-and-dns.md) and [architecture overview](../architecture/overview.md) for the current documented boundaries.
