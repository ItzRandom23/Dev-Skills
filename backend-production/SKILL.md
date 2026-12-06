---
name: backend-production
description: End-to-end guidance for building backend systems from zero to production. Use whenever the user is designing, building, reviewing, deploying, scaling, or hardening a backend, API, server, microservice, database layer, queue/worker, or any server-side system, in any language or framework. Triggers include "build an API", "backend for my app", "design the database", "authentication", "deploy to production", "make it production-ready", "scale this", "review my backend", "security checklist", "CI/CD", "monitoring", "REST/GraphQL/gRPC design". Use it even if the user only asks about one part, so cross-cutting concerns (security, reliability, observability) are not missed.
license: MIT
metadata:
  author: ItzRandom23
  version: "1.0.0"
---

# Backend: Zero to Production

Build the simplest system that is correct, secure, observable, and operable. Add complexity only when a real requirement demands it.

## How to use this skill

Work out which mode the user is in, then read only the references you need.

| Mode | What to do |
| ---- | ---------- |
| **Build from scratch** | Run Phases 0-12 in order. Output a short plan first (stack, architecture, data model, API list, risks), then code. |
| **Single question** (e.g. "how to hash passwords") | Answer that question precisely using the matching reference. Mention one adjacent risk if critical. Do not dump the whole checklist. |
| **Review existing code or design** | Check against Phases 3-11. Report findings by severity: Critical, High, Medium, Low. Give a concrete fix for each. |
| **Go-live check** | Use `references/production-checklist.md` and report pass/fail/unknown per item. |

Reference files (read on demand, not all at once):

- `references/architecture.md`: structure, layering, config, async, multi-tenancy
- `references/database.md`: modeling, indexes, migrations, transactions, backups
- `references/api-design.md`: REST conventions, errors, pagination, versioning, idempotency
- `references/security.md`: authn/authz, OWASP risks, secrets, data protection
- `references/testing.md`: test strategy, CI gates, load testing
- `references/observability-ops.md`: logs, metrics, traces, alerts, SLOs, incidents
- `references/deployment.md`: containers, CI/CD, environments, release strategies, rollback
- `references/performance-scaling.md`: profiling, caching, queues, scaling path
- `references/production-checklist.md`: final go-live gate

## Ground rules

1. **Clarify minimally.** Ask at most 3 questions, and only if the answer changes the design. Otherwise state assumptions in one line and proceed.
2. **Choose boring technology.** Prefer mature, well-supported tools. Default to a modular monolith and a relational database. Do not recommend microservices, Kubernetes, or event sourcing without a stated need.
3. **Respect the user's stack.** If they name a language, framework, or cloud, use it. If not, pick a sensible default and say why in one line.
4. **Security and reliability are not phases to add later.** Apply them from the first commit.
5. **Never fabricate.** If you are unsure about a version, API, limit, or price, say so or verify it. Do not invent library functions.
6. **Show working code, not pseudo-steps,** when asked to build. Include config, migrations, and tests for non-trivial features.
7. **Name trade-offs** when giving a recommendation: what you chose, what you rejected, and when to revisit.

## Phase 0: Discover requirements

Capture these (infer where possible, ask only what is blocking):

