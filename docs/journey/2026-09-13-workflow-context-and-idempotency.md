# When a Workflow Response Replaced the Event Context

**Historical context:** This journey combines the n8n investigation recorded on 2026-09-13 and 2026-09-14. It is a sanitized account of observed workflow behavior, not a claim about current notification health.

## Goal

The workflow needed to discover an event, keep its identity through several HTTP checks, notify only while the event was still relevant, and avoid treating a retry as a new notification. The public lesson is about preserving context and making delivery state durable without overstating what the historical test proved.

## Failure and impact

An n8n HTTP Request node returned response-only fields instead of automatically carrying the incoming event item forward. Downstream nodes therefore lost abstract fields such as event identity, start time, and event details. A later time calculation could become invalid, while a deduplication key could become incomplete or undefined.

The original narrow pre-event window also depended on a run occurring inside a small interval. A late scheduler start or planned downtime could leave no candidate even though the event had not started.

There was a second boundary after notification delivery: a notification could succeed while the durable `sent` record failed. A retry with no durable record could send again. Delivery and recording were therefore one idempotency design problem, not two independent success checks.

## Investigation and failed attempts

Execution output showed the response-only boundary directly: fields expected by the next Code node were absent after HTTP requests. Spreading the current `item.json` was tested as the simple preservation strategy, but it only spread the response and could not restore the discarded event identity.

The narrow time predicate was also observed excluding a still-future event just after its lower boundary. That explained why later validation and notification nodes did not run during that execution; it was not evidence that the event was invalid.

The notification body was first configured in the wrong request field, producing an empty or malformed request. After the body configuration was corrected, delivery was observed, but the following recorder reference did not resolve to the intended upstream node. The notification therefore did not establish a matching durable `sent` record in that historical flow.

## What fixed the observed failures

Each response-processing step was changed to restore the corresponding prior event item, then overlay validated response fields. This preserved identity, timing, and source context for downstream validation and notification preparation.

The approved timing direction was a future-only catch-up window: accept an event after the narrow boundary, while it remains before its start time and within the maximum late-notification interval. This was a design correction for downtime and late runs; a complete live catch-up test was not established in the source session.

Correcting the request-body configuration enabled an observed notification. The following recorder then failed to resolve its intended upstream reference. Repairing that reference and recovering the missing sent-state record were approved next steps, not verified completed work. The session therefore did not establish an exactly-once outcome or a complete retry/catch-up/record loop.

The diagram shows the intended delivery-state model, not a fully validated implementation from that session.

```mermaid
flowchart LR
    E[Event: identity and start time] --> H[HTTP check]
    H --> R[Response-only fields]
    R --> M{Restore identity and merge}
    M --> V[Validated event context]
    V --> W{Future and eligible?}
    W -->|No| S[Stop]
    W -->|Yes| K{Durable sent record?}
    K -->|Yes| S
    K -->|No| D[Attempt notification]
    D --> Q{Delivery succeeds?}
    Q -->|No| T[Retry remains possible]
    Q -->|Yes| P[Record sent state coherently]
    P --> U[Future runs can suppress duplicate work]

    style R fill:#ffcdd2,stroke:#c62828,stroke-width:2px,color:#111827
    style M fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px,color:#111827
    style Q fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#111827
    style T fill:#ffcdd2,stroke:#c62828,stroke-width:2px,color:#111827
```

## Result and scope

The observed malformed downstream records and invalid time path were explained by lost workflow context, and the restoration pattern repaired that path. The historical work also identified a more tolerant eligibility rule and corrected notification request configuration.

The result is not a guarantee of exactly-once delivery. A successful notification followed by a failed record can still be ambiguous on retry; a durable record must be part of a coherent idempotency design. Stable item ordering was sufficient for the observed one-to-one path, but it was not established as a generally safe association method for future branches or filtering.

## Lessons and historical remaining uncertainty

- Treat an HTTP response as a new workflow boundary unless context preservation is explicit.
- Match event identity by a deliberate association, then merge validated response data.
- A time window addresses scheduler downtime; durable state addresses repeat execution.
- Delivery success alone does not prove that the `sent` state was recorded.
- Do not promise exactly once when notification and durable recording can fail separately.
- The historical session did not establish a complete automated retry, catch-up, and record loop.
- Provider coverage and current application health remain outside this journey's evidence.

Read alongside [n8n](../services/n8n.md), [automation and GitOps](../architecture/automation-and-gitops.md), and the [journey index](README.md).
