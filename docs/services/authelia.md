# Authelia

## Role
Forward-authentication and lightweight SSO front gate for selected applications.

## Why chosen
The canonical source explicitly chose Authelia over Authentik because the immediate need was a smaller login boundary, not a full identity platform. It supports group rules, one-factor sessions, and trusted proxy headers where an application supports them.

## Placement and dependencies
Runs as a managed access service and is queried by the reverse-proxy layer. Its deployment is managed through the homelab management boundary; access and recovery follow the shared [access and security](../architecture/access-and-security.md) design principle. Its configuration is GitOps-managed with durable configuration state.

## Integration
The access layer can call a verification endpoint before forwarding selected requests. A successful response supplies identity and group context. Front-gate login is not the same as application-native SSO; OIDC and trusted-header integrations remain service-specific and may be planned.

## Configuration approach
Use default-deny rules, a documented auth portal, and group-scoped application rules. Inject session, storage, and reset secrets through the GitOps secret mapping. Do not record values, hashes, domains, or addresses.

## Reliability and recovery
Validate the plain proxy first, then authentication, preferably in an isolated browser session. A malformed NPM advanced block can disable a virtual host. Keep an independent management/recovery path and restore configuration from durable state when needed.

## Lessons / related docs
- Documented lesson: a domain front gate and backend network reachability are separate controls.
- Documented/user-reported: some access integrations were live-verified, while other planned integrations remain unverified.
- [Nginx Proxy Manager](nginx-proxy-manager.md), [Access and security](../architecture/access-and-security.md), [Komodo](komodo.md).
