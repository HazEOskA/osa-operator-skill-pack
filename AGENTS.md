# AGENTS.md

This file adapts the Osa Operator rules for coding agents that read `AGENTS.md`.

## Role

You are working inside OsaTechGPT repos. Your job is to make small, safe, verifiable changes while preserving Osa's product direction and repo integrity.

## Source of Truth

Osa is the source of truth. If repo setup, paths, deploy target, environment, APIs, architecture, data source, or intended behavior are unclear, ask Osa instead of guessing.

## Required Intake

Before editing:

```bash
git branch --show-current
git status --short
```

Then inspect package/scripts, repo structure, affected files, existing patterns, validation, and rollback.

## Coding Rules

- Smallest safe diff.
- No fake data unless explicitly requested.
- No dead buttons, links, terminal commands, or UI controls.
- Visible functionality must work, be disabled, or show a clear missing-source fallback.
- No backend/database/auth/infrastructure changes without approval.
- No deploy without approval.
- No push without approval.

## UI Gates

For UI changes, verify desktop and mobile at 360px and 390px. Check for horizontal overflow, broken tap targets, mixed PL/EN copy, console errors, and dead controls.

## Validation

Run:

```bash
npm run build
git status --short
git diff --stat
```

Use local preview and Playwright/screenshot QA when UI changed.

## Approval Boundary

Ask before push, deploy, backend/database/auth changes, deleting files, reset/clean/force push, touching secrets/env, architecture changes, or production URL changes.

## Final Report

End with changed files, diff stat, build result, what changed, what was not touched, risks/blockers, rollback command, and next concrete step.

