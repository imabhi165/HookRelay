# ADR-002: Use PostgreSQL as the Initial Job Queue

- **Status:** Proposed
- **Date:** 2026-12-19

## Context

Accepted events and their delivery work must be persisted atomically. Introducing a separate broker immediately would require a reliable dual-write or outbox/relay design.

## Decision

Use PostgreSQL delivery rows as the initial durable work queue. Workers claim due jobs using row locks and `FOR UPDATE SKIP LOCKED`, with bounded batches and short claim transactions.

## Consequences

**Benefits**
- Event and delivery rows can be committed in one transaction.
- Fewer moving parts for the first implementation.
- Operational state and attempt history remain queryable in one place.

**Costs**
- Queue polling and database load need measurement.
- High throughput may require careful indexing, partitioning, or a dedicated broker later.
- Network I/O must never happen while holding row locks or a database transaction open.

Revisit when measured queue volume, latency, or database contention demonstrates the need.
