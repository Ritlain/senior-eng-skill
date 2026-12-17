# SOLID Principles

SOLID helps manage change in object-oriented and modular code. Apply each principle when it
solves a problem you actually have; don't restructure working, stable code to satisfy it.

## S — Single Responsibility Principle

**A module should have one reason to change** — one actor or concern it serves.

- Signs of violation: a class that mixes business rules with persistence, formatting, HTTP
  or email; a file that changes in almost every unrelated PR; tests that need many
  unrelated mocks.
- Apply: separate *policy* (business rules) from *mechanism* (I/O, frameworks). E.g. an
  `InvoiceCalculator` computes totals, an `InvoiceRepository` stores them, an
  `InvoicePdfRenderer` formats them.
- Don't overapply: splitting a 40-line cohesive class into five classes makes it harder to
  read. "One reason to change" is about concerns, not about method count.

## O — Open/Closed Principle

**Extend behavior by adding code rather than editing stable code** — where variation is
real and recurring.

- Apply when: you've added a new case to the same `switch` several times (payment methods,
  export formats, notification channels) and expect more. Introduce a strategy/handler
  registry so new cases are new classes.
- Don't apply speculatively: if there is one variant today, write the straightforward code.
  Refactor toward extension points when the second or third variant arrives.

## L — Liskov Substitution Principle

**Subtypes must be usable anywhere their base type is, without surprising the caller.**

- Violations: overrides that throw `NotSupported`, strengthen preconditions (accept less),
  weaken postconditions (guarantee less), or change side effects. Classic example: `Square`
  extending `Rectangle` and breaking `setWidth`.
- Apply: if a subtype can't honor the full contract, it isn't a subtype — use composition
  or a different, smaller interface.
- Check: would the base type's tests pass against the subtype?

## I — Interface Segregation Principle

**Clients shouldn't depend on methods they don't use.**

- Signs: implementations with empty or throwing methods; consumers that use 2 of 15 methods.
- Apply: define narrow, role-based interfaces from the *consumer's* perspective
  (`OrderReader`, `OrderWriter`) rather than one fat `IOrderService`.
- Don't fragment: one-method interfaces for every method create noise. Split when clients
  genuinely differ.

## D — Dependency Inversion Principle

**High-level policy depends on abstractions; low-level details implement them.**

- Apply at architectural boundaries: domain/application code depends on a
  `PaymentGateway` interface it owns; the Stripe adapter in infrastructure implements it.
  This keeps business logic testable and free of vendor details.
- Use dependency injection (constructor injection preferred) to supply implementations.

  ```
  // Application layer owns the port
  interface PaymentGateway { charge(amount: Money, token: string): Promise<ChargeId> }

  class PlaceOrder {
    constructor(private orders: OrderRepository, private payments: PaymentGateway) {}
    async execute(cmd) { /* domain logic; no Stripe types here */ }
  }

  // Infrastructure implements it; the composition root wires it
  class StripePaymentGateway implements PaymentGateway { ... }
  ```
- Don't apply everywhere: internal collaborators within the same layer that have one
  implementation and no I/O usually don't need an interface. Depending on a concrete,
  pure class is fine.

## Using SOLID in practice

1. Write the simple version first.
2. When a change hurts (shotgun edits, hard-to-test code, growing conditionals), identify
   which principle names the pain.
3. Refactor just enough to relieve it, within the scope of the current task.
4. In existing code, follow the project's established style even if it's less "SOLID" —
   flag significant issues in your summary instead of rewriting.
