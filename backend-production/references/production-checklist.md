# Production Readiness Checklist

Mark each item: PASS, FAIL, or UNKNOWN. Any FAIL in Critical blocks launch.

## Critical (blockers)
- [ ] Authentication and per-resource authorization tested, no debug/test accounts or backdoors
- [ ] HTTPS enforced, no secrets in code/images/logs, secrets in a manager
- [ ] Database not publicly reachable, least-privilege DB and cloud IAM
- [ ] Backups automated, **restore tested**, RPO/RTO known
- [ ] Input validation, parameterized queries, upload and SSRF protections
- [ ] Rate limiting on auth and expensive endpoints
- [ ] Timeouts on all outbound calls, connection pool limits set
- [ ] Monitoring, error tracking, and alerts live, with an owner on call
- [ ] Rollback path tested
- [ ] Migrations safe for zero-downtime and tested on realistic data
- [ ] Debug mode off, verbose errors and stack traces not exposed

## Security
- [ ] Dependency and image scan clean of high/critical issues
- [ ] Security headers, strict CORS, CSRF protection where cookies are used
- [ ] Admin interfaces protected (MFA, network limits)
- [ ] Audit logging for sensitive actions
- [ ] Pen test or security review completed for sensitive systems
- [ ] Incident response plan and contacts documented
- [ ] Privacy policy, consent, retention, and data-subject request process in place; applicable regulations reviewed

## Reliability
- [ ] At least 2 instances across zones, graceful shutdown works
- [ ] Liveness and readiness probes correct
- [ ] Retries use backoff and jitter, only on idempotent operations
- [ ] Idempotency for create/payment endpoints, jobs are idempotent with dead-letter handling
- [ ] Failure of each dependency handled with a defined user experience
- [ ] Queue, cron, and worker behavior verified (single execution of scheduled jobs)

## Performance
- [ ] Load test met targets at expected and peak load
- [ ] Slow queries reviewed, indexes confirmed with query plans
- [ ] Caching and CDN configured with correct headers
- [ ] Autoscaling and capacity headroom validated

## Observability
- [ ] Structured logs with request IDs, no sensitive data
- [ ] Dashboards for traffic, errors, latency, saturation, dependencies
- [ ] SLOs defined for critical journeys
- [ ] Alerts are actionable, each links to a runbook
- [ ] Synthetic checks on key user journeys

## Delivery
- [ ] CI blocks on tests, lint, types, scans
- [ ] Reproducible build, versioned artifact, deploy automated
- [ ] Infrastructure defined as code, no manual drift
- [ ] Environment parity: staging mirrors production
- [ ] Feature flags for risky features, kill switch available

## Data and compliance
- [ ] Data classification and retention rules applied
- [ ] Encryption at rest and in transit
- [ ] No real personal data in non-production environments
- [ ] Terms, privacy policy, cookie/consent requirements handled

## Documentation and people
- [ ] README, architecture diagram, API spec, ADRs current
- [ ] Runbooks for top failure modes
- [ ] On-call rotation, escalation path, access verified
- [ ] Support process and status communication ready
- [ ] Launch plan: timing, rollout steps, owners, rollback criteria

## Cost
- [ ] Budgets and cost alerts configured
- [ ] Resources tagged, no stray test resources running

## Launch day
1. Freeze unrelated changes. Confirm on-call and communication channels.
2. Deploy with canary/gradual rollout. Run smoke tests.
3. Watch error rate, latency, saturation, queue depth, and business metrics.
4. Keep rollback criteria and the decision-maker explicit.
5. Post-launch review within a week: what happened, what to fix.

## Report format
Summarize as: **Blockers**, **High-risk gaps**, **Improvements**, **Passed**, **Unknown (needs checking)**, each with a concrete next action.
