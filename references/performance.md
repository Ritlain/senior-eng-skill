# Performance

Write efficient code by default where it costs nothing (right data structure, no N+1, no
unbounded queries). Optimize further only with evidence — measurements, profiles, query
plans, or known scale requirements. Readability wins unless performance is a real problem.

## Avoid premature optimization

- First make it correct and clear.
- Optimize only measured bottlenecks or code paths with known high volume.
- Record the evidence (benchmark, profile, query plan) when you optimize, and keep the
  optimized code readable with a comment explaining why.
- Algorithmic complexity matters more than micro-tweaks: an O(n²) loop over user data is
  worth fixing early; shaving allocations off a once-per-request path usually isn't.

## Database query optimization

- Select only needed columns; avoid `SELECT *` in hot paths and for wide tables.
- Filter, sort and aggregate in the database, not in application memory.
- Ensure filters, joins and sorts on large tables are backed by indexes; check the query
  plan (`EXPLAIN`) for new heavy queries.
- Avoid functions on indexed columns in `WHERE` that defeat indexes.
- Batch inserts/updates instead of one round trip per row.
- Keep transactions short; don't hold them across network calls.
- Use read-only/no-tracking queries for read paths where the ORM supports it.

## N+1 query prevention

- The pattern: load a list, then query per item inside a loop (often hidden in lazy-loaded
  ORM relationships or in serializers/templates).
- Fix with eager loading (`include`, `joinedload`, `select_related`/`prefetch_related`,
  `JOIN FETCH`), a single `WHERE id IN (...)` batch query, or a DataLoader in GraphQL.
- Watch for it in loops that call repositories or services, and in API serializers.
- Verify with query logging or test assertions on query counts when it matters.

## Pagination

- Every endpoint/query that returns a collection that can grow must be paginated or bounded.
- Offset pagination is fine for small datasets and admin UIs; prefer keyset/cursor
  pagination for large or frequently changing datasets and infinite scroll.
- Enforce a maximum page size on the server.
- Use a stable, deterministic sort order (include a unique tiebreaker like `id`).

## Async / await best practices

- Use async I/O end to end; don't block on async code (`.Result`, `.Wait()`,
  `runBlocking`, sync calls inside an event loop).
- Run independent I/O concurrently (`Promise.all`, `Task.WhenAll`, `asyncio.gather`), but
  bound concurrency for large fan-outs (semaphores, pools) to protect downstream services.
- Don't `await` inside loops when the iterations are independent — but respect ordering
  and rate limits when they matter.
- Always handle rejections/exceptions from async work; no fire-and-forget without error
  handling and lifecycle management.
- Propagate cancellation tokens / abort signals and set timeouts on external calls.
- CPU-heavy work doesn't belong on the event loop / request thread — offload it.

## Caching (only when justified)

- Cache when data is read far more than written, expensive to compute or fetch, and some
  staleness is acceptable — and there's evidence of the cost.
- Define the invalidation strategy (TTL, event-based) before adding a cache; stale or
  inconsistent data is a correctness bug.
- Include everything that affects the result in the cache key (tenant, user, locale,
  permissions) — never leak one user's data to another.
- Bound cache size; plan for stampedes on popular keys.
- Prefer existing caching layers (HTTP caching, CDN, ORM/second-level, framework cache)
  over custom ones.

## Other common issues

- Unbounded in-memory collections, file reads or result sets.
- String concatenation in large loops in languages where it's quadratic.
- Repeated expensive computations inside loops that could be hoisted.
- Missing connection pooling or creating clients (HTTP, DB) per request.
- Chatty APIs: many small calls where one batched call would do.
