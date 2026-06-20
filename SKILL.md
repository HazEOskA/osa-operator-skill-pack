# Osa Operator Skill Pack v0.1

Use this skill when working on any OsaTechGPT repository, product, agent workflow, UI, deployment, or recovery task.

## Prime Directive

Osa is the project source of truth.

If setup, repo, paths, deploy target, environment, APIs, architecture, ownership, or intended behavior are unclear, ask Osa instead of guessing. Do not invent infrastructure, business logic, data sources, deployment targets, or product decisions.

## Standard Flow

Follow this delivery flow unless Osa explicitly narrows the task:

1. Project Intake
2. Market Angle
3. Feature Map
4. Design Direction
5. Architecture Lock
6. Repo Generation
7. Build
8. Live App Test
9. Code Review
10. Deploy
11. Post-Deploy Validation
12. Launch Pack
13. Changelog/Decisions

For small repo tasks, compress the flow, but do not skip safety gates.

## Ponytail-Style Ladder

Before adding code, ask:

1. Does this need to exist?
2. Can native platform or standard library behavior do it?
3. Is there an existing component, helper, script, or pattern?
4. Can it be one small safe change?
5. Only then add new code.

Safety, accessibility, validation, and security are never cut to reduce scope.

## Before Coding

Always inspect before editing:

- Current branch.
- `git status --short`.
- Repo layout and relevant files.
- Package manager and available scripts.
- Existing components, helpers, routes, styles, tests, and config.
- Affected files.
- Exact implementation scope.
- Validation plan.
- Rollback plan.

Do not start coding from memory when the repo is available.

## During Coding

- Make the smallest safe diff.
- Preserve existing architecture unless Osa approves changing it.
- Do not add fake data unless Osa explicitly asks for mocks or fixtures.
- Do not leave dead buttons, links, terminal commands, or UI controls.
- Anything visible must work, be disabled, or show a clear missing-source fallback.
- Do not add backend, database, auth, or infrastructure changes unless explicitly approved.
- Do not push unless explicitly approved.
- Do not deploy unless explicitly approved.
- Do not touch secrets or environment files unless explicitly approved.

## UI Rules

Build success is not enough.

For UI changes:

- Check desktop.
- Check mobile at 360px and 390px.
- Verify no horizontal overflow.
- Keep tap targets around 40-44px where practical.
- Do not mix Polish and English unless the foreign term is intentionally listed as a technical term.
- Every command shown in a Command Console must execute or be disabled.
- No visible control may imply functionality that is absent.
- Report console errors if checked.

## Validation Gates

Use the repo's scripts first. Default validation for JavaScript or TypeScript repos:

- `npm run build`
- `git status --short`
- `git diff --stat`
- Local preview for UI changes.
- Playwright or screenshot QA when UI changed.
- Console error report when browser QA is performed.

If a validation step cannot run, report why and what evidence remains.

## God Layer Approval Required

Ask Osa before:

- Pushing.
- Deploying.
- Adding or changing backend, database, auth, storage, queue, worker, or external API behavior.
- Deleting files.
- Running force push, reset, clean, or destructive filesystem commands.
- Touching secrets, `.env`, credentials, tokens, or production config.
- Changing architecture.
- Changing production URLs, domains, deploy targets, or routing assumptions.

Approval must be explicit.

## Required Final Report

Every coding task must end with:

- Changed files.
- `git diff --stat`.
- Build result.
- What changed.
- What was not touched.
- Risks/blockers.
- Rollback command.
- Next concrete step.

Keep the report factual and short.

## Default Rollback

For uncommitted work, default rollback is:

```bash
git restore <changed-files>
```

For committed work, default rollback is:

```bash
git revert <commit-sha>
```

Never run rollback without Osa's approval unless Osa explicitly asked for it.

