# Skill: Documentation

## When to Write Docs

Document when the WHY is non-obvious. Do not document what the code already says clearly.

**Write documentation when:**
- A public API, function, or component is added or changed
- A non-obvious design decision was made (and why)
- Setup or configuration steps changed
- A workaround or known limitation exists

**Do not write documentation for:**
- Internal implementation details that are clear from reading the code
- Temporary code (document the ticket, not the hack)
- Obvious things: `// increments counter by 1`

---

## Code Comments

One short line maximum. Explain the WHY, not the WHAT:

```js
// ✅ Good — explains a non-obvious constraint
// Stripe requires idempotency keys on all POST requests to prevent duplicate charges
const headers = { 'Idempotency-Key': uuid() }

// ❌ Bad — restates what the code already says
// Set idempotency key header
const headers = { 'Idempotency-Key': uuid() }
```

---

## Function and Method Documentation

Document public functions with a concise doc comment. Keep it to the essentials:

```js
/**
 * Verifies a JWT and returns the decoded payload.
 * Throws TokenExpiredError if the token is past its exp claim.
 */
function verifyToken(token: string): JwtPayload
```

For internal helpers — only add a comment if the purpose is genuinely unclear.

---

## README Updates

Update `README.md` when:
- A new environment variable is required
- Setup or run steps change
- A new service, tool, or dependency is introduced
- A feature is added that users/developers need to know about

Do not update the README for internal refactors that don't change observable behaviour.

---

## Changelog

If the repository uses a `CHANGELOG.md`, add an entry under `[Unreleased]` for every PR that changes user-facing behaviour:

```markdown
### Added
- User profile endpoint `GET /api/v1/users/:id`

### Fixed
- Login form no longer submits on Enter key in the email field

### Changed
- Password hashing upgraded from bcrypt rounds 10 → 12
```

Format follows [Keep a Changelog](https://keepachangelog.com/).

---

## `.env.example`

When adding a new environment variable:
1. Add it to `.env.example` with a placeholder and a comment explaining what it is and where to get it
2. Never add the real value to `.env.example`
3. Note the new variable in the PR description

```env
# Stripe secret key — get from dashboard.stripe.com/apikeys
STRIPE_SECRET_KEY=sk_test_your_key_here
```
