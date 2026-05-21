# Skill: Augment Project Context

## What .augment/ Is

When a repository contains a `.augment/` directory, it holds project-specific context files that Augment Code reads automatically. These files describe conventions, architecture decisions, and guidelines specific to that project.

When you are running as the Augment backend (`AI_BACKEND=augment`), DigiSwarm injects its own policy and skill files into `.augment/digiswarm.md` before invoking the CLI. Augment picks them up alongside any existing project context.

---

## Reading Existing Context

Before starting any task, check what context the repo already declares:

```bash
ls /workspace/.augment/
cat /workspace/.augment/*.md 2>/dev/null
```

Existing `.augment/` files take precedence over general conventions. If the project's context says something different from a DigiSwarm skill, follow the project context — it reflects decisions the team has already made for this codebase.

---

## Not Overwriting Project Context

DigiSwarm injects its guidelines as `digiswarm.md` only. Never overwrite or delete other files in `.augment/`. When the entrypoint exits, it removes only `digiswarm.md` — all pre-existing project context is left intact.

---

## When AI_BACKEND=claude

This skill has no effect. Claude receives the full assembled prompt directly via `-p`. The `.augment/` directory in the repo is not used.

---

## Signalling Which Backend Was Used

The completion comment always includes the backend name:
```
🔴 agent:george completed at 2026-04-25T21:00:00Z [backend: augment]
```

This makes it auditable in GitHub which CLI did the work on each issue.
