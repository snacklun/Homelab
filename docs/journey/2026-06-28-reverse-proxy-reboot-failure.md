# When a Reverse Proxy Looked Up but Was Unreachable

**Incident date:** 2026-06-28  
**Status:** Historical incident account; not a statement about current health.

## Goal

The goal was to restore the reverse-proxy entry point after a host reboot and understand why Nginx Proxy Manager appeared active while requests could not reach it. The useful outcome was a recovery sequence that addressed both the listener conflict and the damaged container state.

## Problem and impact

After power was restored to the host, the container running Nginx Proxy Manager appeared to be up but was unreachable. The reverse proxy could not provide its normal routing function, and services relying on those routes were inaccessible through that path.

This was deceptive: runtime status suggested that the container existed and was active, while the network-facing service was unavailable. The incident required manual intervention rather than a simple observation that the container had started.

## Initial suspicions and attempts

The investigation focused on a listener collision during startup. A native Nginx service and the Docker-managed Nginx Proxy Manager stack both expected to use the same host-facing listener; the incident notes identify the native service as having occupied it first.

The recovery was treated as a sequence rather than as competing fixes:

1. Identify which process owned the occupied listener.
2. Stop the competing native service so the listener became available.
3. Prevent that native service from returning during a later boot.
4. Recreate and redeploy the proxy stack to clear its partial state.

The source records no other failed experiment or alternate diagnosis. This account does not claim that a generic restart was tested as a successful recovery; the recorded fix required recreation and redeployment.

## Investigation

The listener check distinguished a native process from the Docker-managed service. That finding explained why the proxy container could look active without accepting traffic: the required host-facing binding had failed while the stack was being restored.

The source describes this as a partial Docker startup failure, or a “zombie state.” The container could remain present and running while its network exposure was incomplete, making status weaker than an end-to-end reachability check.

The relevant observed chain was:

```mermaid
graph TD
    A[Host reboot and container recovery] --> B[Proxy appears active]
    B --> C[Network-facing service is unreachable]
    C --> D[Listener ownership is checked]
    D --> E[Native Nginx owns the listener]
    E --> F[Competing service is stopped]
    F --> G[Native service is kept from booting]
    G --> H[Proxy stack is recreated and redeployed]
    H --> I[Nginx Proxy Manager starts cleanly]

    style C fill:#ffcdd2,stroke:#c62828,stroke-width:2px,color:#111827
    style E fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#111827
    style I fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px,color:#111827
```

## Root cause and fix

The root cause was a startup dependency and configuration collision: the native Nginx service claimed the listener before Docker restored the Nginx Proxy Manager stack. The resulting bind failure left a stale or partial container state instead of a usable proxy.

The fix had two parts. First, the competing native service was stopped and prevented from starting automatically, leaving the listener for the Docker-managed proxy. Second, the proxy stack was recreated and redeployed rather than merely restarted. The incident record attributes clean startup to clearing the partial state left by the original startup failure.

## Recorded result and evidence

The incident record says the native service was found holding the listener and that stopping it freed the listener. It also records that the service was disabled for future boots and that recreation followed by redeployment made Nginx Proxy Manager start cleanly.

The concrete evidence is the observed listener ownership, the successful release of that listener, and the successful clean startup after redeployment. No raw logs, identifiers, addresses, exact listener values, or current health claims are reproduced here.

## Lessons and remaining uncertainty

- “Running” is not equivalent to reachable when startup includes host-facing bindings.
- A native service and a containerized service need an explicit ownership boundary for any shared listener.
- Stopping the competing service resolves the immediate collision; it does not by itself repair a container left in partial state.
- A clean recreation can be necessary when a stack survives a failed binding in a misleading status.
- Recovery checks should include both process ownership and end-to-end proxy reachability, not just container status.

The source leaves open whether other Docker stacks have similar listener collisions and whether monitoring would have detected this state earlier. It does not establish exact boot timing, a universal startup-order rule, or the current condition of the environment.

See [Nginx Proxy Manager](../services/nginx-proxy-manager.md), [access and security](../architecture/access-and-security.md), and the [journey index](README.md).
