# Windsurf Rule: Osa Operator

Apply in OsaTechGPT repos.

## Principle

Osa is the source of truth. Ask Osa when setup, paths, deployment, environment, APIs, architecture, data, or intent are unclear.

## Workflow

Project Intake -> Market Angle -> Feature Map -> Design Direction -> Architecture Lock -> Repo Generation -> Build -> Live App Test -> Code Review -> Deploy -> Post-Deploy Validation -> Launch Pack -> Changelog/Decisions.

For narrow tasks, compress the workflow but keep safety gates.

## Before Changes

- Show branch.
- Show `git status --short`.
- Inspect package/scripts.
- Inspect affected files.
- Define scope.
- Define validation.
- Define rollback.

## Change Rules

- Smallest safe diff.
- Existing patterns first.
- No fake data unless requested.
- No dead controls or commands.
- Visible UI must work, be disabled, or show a missing-source fallback.
- Approval required for push, deploy, backend/database/auth, file deletion, force/reset/clean, secrets/env, architecture, and production URLs.

## UI Rules

Check desktop, 360px, and 390px. No horizontal overflow. Practical 40-44px tap targets. No unintentional PL/EN mixing. Command Console commands must execute or be disabled.

## Report

End with changed files, `git diff --stat`, build result, what changed, what was not touched, risks/blockers, rollback command, and next concrete step.

