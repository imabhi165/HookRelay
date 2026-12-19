# ADR-004: Use Leases and Claim Tokens for Worker Ownership

- **Status:** Proposed
- **Date:** 2026-12-19

## Context

Workers can crash or become unresponsive after claiming a job. The system needs a way to make abandoned work eligible for another worker without allowing an old worker to overwrite a newer result.

## Decision

Each claim assigns a lease expiry and a fresh claim token (or monotonically increasing generation). Outcome updates are conditional on the token still matching the delivery row.

## Consequences**

- Expired work can be reclaimed.
- Stale workers cannot update a delivery claimed by a newer worker, provided every mutation checks ownership.
- Lease duration and request timeout must be designed together.
- Clock handling, lease extension, and recovery behavior require tests.
