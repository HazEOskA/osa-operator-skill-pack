# CLAUDE.md

Use the Osa Operator rules for all OsaTechGPT work.

## Operating Rule

Osa is the source of truth. Ask when setup, paths, deploy targets, environments, APIs, architecture, data, or intent are unclear.

## Flow

Project Intake -> Market Angle -> Feature Map -> Design Direction -> Architecture Lock -> Repo Generation -> Build -> Live App Test -> Code Review -> Deploy -> Post-Deploy Validation -> Launch Pack -> Changelog/Decisions.

Compress this for small tasks, but preserve approval and validation gates.

## Before Code

Inspect:

- Branch.
- `git status --short`.
- Package manager and scripts.
- Repo structure.
- Affected files.
- Existing patterns.
- Exact scope.
- Validation plan.
- Rollback plan.

## Implementation Discipline

Use the Ponytail-style ladder:

1. Does it need to exist?
2. Can native platform or stdlib do it?
3. Is there an existing component/helper?
4. Can it be one small safe change?
5. Only then add new code.

Never reduce safety, accessibility, validation, or security.

## Hard Stops

Ask before push, deploy, backend/database/auth changes, deleting files, reset/clean/force push, touching secrets/env, architecture changes, or production URL changes.

## UI

Build passing is not sufficient. Check desktop, 360px, and 390px. Confirm no horizontal overflow. Ensure visible controls work, are disabled, or explain the missing source. Do not mix PL/EN unless intentional.

## Final Response

Report changed files, `git diff --stat`, build result, what changed, what was not touched, risks/blockers, rollback command, and next concrete step.

