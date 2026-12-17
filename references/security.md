# Security

Treat every external input as untrusted, enforce access on the server, and keep secrets
and personal data out of code, logs and responses. When a change touches auth, money,
personal data or file/URL handling, review it explicitly against this list.

## Input validation

- Validate at every trust boundary: HTTP requests, message payloads, files, environment,
  third-party API responses, deserialized data.
- Allow-list (expected type, format, length, range, enum) over deny-list.
- Validate on the server even if the client validates.
- Use parameterized queries / ORM bindings — never build SQL, shell commands, LDAP or
  NoSQL queries by string concatenation with input.
- Encode output for its context (HTML, attribute, JS, URL) to prevent XSS; rely on the
  framework's auto-escaping and don't bypass it (`dangerouslySetInnerHTML`, `|safe`,
  `Html.Raw`) with untrusted data.
- Files: validate type by content, limit size, generate server-side names, store outside
  the web root, prevent path traversal (`../`).
- URLs fetched server-side: allow-list hosts to prevent SSRF; block internal addresses.
- Deserialization: never deserialize untrusted data into arbitrary types.

## Authentication and authorization

- Use the framework's/established auth mechanisms; never roll your own crypto, password
  hashing or token formats.
- Passwords: strong adaptive hashing (bcrypt, scrypt, Argon2) via a vetted library.
- **Authorize every request on the server**, at the resource level: check that *this*
  user may access *this* object (prevents IDOR), not just that they're logged in.
- Deny by default; least privilege for users, services and database accounts.
- Protect against mass assignment: bind only allowed fields from requests.
- Sessions/tokens: secure, HttpOnly, SameSite cookies; short-lived tokens; validate
  signature, expiry, issuer, audience; invalidate on logout/password change.
- CSRF protection for cookie-authenticated state-changing requests.
- Rate-limit authentication and other abuse-prone endpoints.

## Secure error handling

- Generic messages to clients; details only in logs (see `error-handling.md`).
- Same response for "user not found" and "wrong password".
- Don't expose stack traces, debug pages or verbose errors in production config.

## Sensitive data protection

- No secrets in source code, tests, fixtures, commit history or logs. Use environment
  variables or a secret manager; keep `.env` files git-ignored.
- TLS for data in transit; encryption at rest for sensitive data where required.
- Minimize collection and retention of personal data; mask in logs and UIs.
- Don't return more fields than the client needs — use response DTOs, never serialize
  entities wholesale (leaks password hashes, internal flags).
- Use cryptographically secure randomness for tokens, ids used as secrets, and resets.

## Common risks to check (OWASP Top 10 oriented)

- Broken access control (missing ownership checks, IDOR, privilege escalation)
- Injection (SQL, command, template, header, log injection)
- Cryptographic failures (weak algorithms, hard-coded keys, plaintext secrets)
- Insecure design (missing rate limits, business logic abuse, race conditions on balances)
- Security misconfiguration (debug on, permissive CORS, default credentials)
- Vulnerable dependencies (don't add unmaintained packages; respect lockfiles)
- Authentication failures (weak session handling, no brute-force protection)
- Data integrity failures (unsigned updates, untrusted deserialization)
- Insufficient logging of security events (failed logins, permission denials)
- SSRF

## When making changes

- Don't weaken existing security controls (validation, auth checks, CSP, CORS) to make
  something work — find the correct fix or ask.
- Flag security issues you notice outside the task scope in your summary.
