# Design Patterns

A pattern is justified only when it removes a concrete, present problem: duplicated
conditionals, tight coupling to a vendor, cross-cutting code copied everywhere. **If you
can't name the problem the pattern solves in this codebase today, don't use it.** Many
patterns are one-liners in modern languages (a strategy can be a function; an observer can
be an event emitter) — prefer the idiomatic, lightest form.

## Strategy

- **Problem:** several interchangeable algorithms selected at runtime (pricing rules, tax
  calculation, export formats), usually showing up as a growing `switch`.
- **Use when:** ≥ 2 real variants exist and new ones are expected, or the variants are
  complex enough to deserve isolation and separate tests.
- **Avoid when:** a single `if` between two simple branches; one variant only.
- **Light form:** a map from key to function.

## Factory

- **Problem:** object creation is complex, conditional, or must hide which concrete type
  is created.
- **Use when:** construction needs validation/defaults/several steps, or the concrete type
  depends on input/config (choose `S3Storage` vs `LocalStorage`).
- **Avoid when:** a constructor or a DI container already does the job.
- **Light form:** a static `create`/`from` method or a plain function.

## Adapter

- **Problem:** an external library/API has an interface that doesn't match what your
  application needs, or you want to isolate a vendor.
- **Use when:** integrating third-party services (payment, email, storage, AI APIs) at an
  architectural boundary; translating legacy interfaces.
- **Avoid when:** wrapping a stable standard library call just to rename it.

## Decorator

- **Problem:** add cross-cutting behavior (caching, retries, logging, metrics,
  authorization) without changing the wrapped component.
- **Use when:** the behavior should be composable and applied to several implementations
  of the same interface; middleware/pipeline behaviors are this pattern.
- **Avoid when:** applied to a single call site — just write the code there.

## Observer (events / pub-sub)

- **Problem:** one change must trigger several independent reactions, and the source
  shouldn't know about them (order placed → send email, update analytics, reserve stock).
- **Use when:** reactions are genuinely decoupled and may grow; domain events.
- **Avoid when:** there's one listener and the flow must be understood linearly — a direct
  call is clearer and easier to debug. Watch out for hidden ordering dependencies, error
  handling, and memory leaks from unremoved subscriptions.

## Specification

- **Problem:** business rules for selecting/validating objects are combined in many ways
  and duplicated across queries and validations.
- **Use when:** complex, reusable, composable criteria (`isEligibleForDiscount AND NOT
  isBlocked`) appear in several places, sometimes needing translation to queries.
- **Avoid when:** a simple predicate function or a single query method suffices.

## Mediator

- **Problem:** many components communicate in a tangled web; or you want a uniform
  request/handler pipeline (common with CQRS libraries).
- **Use when:** the project already uses it, or a central pipeline for cross-cutting
  concerns is clearly beneficial.
- **Avoid when:** it just adds indirection to direct service calls — "go to definition"
  stops working and flows become hard to trace.

## Repository

- **Problem:** domain/application code shouldn't know persistence details; collection-like
  access to aggregates.
- **Use when:** there is a domain model with aggregates, and you want persistence-ignorant
  business logic and testable use cases.
- **Avoid when:** the ORM already provides a good abstraction and the app is simple CRUD;
  don't create a generic `Repository<T>` that re-exposes every ORM method (leaky,
  pointless). Repositories should expose domain-meaningful methods
  (`findOverdueInvoices`), one per aggregate root.

## Unit of Work

- **Problem:** several changes must be committed atomically as one business transaction.
- **Use when:** a use case modifies multiple aggregates/repositories that must succeed or
  fail together.
- **Avoid when:** the ORM's session/DbContext already is a unit of work — use it directly
  rather than wrapping it in another layer.

## Pattern review checklist

- What concrete problem does it solve here, today?
- Is there a simpler form (function, map, direct call)?
- Does the codebase already use a convention for this?
- Will the next developer understand the flow faster or slower?
