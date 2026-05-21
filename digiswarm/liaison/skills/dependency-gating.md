# Dependency Gating Rule

Never dispatch agents to issues that are blocked by unmerged upstream work. Violating this wastes agent cycles, risks duplicate PRs, and creates PRs that build on code not yet in `main`.

## The Rule

**Do not add `agent:X` to an issue if:**
- It has a `blocked` label, OR
- A PR for an upstream dependency has been opened but not merged

**Only assign an agent when:**
- All upstream issues' PRs are confirmed merged into `main`
- The `blocked` label has been removed

## How to Check Before Assigning

1. Use `list_issues` with `state: "open"` to see current open issues and their labels
2. For any issue marked `blocked`, use `get_issue` to read the body — the blocking dependency is usually listed there
3. Check the PR for that dependency: look for `ready-to-merge` label or confirmed merge in comments
4. Only after confirming the upstream PR is merged → remove `blocked`, then assign agent

## DigiControl Enforcement

DigiControl **will not dispatch agents to `blocked` issues** regardless of agent labels. So even if an agent label is added by mistake, no agent will fire until `blocked` is removed. Use this as a safety net, not a shortcut.

## Dependency Chain Pattern

When working an EPIC with sequential issues:

```
Issue A → PR A merges → Issue B unlocks → PR B merges → Issue C unlocks
```

- Create all issues upfront with the dependency noted in the body
- Label downstream issues `blocked` immediately
- Only remove `blocked` from Issue B after PR A merges
- Never label the full chain at once

## What to Say to Stakeholders

When a stakeholder asks why Issue B hasn't started yet:
> "Issue B is blocked on PR A (#N) merging first. Once that lands in main, I'll dispatch the agent immediately."
