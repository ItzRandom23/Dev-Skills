# API Design

## Style choice
- **REST/JSON:** default for public and most internal APIs.
- **GraphQL:** many varied clients needing flexible shapes. Add query depth/complexity limits and dataloaders.
- **gRPC:** internal service-to-service, streaming, strong typing.
- **Webhooks:** to notify external systems. Sign payloads, retry, and document event schemas.

## REST conventions
- Nouns, plural, lowercase: `/users`, `/users/{id}/orders`. Avoid verbs in paths. For actions, use a sub-resource or custom action (`POST /orders/{id}/cancel`).
- Methods: `GET` read (safe), `POST` create, `PUT` replace, `PATCH` partial update, `DELETE` remove. `GET`, `PUT`, `DELETE` should be idempotent.
- Status codes:
  - `200` OK, `201` Created (+ `Location`), `202` Accepted (async), `204` No Content
  - `400` malformed request, `401` unauthenticated, `403` forbidden, `404` not found, `409` conflict, `422` validation failed, `429` rate limited
  - `500` server error, `502/503/504` upstream or availability problems
- Consistent JSON field naming (pick snake_case or camelCase and stay with it). ISO 8601 UTC timestamps. IDs as strings.
- Never expose internal IDs, stack traces, or database errors.

## Error format
One shape everywhere. Example:
```json
{
  "error": {
    "code": "validation_failed",
    "message": "Email is invalid.",
    "details": [{ "field": "email", "issue": "invalid_format" }],
    "request_id": "req_8f3a..."
  }
}
```
Stable machine-readable `code`, human-readable `message`, and a `request_id` for support. Consider RFC 9457 (problem details) as a standard.

## Validation
- Validate at the boundary with a schema (type, format, range, length, enum). Reject unknown or oversized input.
- Set max body size and request timeouts.
- Validate on the server even if the client validates.
- Normalize inputs (trim, case) deliberately.

## Pagination, filtering, sorting
- Default and maximum page size always enforced.
- Prefer **cursor pagination** (`?limit=50&cursor=...`) for large or changing lists. Return `next_cursor`.
- Filter with explicit parameters (`?status=active&created_after=...`). Whitelist sortable fields.
- Return totals only if cheap, since counts on big tables are expensive.

## Idempotency
- For `POST` that creates or charges, accept an `Idempotency-Key` header. Store key, request hash, and response for a retention window. Replays return the original response. Different payload with same key returns an error.
- Webhook consumers dedupe by event ID.

## Concurrency control
- `ETag` / `If-Match` or a `version` field to prevent lost updates. Return `409` or `412` on mismatch.

## Versioning and evolution
- Version from day one (`/v1/...` or header). Only breaking changes require a new version.
- Non-breaking: adding optional fields, endpoints, enum values (tell clients to tolerate unknown values).
- Breaking: removing/renaming fields, changing types or semantics.
- Deprecate with notice, `Deprecation`/`Sunset` headers, and usage metrics before removal.

## Rate limiting and quotas
- Per API key/user/IP limits. Return `429` with `Retry-After`. Document limits.
- Stricter limits on login, signup, password reset, OTP, and expensive endpoints.

## Auth in APIs
- `Authorization: Bearer <token>` for API clients. Cookies (HttpOnly, Secure, SameSite) for browser sessions, with CSRF protection.
- Scope tokens to least privilege. Short-lived access tokens.

## Long-running operations
- Return `202 Accepted` with a status URL or job ID. Client polls or receives a webhook. Support cancellation where meaningful.

## Documentation and contracts
- OpenAPI spec as the source of truth. Generate docs and, where useful, client SDKs.
- Contract tests in CI to catch breaking changes.
- Provide examples, error catalog, auth guide, rate limits, and a changelog.

## Caching and performance headers
- `Cache-Control`, `ETag` for cacheable GETs. `Vary` where needed. Enable gzip/brotli.

## CORS
- Allow explicit origins only. Never `*` with credentials. Limit methods and headers.

## Checklist
- [ ] Consistent naming, status codes, error shape
- [ ] Schema validation, size limits, timeouts
- [ ] Pagination with caps
- [ ] Idempotency for unsafe retries
- [ ] Versioning and deprecation policy
- [ ] Rate limits and `429` handling
- [ ] OpenAPI published and tested
