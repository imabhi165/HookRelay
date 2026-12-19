# Problem Statement

## The problem

Applications often need to notify external systems when something happens: an order is created, a payment is completed, or a resource changes. Calling every customer endpoint directly during the producer's request couples API latency and availability to every receiver's network and processing time.

## Problems with synchronous delivery

```mermaid
sequenceDiagram
    participant P as Producer
    participant A as Application API
    participant R1 as Receiver A
    participant R2 as Receiver B
    P->>A: Submit event
    A->>R1: HTTP request
    Note over A,R1: Slow or unavailable receiver
    R1-->>A: Delayed response / timeout
    A->>R2: HTTP request
    R2-->>A: Response
    A-->>P: Final response
```

Typical consequences:

- **Latency coupling:** the producer waits for external network calls.
- **Availability coupling:** a receiver outage can affect the producer's request.
- **Fragile retries:** retrying the producer request may duplicate work or create duplicate events.
- **Partial fan-out:** one receiver may succeed while another fails.
- **Weak auditability:** without durable attempt records, it is difficult to explain what happened to a notification.

## Proposed solution

HookRelay accepts an event, records it durably, and schedules one delivery per matching endpoint. Background workers perform the network requests independently.

```mermaid
sequenceDiagram
    participant P as Producer
    participant A as HookRelay API
    participant DB as PostgreSQL
    participant W as Worker
    participant R as Receiver
    P->>A: POST event + idempotency key
    A->>DB: Begin transaction
    A->>DB: Insert event and delivery rows
    A->>DB: Commit
    A-->>P: 202 Accepted + event ID
    W->>DB: Claim due delivery
    W->>R: Signed HTTP request
    R-->>W: HTTP response / timeout
    W->>DB: Record attempt and outcome
```

## Goals

- Accept events without waiting for customer receivers.
- Ensure a successful API acceptance means the event and its delivery work were persisted.
- Deliver to each subscribed endpoint independently.
- Retry transient failures with bounded exponential backoff and jitter.
- Keep an auditable history of delivery attempts.
- Scope resources and credentials to tenants.
- Make failure states and operational health observable.

## First-version scope

The initial version is expected to include tenant authentication, endpoint registration, event ingestion, event subscriptions, durable delivery jobs, worker execution, retry scheduling, delivery attempt history, and basic health/metrics endpoints.

The exact public API, retry limits, payload limits, and retention periods should be finalized before implementation of their respective milestones.

## Explicit reliability contract

The intended contract is **at-least-once delivery**. A worker can send a request and lose the connection before it can record the receiver's response. Retrying that job can cause the receiver to observe the same event more than once.

HookRelay should provide a stable event identifier and signing metadata so receivers can implement deduplication. HookRelay must not claim exactly-once delivery.
