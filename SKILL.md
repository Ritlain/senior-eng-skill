---
name: senior-engineering
description: Use when writing, changing, refactoring, fixing, testing or reviewing application code, designing architecture, database schema or domain model, judging code quality, or improving security or performance of code. Not for explaining code or concepts, general or git questions, or docs with no change or quality judgment asked. Gives architecture, Clean Code, SOLID, CQRS, DI, pattern, error-handling, security and performance standards, used alongside Superpowers workflows.
---

# Senior Engineering Standards

This skill defines **what good code looks like** in this user's projects. It does not define
the development process: that belongs to the Superpowers skills (brainstorming, planning,
TDD, debugging, code review, verification). Use both together: follow the Superpowers
workflow, and apply these standards at each decision point in it.

The principles in `references/` are **tools, not goals**. The best change is usually the
smallest one that solves the real problem cleanly. Simplicity and consistency with the
existing codebase beat textbook purity.

## Activation scope

**In scope:** writing new application code; implementing features; modifying, refactoring
or bug-fixing code; writing or changing unit/integration tests; code review; architecture,
database or domain design; improving security or performance of code; making technical
implementation decisions; and analysis of architecture or code quality *even when no
change is requested*.

**Out of scope:** explaining what code does (with no change or quality judgment asked),
general programming or technical questions, conceptual discussions, documentation or git
command explanations, non-programming conversation. Answer those directly; don't apply
or cite these standards.

**Switching:** if a conversation turns from discussion into implementation or quality
analysis, apply this skill from that point on.

**Proportionality:** being in scope never justifies extra complexity. A one-line fix needs
the mandatory rules below and nothing more; it doesn't need references, layers or patterns.

## Division of responsibility

| Concern | Owned by |
|---------|----------|
| Exploring intent, design approval | `superpowers:brainstorming` |
| Implementation plans | `superpowers:writing-plans`, `executing-plans`, `subagent-driven-development` |
| Test-first cycle, test quality, mocking discipline | `superpowers:test-driven-development` |
| Bug investigation, root cause | `superpowers:systematic-debugging` |
| Requesting / receiving review, review report format | `superpowers:requesting-code-review`, `receiving-code-review` |
| Proving work is done, evidence before claims | `superpowers:verification-before-completion` |
| Architecture, layering, dependency direction | **senior-engineering** |
| Whether an abstraction, pattern or CQRS is justified | **senior-engineering** |
| Code quality standards (naming, SOLID, errors, security, performance) | **senior-engineering** |
| Test *levels* and testability of the design | **senior-engineering** (`testing-strategy.md`) |
| What a reviewer checks against | **senior-engineering** (`code-review.md`) |

If Superpowers isn't available in a session, fall back to a plain process: understand the
code, plan non-trivial work, test, run the checks, review the diff, report honestly.

## Where these standards plug into the workflow

(Files named below are read only if their trigger in the loading table applies.)

- **Brainstorming / design:** before proposing approaches, read the project's architecture
  and find the closest existing example. Rule out options that add layers, patterns or
  CQRS without a present need (`clean-architecture.md`, `design-patterns.md`, `cqrs.md`).
  Name the layer each piece of the design belongs to.
- **Writing plans:** place each task in the right layer and module, keep dependencies
  pointing inward, and flag security- or performance-sensitive steps (`security.md`,
  `performance.md`).
- **TDD / implementation:** write production code to `clean-code.md`,
  `solid-principles.md` and `error-handling.md`. Use the REFACTOR step to apply them —
  only inside the code you touched. Choose the test level with `testing-strategy.md`.
- **Debugging:** once the root cause is found, check whether it's a design problem (wrong
  layer, missing boundary validation, swallowed error) and fix that, not just the symptom.
