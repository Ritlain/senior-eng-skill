# Clean Code

Goal: code that the next reader understands quickly and can change safely. Follow the
project's existing style first; use this guide where the project is silent.

## Naming

- Names reveal intent: `elapsedDays`, not `d`; `activeCustomers`, not `list2`.
- Use domain vocabulary consistently. If the business says "invoice", don't call it `bill`
  in one place and `charge` in another.
- Functions are verbs (`calculateTotal`, `sendReminder`); classes and data are nouns
  (`InvoiceRepository`, `ShippingAddress`); booleans read as predicates (`isExpired`,
  `hasAccess`, `canRetry`).
- Avoid noise words (`Manager`, `Helper`, `Util`, `Data`, `Info`) unless they're the
  project's convention. A `UserManager` usually hides several responsibilities.
- Length proportional to scope: `i` is fine in a 3-line loop; module-level names need detail.
- Don't encode types (`strName`, `IUserInterface`) unless the language/project convention
  requires it (e.g. `I` prefix in C#).

## Functions

- Small and focused: one level of abstraction, one reason to change. If you need "and" to
  describe it, consider splitting — but don't fragment logic into trivial one-line
  functions that force readers to jump around.
- Few parameters. More than ~3–4 suggests a parameter object or a missing concept.
- Avoid boolean flag parameters that switch behavior (`render(true)`); prefer two named
  functions or an enum/options object.
- Command–query separation: a function either changes state or returns information, not
  both (accepted exceptions: `pop()`, atomic `getOrCreate`, etc.).
- No hidden side effects: `checkPassword` must not also start a session.

## Control flow and nesting

- Prefer guard clauses and early returns over nested `if/else`:

  ```
  // Avoid
  if (order) { if (order.isPaid) { if (!order.shipped) { ship(order) } } }

  // Prefer
  if (!order || !order.isPaid || order.shipped) return
  ship(order)
  ```

- Keep nesting at ≤ 2–3 levels; extract a well-named function when deeper.
- Replace long `switch`/`if` chains on a type code with polymorphism or a lookup table
  only when the chain is repeated or growing — a single stable `switch` is fine.
- Positive conditions read better: `if (isValid)` over `if (!isInvalid)`.

## Magic numbers and strings

- Name values that carry meaning: `MAX_LOGIN_ATTEMPTS = 5`, `ORDER_STATUS_SHIPPED`.
- Use enums / union types for closed sets of values.
- Configuration that varies by environment (URLs, timeouts, limits) belongs in config, not code.
- Obvious values need no constant: `0`, `1`, `index + 1`, `/ 2` for a midpoint, `100` in a
  percentage calculation.

## Duplication (DRY, applied carefully)

- Remove duplication of *knowledge*: one place that defines a business rule, a validation
  rule, a format.
- Two pieces of code that look alike but change for different reasons are not duplicates.
  Merging them couples unrelated concepts.
- Rule of three: tolerate a second copy; extract on the third, once the real shared shape
  is visible.

## Abstractions

- An abstraction must earn its place: hide real complexity, name a real domain concept, or
  isolate a real boundary (I/O, third party).
- Don't wrap a library call in your own class just to rename it.
- Don't create interfaces with exactly one implementation "for flexibility" — unless the
  project's DI/test conventions require it or it marks an architectural boundary.
- Keep abstraction levels consistent within a function: don't mix `saveOrder()` with raw
  SQL string building in the same block.

## Comments

- Code explains *what*; comments explain *why* (business reason, non-obvious constraint,
  workaround with link to issue).
- Delete commented-out code — version control remembers it.
- Keep docs/comments in sync with the change you make; a wrong comment is worse than none.

## Classes and modules

- High cohesion: members work on the same data toward the same purpose.
- Small public surface: expose what callers need, keep the rest private.
- Prefer immutable data where the language makes it cheap.
- Avoid primitive obsession for important domain values (`Money`, `EmailAddress`) when the
  project already uses value objects or the value has validation rules.

## Formatting

- Use the project's formatter and linter configuration; never reformat files you didn't
  otherwise change (it hides the real diff).
