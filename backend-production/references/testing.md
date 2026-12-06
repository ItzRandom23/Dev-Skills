# Testing

## Strategy
Aim for fast feedback and confidence in behavior that matters, not a coverage number.

| Layer | Purpose | Notes |
| ----- | ------- | ----- |
| Unit | Business rules, pure functions, edge cases | Fast, no I/O. Most tests live here. |
| Integration | Code with real DB, queue, cache | Use real dependencies in containers (for example Testcontainers). Avoid mocking the database for query logic. |
| Contract | API shape between services/clients | OpenAPI validation, consumer-driven contracts. |
| End-to-end smoke | A few critical user journeys on deployed env | Small, stable, run after every deploy. |
| Non-functional | Load, security, resilience | See below. |

## What to test
- Happy path, validation failures, boundary values, empty and large inputs.
- **Authorization:** each role and ownership rule. User A cannot access user B's data.
- Error handling: dependency timeouts, 5xx from third parties, partial failure, retries.
- Idempotency: same request twice yields one effect.
- Concurrency: two simultaneous updates, double submit.
- Migrations: apply to a copy with realistic data, verify old and new app versions work.
- Background jobs: retry, dead-letter, duplicate delivery.
- Time-dependent logic: control the clock, test timezones and DST edges.

## Good test habits
- Deterministic: no reliance on real time, network, or test order. Fix flaky tests or delete them.
- Independent: each test sets up and cleans its own data (transactions rolled back or fresh containers).
- Descriptive names stating behavior and condition.
- Use factories/builders for test data, not giant fixtures.
- Mock only external boundaries you do not control (payment gateway, email). Prefer fakes over deep mocks.
- Test behavior, not implementation details.

## CI gates
Block merge on:
- Lint, format, and type check
- Unit and integration tests
- Dependency and secret scanning (fail on high/critical)
- Build success and container image scan
- Optional: coverage floor on changed code, OpenAPI breaking-change check

Keep the pipeline fast (aim for minutes). Parallelize and cache.

## Security testing
- Static analysis (SAST) and dependency scanning in CI.
- Dynamic scanning (DAST) against staging.
- Periodic penetration test before major launches or for sensitive systems.
- Fuzz or property-based tests for parsers and critical input handling.

## Load and performance testing
- Tools: k6, Locust, Gatling, or similar.
- Use production-like data volume and infrastructure. Test one change at a time.
- Scenarios: expected load, peak (2-3x expected), soak (hours), spike, and breakpoint to find limits.
- Record: p50/p95/p99 latency, error rate, throughput, CPU/memory, DB connections and slow queries.
- Define pass criteria beforehand (for example p95 < 300 ms and error rate < 0.1% at target RPS).
- Rerun before launch and after major changes.

## Resilience testing
- Kill an instance, restart the database, add latency or errors to a dependency, fill the disk. Confirm graceful degradation, recovery, and alerts.
- Test backup restore and failover as drills.

## Testing in production (carefully)
- Synthetic monitoring of key journeys.
- Canary releases with automatic rollback on error-rate/latency regression.
- Feature flags for gradual exposure.

## Definition of done for a feature
- [ ] Unit and integration tests written, authorization and failure paths covered
- [ ] Migration safe and tested
- [ ] Logs/metrics added for new behavior
- [ ] API spec and docs updated
- [ ] Reviewed, CI green
