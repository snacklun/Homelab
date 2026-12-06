# Accessing My Homelab Away from Home with Tailscale and Friendly Service Names

**Historical context:** remote-access work recorded on 2026-06-16, with the owner's later account of the motivation. This is a sanitized journey, not a fresh connectivity test or setup guide.

## The problem: useful at home, awkward away from home

Self-hosting becomes more useful when I can reach selected applications while away from home. I wanted to open a familiar service name from another network rather than remember internal addresses and application ports.

There were two different problems to solve: getting an authorized connection back to the homelab, and directing a browser request to the right application. A friendly name alone would not solve both.

## Tailscale solved the connection problem

Tailscale provided the private connectivity layer for authorized devices. That gave me a way to use selected home services from another network, subject to the configured access policy and available connectivity.

The important change was separating where I was sitting from how I reached the application. Being outside the house did not have to mean publishing each application's backend for unrestricted internet access.

This does not mean every device or address on the home LAN became reachable. Access to a selected application and access to an entire network are different capabilities.

## Friendly names solved the usability problem

I wanted names that described the service, not its implementation. For illustration only:

- `reader.homelab.example.com`
- `documents.homelab.example.com`

These are synthetic examples, not real homelab endpoints or published DNS records. They demonstrate the naming pattern without disclosing actual service assignments.

DNS helps the client locate the intended entry point. The hostname identifies the application I want; it is not a password, an access grant, or proof that a connection will succeed.

## Nginx Proxy Manager connected the name to the application

Nginx Proxy Manager supplied the reverse-proxy role. Instead of making the browser track every backend address, the proxy could select the appropriate application based on the requested hostname.

This is reverse proxying, not necessarily an HTTP redirect. The browser can keep the friendly service URL while the proxy forwards the request to the backend and returns its response.

```mermaid
flowchart LR
    Browser["Authorized remote device"] -->|"Private connectivity"| Tailscale["Tailscale"]
    Tailscale --> Proxy["Nginx Proxy Manager"]
    Proxy -->|"Route by requested hostname"| Service["Selected home application"]
```

This is a logical request flow only. It intentionally omits DNS record targets, administrative routes, backend mappings, addresses, and ports. It does not assert connectivity for every application.

## The result: a familiar way to reach home services

The June journey records access from networks outside the home using Tailscale and service hostnames. My goal was convenience without treating a memorable URL as a replacement for access control: connect from an authorized device, open the familiar name, and use the application.

The recorded outcome applies to that historical work and the selected services involved. It is not evidence that all routes are working today, that every client is compatible, or that all application authentication and network restrictions have been verified.

## What I learned

- **Naming is not connectivity:** a hostname can resolve even when the client cannot reach its destination.
- **Connectivity is not authentication:** reaching a proxy does not establish permission to use an application.
- **HTTPS is another layer:** certificate validation and encrypted browser traffic remain distinct from private network transport.
- **Reverse proxying is not the same as redirection:** hostname-based routing can keep backend details out of the browser's address bar.
- **Convenience matters:** memorable service names make a homelab easier to use without requiring users to remember its internal layout.

Related reading: [access and security](../architecture/access-and-security.md), [networking and DNS](../architecture/networking-and-dns.md), [Nginx Proxy Manager](../services/nginx-proxy-manager.md), and the [journey index](README.md).
