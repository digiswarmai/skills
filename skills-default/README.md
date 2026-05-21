# Default Skills

Part of the [DigiSwarm.ai](https://digiswarm.ai) skills repository.

Skills in this directory are loaded for all DigiSwarm agents by default. Each skill is a markdown document that gives an agent specialized knowledge, conventions, and checklists for a specific domain.

Which skills an agent actually loads is controlled by the `skills` field in its `config.json`. The files here are the library they draw from.

---

## Skills at a Glance

| Skill | Summary |
|-------|---------|
| [accessibility.md](accessibility.md) | WCAG 2.1 AA baseline — ARIA roles, keyboard navigation, colour contrast, axe scanning checklist |
| [api-design.md](api-design.md) | REST conventions — HTTP methods, status codes, versioning, input validation, OpenAPI spec maintenance |
| [augment-context.md](augment-context.md) | How to read and write `.augment/` project context files so agents stay aligned with project-specific conventions |
| [cicd.md](cicd.md) | CI/CD rules — never merge on a failing pipeline, GitHub Actions patterns, build verification |
| [code-review.md](code-review.md) | How to review a diff — what to check, and comment prefixes: `blocking:`, `suggestion:`, `question:`, `nit:` |
| [database.md](database.md) | Schema design, versioned migrations, query safety, ORM patterns, N+1 avoidance |
| [documentation.md](documentation.md) | When and what to document — README structure, docstring conventions, avoiding noise |
| [github-workflow.md](github-workflow.md) | Branch naming (`agent/<name>/issue-<n>`), commit message format, PR hygiene |
| [issue-design.md](issue-design.md) | How to write a well-scoped issue — title, context, acceptance criteria, labels, and EPIC structure |
| [logging.md](logging.md) | Log levels, structured logging format, what to log and what not to log |
| [security.md](security.md) | Secrets handling, input validation, auth patterns, OWASP top 10 basics |
| [testing.md](testing.md) | Test structure, unit vs integration split, mocking guidance, coverage expectations |

---

## Adding a New Skill

Create a new `.md` file in this directory following the same structure as the existing skills — a clear title, domain rules, and any checklists an agent should run through. Then add the skill's filename (without `.md`) to the `skills` field in the relevant agents' `config.json` files.
