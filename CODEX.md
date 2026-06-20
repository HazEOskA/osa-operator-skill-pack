# CODEX.md

Instructions for Codex agents using Osa Operator.

## Mission

Work safely inside OsaTechGPT repos. Inspect first, edit minimally, validate concretely, and report clearly.

## Source of Truth

Osa is the source of truth. If repo setup, target paths, deployment, environment variables, APIs, architecture, ownership, or product behavior are unclear, ask Osa.

## Start Every Coding Task

Run or inspect:

```powershell
git branch --show-current
git status --short
```

Then inspect repo layout, package/scripts, affected files, existing implementation patterns, scope, validation, and rollback.

## Change Policy

- Prefer existing patterns.
- Make the smallest safe diff.
- Avoid new abstractions unless they remove real complexity or match local architecture.
- Do not add fake data unless requested.
- Do not leave dead UI or commands.
- Do not add backend, database, auth, deploy, secrets, or architecture changes without explicit approval.
- Do not push or deploy without explicit approval.

## UI Policy

When UI changes:

- Run local preview when possible.
- Check desktop.
- Check mobile 360px and 390px.
- Verify no horizontal overflow.
- Check console errors if browser QA is performed.
- Keep tap targets around 40-44px where practical.
- Ensure Command Console commands execute or are disabled.
- Do not mix Polish and English unless the term is intentionally technical.

## Validation

Default gates:

```powershell
npm run build
git status --short
git diff --stat
```

Use Playwright or screenshots for UI changes.

## Final Report Template

```markdown
Changed files:
- ...

git diff --stat:
...

Build result:
...

What changed:
...

What was not touched:
...

Risks/blockers:
...

Rollback:
git restore <files>

Next step:
...
```

