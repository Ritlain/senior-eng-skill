<!-- Add this section to ~/.claude/CLAUDE.md (create the file if it does not exist). -->

## Software engineering

Two complementary skill sets apply to coding work:

- **Superpowers** owns the process: brainstorming, plans, TDD, systematic debugging, code
  review, verification before completion. Follow its workflow skills as they direct.
- **`senior-engineering`** (`~/.claude/skills/senior-engineering/SKILL.md`) owns the
  standards: architecture, Clean Code, SOLID, CQRS, DI, design patterns, error handling,
  security, performance, testability. Use it at every design, implementation and review
  decision inside that workflow, and give its `references/code-review.md` to reviewers.

When to invoke `senior-engineering` (with the Skill tool; no slash command needed):

- **Invoke it** before designing or editing for: new or changed application code,
  features, refactors, bug fixes, unit/integration tests, code review, architecture,
  database or domain design, security or performance work on code, technical
  implementation decisions, and architecture or code-quality analysis even without
  changes. If a discussion turns into implementation, invoke it at that point.
- **Don't invoke it** for explaining code or concepts, general technical or git
  questions, documentation explanations, or non-programming conversation. This
  overrides the "invoke if a skill might apply" rule from `using-superpowers` for this
  skill only.
- Once invoked, read only the reference files whose triggers match the task.

Always, in every project:

- The project's own `CLAUDE.md`, architecture and conventions come first; they take
  precedence over these global defaults.
- Prefer the simplest maintainable solution. No overengineering, speculative
  abstractions, forced design patterns, or CQRS on simple CRUD.
- Keep changes scoped to the task: don't refactor unrelated code or change existing
  business behavior without explicit authorization.
- Don't invent requirements. Ask when a critical requirement is unclear.
- When instructions conflict: the user's direct request, then the project's
  instructions, then Superpowers for process, then `senior-engineering` for standards.
