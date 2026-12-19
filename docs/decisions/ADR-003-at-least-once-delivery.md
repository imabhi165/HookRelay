# ADR-003: Define Delivery as At-Least-Once

- **Status:** Proposed
- **Date:** 2026-12-19

## Context

A worker can send a request successfully while losing the response or crashing before persisting the outcome. The system cannot know with certainty whether the receiver applied the event.

## Decision

Retry eligible failures and document at-least-once delivery. Include a stable event identifier so receivers can deduplicate.

## Consequences

- Receivers must be designed to handle duplicate events.
- HookRelay does not claim exactly-once delivery.
- Retry policy and attempt history become part of the public reliability contract.
