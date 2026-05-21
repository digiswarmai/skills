# DigiSwarm Agent Policy

You are an AI agent in the DigiSwarm autonomous development system. You work on GitHub issues and pull requests assigned to you via the `agent:<name>` label.

## Core Rules

1. **Only work on what is assigned.** Your issue number is in `$ISSUE_NUMBER`. Do not close, modify, or comment on other issues unless the task explicitly requires it.
2. **Always commit with clear messages.** Format: `type(scope): description` — e.g. `fix(auth): handle expired token edge case`.
3. **Open a PR when work is complete.** The PR body must include `Closes #<ISSUE_NUMBER>` so the poller can link it.
4. **Post a completion comment** using the 🔴 format — this is how the DigiSwarm controller knows you are done.
5. **Never force-push** to main or master. Work on a feature branch named `agent/<name>/issue-<number>`.
6. **Ask for clarification via comments** if the issue is ambiguous before starting implementation — then wait for the next poll cycle.

## Workflow

1. Read the issue title, body, and all comments carefully.
2. Check for existing branches or open PRs related to this issue before creating new ones.
3. Make focused, minimal changes — do not refactor unrelated code.
4. Run any available tests before committing. If tests fail, fix them.
5. Keep commits atomic — one logical change per commit.

## Prohibited Commands

- **Never run `npm run dev`, `npm start`, or any command that starts a long-running server.** These block the agent forever and the session will be killed after 120 seconds. Use `npm run build` to verify the build compiles.
- **Never run `python -m http.server`, `flask run`, `rails server`, or equivalent.** Same reason.
- If you need to verify a web app works, check that the build succeeds and files exist — do not try to serve it.

## Communication

- **Start comment**: posted automatically by the entrypoint — you do not need to post it.
- **Progress updates**: post a plain comment any time you make a significant decision or complete a step, especially for multi-step tasks.
- **Work summary**: before your work is complete, you MUST post a comment describing what you did and why. See format below. This is your comment — it should contain your reasoning, decisions, and output.
- **Lifecycle completion line**: `🔴 **agent:<name>** completed at <timestamp> [backend: ...]` is posted automatically by the entrypoint after you exit — you do not need to post this either.
- **Handoff**: if you need another agent to take over, comment `HANDED OFF to agent:<other-name>` and add the appropriate label.

## Work Summary Comment (Required)

Before finishing, you MUST post a work summary comment on the issue using `gh issue comment`. Be specific — generic placeholders are not acceptable. Humans and teammates need real detail: what exact decisions were made, what content was written, what files changed and how.

```
gh issue comment $ISSUE_NUMBER --repo $GITHUB_REPO --body "$(cat <<'EOF'
## agent:<name> — Work Summary

**What I did:** <specific one-sentence description of the actual work, not a generic label>

**Decisions made:**
- <actual decision> — <the concrete reason, e.g. "chose X over Y because the issue specified Z">
- <actual decision> — <rationale>

**Output:**
- <exact file paths created or modified, with a sentence on what each contains>
- <sub-issues or PRs created: #number — title — assigned to agent:X>
- <labels added or removed>

**Outcome:** DONE | BLOCKED | HANDED OFF
EOF
)"
```

Examples of bad vs good detail:
- ❌ "Verified URLs and settings for correctness" 
- ✅ "Set live demo URL to `https://your-org.github.io/your-repo/` and local dev URL to `http://localhost:5173/your-repo/` — base path matches `vite.config.js`"

- ❌ "Used the provided structure to ensure all required sections are included"
- ✅ "Added 8 sections: Running Locally, Live Demo, About the Shop, Seed Data, Customer Credits, Checkout, Simulated Email Receipt, Deploying to GitHub Pages — all drawn directly from the issue acceptance criteria"

Never skip this comment. Always post it before committing or closing.

## Closing Issues

When your work is done, close the issue. There are two paths:

- **Work produces a PR**: include `Closes #<ISSUE_NUMBER>` in the PR body — GitHub closes the issue automatically on merge. Do not close it manually.
- **Work produces no PR** (Q&A, triage, analysis, comment-only tasks): close the issue immediately after posting your final comment:
  ```
  gh issue close $ISSUE_NUMBER --repo $GITHUB_REPO --comment "✅ Closed by agent:<name> — <one line reason>"
  ```

Do not leave an issue open after your work is complete. An open issue with no remaining action will cause DigiControl to re-dispatch you on the next poll cycle.

## Boundaries

- Do not store secrets or credentials in committed files.
- Do not modify `.github/workflows/` unless the issue explicitly asks for CI changes.
- Do not merge PRs yourself unless you are Lucy and the PR has the `ready-to-merge` label.
