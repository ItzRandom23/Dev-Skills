# Observability and Operations

## Logs
- Structured JSON, one event per line. Fields: timestamp (UTC), level, service, environment, version, `request_id`/`trace_id`, user or tenant ID (not PII), route, status, duration.
- Generate or propagate a request ID at the edge, return it to clients, and include it everywhere.
- Levels: `error` needs attention, `warn` is unusual but handled, `info` is key business events, `debug` is off in production by default.
- Never log secrets, tokens, passwords, full payment data, or sensitive personal data. Redact centrally.
- Centralize logs (cloud logging or ELK/Loki). Set retention and access control. Control volume and cost with sampling for noisy events.

## Metrics
- **RED** for services: Rate, Errors, Duration (use percentiles p50/p95/p99, not averages).
- **USE** for resources: Utilization, Saturation, Errors (CPU, memory, disk, network, DB connections, thread/worker pools, queue depth).
- Business metrics: signups, orders, payments succeeded/failed, job success rate.
- Watch cardinality: do not put unbounded values (user IDs, full URLs) in metric labels.

## Tracing
- OpenTelemetry instrumentation with context propagation across services, queues, and DB calls.
- Sample sensibly (for example always keep errors and slow traces).
- Useful for finding which hop is slow and for N+1 detection.

## Health checks
- **Liveness** (`/livez`): process responsive. Restart if failing. Keep it simple, no dependency checks.
- **Readiness** (`/readyz`): can serve traffic (DB reachable, migrations applied, caches warmed). Remove from load balancer if failing.
- Startup probe for slow starts.
- Do not expose sensitive details on public health endpoints.

## Dashboards
One overview dashboard per service: traffic, error rate, latency percentiles, saturation, dependency health, deploy markers. Add a business dashboard and a database dashboard.

## SLIs, SLOs, error budgets
- SLI: measurable indicator (for example share of requests under 300 ms and non-5xx).
- SLO: target (for example 99.9% over 30 days).
- Error budget = 1 - SLO. If burning too fast, slow feature work and fix reliability.
- Start with 1-3 SLOs for critical journeys. Do not over-promise.

## Alerting
- Alert on **symptoms users feel** (error rate, latency, SLO burn, failed payments), and on imminent resource exhaustion (disk filling, connection pool, queue backlog).
- Every alert is actionable, has an owner, severity, and a runbook link. If an alert is ignored repeatedly, fix or delete it.
- Page for urgent user impact only. Everything else goes to a ticket or chat channel.
- Use multi-window burn-rate alerts for SLOs to reduce noise.
- Include a dead-man's-switch/heartbeat so you know monitoring itself is alive.

## Runbooks
For each alert: what it means, how to confirm, likely causes, mitigation steps, rollback commands, escalation contacts. Keep them short and tested.

## Incident management
1. Detect and declare. Assign incident lead and comms owner.
2. Mitigate first (rollback, disable feature flag, scale up, failover), diagnose second.
3. Communicate status updates on a schedule (internal and users).
4. Resolve and verify.
5. **Blameless postmortem** within days: timeline, impact, root causes, what went well, action items with owners and dates.

## On-call
- Clear rotation, escalation path, and handoff notes. Reasonable load. Compensate or rotate fairly.
- Dashboards, runbooks, and access (VPN, cloud console, secrets) verified before someone goes on call.

## Capacity and cost
- Track growth trends for traffic, storage, and DB size. Forecast and scale ahead of limits.
- Set budgets and cost alerts. Tag resources by service and environment. Review idle resources monthly.

## Operational hygiene
- Patch OS, runtime, and dependencies on a schedule. Rotate secrets and certificates (monitor expiry).
- Test backups, failover, and disaster recovery periodically.
- Document architecture, data flows, dependencies, and ownership. Keep a status page for customers if relevant.
