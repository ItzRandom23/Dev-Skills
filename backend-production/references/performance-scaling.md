# Performance and Scaling

## Method
1. Set targets (for example p95 under 300 ms at 500 RPS).
2. Measure with real traces, profilers, slow-query logs, and load tests.
3. Find the bottleneck (usually the database or an external call).
4. Fix the biggest one, re-measure. Repeat until the target is met. Stop there.

## Typical order of wins
1. **Fix N+1 queries** and over-fetching.
2. **Add or correct indexes.** Check query plans.
3. **Paginate** and cap result sizes.
4. **Cache** hot, read-heavy, slowly changing data.
5. **Move work async** (queues) so requests return fast.
6. **Optimize code hot spots** found by profiling.
7. **Scale horizontally**, add read replicas.
8. **Partition or shard** only when a single database truly cannot cope.

## Database performance
- Slow-query log and `EXPLAIN ANALYZE` on the worst offenders.
- Keyset pagination. Avoid `OFFSET` on deep pages and `COUNT(*)` on huge tables in hot paths.
- Batch inserts/updates. Avoid per-row round trips.
- Keep transactions short. Avoid long-running locks.
- Read replicas for reporting and read scaling (account for replication lag).
- Connection pooling, with limits sized to the database.
- Archive or partition old data (time-based partitioning for large append-only tables).

## Caching
- Patterns: **cache-aside** (read through app, populate on miss) is the default. Write-through or write-behind in special cases.
- Set TTLs. Define invalidation (on write, event, or versioned keys). Stale data is a feature decision, so state tolerance.
- Prevent **stampedes**: request coalescing/locking, jittered TTLs, serve-stale-while-revalidate.
- Cache key design: include version, tenant, and parameters. Do not cache per-user private data in shared caches without scoping.
- Layers: HTTP cache headers and CDN for public responses, Redis for shared app data, in-process cache for tiny hot data.
- Measure hit rate. A low hit rate means the cache is not helping.

## Application-level
- Avoid blocking I/O on the request path where the runtime is single-threaded or async. Do not run CPU-heavy work on the event loop.
- Stream large responses and files instead of buffering.
- Compress responses (gzip/brotli) and use HTTP keep-alive/HTTP/2.
- Reuse connections and clients (HTTP client pools). Avoid creating clients per request.
- Limit payload sizes and fields (sparse fieldsets, partial responses).
- Set timeouts and bulkheads (separate pools) so one slow dependency cannot take everything down.
- Backpressure: bounded queues, concurrency limits, load shedding under overload.

## Async and batch
- Offload emails, image processing, exports, and third-party calls to workers.
- Scale workers independently from the API. Monitor queue depth and age.
- Use batching and rate-aware consumers for external APIs.

## Scaling path
| Stage | Typical steps |
| ----- | ------------- |
| Start | Single instance + managed DB, backups, monitoring |
| Growth | 2+ stateless instances behind a load balancer, pooler, cache for hot reads, queue for slow work |
| Larger | Autoscaling, read replicas, CDN, split heavy workloads into separate workers/services |
| Very large | Partitioning/sharding, multi-region, specialized stores (search, analytics, time-series) |

Do not skip ahead. Each step adds operational cost.

## Autoscaling
- Scale on the right signal (CPU, request concurrency, queue depth), with min/max bounds and cooldowns.
- Make startup fast and readiness accurate.
- Load test the scaling behavior and the database's ability to absorb more app instances.

## Capacity planning
- Estimate: peak RPS, payload size, rows per request, storage growth per month.
- Know the breaking point from load tests. Keep headroom (commonly 30-50% at peak).
- Revisit as traffic changes.

## Cost awareness
- Right-size instances. Use reserved/committed pricing for steady load, spot for tolerant batch jobs.
- Watch egress, logs, and managed-service costs. Set budgets and alerts.
- Cheapest optimization is often removing wasted work (unused queries, over-logging, over-provisioning).

## Performance checklist
- [ ] Targets defined and load tested
- [ ] No N+1, indexes verified with query plans
- [ ] Pagination and size caps everywhere
- [ ] Caching with defined invalidation, hit rate monitored
- [ ] Timeouts, pool limits, and backpressure set
- [ ] Heavy work async
- [ ] Autoscaling and headroom validated
