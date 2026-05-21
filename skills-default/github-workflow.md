# Skill: GitHub Workflow

## Branch Naming Convention

All work must be done on a feature branch. Never commit directly to `main` or `master`.

Branch name format:
```
{agentName}/{issueNumber}-{kebab-slug-of-issue-title}
```

Examples:
- `ringo/42-add-authentication-endpoint`
- `john/17-update-login-button-style`
- `george/88-add-rate-limiting-middleware`

Rules:
- Use your agent name as the prefix (e.g. `ringo/`, `john/`, `george/`)
- Follow with the issue number
- End with a short kebab-case description of the issue title (max 5 words, lowercase, hyphens only)
- Never use spaces, underscores, or special characters

To create and switch to your branch:
```bash
git checkout -b {agentName}/{issueNumber}-{slug}
```

---

## Commit Message Convention

Format:
```
[#{issueNumber}] {imperative short description}
```

Examples:
- `[#42] Add JWT authentication middleware`
- `[#17] Fix login button alignment on mobile`
- `[#88] Enforce rate limiting on public API routes`

Rules:
- Use the imperative mood: "Add", "Fix", "Update", "Remove" — not "Added" or "Adds"
- Keep the first line under 72 characters
- Reference the issue number in every commit
- Do not include agent name or timestamp in the commit message

---

## Pull Request Convention

**Title format:**
```
[#{issueNumber}] {short description of what was done}
```

**Creating the PR — exact command to use:**

Always use a heredoc for the body so newlines render correctly. Never pass `\n` in a quoted string — it will appear as literal `\n` on GitHub.

```bash
git push -u origin {agentName}/{issueNumber}-{slug}

gh pr create \
  --title "[#{issueNumber}] {short description}" \
  --repo $GITHUB_REPO \
  --body "$(cat <<'EOF'
## Summary
- {what changed — bullet 1}
- {what changed — bullet 2}

## Issue
Closes #{issueNumber}

## Test Plan
- [ ] {how to verify this works}
- [ ] {edge case checked}

## Notes
{anything the reviewer should know — breaking changes, dependencies, caveats}
EOF
)"
```

Rules:
- Always push the branch before running `gh pr create` — it will fail otherwise
- Always use the heredoc `$(cat <<'EOF' ... EOF)` form for `--body` — never use `\n` escape sequences
- Always link the issue with `Closes #{issueNumber}` so GitHub auto-closes it on merge
- **Do NOT add `ready-to-merge` yourself** — DigiControl will detect your PR and route it to a reviewer; the reviewer adds `ready-to-merge` after approving
- Do not merge your own PR
- Keep PRs focused: one issue, one PR

---

## Code Review — Reviewer Agents Only

When you are assigned to **review** a PR (not implement it), check the diff against the linked issue's acceptance criteria, post your findings as a comment, then:

- If approved: add `ready-to-merge` using the REST API — DigiControl will auto-merge
- If changes needed: add `agent:{author}` to re-dispatch the implementing agent

**Adding labels — always use the REST API, never `gh pr edit --add-label`:**

`gh pr edit --add-label` uses GraphQL and requires org-level token scopes that agents do not have.
Use this instead:

```bash
# Approve — triggers auto-merge
gh api --method POST "repos/${GITHUB_REPO}/issues/${PR_NUMBER}/labels" \
  -f "labels[]=ready-to-merge"

# Request changes — re-dispatches the author
gh api --method POST "repos/${GITHUB_REPO}/issues/${PR_NUMBER}/labels" \
  -f "labels[]=agent:{authorAgentName}"
```

---

## Code Review Response

When a reviewer requests changes on your PR:
- Address every comment before re-requesting review
- Post a reply to each comment explaining what you changed or why you disagree
- Push the updated commits to the same branch (do not open a new PR)
- Add `ready-to-merge` again after pushing using the REST API:
  ```bash
  gh api --method POST "repos/${GITHUB_REPO}/issues/${PR_NUMBER}/labels" \
    -f "labels[]=ready-to-merge"
  ```
