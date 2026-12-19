# Delivery Lifecycle

## State model

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> processing: worker claims
    retry_scheduled --> processing: retry becomes due
    processing --> succeeded: receiver returns 2xx
    processing --> retry_scheduled: retryable failure
    processing --> dead: permanent failure / limit reached
    processing --> pending: operator retry / safe reset
    processing --> pending: lease expires and recovery runs
```

The exact transitions and permitted operator actions should be enforced in application logic and database updates. Terminal states should not be changed casually.

## Delivery lifecycle

1. **Pending:** a durable delivery row exists and is eligible for a worker.
2. **Processing:** a worker atomically claims the row and receives a lease plus a unique claim token.
3. **Succeeded:** the receiver returns a response classified as successful and the worker records the outcome.
4. **Retry scheduled:** a retryable failure occurred; the next eligible time is stored in the row.
5. **Dead:** a permanent failure occurred or the configured attempt policy was exhausted.

## Claim ownership and leases

A claim transaction should:

- Select a bounded batch of due rows.
- Lock candidates using `FOR UPDATE SKIP LOCKED`.
- Update them to `processing`.
- Assign `lease_until` and a fresh `claim_token`.
- Commit before performing network I/O.

Every later state update must include the current claim token in its predicate. If a lease expires and another worker claims the delivery, an older worker must not be able to overwrite the newer worker's state.

Do not keep a database transaction open while making an HTTP request.

## Retry policy

Use bounded exponential backoff with jitter for transient failures. The specific base delay, maximum delay, maximum attempts, retryable status codes, and timeout policy are configuration/API-contract decisions to make before implementation.

Examples of failures that may be retryable include connection errors, timeouts, and selected 5xx responses. Classification of 4xx responses must be explicit rather than assumed universally.

## Delivery attempts

Each outbound request should produce an immutable attempt record with enough context to troubleshoot without storing secrets or unbounded response bodies. Useful fields include attempt number, start time, duration, response status, classified outcome, and a safely truncated error/response summary.

## At-least-once behavior

A worker may send the request successfully and crash before persisting success. Once its lease expires, another worker may retry the same delivery. Duplicate delivery is therefore possible and is part of the at-least-once contract. Receivers should deduplicate using the stable event or delivery identifier.
