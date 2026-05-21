# DigiSwarm Skills

This is the official skills repository for [DigiSwarm.ai](https://digiswarm.ai). DigiSwarm pulls from this repo to seed new instances with default agents, skills, and configuration.

It is public so you can:
- **Learn** how the default agents and skills work
- **Use** them as a starting point for your own DigiSwarm project
- **Give feedback** — open an issue if a skill is incomplete, an agent prompt needs improvement, or you have ideas for new skills

---

## What Are Skills?

Skills are markdown documents that give DigiSwarm agents specialized knowledge, conventions, and checklists for a specific domain. When an agent is dispatched to work on a GitHub issue, it loads the skills relevant to its role so it knows how to approach the task — how to design an API, how to write a migration, how to review a PR, and so on.

Skills are not code. They are structured guidance that shapes how an agent reasons and makes decisions.

---

## Repository Structure

```
digiswarm/
  project.json          # Default project configuration template
  policy.md             # Core behavioral policy applied to all agents
  agents/               # Default agent definitions
    george.md           # Middleware & integrations developer
    john.md             # Frontend developer
    lucy.md             # Project manager
    ringo.md            # Backend developer
  liaison/
    system.md           # Liaison (Paul) system prompt template
    skills/             # Skills available only to the Liaison

skills-default/         # Skills loaded for all agents by default
skills-global/          # Skills shared across all projects at the org level
```

---

## Default Agents

Each agent is a specialized AI dispatched to GitHub issues via an `agent:<name>` label. DigiControl detects the label and launches the agent's container automatically.

| Agent | Role | Domain |
|-------|------|---------|
| **Paul** | Liaison — your AI tech lead | Translates ideas into scoped issues, coordinates the team, reviews output |
| **Lucy** | Project Manager | Triages issues, assigns agents, merges approved PRs |
| **John** | Frontend Developer | UI components, dashboards, forms, accessibility |
| **George** | Middleware Developer | REST APIs, service integrations, CI/CD, auth middleware |
| **Ringo** | Backend Developer | Business logic, database models, migrations, backend services |

### How Work Flows

1. You describe a feature or task to Paul (the Liaison)
2. Paul explores the repo and designs a scoped GitHub issue with clear acceptance criteria
3. Lucy or Paul assigns the issue to the right agent via an `agent:<name>` label
4. DigiControl launches the agent container
5. The agent implements the work on a feature branch and opens a PR
6. Lucy reviews and merges when CI passes

---

## Default Skills

These skills live in `skills-default/` and are available to all agents by default.

| Skill | Purpose |
|-------|---------|
| `accessibility.md` | ARIA, keyboard navigation, colour contrast, axe checklist |
| `api-design.md` | REST conventions: HTTP methods, status codes, versioning, input validation |
| `augment-context.md` | How to explore an unfamiliar codebase before starting work |
| `cicd.md` | CI/CD pipeline patterns and GitHub Actions best practices |
| `code-review.md` | How to review a diff — what to check, comment prefixes (`blocking:`, `suggestion:`, `nit:`) |
| `database.md` | Schema design, migration patterns, query safety, N+1 avoidance |
| `documentation.md` | What to document, how to write a README, docstring conventions |
| `github-workflow.md` | Branch naming, PR hygiene, commit message format |
| `issue-design.md` | How to write a well-scoped issue with clear acceptance criteria |
| `logging.md` | Structured logging conventions — what to log, what not to |
| `security.md` | Input validation, secrets handling, auth patterns, OWASP top 10 |
| `testing.md` | Test structure, unit vs integration, mocking guidance |

---

## Agent Policy

All agents share a common `policy.md` that enforces consistent behavior across the team:

- Work only on the assigned issue — never touch other issues
- Commit with `type(scope): description` format
- Open a PR with `Closes #<issue>` when work is complete
- Post a detailed work summary comment before finishing (this is how DigiControl tracks completion)
- Never force-push to `main` or `master`
- Never start long-running servers inside the container

---

## Giving Feedback

This repo is a living reference. If a skill is missing important guidance, an agent prompt produces bad behavior, or you have an idea for a new skill, please [open an issue](https://github.com/digiswarmai/skills/issues).

**Useful feedback includes:**
- Which file you're commenting on (`skills-default/security.md`, `digiswarm/agents/lucy.md`, etc.)
- What behavior you observed or what's missing
- What you'd expect instead

New skill requests are welcome too — describe the domain and what kinds of tasks agents should know how to handle.
