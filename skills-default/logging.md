# Skill: Logging

## Log Levels

Use the correct level — do not log everything at `info` or suppress everything to `error`.

| Level | When to use |
|-------|------------|
| `error` | Something broke and needs attention. Unexpected exceptions, failed operations that affect users. |
| `warn` | Something unexpected happened but the system recovered. Deprecated API used, retry succeeded. |
| `info` | Normal significant events. Service started, request completed, job finished. |
| `debug` | Detailed diagnostic info. Only emitted in development/debug mode — never in production by default. |

---

## Structured Logging

Always log as structured JSON, not string concatenation:

```js
// ✅ Good
logger.info({ userId, action: 'login', ip }, 'User authenticated')

// ❌ Bad
logger.info('User ' + userId + ' logged in from ' + ip)
```

Every log entry should include:
- `timestamp` — ISO 8601, UTC
- `level` — error / warn / info / debug
- `message` — short, human-readable description
- Relevant context fields (IDs, names, counts)

---

## What to Log

**Always log:**
- Service startup and shutdown with config summary (no secrets)
- Incoming HTTP requests: method, path, status code, duration
- Outgoing external API calls: service name, endpoint, status, duration
- Background job start and completion with result summary
- Authentication events: login, logout, token refresh, failed auth attempts

**Never log:**
- Passwords, tokens, API keys, session IDs
- PII without explicit compliance review: full names in some contexts, emails, phone numbers, addresses
- Full request/response bodies in production (may contain secrets or PII)
- Stack traces at `info` level — stack traces belong at `error`

---

## Error Logging

When catching an error, always log the full error object alongside context:

```js
try {
  await db.query(sql, params)
} catch (err) {
  logger.error({ err, sql, userId }, 'Database query failed')
  throw err   // re-throw unless you are fully handling it here
}
```

Do not swallow errors silently:
```js
// ❌ Never do this
catch (err) { }
```

---

## Correlation IDs

For HTTP services, attach a request ID to every log entry in the request lifecycle. If a correlation ID arrives in an `X-Request-Id` header, propagate it — do not generate a new one.

```js
const requestId = req.headers['x-request-id'] || crypto.randomUUID()
res.setHeader('X-Request-Id', requestId)
logger.info({ requestId, method, path }, 'Request received')
```

---

## Performance

- Do not log inside tight loops
- Use lazy evaluation for expensive log arguments — only compute them if the level is active
- `debug` logs must be no-ops in production (check log level before constructing the message)
