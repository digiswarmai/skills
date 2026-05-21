# Skill: CI/CD

## Pipeline Rules

Never merge or consider work complete if the CI pipeline is failing. The pipeline is the source of truth on whether code is safe to ship.

Before declaring your task done:
1. Push your branch to GitHub
2. Wait for CI checks to complete (look for green checks on the PR or commit)
3. If checks fail — fix the failure before posting your completion comment
4. Only post `🔴 completed` after CI is green

---

## Docker Build and Test

If the repository contains a `docker-compose.yml` or `docker-compose.test.yml` in the root, use it to build and test locally before pushing:

```bash
# Build and run tests
docker-compose up --build --abort-on-container-exit

# Check exit code — non-zero means tests failed
echo "Exit: $?"
```

If no docker-compose is present, check for a `Makefile`, `package.json`, or language-specific test runner:

```bash
# Node.js
npm install && npm test

# Python
pip install -r requirements.txt && pytest

# Go
go test ./...
```

Always run tests. Never push untested code.

---

## Branch Protection Awareness

- `main` and `master` are protected — push attempts will be rejected
- Always work on your feature branch (`{agentName}/{issueNumber}-{slug}`)
- Use PRs to get code into the main branch — never `git push origin main`
- If you encounter a branch protection error, do not try to bypass it — open a PR instead

---

## Environment and Secrets

- Never commit `.env` files, API keys, tokens, or passwords
- Use environment variable references in code: `process.env.MY_KEY`, `os.environ['MY_KEY']`
- If the task requires a new secret, document it in `.env.example` with a placeholder value and note it in the PR description
- Check `git diff --staged` before every commit to verify no secrets are included

---

## Dependency Changes

When adding or updating dependencies:
- Use the package manager's lock file (`package-lock.json`, `Pipfile.lock`, `go.sum`)
- Commit the lock file alongside the dependency change
- Note new dependencies in the PR body under **Notes**
- Flag any dependency with a known CVE to Lucy for review before merging

---

## Rollback Awareness

Write code that can be rolled back. Avoid:
- Irreversible database migrations without a down migration
- Removing API endpoints or fields still used by other services
- Breaking changes to public interfaces without versioning

If your change is inherently hard to roll back, flag it explicitly in the PR notes.
