# Database

## Choosing
- Default: **PostgreSQL** (or MySQL) for relational data with transactions.
- Add others only for a clear need: Redis (cache, rate limits, queues), search engine (full-text/faceted), document or wide-column stores (specific access patterns), time-series DB (metrics/events), object storage (files).
- Prefer a managed service for backups, patching, and failover.

## Modeling
- Start from entities, relationships, and the main queries.
- Normalize to avoid duplicated truth. Denormalize only for measured read performance.
- Use surrogate primary keys (bigint or UUID). UUIDv7/ULID-style IDs keep index locality better than random UUIDv4.
- Store money as integer minor units or exact decimal, never float. Store timestamps in UTC with timezone awareness.
- Enforce rules in the database: `NOT NULL`, `UNIQUE`, `FOREIGN KEY`, `CHECK`. Application code is not enough.
- Soft delete (`deleted_at`) only when needed, and make sure unique constraints and queries account for it.
- Standard columns: `id`, `created_at`, `updated_at`. Consider `created_by` for audit.

## Indexing
- Index foreign keys, columns in `WHERE`/`JOIN`/`ORDER BY` of frequent queries.
- Composite index order: equality columns first, then range/sort columns.
- Use partial indexes and covering indexes where useful.
- Verify with `EXPLAIN (ANALYZE)`. Watch for sequential scans on big tables.
- Indexes cost write speed and storage. Remove unused ones.
- On large live tables, create indexes without blocking writes (for example `CREATE INDEX CONCURRENTLY` in PostgreSQL).

## Queries
- Avoid `SELECT *` in application code. Select needed columns.
- Fix N+1: batch with joins, `IN` queries, or dataloader patterns.
- Use parameterized queries always (prevents SQL injection).
- Paginate with keyset (cursor) pagination for large tables. Offset gets slow at depth.
- Set statement timeouts. Log slow queries.
- Heavy analytics belong on a replica or warehouse, not the primary.

## Transactions and concurrency
- Wrap multi-step writes in a transaction. Keep transactions short. No network calls inside.
- Know your isolation level. Handle serialization failures and deadlocks with retries.
- Prevent lost updates: optimistic locking (version column) or `SELECT ... FOR UPDATE`.
- Use unique constraints plus upsert for idempotent creates.
- Avoid distributed transactions across services. Use sagas or the outbox pattern.

## Migrations
- Tool-managed, versioned, stored in git, run in CI/CD.
- **Expand, migrate, contract:** add new column/table (compatible with old code), backfill, switch code, then remove old structure in a later release.
- Never edit an applied migration. Add a new one.
- Avoid long locks: no table rewrites on large tables during peak. Add columns as nullable or with safe defaults, backfill in batches.
- Test migrations on a production-size copy. Have a rollback or forward-fix plan.

## Connections
- Use a connection pool. Size it against the database's connection limit across all instances.
- Add a pooler (for example PgBouncer) when many app instances or serverless functions connect.
- Set connect, query, and idle timeouts.

## Backup and recovery
- Automated daily backups plus point-in-time recovery (WAL/binlog archiving).
- Define **RPO** (acceptable data loss) and **RTO** (acceptable downtime) and verify the setup meets them.
- Store backups in a separate account/region. Encrypt them.
- **Restore test on a schedule.** An untested backup is not a backup.
- Replicas provide read scaling and failover, not backups.

## Data lifecycle and privacy
- Define retention and deletion rules. Implement deletion and export for user data requests.
- Encrypt at rest and in transit. Encrypt or tokenize highly sensitive fields.
- Keep production data out of dev/staging unless anonymized.
- Restrict access with least-privilege DB roles: separate roles for app, migrations, and read-only analytics.

## Seed and test data
- Seed scripts for local dev. Factories/fixtures for tests. Never rely on production dumps with real personal data.
