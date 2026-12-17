# Code Review Standards

This is the **checklist of engineering standards** a review checks a diff against. The
review *process* is owned by Superpowers: `superpowers:requesting-code-review` (when to
review, dispatching the reviewer, the Critical / Important / Minor report format and
merge verdict) and `superpowers:receiving-code-review` (evaluating feedback). When
dispatching a reviewer, include this checklist in its requirements, or tell it to read
`~/.claude/skills/senior-engineering/references/code-review.md`.

Read the full diff and the surrounding code, not just the changed lines. Don't drown real
problems in style nitpicks the formatter or linter should handle.

## Severity mapping (Superpowers format)

- **Critical:** bugs, broken existing behavior, security holes, data-loss risk.
- **Important:** architecture violations (wrong layer, inverted dependency, new cycle),
  swallowed errors, N+1 or unbounded queries, missing tests for new behavior,
  unjustified abstractions, patterns or CQRS that add real complexity.
- **Minor:** naming, small duplication, comments, readability polish.

## Checklist (most important first)

### 1. Correctness and behavior
- Does it do what the requirement asks — no more, no less?
- Edge cases: null/empty, boundaries, error paths, concurrency, time zones.
- Is existing business behavior preserved unless the change was authorized?
- Any unrelated changes or reformatting mixed in? Remove them.

### 2. Security
- Untrusted input validated? Queries parameterized? Output encoded?
- Authorization enforced on the server for the specific resource?
- Secrets, tokens or personal data in code, logs, errors or responses?
- See `security.md`.

### 3. Architectural consistency
- Does it follow the project's existing layering, conventions and patterns?
- Dependencies point in the right direction? No new circular dependencies?
- Business logic in the right layer (not in controllers, views or repositories)?
- See `clean-architecture.md`.

### 4. Error handling
- No swallowed exceptions; errors carry context; resources cleaned up.
- User-facing vs technical errors separated. See `error-handling.md`.

### 5. Performance
- N+1 queries, unbounded queries/collections, missing pagination.
- Blocking calls in async code, unbounded concurrency.
- Obvious algorithmic problems on large inputs. See `performance.md`.

### 6. Tests and testability
- New behavior covered at the right level? Bug fix has a regression test?
- Edge cases and error paths tested?
- Is the new code testable without heavy mocking? If not, is the design too coupled?
  See `testing-strategy.md` (test quality rules: `superpowers:test-driven-development`).

### 7. Design quality
- SOLID violations that cause real pain (god classes, fat interfaces, concrete vendor
  dependencies in domain code). See `solid-principles.md`.
- Duplication of business knowledge.
- **Unnecessary abstractions:** single-use interfaces, factories for trivial objects,
  patterns without a problem, CQRS on simple CRUD, speculative configuration options.
  Removing indirection is a valid review outcome.

### 8. Maintainability and readability
- Clear names, small focused functions, shallow nesting, no magic values.
- Dead code, commented-out code, debug prints, TODOs without context removed.
- Comments explain *why*; docs updated where behavior changed.
- See `clean-code.md`.

## Diff hygiene (quick pass before requesting review)

- [ ] No unrelated changes, no accidental reformatting
- [ ] No debug code, leftover logs, or commented-out code
- [ ] No secrets or credentials added
- [ ] Public API / schema / config changes are intentional and documented
- [ ] Migrations are reversible, or the irreversibility is called out

(Running tests, build and lint, and proving they pass, is
`superpowers:verification-before-completion`.)

## Judging findings

- Don't demand changes that only reflect personal taste when the code follows project
  conventions; distinguish facts from preferences.
- "Remove this abstraction" is a valid finding. Simpler is a legitimate review outcome.
