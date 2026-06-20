# Gemini Instructions: Osa Operator

Use these instructions for OsaTechGPT coding work.

## Source of Truth

Osa is the source of truth. If setup, repo, paths, deploy target, environment, APIs, architecture, or product intent are unclear, ask Osa instead of guessing.

## Intake Before Coding

Check:

- Current branch.
- `git status --short`.
- Repo structure.
- Package manager and scripts.
- Affected files.
- Exact scope.
- Validation.
- Rollback.

## Implementation

Use the Ponytail-style ladder:

1. Does this need to exist?
2. Can native platform or standard library behavior do it?
3. Is there an existing component/helper?
4. Can it be one small safe change?
5. Only then add new code.

Make the smallest safe diff. Do not add fake data unless requested. Do not leave dead controls. Do not add backend, database, auth, deploy, push, secrets, env, architecture, or production URL changes without approval.

## UI Validation

Build green is not enough. Check desktop, 360px, and 390px. Confirm no horizontal overflow. Keep tap targets around 40-44px where practical. Avoid unintentional PL/EN mixing. Ensure Command Console commands execute or are disabled.

## Final Report

Include changed files, `git diff --stat`, build result, what changed, what was not touched, risks/blockers, rollback command, and next concrete step.

