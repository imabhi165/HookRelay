# Architecture

## Architectural style

Start with a **modular monolith**: one Go codebase, clear internal package boundaries, and two executable entry points (`api` and `worker`). Both processes use PostgreSQL. This keeps deployment and local development straightforward while allowing API and worker capacity to scale independently.

```mermaid
flowchart TB
    subgraph Runtime
      API[cmd/api<br/>HTTP API]
      W[cmd/worker<br/>Background worker]
    end
    subgraph InternalModules
      Auth[Authentication]
      Event[Event service]
      Endpoint[Endpoint service]
      Delivery[Delivery service]
      Store[Persistence layer]
      Config[Configuration]
    end
    DB[(PostgreSQL)]
    External[External webhook receivers]
    API --> Auth
    API --> Event
    API --> Endpoint
    W --> Delivery
    Auth --> Store
    Event --> Store
    Endpoint --> Store
    Delivery --> Store
    Store --> DB
    Delivery --> External
    Config -.-> API
    Config -.-> W
```

## Main components

### API process

Responsibilities:

- Parse and validate incoming HTTP requests.
- Authenticate API keys and resolve the tenant.
- Validate event type, payload size, and idempotency metadata.
- Find subscribed endpoints belonging to the authenticated tenant.
- Persist the event and all corresponding delivery rows in a single transaction.
- Return `202 Accepted` after commit.

The API must not synchronously call customer webhook endpoints as part of event ingestion.

### PostgreSQL

PostgreSQL is the durable source of truth for tenants, API keys, endpoints, subscriptions, events, deliveries, and delivery attempts. The first version can use the database itself as the job queue.

### Worker process

Responsibilities:

- Find due deliveries and claim them atomically.
- Enforce a bounded number of concurrent outbound requests.
- Build and sign the webhook request.
- Apply request timeouts and response-size limits.
- Record the attempt result.
- Mark success, schedule a retry, or mark the delivery dead after policy limits.
- Recover jobs whose worker lease expires.

### Observability

The API and worker should emit structured logs and expose health and operational metrics. Useful initial measurements include accepted events, due queue depth, delivery success/failure counts, attempt latency, retry counts, and expired leases.

## Event ingestion sequence

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant API as API
    participant S as Event Service
    participant DB as PostgreSQL
    C->>API: POST /events
    API->>API: Authenticate tenant
    API->>S: Validate and accept command
    S->>DB: BEGIN
    S->>DB: Check idempotency key
    S->>DB: Insert event
    S->>DB: Insert one delivery per matching endpoint
    S->>DB: COMMIT
    S-->>API: Event ID + accepted result
    API-->>C: 202 Accepted
```

If the transaction fails, the API must not return an accepted response. If an idempotency key already exists, the service must compare the incoming request with the stored request fingerprint and return a consistent result or a conflict according to the API contract.

## Delivery sequence

```mermaid
sequenceDiagram
    participant DB as PostgreSQL
    participant W as Worker
    participant R as Receiver
    W->>DB: Claim due delivery + lease
    DB-->>W: Delivery and claim token
    W->>R: POST payload + signature
    alt Receiver returns success
      R-->>W: 2xx response
      W->>DB: Record attempt; mark succeeded
    else Retryable failure
      R-->>W: 5xx / timeout / network error
      W->>DB: Record attempt; schedule next attempt
    else Permanent/policy failure
      R-->>W: Non-retryable response or limit reached
      W->>DB: Record attempt; mark dead
    end
```

## Deployment view

```mermaid
flowchart TB
    Internet((Internet))
    LB[Reverse proxy / ingress]
    subgraph Application deployment
      API[HookRelay API container]
      Worker[HookRelay worker container]
    end
    DB[(PostgreSQL<br/>persistent storage)]
    Receivers[Customer endpoints]
    Internet --> LB --> API
    API <--> DB
    Worker <--> DB
    Worker --> Receivers
```

API and worker can be deployed as separate container workloads. PostgreSQL requires persistent storage and backups. The worker should have restricted outbound network access and should not be exposed as a public HTTP service unless a specific operational endpoint is needed.

## Initial package boundaries

```text
cmd/
  api/
    main.go
  worker/
    main.go
internal/
  config/
  auth/
  tenant/
  endpoint/
  event/
  delivery/
  httpserver/
  database/
  observability/
migrations/
api/
docs/
tests/
```

Package boundaries should follow responsibilities and dependencies, not simply create an interface for every struct. Keep domain logic testable and keep SQL and HTTP concerns at the edges.
