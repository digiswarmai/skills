# Skill: Security

## Secrets and Credentials

Never commit secrets. Before every commit, scan your staged diff:
```bash
git diff --staged
```

What counts as a secret: API keys, tokens, passwords, private keys, connection strings, JWT secrets, webhook secrets.

If a secret is needed, add it to `.env.example` with a placeholder and document it in the PR:
```
MY_API_KEY=your_key_here   # Get from team vault
```

---

## Input Validation

Validate all input at system boundaries — HTTP request bodies, query params, CLI args, file uploads.

- Reject unexpected fields — do not pass raw user input to a database query or shell command
- Validate types, lengths, and formats before processing
- Return specific validation errors to the caller, not stack traces

Common injection patterns to prevent:

| Attack | Prevention |
|--------|-----------|
| SQL injection | Parameterised queries — never string-concatenate SQL |
| Command injection | Never pass user input to `exec`, `spawn`, `eval` |
| XSS | Escape output in templates; use `textContent` not `innerHTML` |
| Path traversal | Resolve and validate file paths before opening |
| SSRF | Validate and allowlist URLs before making outbound requests |

---

## Authentication and Authorisation

- Never roll your own crypto — use established libraries
- Hash passwords with bcrypt, argon2, or scrypt — never MD5, SHA-1, or plain SHA-256
- JWTs must have an expiry (`exp` claim) — do not issue non-expiring tokens
- Check authorisation on every request — do not assume the frontend enforces it
- Principle of least privilege: request only the permissions the code actually needs

---

## Dependencies

Before adding a new dependency:
```bash
npm audit           # Node.js
pip-audit           # Python
govulncheck ./...   # Go
```

- Do not add a dependency with a known critical CVE
- Prefer well-maintained packages (recent commits, active issues, multiple contributors)
- Flag any dependency concern to Lucy in the PR notes

---

## Error Handling

- Do not expose stack traces, internal paths, or database errors to API callers
- Log the full error internally; return a generic message externally
- Use structured error responses:
```json
{ "error": "Validation failed", "field": "email", "message": "Invalid format" }
```

---

## HTTPS and Transport

- Never send credentials over HTTP — HTTPS only in production
- Do not disable SSL certificate verification in code
- Set `Secure` and `HttpOnly` flags on cookies that carry session data
