# Nginx Proxy Manager

## Role
Single reverse-proxy entry point for selected applications, providing TLS termination, routing, and optional forward authentication.

## Why chosen
The documented decision favored a GUI, automated certificate handling, and a single access boundary compatible with Tailscale. Caddy, Traefik, and HAProxy were recorded as alternatives with different configuration or complexity trade-offs.

## Placement and dependencies
Runs as a managed reverse-proxy service. It depends on DNS, the certificate challenge provider, backend services, and an optional forward-auth service for selected access policies. Durable proxy database/configuration and certificate state must live outside a disposable runtime.

## Integration
The request Host/SNI selects a backend, while an access policy may consult a forward-auth service before forwarding approved identity context. WebSocket support is required by some applications. Proxy authentication and backend network reachability are separate controls; this page does not establish that every access path is protected.

## Configuration approach
Keep public DNS, wildcard certificate issuance, proxy hosts, forwarded headers, and authentication rules explicit. Add forward-auth one host at a time: validate plain HTTPS first, then the auth block. Never publish real domains, addresses, tokens, or certificate material.

## Reliability and recovery
Preserve the database and certificate state before migration. TLS/SNI failures occur before HTTP headers, so header edits cannot solve an incorrect name. Apply the shared [access and security](../architecture/access-and-security.md) design principle to circular-dependency recovery.

## Lessons / related docs
- Documented lesson: custom `location` blocks must preserve Host and forwarded context.
- [Authelia](authelia.md), [Vaultwarden](vaultwarden.md), [Access and security](../architecture/access-and-security.md), [Networking and DNS](../architecture/networking-and-dns.md).
