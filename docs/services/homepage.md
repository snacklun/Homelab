# Homepage Dashboard

## Role
Aggregated dashboard for service links, health indicators, and Proxmox resource widgets.

## Why chosen
The source records a lightweight self-hosted dashboard, YAML customization, and broad integrations as the reasons for choosing Homepage over simpler or heavier dashboards.

## Placement and dependencies
Runs as a managed dashboard service. It queries the Proxmox API and selected application endpoints. The access layer supplies a domain path; host validation must include every approved access name without using an unrestricted wildcard.

## Integration
The browser loads the dashboard; Homepage then retrieves infrastructure metrics and service statuses. API tokens and widget credentials are read through Homepage-native variable substitution, not Docker Compose syntax in the configuration files.

## Configuration approach
Keep layout, service cards, refresh interval, and explicit allowed-host values in GitOps-managed configuration. Use placeholders for API credentials and tokens. Treat widget success as a separate signal from service health.

## Reliability and recovery
The dashboard is an observability convenience, not a dependency for application operation. A missing allowed host causes a 401 only on that access path. API permission errors can show empty metrics while the application remains healthy.

## Lessons / related docs
- Documented lesson: Homepage variable syntax differs from Compose variable syntax.
- [Nginx Proxy Manager](nginx-proxy-manager.md), [Beszel](beszel.md), [Access and security](../architecture/access-and-security.md).
