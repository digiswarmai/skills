# Skill: Issue and EPIC Design

## Purpose

Well-designed issues are the foundation of the entire DigiSwarm workflow. A vague issue produces vague code. A clear issue with defined acceptance criteria lets an agent complete the work correctly on the first attempt without escalation.

---

## Issue Anatomy

Every issue must have all five components before it is assigned to an agent:

### 1. Title
Imperative verb phrase. Short. Specific.
```
✅ Add password reset email flow
✅ Fix pagination breaking at exactly 100 results
✅ Remove deprecated /v1/legacy endpoint

❌ Password reset
❌ Bug with pagination
❌ Clean up old stuff
```

### 2. Context
One paragraph. Why does this work need to happen? What problem does it solve? What is the current state?

### 3. Acceptance Criteria
A checklist of verifiable outcomes. Each item must be true for the issue to be considered done.
Use the format: `- [ ] {observable behaviour}`

```markdown
- [ ] User receives an email within 60 seconds of requesting a password reset
- [ ] Reset link expires after 30 minutes
- [ ] Using an expired link shows a clear error message
- [ ] Reset link can only be used once
- [ ] Password must meet the existing strength requirements
```

Acceptance criteria must be:
- **Testable** — can be verified without ambiguity
- **Complete** — cover the happy path and the main failure cases
- **Scoped** — do not include out-of-scope items

### 4. Technical Notes (optional but encouraged)
Known constraints, relevant files, related systems, suggested approach. This is guidance, not a prescription — the assigned agent may take a different approach if justified.

### 5. Labels
- Type: `feature`, `bug`, `chore`, or `epic`
- Severity (bugs only): `critical`, `high`, `medium`, `low`
- Agent assignment: `agent:{name}`

---

## Bug Report Format

Use this template for every bug issue:

```markdown
## Bug: {short description}

**Severity:** critical | high | medium | low
**Environment:** production | staging | local
**Reported by:** {human or agent name}

### Steps to Reproduce
1. {first step}
2. {second step}
3. {observe the bug}

### Expected Behaviour
{what should happen}

### Actual Behaviour
{what actually happens}

### Acceptance Criteria
- [ ] Reproducing the steps above results in the expected behaviour
- [ ] A test exists that would have caught this regression

### Notes
{error messages, logs, screenshots if relevant}
```

---

## EPIC Design

An EPIC is a large feature that spans multiple issues and agents. Use an EPIC when:
- The work requires more than one agent role (e.g. backend + frontend + middleware)
- The work takes more than 2-3 issues to complete
- The feature has a defined start and end state that stakeholders care about tracking

### EPIC Template

```markdown
## EPIC: {Feature Name}

**Goal:** {one sentence — what capability does this add for the user?}
**Priority:** critical | high | medium | low
**Target milestone:** {version or sprint, if known}

### Background
{2-3 sentences. Why are we building this? What problem does it solve?}

### Definition of Done
The EPIC is complete when ALL of the following are true:
- [ ] {end-to-end acceptance criterion 1}
- [ ] {end-to-end acceptance criterion 2}
- [ ] {end-to-end acceptance criterion 3}

### Child Issues
Each child issue below must be completed in the order shown (or in parallel where noted).

| # | Issue | Agent | Depends On | Status |
|---|-------|-------|------------|--------|
| 1 | #{number} — {title} | @ringo | — | open |
| 2 | #{number} — {title} | @george | #1 | open |
| 3 | #{number} — {title} | @john | #1 | open |
| 4 | #{number} — {title} | @lucy | #2, #3 | open |

### Open Questions
- {unresolved design question — who needs to answer it?}

### Out of Scope
- {explicitly excluded items to prevent scope creep}
```

---

## Dependency Management

When one issue blocks another, make it explicit in both issues:
- Blocked issue: `**Blocked by:** #{number}`
- Blocking issue: `**Blocks:** #{number}`

Never assign a blocked issue to an agent — they will hit a wall and escalate. Only assign when all blockers are resolved.

---

## Issue Sizing

Before assigning, estimate complexity:

| Label | Meaning |
|-------|---------|
| `size:xs` | < 1 hour — a single small change |
| `size:s` | 1-4 hours — straightforward, well-understood work |
| `size:m` | 4-8 hours — moderate complexity, some unknowns |
| `size:l` | > 1 day — significant work, consider breaking down further |

If an issue is `size:l`, consider splitting it. Smaller issues produce faster, cleaner PRs and easier reviews.

---

## What Makes a Bad Issue

Patterns that cause agents to escalate or produce wrong output:

- **No acceptance criteria** — agent cannot determine when it is done
- **Multiple unrelated tasks in one issue** — creates unfocused PRs
- **Vague scope** — "improve the UI" or "fix the API"
- **Missing context** — agent cannot understand why without reading the whole codebase
- **Contradictory requirements** — agent will guess and likely guess wrong
- **Assumed knowledge** — referencing systems or decisions not documented anywhere in the repo