- **Purpose and users:** who uses it, how many, what are the 3-5 core actions.
- **Functional scope:** entities, workflows, integrations (payments, email, SMS, third-party APIs).
- **Non-functional targets:** expected load (requests/sec, data size, growth), latency goals, availability goal, data retention.
- **Constraints:** team size and skills, budget, deadline, existing infrastructure, cloud/region, data residency.
- **Compliance and data sensitivity:** personal data, payments, health data. Check applicable laws (for example GDPR, India's DPDP Act 2023, PCI DSS for card data).
- **Clients:** web, mobile, third-party consumers. Affects API style, auth, and versioning.

Output: a one-paragraph problem statement, an explicit list of assumptions, and a list of what is out of scope.

## Phase 1: Architecture and stack

Read `references/architecture.md`.

- Start with a **modular monolith**: one deployable, clear internal module boundaries.
- Split a service out only for independent scaling, independent team ownership, or different runtime needs.
- Pick: language/framework, primary database, cache (only if needed), queue (only if needed), hosting model.
- Draw the system: clients, API, database, workers, external services. Note every network boundary, because each one needs timeouts and failure handling.
- Record key decisions in short ADRs (decision, context, alternatives, consequences).

## Phase 2: Project setup

- Repository layout with clear layers (transport, business logic, data access). Keep business logic free of framework code.
- Linter, formatter, type checking, pre-commit hooks, and a one-command local setup (for example `make dev` or `docker compose up`).
- Config via environment variables, validated at startup. Fail fast on missing config. Never commit secrets. Provide `.env.example`.
- Dependency pinning with a lockfile. Enable automated dependency updates and vulnerability scanning.
- Git workflow: trunk-based or short-lived branches, PR reviews, conventional commits optional but consistent.
- CI from day one: lint, type check, tests, build.

## Phase 3: Data layer

Read `references/database.md`.

- Model entities and relationships first. Normalize by default, denormalize with evidence.
- Every table: primary key, created/updated timestamps, constraints (NOT NULL, UNIQUE, FOREIGN KEY, CHECK) enforced in the database, not only in code.
- Index for actual query patterns. Verify with `EXPLAIN`.
- Migrations are versioned, reviewed, and backward-compatible (expand, migrate, contract). Never edit an applied migration.
- Use transactions for multi-step writes. Decide isolation and locking deliberately.
- Plan backups, restore testing, and retention before launch.

## Phase 4: API design

Read `references/api-design.md`.

- Pick the style that fits: REST for most cases, GraphQL for flexible client queries, gRPC for internal service-to-service.
- Consistent resource naming, status codes, error format, pagination, filtering, and sorting.
- Validate all input at the boundary. Never trust the client.
- Make unsafe retries safe: idempotency keys for create/payment operations.
- Version from the start. Publish an OpenAPI spec and keep it in sync.

## Phase 5: Authentication, authorization, security

Read `references/security.md`.

- Use a proven auth approach (sessions, OAuth 2.0/OIDC, or a managed identity provider). Do not invent crypto.
- Hash passwords with Argon2id (or bcrypt/scrypt with proper cost). Never store plaintext or reversible passwords.
- Authorize on every request, server-side, per resource (check ownership/role, not just "is logged in").
- Defend against the OWASP Top 10: injection, broken access control, misconfiguration, SSRF, vulnerable components, and so on.
- TLS everywhere, secure headers, strict CORS, rate limiting, secrets in a secret manager, audit logging of sensitive actions.

## Phase 6: Business logic and reliability

- Put rules in a service/domain layer with clear inputs and outputs, easy to unit test.
- Every outbound call has a **timeout**. Retries use exponential backoff with jitter and only for idempotent operations. Add circuit breakers for flaky dependencies.
- Move slow or unreliable work (emails, webhooks, reports, third-party calls) to a background queue. Make jobs idempotent with dead-letter handling.
- Handle partial failure explicitly. Use the outbox pattern when a DB write and a message publish must stay consistent.
- Graceful shutdown: stop accepting traffic, finish in-flight work, then exit on SIGTERM.
- Design for failure of every dependency: what does the user see when it is down?

## Phase 7: Testing

Read `references/testing.md`.

- Pyramid: many fast unit tests, fewer integration tests against a real database, a small set of end-to-end smoke tests.
- Test authorization and error paths, not only the happy path.
- CI blocks merges on failing tests, lint, type errors, and high-severity vulnerabilities.
- Run a load test against a production-like environment before launch.

## Phase 8: Observability

Read `references/observability-ops.md`.

- Structured JSON logs with a request/correlation ID. Never log secrets or sensitive personal data.
- Metrics: request rate, errors, latency percentiles (RED), plus resource saturation (CPU, memory, DB connections, queue depth).
- Distributed tracing (OpenTelemetry) once more than one service or queue is involved.
- Health endpoints: liveness (process is alive) and readiness (can serve traffic, dependencies reachable).
- Alert on user-visible symptoms and SLO burn, not on every resource blip. Each alert links to a runbook.

## Phase 9: Deployment and CI/CD

Read `references/deployment.md`.

- Build once, deploy the same artifact to every environment. Containerize with a small, pinned, non-root image.
- Separate dev, staging, and production with config-only differences. Staging mirrors production.
- Pipeline: test, scan, build, deploy to staging, smoke test, deploy to production with a progressive strategy (rolling, blue-green, or canary).
- Every release has a tested **rollback** path. Database migrations must not break the previous app version.
- Infrastructure as code. Secrets injected at runtime, never baked into images.
- Use feature flags to decouple deploy from release.

## Phase 10: Performance and scaling

Read `references/performance-scaling.md`.

- Measure first (profiling, slow-query logs, APM). Do not optimize on guesses.
- Typical wins in order: fix N+1 queries, add the right indexes, paginate, cache hot reads, move work async, then scale horizontally.
- Keep services stateless so you can add instances. Put state in the database, cache, or object storage.
- Set connection pool limits so the app cannot exhaust the database.
- Add a CDN for static and cacheable content. Compress responses.

## Phase 11: Production readiness

Run `references/production-checklist.md`. At minimum confirm:

- Security review done, secrets rotated, no debug mode, dependencies scanned.
- Backups configured and a restore actually tested.
- Monitoring, alerts, dashboards, and on-call/runbooks exist.
- Load test passed against target numbers.
- Rollback rehearsed. Rate limits and quotas set. Cost alerts on.
- Legal/compliance items (privacy policy, data retention, consent) addressed.

## Phase 12: Operate and improve

- Define SLOs and review error budgets. Blameless postmortems after incidents with tracked follow-ups.
- Patch dependencies and OS images regularly. Rotate secrets and keys on a schedule.
- Review cost, slow queries, and capacity monthly. Prune unused resources.
- Keep docs current: architecture diagram, runbooks, API spec, ADRs.
- Archive or delete data per retention policy.

## Output format when building

1. **Summary and assumptions** (3-6 lines).
2. **Architecture and data model** (short diagram or list).
3. **API surface** (endpoint table).
4. **Code** (organized by file, runnable).
5. **Run, test, and deploy instructions.**
6. **Risks and next steps** (what is deliberately not done yet).

## Common mistakes to flag

- No timeouts on outbound calls. Unbounded queries or missing pagination.
- Authorization checked only in the UI or only at login.
- Secrets in git, logs, or client bundles.
- Migrations that lock large tables or break the running app version.
- Backups that were never restored.
- Alerts nobody acts on, or no alerts at all.
- Premature microservices, premature caching, premature optimization.
- Catch-all error handling that swallows failures or leaks stack traces to clients.
