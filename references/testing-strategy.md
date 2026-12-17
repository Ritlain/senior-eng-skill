# Testing Strategy

This file covers **what to test, at which level, and how to design code so it's
testable**. The process is owned by Superpowers: the red-green-refactor cycle and test
quality rules (name the break, no mirror assertions, mocks earn no assertions) are in
`superpowers:test-driven-development` and its `writing-good-tests.md`; running checks and
reporting results are in `superpowers:verification-before-completion`. Where they overlap,
follow Superpowers.

Use the project's existing test framework, structure, naming and helpers.

## Choosing the test level

- **Unit tests** — business logic, calculations, validation, state transitions, pure
  functions. Fast, isolated, many of them.
- **Integration tests** — boundaries: database queries/repositories, HTTP endpoints,
  message handlers, serialization, third-party adapters (against a sandbox or fake
  server). Fewer, but they catch what mocks hide.
- **End-to-end tests** — a few critical user journeys. Expensive; don't add them for every
  change unless the project expects it.
- Test at the level where the behavior lives. A SQL query's correctness needs a real
  database (container, in-memory equivalent only if faithful), not a mocked repository.

## What to test

- The happy path.
- **Edge cases:** empty/null/missing input, zero, negative, boundaries (min, max, off-by-
  one), very large input, unicode/special characters, duplicates, time zones and DST,
  concurrency where relevant.
- Error paths: invalid input, dependency failures, timeouts, permission denied.
- Business rules and invariants, each explicitly.
- Don't test framework or library code, trivial getters/setters, or private methods
  directly — test through the public behavior.

## Regression testing

- Every bug fix gets a test that reproduces the bug (watched failing first, per TDD),
  placed at the level where the bug lives: a wrong SQL filter needs an integration test,
  not a unit test with a mocked repository.
- When a bug came from an untested boundary (serialization, query, configuration), add
  coverage for that boundary, not just the single case.

## Test isolation

- Each test sets up its own data and doesn't depend on other tests or execution order.
- No shared mutable state; reset databases/fixtures between tests (transactions rolled
  back, fresh containers, unique ids).
- Control non-determinism: inject clock, random, UUID generators; avoid `sleep` — wait on
  conditions.
- No real network calls to external services in unit tests.

## Mocking and the architecture

Default (from Superpowers TDD): exercise real code; replace a dependency only when it is
slow or external. The architecture decides *where* that line falls:

- Replace at architectural boundaries you own: the ports the application layer defines
  (repositories, payment gateways, email senders, clock). Never mock domain objects or
  value objects.
- Prefer fakes (in-memory implementations of a port) over interaction mocks; verify an
  interaction only when the interaction *is* the behavior ("a refund was requested from
  the gateway").
- Don't mock types you don't own. Wrap the vendor SDK in an adapter, fake the adapter in
  unit tests, and cover the adapter itself with an integration test.
- Needing many mocks is a design signal: the unit has too many responsibilities or
  belongs at the integration level. Fix the design (`solid-principles.md`) rather than
  adding mocks.

## Designing for testability

Testability problems are usually coupling problems. When code is hard to test, change the
design (within the scope of the task), not the test tooling:

- **Business logic free of I/O.** Pure functions and domain objects need no mocks.

  ```
  // Hard to test: rule mixed with I/O and the system clock
  async function canCancel(orderId) {
    const order = await db.orders.find(orderId)
    return Date.now() - order.placedAt < 24 * 3600 * 1000
  }

  // Testable: rule is pure, I/O stays in the use case
  const CANCELLATION_WINDOW_MS = 24 * 60 * 60 * 1000
  function canCancel(order, now) {
    return now - order.placedAt < CANCELLATION_WINDOW_MS
  }
  ```

- **Inject non-determinism:** clock, random, id generators, environment.
- **No hidden globals or singletons** reached from inside logic; pass them in.
- **Small public surface:** test through public behavior; needing to test a private method
  suggests a missing class.

## Naming and structure

- Names describe behavior and expectation, in the project's convention, e.g.
  `calculateTotal_appliesDiscount_whenCustomerIsPremium` or
  `it("rejects orders with no items")`.
- Arrange–Act–Assert (Given–When–Then), visually separated.
- One behavior per test; multiple assertions are fine if they verify that one behavior.
- Use builders/factories for test data; keep only the relevant details visible in the test.
- Test code is production code: readable, no duplication of complex setup, no logic
  (loops/conditionals) in assertions when avoidable.
- If tests were already failing before your change, report it rather than silently
  changing or skipping them (existing behavior is protected; see rule 6 in SKILL.md).
