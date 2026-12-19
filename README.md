# HookRelay

HookRelay is a reliable asynchronous webhook delivery platform built with Go and PostgreSQL.

The goal is to accept events quickly, persist them safely, and deliver them to subscribed HTTP endpoints in the background with retries and observable delivery history.

## Architecture at a glance

```mermaid
flowchart LR
    Client[Producer] --> API[Go API]
    API --> DB[(PostgreSQL)]
    DB --> Worker[Go Worker]
    Worker --> Receiver[Customer Webhook Endpoint]
    Worker --> DB
```

## Design principles

- Persist events and their delivery records before acknowledging ingestion.
- Deliver asynchronously so slow receivers do not block API requests.
- Use PostgreSQL as the initial durable queue.
- Provide at-least-once delivery semantics; receivers should deduplicate where needed.
- Retry transient failures with bounded backoff and jitter.
- Make delivery attempts and state transitions observable.
- Treat outbound endpoint validation as a security boundary.

## Documentation

- [Problem statement](docs/problem-statement.md)
- [Architecture](docs/architecture.md)
- [Database design](docs/database-design.md)
- [Delivery lifecycle](docs/delivery-lifecycle.md)
- [Security design](docs/security-design.md)
- [Architecture decisions (ADRs)](docs/decisions/README.md)

> These documents describe the initial design proposal. API contracts, schema details, retry limits, retention, and operational settings will be refined as implementation and testing expose requirements.
