# Skill: Testing

## Requirement

Every code change must include tests. Do not open a PR without them. Tests are not optional.

---

## What to Test

**Unit tests** — test a single function or module in isolation. Mock external dependencies.

**Integration tests** — test how two or more modules work together. Use real implementations where practical.

**Edge cases to always cover:**
- Empty input / null / undefined
- Maximum and minimum boundary values
- Error paths and failure modes
- Concurrent or repeated calls if relevant

---

## Test File Conventions

Place test files alongside the code they test:
```
src/
├── auth/
│   ├── auth.service.js
│   └── auth.service.test.js   ← co-located test
```

Or in a `__tests__` directory mirroring the source tree:
```
__tests__/
└── auth/
    └── auth.service.test.js
```

Follow whatever convention already exists in the repository — do not introduce a second pattern.

---

## Naming

Test names must describe behaviour, not implementation:

```js
// ✅ Good — describes what it does
it('returns 401 when token is expired')
it('throws ValidationError when email is missing')

// ❌ Bad — describes how it does it
it('calls verifyToken and checks exp field')
```

Format: `it('{subject} {condition} {expected outcome}')`

---

## Coverage Targets

- New code: aim for 80%+ line coverage on business logic
- Bug fixes: the failing scenario must have a test that proves it is fixed
- Do not add tests purely to hit a coverage number — a meaningful test at 70% is better than a trivial test at 90%

---

## Running Tests

Before pushing, always run the full test suite:
```bash
npm test          # Node.js
pytest            # Python
go test ./...     # Go
```

If the repository uses docker-compose for testing:
```bash
docker-compose -f docker-compose.test.yml up --build --abort-on-container-exit
```

A failing test suite blocks the PR. Fix the failure — do not skip or comment out tests.

---

## Test Data

- Use factories or fixtures for test data, not production data
- Never hardcode real email addresses, tokens, or user IDs in tests
- Clean up any state created during tests (database rows, files, mock calls)