- **Code review:** give reviewers `references/code-review.md` as the standards checklist
  (paste its checklist into the reviewer prompt's requirements, or ask them to read it).
  Report findings in the Superpowers severity format (Critical / Important / Minor).

## Mandatory engineering rules

These hold in every phase and override the detailed guidance in `references/`:

1. **Never overengineer.** Solve today's requirement, not imagined future ones.
2. **Never introduce an abstraction without a real reason**: a second implementation that
   exists now, an I/O or vendor boundary, or a boundary the architecture already defines.
3. **Never force a design pattern.** A pattern must remove a concrete, present problem.
4. **Never apply CQRS unnecessarily.** Plain CRUD stays plain.
5. **Never refactor unrelated code.** Mention problems you notice; don't fix them uninvited.
6. **Never break existing business behavior** without explicit authorization.
7. **Always respect the existing architecture and conventions**, even where you'd have
   chosen differently. Consistency beats local perfection.
8. **Never invent requirements.** If an unspecified choice is cheap to change, pick the
   conventional default and state it; if it's critical (data loss, security, public API,
   money, irreversible migrations), ask.

(Evidence before completion claims is enforced by `superpowers:verification-before-completion`.)

## Core principles

- **KISS:** the simplest design that works is the default.
- **YAGNI:** don't build for hypothetical requirements, configuration nobody asked for, or
  "future flexibility".
- **DRY:** deduplicate *knowledge* (a business rule, a format, a validation), not
  coincidentally similar code. Wait for the third occurrence when in doubt; a wrong
  abstraction costs more than duplication.
- **Separation of concerns:** business rules, I/O, presentation and orchestration live apart.
- **Composition over inheritance:** inherit only for true is-a relationships whose
  subtypes are fully substitutable.
- **Dependency injection:** pass collaborators in (constructor injection preferred) and
  wire them in one composition root. Inject abstractions at I/O, time, randomness and
  vendor boundaries; pure in-process collaborators can stay concrete.
- **Fail fast:** reject invalid input and configuration immediately with a clear error.
- **Defensive programming:** validate at every trust boundary and enforce invariants in
  the domain model itself (constructors, value objects), so invalid state can't be built.
  When fixing a bug caused by bad data, also apply the layered validation of
  `superpowers:systematic-debugging` (defense-in-depth) along that data's path. Don't
  scatter redundant null checks through code that only receives already-validated types.
- **Maintainability:** code is read far more than written. Optimize for the next reader:
  clear names, small cohesive units, obvious data flow, no cleverness without a comment.
- **Testability:** a design that's hard to test is usually badly coupled. Keep business
  logic pure and free of I/O, inject time and external services, and avoid static or
  global state, so most behavior can be tested without mocks.

## Reference documents

**Progressive loading:** the rules and principles above are enough for most changes. Read
a reference file only when its trigger applies to the current task, and only that file.
Never read all of them up front. Read each one at most once per task.

| Read this file | Only when the task involves |
|----------------|-----------------------------|
| [references/clean-architecture.md](references/clean-architecture.md) | Creating or changing architectural boundaries: new modules/layers, moving code between layers, dependency direction, DI wiring, domain or database design |
| [references/solid-principles.md](references/solid-principles.md) | Designing or refactoring class/module responsibilities, interfaces or dependencies |
| [references/cqrs.md](references/cqrs.md) | Command/query separation: the project uses commands/queries/handlers, or someone proposes adding them |
| [references/design-patterns.md](references/design-patterns.md) | Introducing, or judging, Strategy, Factory, Adapter, Decorator, Observer, Specification, Mediator, Repository or Unit of Work |
| [references/testing-strategy.md](references/testing-strategy.md) | Writing or modifying tests, choosing test levels, or code that is hard to test |
| [references/security.md](references/security.md) | Authentication, authorization, sensitive or personal data, secrets, external input, file uploads, server-side URL fetches, raw queries |
| [references/performance.md](references/performance.md) | Investigating or improving performance; new database queries over collections, pagination, caching, async fan-out |
| [references/error-handling.md](references/error-handling.md) | Designing exception types, global handlers, logging, retries, or user-facing error responses |
| [references/clean-code.md](references/clean-code.md) | A substantial amount of new code, or a refactor aimed at readability |
| [references/code-review.md](references/code-review.md) | Reviewing a diff or judging code quality, and when briefing a review subagent |

## Language and framework adaptation

The references are language-neutral. Translate them into the project's idioms: Go favors
small consumer-defined interfaces and explicit error returns; Python favors functions and
modules over class hierarchies; functional codebases use pure functions and composition
instead of OO patterns; framework conventions (Rails, Django, Spring, ASP.NET, NestJS,
React) take precedence over generic layering advice.
