# Mandatory API security and verification rules

Apply these requirements to changes in NestJS, Prisma, configuration, workflows, tests
and documentation. Flag unmet requirements in the handoff and keep the PR in draft.

## Authentication and ownership

- Deny access by default. Document any public route and its abuse controls. Authenticate
  protected routes with the appropriate guard. Derive the actor from validated credentials.
  Never trust an owner ID, role or verification status supplied by the client.
- Check permission for the operation and fields in the service. Scope reads, counts,
  relations, updates and deletes to the authorized account in the database operation.
  Return a consistent error that does not reveal another account's records.
- Validate token purpose, signature, expiry and applicable issuer and audience. Enforce
  rotation and revocation. Throttle sign-in, recovery and OTP attempts. Bound OTP lifetime
  and attempts, consume codes once and avoid account enumeration.
- Only the authenticated owner may manage Shortcut credentials. Reveal a new token once,
  store only a verifier and reject revoked credentials. An import credential must never
  authorize a general account operation.

## HTTP and integrations

- Keep versioned routes and explicit request and response DTOs. Document authentication,
  errors, limits and synthetic examples in Swagger. Never return raw Prisma entities.
- Keep global whitelisting and rejection of unknown properties enabled. Use class validators,
  bound strings, arrays, payloads and pagination, allowlist filters and map writable fields
  explicitly. Validate business invariants in services. Never mutate state through GET.
- Require HTTPS and exact allowed browser origins in production. Never use credentialed
  wildcard CORS or treat origin checks as authorization. Protect cookie mutations against CSRF.
- Restrict outbound destinations, validate provider responses and apply timeouts. Retry only
  safe operations with bounds. Authenticate callbacks and reject replays before side effects.

## Financial integrity and persistence

- Preserve the distinction between user reports, parsed messages and independently verified
  provider evidence. Never promote client assertions to verified payments. Validate currency,
  amount, precision and allowed state transitions without floating-point rounding.
- Make imports, review decisions and other retryable writes idempotent per owner. Enforce
  uniqueness and atomic transitions under concurrent requests. A repeated approval must
  never create a second income record.
- Use parameterized queries and least privilege. This API owns Prisma schema and migrations.
  Separate pooled runtime and direct migration connections. Never rewrite applied migrations.
  Review SQL, compatibility, data loss risks and recovery steps before a human applies changes
  to an explicitly selected environment.

## Privacy and operations

- Never open real environment files, copy credentials or request production data. Validate
  required configuration at startup. Keep examples synthetic. If exposed, stop propagation,
  notify the owner privately and require revocation or rotation without repeating the value.
- Minimize collection, retention and response fields. Protect sensitive records in transit
  and at rest. Exclude tokens, OTPs, headers, raw messages, payment details, identifiers
  tied to customers and connection strings from logs, traces, errors and PR evidence.
- Use stable public errors. Record security events with safe actor references, operation,
  request ID and outcome. Never expose stack traces, SQL or provider error bodies.
- Justify dependencies and review compatibility, maintenance, licenses and advisories.
  Restrict CI permissions and keep deployment credentials away from untrusted PR code.

## Evidence required for affected paths

Use deterministic fakes for database, email and provider calls in unit tests. Keep real
guards in HTTP authorization tests. Exercise success, malformed input, missing or revoked
credentials, cross-account denial without mutation, duplicate or concurrent requests,
dependency failure and redaction where relevant. Include regression tests for fixes.
Document any uncovered case and the human verification needed. Use only synthetic data in
isolated development environments for integration and migration checks.
