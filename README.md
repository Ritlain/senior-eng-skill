# senior-engineering — a Claude Code skill

Senior-level engineering standards for [Claude Code](https://claude.com/claude-code):
architecture, Clean Code, SOLID, Clean Architecture, CQRS, dependency injection, design
patterns, error handling, security, performance and testability, with a strong bias
toward the simplest maintainable solution and the existing project's conventions.

It defines **what good code looks like**. It's designed to work alongside the
[Superpowers](https://github.com/obra/superpowers) plugin, which defines **how the work
proceeds** (brainstorming, plans, TDD, debugging, code review, verification). It also
works on its own.

## What's inside

```
SKILL.md                  activation scope, core rules, principles, reference loading map
references/
  clean-code.md           naming, functions, nesting, magic values, comments
  solid-principles.md     each principle: when to apply, when not to
  clean-architecture.md   layers, dependency rule, DI, cycles, boundaries
  cqrs.md                 when CQRS is (and isn't) justified, commands, queries, handlers
  design-patterns.md      Strategy, Factory, Adapter, Decorator, Observer, Specification,
                          Mediator, Repository, Unit of Work: problem, use, avoid
  testing-strategy.md     test levels, mocking vs architecture, designing for testability
  error-handling.md       meaningful errors, global handlers, logging, user-facing errors
  security.md             input validation, authN/authZ, secrets, OWASP-oriented checks
  performance.md          queries, N+1, pagination, async, caching, premature optimization
  code-review.md          standards checklist and severity mapping for reviewers
claude-md-snippet.md      optional always-on activation rules for ~/.claude/CLAUDE.md
```

Reference files are loaded progressively: Claude reads only the file whose trigger matches
the current task, so simple changes don't pay for the whole library.

## Install

Clone it into your global skills folder:

```bash
git clone https://github.com/Ritlain/senior-eng-skill.git ~/.claude/skills/senior-engineering
```

On Windows (PowerShell):

```powershell
git clone https://github.com/Ritlain/senior-eng-skill.git "$HOME\.claude\skills\senior-engineering"
```

Then, recommended: append the contents of `claude-md-snippet.md` to `~/.claude/CLAUDE.md`
(create it if it doesn't exist). Skill descriptions alone let Claude *choose* the skill;
the snippet makes the activation rules always-on and resolves precedence with Superpowers.

Start a new Claude Code session. The skill is invoked automatically for relevant work, or
manually with `/senior-engineering`.

## Activation

- **Used for:** writing or changing application code, features, refactors, bug fixes,
  tests, code review, architecture / database / domain design, security or performance
  work, and architecture or code-quality analysis.
- **Not used for:** explaining code or concepts, general or git questions, documentation
  explanations, non-programming conversation.

## Update

```bash
cd ~/.claude/skills/senior-engineering && git pull
```
