# Security Design

Security requirements must be treated as part of the architecture, not postponed until after delivery works.

## Tenant isolation

- Derive the tenant identity from a validated credential, not from a caller-supplied tenant ID.
- Scope every endpoint, event, and delivery query by the authenticated tenant.
- Add database constraints where they can prevent cross-tenant relationships.
- Test attempts to access another tenant's resources.

## API key handling

- Generate high-entropy random API keys.
- Store a one-way hash, not the raw key.
- Store a short prefix for identification and support.
- Return the raw secret only at creation time.
- Support revocation and safe rotation.
- Never log credentials or authorization headers.

## Webhook request signing

Sign a well-defined byte sequence that includes a timestamp and the exact transmitted body. Use HMAC-SHA256 with a per-endpoint secret and compare signatures in constant time on the receiving side.

The signing format, header names, timestamp tolerance, secret rotation behavior, and canonical byte representation must be specified before implementation. Do not sign one serialization and send a different serialization.

## SSRF protection

Customer-controlled webhook URLs create an outbound request boundary and can be abused to target internal services.

At minimum:

- Require HTTPS by default; if HTTP is supported for local development, make the policy explicit and configurable.
- Reject URL schemes other than the supported schemes.
- Reject credentials embedded in URLs.
- Resolve hostnames and reject loopback, private, link-local, multicast, and other non-public/reserved destinations.
- Defend against DNS rebinding by validating the addresses actually used for the connection, not only a one-time DNS lookup.
- Disable redirects or revalidate every redirect target under the same policy.
- Apply connection, TLS handshake, response-header, and total request timeouts.
- Limit response-body bytes read and stored.
- Prevent access to cloud metadata endpoints and internal control planes.
- Consider an egress proxy or network policy as an additional defense.

A simple string check or a one-time DNS lookup is not a complete SSRF defense.

## Resource limits

- Enforce maximum request body size.
- Validate event type length and payload structure.
- Bound worker concurrency and outbound connection pools.
- Bound response-body reads and attempt-history fields.
- Apply rate limits per tenant where appropriate.

## Secrets and operational hygiene

- Load database credentials and signing secrets from environment/configuration backed by a secret manager in production.
- Do not commit secrets to the repository.
- Redact sensitive fields in logs.
- Use TLS for external traffic and secure database connections in deployed environments.
- Define backup access controls and retention.
