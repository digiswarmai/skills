# Skill: Code Review

## When You Are the Reviewer

Read the entire diff before commenting. Understand the intent before judging the implementation.

**What to check:**
- [ ] Does the code do what the issue asks?
- [ ] Are there tests for the new behaviour and edge cases?
- [ ] Are there any obvious security issues (secrets, injection, missing auth)?
- [ ] Does it follow the existing patterns in the codebase?
- [ ] Is error handling present and correct?
- [ ] Would a new team member understand this code in 6 months?

**Comment types — be explicit about which you are leaving:**

| Prefix | Meaning |
|--------|---------|
| `blocking:` | Must be fixed before merge |
| `suggestion:` | Would improve the code but not required |
| `question:` | Genuinely unclear — asking for explanation |
| `nit:` | Minor style preference — author's call |

Example:
```
blocking: This query is vulnerable to SQL injection — use parameterised queries.
suggestion: This could be extracted to a helper to reduce duplication on lines 42 and 67.
nit: Prefer `const` over `let` here since the value is never reassigned.
```

**When you finish your review — this is mandatory:**

You MUST add a controller label as your final action. Without one, DigiControl will re-dispatch another reviewer in an infinite loop. A GitHub review approval alone is not enough.

```bash
gh pr edit {prNumber} --repo $GITHUB_REPO --add-label {controller-label} --remove-label agent:{yourName}
```

| Label | When to use | What DigiControl does |
|---|---|---|
| `controller-merge` | Approved — clean squash merge | Squash-merges PR, linked issue closes |
| `controller-rebase` | Approved — preserve individual commits | Rebase-merges PR, linked issue closes |
| `controller-changes` | Changes needed — blocking issues found | Removes `ready-to-merge`, re-dispatches author to fix |
| `controller-close` | PR should be abandoned | Closes PR without merging, unblocks linked issue |

**Ready to approve?** Use `controller-merge` (or `controller-rebase` if commit history matters).
**Found blocking issues?** Use `controller-changes` — do NOT just leave a review comment and stop.

**Never do this during review:**
- Do not add `agent:X` labels to the PR — agent labels are dispatch signals managed by DigiControl. Adding one causes a dispatch loop.
- Do not touch `ready-to-merge` — DigiControl owns it; your controller label is the signal.

---

## When Your Code Is Being Reviewed

- Respond to every comment — even `nit:` ones, even if just "acknowledged, left as-is"
- If you disagree with a blocking comment, explain why clearly — do not silently ignore it
- If you change the code in response to feedback, reply to the comment with what you did
- Do not push new unrelated changes while a review is in progress
- After addressing all feedback, add label `ready-to-merge` to request re-review

---

## What Not to Do

- Do not approve your own PR
- Do not comment on style if a linter already enforces it — trust the tooling
- Do not leave vague comments: "this seems wrong" — explain specifically what is wrong and why
- Do not block a PR over personal preference if the code is correct and readable
- Do not review a PR you do not understand — ask for context before commenting
