# Database Design

> This is a conceptual first-pass schema. Column types, indexes, constraints, deletion policy, retention, and partitioning must be validated during implementation.

## Entity relationship diagram

```mermaid
erDiagram
    TENANTS ||--o{ API_KEYS : owns
    TENANTS ||--o{ WEBHOOK_ENDPOINTS : owns
    TENANTS ||--o{ EVENTS : creates
    WEBHOOK_ENDPOINTS ||--o{ ENDPOINT_SUBSCRIPTIONS : subscribes
    EVENTS ||--o{ DELIVERIES : fans_out
    WEBHOOK_ENDPOINTS ||--o{ DELIVERIES : receives
    DELIVERIES ||--o{ DELIVERY_ATTEMPTS : records

    TENANTS {
      uuid id PK
      text name
      timestamptz created_at
    }
    API_KEYS {
      uuid id PK
      uuid tenant_id FK
      text key_prefix
      text key_hash
      timestamptz created_at
      timestamptz revoked_at
    }
    WEBHOOK_ENDPOINTS {
      uuid id PK
      uuid tenant_id FK
      text url
      boolean enabled
      timestamptz created_at
      timestamptz updated_at
    }
    ENDPOINT_SUBSCRIPTIONS {
      uuid endpoint_id PK,FK
      text event_type PK
    }
    EVENTS {
      uuid id PK
      uuid tenant_id FK
      text event_type
      jsonb payload
      text idempotency_key
      text request_hash
      timestamptz created_at
    }
    DELIVERIES {
      uuid id PK
      uuid event_id FK
      uuid endpoint_id FK
      text status
      integer attempt_count
      timestamptz next_attempt_at
      timestamptz lease_until
      uuid claim_token
      timestamptz created_at
      timestamptz updated_at
    }
    DELIVERY_ATTEMPTS {
      uuid id PK
      uuid delivery_id FK
      integer attempt_number
      integer response_code
      text error_message
      integer duration_ms
      timestamptz attempted_at
    }
```

## Table responsibilities

| Table | Purpose |
|---|---|
| `tenants` | Customer/account boundary |
| `api_keys` | Hashed credentials used to authenticate a tenant |
| `webhook_endpoints` | Receiver URL and endpoint configuration |
| `endpoint_subscriptions` | Event types an endpoint wants to receive |
| `events` | Immutable accepted event payload and idempotency metadata |
| `deliveries` | One independently scheduled delivery for an event/endpoint pair |
| `delivery_attempts` | Append-only record of outbound attempts |

## Important constraints to consider

- `api_keys.key_hash` should be unique. Store only a one-way hash of the secret; show the raw key only at creation time.
- `endpoint_subscriptions` should have a composite primary key `(endpoint_id, event_type)`.
- `events` should have a tenant-scoped uniqueness constraint for idempotency, for example `(tenant_id, idempotency_key)` where the key is present.
- `deliveries` should prevent duplicate fan-out rows for the same event and endpoint, for example `UNIQUE(event_id, endpoint_id)`.
- `delivery_attempts` should have `UNIQUE(delivery_id, attempt_number)`.
- Use foreign keys and deliberate deletion behavior. Avoid cascading deletion of delivery history without an explicit retention policy.

## Delivery state and scheduling fields

The `deliveries` table is both the work queue and the current delivery state. At minimum it needs:

- `status`
- `attempt_count`
- `next_attempt_at`
- `lease_until`
- `claim_token`
- timestamps

A partial index over due work can be considered, such as an index on `(next_attempt_at, created_at)` for statuses eligible for processing. The final index must match the actual claim query and be checked with `EXPLAIN (ANALYZE, BUFFERS)` against representative data.

## Transaction boundary

Event acceptance and fan-out creation belong in one database transaction:

1. Validate the tenant and request before opening the transaction where possible.
2. Insert or resolve the idempotent event.
3. Determine matching enabled endpoints for the tenant.
4. Insert one delivery row per matching endpoint.
5. Commit.
6. Return `202 Accepted`.

Do not commit the event and create delivery rows later in a separate best-effort operation. That would create a window where an event is accepted but no delivery work exists.

## Idempotency behavior

The idempotency key is scoped to a tenant. Store a request fingerprint (for example, a hash of canonicalized request content) to distinguish a safe replay from reuse of the same key with a different payload. The exact canonicalization rules and API response semantics must be defined before implementation.

## Queue claim query concept

Workers need to claim jobs without two workers processing the same unleased row concurrently. PostgreSQL's `FOR UPDATE SKIP LOCKED` is a useful primitive for this pattern. The final SQL should claim a bounded batch and assign a lease/claim token within a transaction.
