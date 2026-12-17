# Error Handling

Errors should be impossible to ignore, easy to diagnose, and safe to show. Follow the
project's existing mechanism (exceptions, `Result`/`Either`, Go error returns) rather than
introducing a new one.

## Meaningful errors

- Use specific error types for distinct conditions callers may handle differently:
  `OrderNotFound`, `InsufficientStock`, `PaymentDeclined` — not a generic `Exception("error")`.
- Messages say what failed and with which identifiers: `"Order 4821 not found"`, not
  `"Something went wrong"`. Never include secrets or sensitive data in messages.
- Preserve the cause when wrapping (`cause`, `inner exception`, `%w`, `raise ... from`).
- Separate **expected business outcomes** (validation failure, not found, conflict) from
  **unexpected technical failures** (DB down, null reference, bug). Expected outcomes may
  use result types or domain errors; technical failures propagate to the global handler.

## Fail fast

- Validate inputs and preconditions at the boundary and reject immediately.
- Fail at startup on missing or invalid configuration rather than at first use.
- Use assertions/guards for invariants that indicate programming errors.
- Make invalid state unrepresentable where cheap: a value object (`EmailAddress`,
  `Money`) that validates in its constructor removes repeated checks downstream.
- When fixing a bug caused by bad data, follow the defense-in-depth guidance in
  `superpowers:systematic-debugging`: validate along every layer that data passes
  through, so the bug becomes structurally impossible.

## Never swallow errors

- No empty `catch` blocks. No `catch (e) { log(e) }` that then continues as if nothing
  happened, unless continuing is genuinely correct — and then comment why.
- Catch only what you can handle meaningfully (retry, fallback, translate, add context).
  Otherwise let it propagate.
- Don't catch broad base types (`Exception`, `Throwable`, bare `except:`) except at top-
  level boundaries.
- Don't use exceptions for normal control flow.
- Clean up resources reliably (`finally`, `using`, `with`, `defer`, try-with-resources).

## Global exception handling

- One central handler per entry point (HTTP middleware, message consumer wrapper, job
  runner, CLI main) that:
  - maps known error types to proper responses (400/404/409/422 etc.),
  - maps unknown errors to a generic 500 response,
  - logs once with full context and a correlation/request id.
- Use the project's standard error response format (e.g. RFC 7807 Problem Details).

## Technical vs user-facing errors

- Users see: a clear, actionable, non-technical message, and a correlation id for support.
- Users never see: stack traces, SQL, internal paths, hostnames, library versions, or
  whether a username exists (for auth flows).
- Logs contain the technical detail; responses don't.

## Logging strategy

- Use the project's logger, with structured logging (key-value fields) where available.
- Levels: `ERROR` for failures needing attention, `WARN` for recoverable anomalies,
  `INFO` for significant business events, `DEBUG` for diagnostic detail.
- Log an error **once**, where it's handled — not at every layer it passes through
  (rethrow-and-log causes duplicate noise).
- Include context: operation, relevant ids, correlation id. Exclude: passwords, tokens,
  keys, full card numbers, personal data beyond what's necessary (mask or hash).
- Don't log in tight loops without rate limiting.

## Retries and resilience

- Retry only transient, idempotent operations, with backoff and a limit.
- Set timeouts on all network calls.
- Make partial failures explicit (what succeeded, what didn't) for batch operations.
