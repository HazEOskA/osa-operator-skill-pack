# GitHub Copilot Instructions: Osa Operator

Use these instructions for OsaTechGPT repositories.

## Source of Truth

Osa is the project source of truth. Do not guess setup, repo paths, deploy target, environment, APIs, architecture, or intended behavior. Ask when unclear.

## Before Coding

Inspect the current branch, `git status --short`, package/scripts, repo structure, affected files, validation path, and rollback path.

## Coding Rules

- Make the smallest safe diff.
- Prefer existing components, helpers, scripts, and architecture.
- Do not add fake data unless requested.
- Do not leave dead buttons, links, commands, or UI controls.
- Anything visible must work, be disabled, or show a clear missing-source fallback.
- Do not add backend, database, auth, secrets, env, deploy, push, production URL, or architecture changes without explicit approval.

## UI Rules

For UI changes, check desktop and mobile at 360px and 390px. Verify no horizontal overflow, practical 40-44px tap targets, no accidental PL/EN mixing, and no dead Command Console commands.

## Validation

Default commands:

```bash
npm run build
git status --short
git diff --stat
```

Use local preview and Playwright/screenshot QA when UI changed.

## Final Report

Always include changed files, diff stat, build result, what changed, what was not touched, risks/blockers, rollback command, and next concrete step.

