# Security

Security is part of every phase. Apply threat thinking early: what are the assets, who are the attackers, what can go wrong.

## Authentication
- Prefer a proven approach: managed identity provider, OAuth 2.0 / OpenID Connect, or well-maintained framework sessions. Do not write your own crypto or token scheme.
- **Passwords:** hash with Argon2id (preferred), or bcrypt/scrypt with adequate cost. Unique salt per password (handled by these algorithms). Enforce length (at least 8-12, allow long passphrases), check against breached-password lists, no arbitrary composition rules.
- Add MFA (TOTP, WebAuthn/passkeys) for admin and sensitive accounts.
- Protect login, signup, reset, and OTP endpoints with rate limits and lockout/backoff. Use generic error messages that do not reveal whether an account exists.
- Password reset: single-use, short-lived, random tokens, stored hashed. Invalidate on use and on password change.
- Sessions: random IDs, server-side storage or signed tokens, rotation on login/privilege change, idle and absolute timeouts, logout that actually invalidates.
- **JWT pitfalls:** short-lived access tokens (minutes), rotating refresh tokens with reuse detection, verify signature, `alg`, `iss`, `aud`, `exp`. Never accept `alg: none`. Do not put secrets or sensitive data in the payload. Plan for revocation.
- Cookies: `HttpOnly`, `Secure`, `SameSite=Lax/Strict`. CSRF tokens for cookie-authenticated state-changing requests.

## Authorization
- Deny by default. Check permission **server-side on every request**, per resource.
- Broken access control is the most common serious flaw. Check object ownership (IDOR): `GET /orders/123` must verify the order belongs to the caller or caller has the role.
- Model roles/permissions (RBAC) or attribute rules (ABAC). Centralize checks in one layer.
- Separate admin surfaces and protect them extra (network restrictions, MFA, audit).
- Test authorization with automated tests: user A cannot read or modify user B's data.

## Input and output handling
- Validate all input. Use parameterized queries (SQL injection). Avoid shell execution with user input. Sanitize or encode output for its context (XSS if rendering HTML).
- Limit body size, file size, array length, nesting, query complexity.
- File uploads: check type by content, size limits, random storage names, store outside web root/in object storage, scan if untrusted, never execute uploads.
- **SSRF:** when fetching user-supplied URLs, allowlist hosts, block internal/link-local/metadata IP ranges, disable redirects or revalidate.
- Deserialization: avoid unsafe formats for untrusted data.
- Mass assignment: whitelist fields that clients may set (never bind request body straight to models).

## Transport and headers
- HTTPS only (TLS 1.2+), HSTS. Redirect HTTP to HTTPS.
- Security headers on web responses: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, frame protections (`frame-ancestors` / `X-Frame-Options`), `Permissions-Policy`.
- CORS: explicit allowlist.
- Hide server version banners. Return generic error pages.

## Secrets and keys
- Never in git, images, client code, or logs. Use a secret manager (cloud KMS/secrets service, Vault, etc.).
- Least privilege per service. Rotate on a schedule and immediately on suspected leak.
- Separate secrets per environment. Use short-lived credentials/workload identity instead of long-lived keys where possible.
- Scan repositories and CI for leaked secrets (pre-commit and CI).

## Data protection
- Classify data. Collect the minimum. Define retention and deletion.
- Encrypt in transit and at rest. Field-level encryption or tokenization for highly sensitive data (payments, IDs, health).
- Do not log passwords, tokens, full card numbers, or sensitive personal data. Mask where needed.
- Payments: use a PCI-compliant provider and avoid handling raw card data.
- Privacy compliance: map applicable laws (GDPR, India's DPDP Act 2023, others), consent, user rights (access, correction, deletion), breach notification process.

## Dependencies and supply chain
- Lockfiles, pinned versions, automated update PRs, vulnerability scanning in CI.
- Prefer maintained, widely used packages. Review new dependencies.
- Pin and scan container base images. Generate an SBOM if required.
- Protect CI/CD credentials, require reviews for pipeline changes, sign artifacts where possible.

## Infrastructure
- Least-privilege IAM. No wildcard permissions.
- Private networks for databases and internal services. Only the load balancer/gateway is public.
- Security groups/firewalls default deny. No database exposed to the internet.
- Run containers as non-root, read-only filesystem where possible.
- Patch OS and runtime regularly. Enable cloud audit logs.

## Abuse and availability
- Rate limit and quota per user/IP/key. Add bot and abuse protection for public forms.
- Protect against resource exhaustion: timeouts, pagination caps, GraphQL depth limits, upload limits.
- Consider a WAF/CDN for DDoS and common attack filtering.

## Logging, monitoring, response
- Audit log sensitive actions (login, permission changes, data export, admin actions) with who, what, when, from where. Make logs tamper-resistant.
- Alert on anomalies: login failure spikes, privilege changes, unusual data access.
- Have an incident response plan: roles, contacts, containment, communication, evidence preservation, breach notification timelines.

## OWASP Top 10 quick map
| Risk | Main defenses |
| ---- | ------------- |
| Broken access control | Deny by default, per-resource checks, tests |
| Cryptographic failures | TLS, strong hashing, encrypt sensitive data, no custom crypto |
| Injection | Parameterized queries, validation, safe APIs |
| Insecure design | Threat modeling, abuse cases, secure defaults |
| Security misconfiguration | Hardened defaults, no debug in prod, IaC review |
| Vulnerable components | Scanning, updates, minimal dependencies |
| Identification/auth failures | MFA, rate limits, session hygiene |
| Software/data integrity failures | Signed artifacts, protected CI/CD, safe deserialization |
| Logging/monitoring failures | Audit logs, alerts, tested response |
| SSRF | Allowlists, block internal ranges |

## Security checklist
- [ ] Authn solid, passwords hashed with Argon2id/bcrypt, MFA for privileged users
- [ ] Authorization enforced per resource, tested for IDOR
- [ ] Inputs validated, queries parameterized, uploads and URL fetches restricted
- [ ] TLS, security headers, strict CORS, CSRF handled
- [ ] Secrets managed and scanned, rotation plan
- [ ] Dependencies and images scanned in CI
- [ ] Rate limits and abuse controls
- [ ] Audit logs and security alerts
- [ ] Data classification, retention, privacy obligations met
- [ ] Incident response plan exists
