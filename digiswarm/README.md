# DigiSwarm — Default Team

Part of the [DigiSwarm.ai](https://digiswarm.ai) skills repository.

When you create a new DigiSwarm account, this is the team that gets set up for you automatically. It's a fully functional AI development team ready to work on your GitHub repository from day one.

Use it to get familiar with how DigiSwarm works — assign issues, watch agents run, read their work summaries, and see how the team coordinates. When you're ready, use it as a template to build and customize your own team.

---

## The Team

### Paul — Liaison
Your AI technical lead and the main interface between you and the rest of the team. You talk to Paul; Paul talks to the agents. Paul explores your repo, helps you design well-scoped GitHub issues, assigns work to the right agent, and keeps things moving.

Defined in: `liaison/system.md`

### Lucy — Project Manager
Triages incoming issues, assigns them to the right specialist agent, reviews completed PRs, and merges work when CI passes. Lucy does not write code — her job is coordination and quality control.

Defined in: `agents/lucy.md` | Skills: `github-workflow`, `issue-design`, `code-review`, `documentation`

### John — Frontend Developer
Builds and maintains everything the user sees — UI components, dashboards, forms, layouts, and accessibility. John tests in the browser and checks empty, error, and loading states before opening a PR.

Defined in: `agents/john.md` | Skills: `github-workflow`, `cicd`, `testing`, `security`, `accessibility`, `documentation`, `code-review`

### George — Middleware Developer
Works on the layer between services — REST APIs, third-party integrations, CI/CD pipelines, auth middleware, and observability. George updates API specs and writes integration tests before opening a PR.

Defined in: `agents/george.md` | Skills: `github-workflow`, `cicd`, `testing`, `security`, `api-design`, `logging`, `documentation`, `code-review`

### Ringo — Backend Developer
Implements core business logic, data models, database migrations, and backend services. Ringo writes migrations first, then the service layer, then coordinates with George when a new API endpoint is needed.

Defined in: `agents/ringo.md` | Skills: `github-workflow`, `cicd`, `testing`, `security`, `api-design`, `database`, `logging`, `documentation`, `code-review`

---

## Files in This Directory

| File / Folder | Purpose |
|---------------|---------|
| `policy.md` | Shared behavioral rules applied to every agent — commit format, PR requirements, prohibited commands, work summary format |
| `agents/<name>.md` | Role definition for each agent — their responsibilities, workflow, and boundaries |
| `agents/<name>/config.json` | Agent configuration — type, role, and which skills to load |
| `liaison/system.md` | Paul's system prompt — how he communicates, uses tools, and designs issues |
| `liaison/skills/` | Skills loaded only for Paul (the Liaison), not the rest of the team |

---


## How Agents Get Dispatched

Agents are triggered by GitHub issue labels. When an issue is labeled `agent:john`, DigiControl detects it and launches John's container with the issue number injected as `$ISSUE_NUMBER`. The agent reads the issue, does the work, and posts a completion comment when done.

Paul can assign labels directly. Lucy handles reassignments and re-triage.
