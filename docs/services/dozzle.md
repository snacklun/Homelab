# Dozzle

## Role
Central real-time Docker log viewer for application workloads.

## Why chosen
The documented choice favors a lightweight, self-hosted, real-time UI with no database and remote-agent support. Portainer, Loki, and the Docker CLI were recorded as heavier or less convenient alternatives.

## Placement and dependencies
The central UI receives streams from agents associated with monitored Docker environments. The access layer provides the documented management boundary.

## Integration
The central component uses an explicit agent list and receives log streams over the agent port. It is separate from application Compose stacks and is also managed as part of the management boundary. WebSocket support is required for the central dashboard path.

## Configuration approach
Maintain the agent inventory, central endpoint, and proxy-header settings as GitOps configuration. Never expose socket paths, addresses, or authentication headers as public operational values; describe them by role only.

## Reliability and recovery
Dozzle is largely stateless, so recovery is mainly recreating the UI and agents with the correct inventory. Missing agents usually indicate configuration drift or an unavailable agent connection. Logs are an observation channel, not a durable log archive.

## Lessons / related docs
- Documented lesson: agent discovery is explicit, not automatic.
- Documented/user-reported: true SSO header trust was planned through GitOps; front-gate status and app-level SSO are distinct.
- [Komodo](komodo.md), [Authelia](authelia.md), [Access and security](../architecture/access-and-security.md).
