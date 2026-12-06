# Access and security

> **Status:** Sanitized documented architecture, reviewed 2026-12-06. No live infrastructure checks were performed for this publication.

Access is layered: private remote transport, HTTPS proxying, and authentication on selected routes have different responsibilities. Direct application access and application-native login remain separate concerns.

Read the [architecture overview](overview.md); service-specific behavior is in the [service catalog](../services/README.md).

## Request roles

```mermaid
flowchart LR
    Client["Client"] --> Transport["Private transport or local path"]
    Transport --> Proxy["HTTPS proxy"]
    Proxy -. "selected routes" .-> Auth["Authentication gate"]
    Proxy --> App["Application backend"]
    Auth -. "authorization result" .-> Proxy
```

Transport does not imply reachability of every guest. A proxy route does not prove that direct backend access is protected. Forward authentication is not universal network policy or automatic application SSO.

## Common principles

- Layer controls instead of treating one product as a complete boundary.
- Use strong authentication and least privilege.
- Keep recovery access independent of the control it may need to repair.
- Treat application-native authorization separately from transport and proxy behavior.
- Use reactive login protection as one control, not as a substitute for patching, boundaries, or recovery planning.

Exact domains, groups, addresses, headers, credentials, configuration paths, trusted source classes, and administrative mappings are omitted. No live access, certificate, authentication, or ban-state verification was performed.

## Trade-offs

| Choice | Benefit | Limit |
|---|---|---|
| Private transport before proxy | Reduces unnecessary backend exposure | Depends on transport identity and reachability |
| Central authentication gate | Consistent selected-route control | Direct paths can differ |
| Application-native login | Preserves service semantics | Users may authenticate more than once |
| Independent recovery access | Avoids circular recovery dependency | Remains a sensitive management surface |

Related pages: [networking and DNS](networking-and-dns.md), [compute and storage](compute-and-storage.md), and [automation and GitOps](automation-and-gitops.md).
