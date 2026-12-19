# ADR-001: Start with a Modular Monolith

- **Status:** Proposed
- **Date:** 2026-12-19

## Context

The first version needs an API and background delivery workers. Splitting the system into multiple independently deployed services would add deployment, networking, and operational complexity before scale requirements are known.

## Decision

Use one Go codebase with explicit internal package boundaries and separate API and worker executables. They share domain logic and PostgreSQL access code.

## Consequences

**Benefits**
- Easier local development and integration testing.
- Shared types and domain rules without network calls between internal modules.
- API and worker processes can still be scaled independently.

**Costs**
- Package boundaries need discipline to avoid a tightly coupled codebase.
- API and worker releases are initially coordinated.

Revisit this decision if independent ownership, scaling, or fault-isolation requirements justify service separation.
