# CQRS (Command Query Responsibility Segregation)

Separate operations that **change state** (commands) from operations that **read state**
(queries). At its lightest it's a code-organization choice; at its heaviest it means
separate read/write models or stores. Use the lightest form that solves the problem.

## Decision first: should CQRS be used here?

**Use it (or keep using it) when:**

- The project already uses commands/queries/handlers (e.g. MediatR, Axon, NestJS CQRS) —
  follow the existing convention for new features.
- Read and write sides have genuinely different shapes or loads: complex validation and
  invariants on writes, wide denormalized projections on reads.
- Writes need a clear pipeline (validation, authorization, auditing, transactions) applied
  uniformly.
- Event sourcing or separate read models are already in place.

**Don't introduce it when:**

- The feature is simple CRUD: a form that saves and a list that displays it. A service or
  controller calling a repository is the right design.
- The project doesn't use it and the task is a small feature or fix — introducing a new
  architectural style is a separate decision for the team, not a side effect of a task.
- It would create one-line handlers that just forward to a repository, multiplying files
  without adding behavior.

If unsure in a project that doesn't use it: don't.

## Commands

- Represent an intent to change state, named imperatively in domain language:
  `PlaceOrder`, `CancelSubscription`, `ApproveInvoice` — not `UpdateOrderStatus` when a
  more meaningful intent exists.
- Carry only the data needed for the operation.
- Validated before execution (shape/format at the boundary, business invariants in the
  domain).
- Return nothing, or a minimal result (new id, success/failure result). Don't return
  rich read models from commands — query for them.
- One command → one handler. The handler orchestrates: load aggregate, invoke domain
  behavior, persist, publish events. Business rules live in the domain, not the handler.

Example of a focused command handler (the business rule stays in the domain):

```
class CancelSubscriptionHandler {
  constructor(private subs: SubscriptionRepository, private clock: Clock) {}

  async handle(cmd: CancelSubscription): Promise<void> {
    const sub = await this.subs.get(cmd.subscriptionId)
    if (!sub) throw new SubscriptionNotFound(cmd.subscriptionId)
    sub.cancel(this.clock.now())   // invariants enforced inside the aggregate
    await this.subs.save(sub)
  }
}
```

Counter-example, which is not worth it: `GetUserByIdQuery` + `GetUserByIdHandler` whose
handler is just `return repo.findById(id)` in a project with no CQRS. Call the repository
or service directly.

## Queries

- Read-only. No side effects — no writes, no state changes, no "mark as read while
  fetching". (Logging/metrics are fine.)
- Named for what they return: `GetOrderDetails`, `ListOverdueInvoices`.
- May bypass the domain model and read directly from optimized views/projections/DTO
  queries. Return DTOs shaped for the consumer.
- Always paginate unbounded collections.

## Handlers

- Keep them focused and thin: one use case each.
- Cross-cutting concerns (validation, logging, transactions, authorization) go in a
  pipeline/middleware/decorator, not copy-pasted into every handler.
- Handlers don't call other handlers; extract shared logic into domain services or use
  domain events.

## Levels of CQRS (choose the lowest that works)

1. **Method-level separation** — methods either mutate or return data (always good practice).
2. **Separate command/query classes and handlers**, same database and model.
3. **Separate read models** (views, projections, denormalized tables) on the same store.
4. **Separate stores** with eventual consistency, often with event sourcing — only with a
   strong, demonstrated need; it adds consistency, operational and debugging cost.
