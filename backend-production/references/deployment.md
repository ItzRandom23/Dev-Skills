# Deployment and CI/CD

## Principles
- **Build once, deploy many.** The same immutable artifact (container image) goes through every environment. Only configuration differs.
- Everything reproducible: infrastructure as code, pinned versions, scripted pipelines.
- Small, frequent releases are safer than big rare ones.

## Environments
| Env | Purpose |
| --- | ------- |
| Local | Fast dev loop, containers for dependencies |
| CI/Preview | Ephemeral per-PR environments for review (optional) |
| Staging | Production-like infra and data shape, final verification |
| Production | Real users, restricted access, full monitoring |

Keep staging close to production (same topology, versions, config shape). Separate accounts/projects and secrets per environment.

## Containers
- Multi-stage builds. Small base image (slim or distroless), pinned by version/digest.
- Run as non-root. No secrets in layers. Use `.dockerignore`.
- One process per container. Handle SIGTERM for graceful shutdown.
- Set resource requests/limits. Include health probes.
- Scan images in CI. Rebuild regularly for base-image patches.
- Tag images with the git SHA (and semantic version). Never deploy `latest` to production.

## CI pipeline (typical)
1. Checkout, restore caches
2. Lint, format check, type check
3. Unit tests, integration tests
4. Dependency, secret, and static security scans
5. Build image, scan image, push to registry
6. Deploy to staging, run migrations, smoke tests
7. Manual or automatic approval gate
8. Deploy to production with progressive rollout
9. Post-deploy smoke tests and monitoring watch

Fail fast, keep it fast, and make the pipeline itself secure (least-privilege credentials, protected branches, reviewed pipeline changes, OIDC instead of long-lived keys).

## Release strategies
| Strategy | How | Good for | Watch out |
| -------- | --- | -------- | --------- |
| Rolling | Replace instances gradually | Default for stateless services | Two versions run together, so be backward compatible |
| Blue-green | Switch traffic between two full environments | Instant rollback | Double capacity, DB changes must be compatible |
| Canary | Send small % of traffic to new version, watch metrics, expand | Risky changes, high traffic | Needs good metrics and automated rollback |
| Feature flags | Ship code dark, enable gradually | Decouple deploy from release | Clean up old flags |

## Database changes in releases
- Migrations run as a separate step before the app rollout (or as a controlled job).
- Use **expand/contract** so the old and new app versions both work against the schema during rollout.
- Never couple a destructive migration (drop column) to the same release that stops using it. Do it one release later.
- Have a forward-fix plan. Down-migrations are often unsafe on production data.

## Rollback
- Define the rollback trigger (error rate, latency, failed health checks) and automate where possible.
- Keep the previous artifact available. Rollback should be one command or one click, and rehearsed.
- Remember data: if a release wrote new-format data, can the old version read it?

## Configuration and secrets
- Config from environment/config service. Secrets from a secret manager, injected at runtime (not baked into images or committed).
- Rotate without redeploy where possible.
- Validate config on startup.

## Infrastructure as code
- Terraform/Pulumi/CloudFormation or similar. Review changes via PRs, plan before apply, remote state with locking.
- Avoid manual console changes (drift). Tag resources.
- Modules for repeatable stacks. Separate state per environment.

## Hosting options (choose by need)
- **PaaS** (Render, Railway, Fly.io, Heroku-style, App Engine): fastest to operate, good starting point.
- **Managed containers** (ECS/Fargate, Cloud Run, Azure Container Apps): balance of control and low ops.
- **Kubernetes:** powerful but operationally heavy. Choose when you need its flexibility and have the skills.
- **Serverless functions:** spiky workloads, event handlers. Watch cold starts, connection limits, timeouts.
- **VMs:** full control, more maintenance. Use configuration management and automate patching.

## Networking and edge
- Load balancer with TLS termination, HTTP to HTTPS redirect, and health checks.
- Private subnets for apps and databases. Egress controls where needed.
- DNS with sensible TTLs. Automate certificate renewal and monitor expiry.
- CDN/WAF in front for static assets, caching, and DDoS protection.

## Zero-downtime checklist
- [ ] Readiness probes gate traffic
- [ ] Graceful shutdown drains connections
- [ ] Backward-compatible schema and API changes
- [ ] Min instances > 1 across zones
- [ ] Rollback tested

## Disaster recovery
- Define RPO/RTO. Multi-AZ by default for critical services. Multi-region only if requirements justify the cost.
- Documented, rehearsed recovery runbook: restore database, redeploy infrastructure from code, switch DNS.

## Post-deploy
- Watch dashboards for a defined window. Annotate deploys on graphs.
- Automated smoke tests and synthetic checks.
- Record version and changelog. Communicate notable changes.
