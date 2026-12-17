# Clean Architecture

Organize code so business rules don't depend on frameworks, databases or UI. **Always
follow the architecture the project already has.** Use this guide to place code correctly
within it, and as a default only for new projects or modules — and even then, scale it
to the project's size. A small script or CRUD app doesn't need four layers.

## Layers (typical)

```
Presentation / API  →  Application  →  Domain
Infrastructure      →  Application / Domain  (implements their interfaces)
```

- **Domain** — entities, value objects, domain services, domain events, business invariants.
  No framework, ORM, HTTP or I/O dependencies. Pure, highly testable.
- **Application** — use cases (services, or command/query handlers). Orchestrates domain
  objects, defines ports (interfaces) it needs: repositories, gateways, clock, email
  sender. Handles transactions and authorization checks. Contains no business rules that
  belong to the domain and no infrastructure details.
- **Infrastructure** — implementations of ports: ORM repositories, HTTP clients, message
  brokers, file storage, email providers. Framework and vendor code lives here.
- **Presentation** — controllers, endpoints, CLI, UI. Maps requests to use-case calls and
  results to responses. No business logic.

## Dependency rule

- Source dependencies point **inward**: Presentation and Infrastructure → Application →
  Domain. The domain knows nothing about outer layers.
- When inner code needs something outer (persistence, email), it defines an interface; the
  outer layer implements it (Dependency Inversion).
- Data crossing boundaries uses simple DTOs; don't leak ORM entities or HTTP request types
  into the domain, or domain internals into API responses.

## Separation of concerns

- Controllers: parse/validate input, call a use case, map output. Thin.
- Use cases: one business operation each, coordinating domain and ports.
- Domain: rules and invariants. Prefer rich behavior on entities over anemic models with
  all logic in services — when the project's style allows.
- Infrastructure: no business decisions.

## Dependency injection

- Prefer constructor injection; dependencies are explicit and required.
- Compose the object graph in one place (composition root / DI container config).
- Avoid service locators and static/global access to dependencies.
- Inject abstractions at boundaries (I/O, time, randomness, external services); concrete
  pure classes can be injected or instantiated directly.
- Lifetimes: be careful with scoped/transient dependencies captured by singletons.

## Avoiding circular dependencies

- Modules and layers must form a directed acyclic graph.
- If A needs B and B needs A: extract the shared concept into a third module, invert one
  direction with an interface, or communicate via events.
- Within a feature, prefer organizing by feature/vertical slice where the project does so,
  with explicit, minimal public APIs between features.
- Use tooling where available (e.g. `madge`, `dependency-cruiser`, ArchUnit, `go vet`,
  import-linter) to detect cycles.

## Infrastructure boundaries

- Wrap third-party APIs behind an adapter the application owns, so vendor changes and
  vendor errors don't spread.
- Translate external errors and models at the boundary.
- Keep configuration (connection strings, keys) in infrastructure/config, injected in.

## When to bend

- Small apps: collapse layers (e.g. application + domain in one module) while keeping the
  dependency direction.
- Framework-centric stacks (Rails, Django, Laravel): follow framework conventions; extract
  service objects/domain modules only where business logic is genuinely complex.
