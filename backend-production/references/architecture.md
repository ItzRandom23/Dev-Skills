# Architecture

## Choosing a shape
| Situation | Choice |
| --------- | ------ |
| New product, small team, unclear boundaries | Modular monolith |
| Clear independent scaling or team ownership needs | Extract that one module into a service |
| Spiky or event-driven workloads, minimal ops wanted | Serverless functions for those parts only |
| Heavy real-time (chat, live updates) | Add WebSocket/SSE gateway, keep core API separate if needed |

Microservices cost: network failures, distributed transactions, versioning, deployment and observability overhead. Pay that cost only for a clear benefit.

## Layering
- **Transport** (HTTP handlers, GraphQL resolvers, gRPC): parse, validate, call service, format response. No business rules.
- **Service/domain:** business rules and orchestration. Framework-free and unit-testable.
- **Data access** (repositories/queries): all SQL or ORM calls live here.
- **Integrations:** wrappers around third parties with timeouts, retries, and mapping to internal types.
- Dependencies point inward. Domain code never imports transport or framework types.

## Suggested structure
```
src/
  modules/
    users/        (routes, service, repository, schema, tests)
    orders/
    billing/
  shared/         (config, logging, errors, db, auth middleware)
  jobs/           (background workers)
migrations/
tests/
```
Modules talk through their public service interface, not each other's tables.

## Configuration (12-factor style)
- Config from environment variables. Validate with a schema at startup, fail fast.
- Separate config from secrets. Secrets come from a secret manager.
- Same build for all environments. No `if env == "prod"` branches in business logic.
- Feature flags for risky or gradual releases.

## Statelessness
- No user session or files on local disk of an instance. Use DB, Redis, or object storage.
- Enables horizontal scaling, rolling deploys, and autoscaling.

## Async and messaging
- Use a queue for: email/SMS, webhooks, report generation, media processing, third-party sync.
- Jobs must be **idempotent** (safe to run twice) and have retry limits and a dead-letter queue.
- **Outbox pattern:** write the event to an outbox table in the same transaction as the data change, publish from there. Avoids lost or phantom events.
- Choose delivery semantics knowingly: at-least-once is the practical default, so consumers dedupe.
- Scheduled jobs (cron): ensure only one instance runs them (lock or dedicated scheduler).

## Caching layers
Browser/CDN, application cache (Redis), database cache. Add only when measurements justify. Define invalidation up front (TTL, event-based, or versioned keys).

## Multi-tenancy (if SaaS)
- Options: shared schema with `tenant_id` column (simplest), schema-per-tenant, database-per-tenant (strongest isolation).
- Enforce tenant scoping centrally (row-level security or a mandatory query filter), never ad hoc.
- Include `tenant_id` in logs, metrics, and cache keys. Test cross-tenant access explicitly.

## File and media handling
- Store files in object storage (S3-compatible), not in the DB or app disk.
- Upload via pre-signed URLs. Validate type and size. Scan for malware if untrusted.
- Serve through a CDN with access control where needed.

## Third-party integrations
- Wrap each in an adapter. Set timeout, retry with backoff, circuit breaker.
- Verify webhook signatures and make handlers idempotent.
- Store provider IDs and keep a way to reconcile state.

## Error handling model
- Distinguish expected errors (validation, not found, conflict) from unexpected ones (bugs, outages).
- Map to consistent API errors. Log unexpected errors with context. Never leak internals to clients.

## Decision record template
```
Title:
Status: proposed | accepted | superseded
Context:
Decision:
Alternatives considered:
Consequences / revisit when:
```
