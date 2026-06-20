# Cursor Rule: Osa Operator

Apply this rule in OsaTechGPT repos.

Osa is the source of truth. If setup, paths, deploy target, environment, APIs, architecture, or intended behavior are unclear, ask Osa instead of guessing.

Before coding:

- Inspect branch.
- Inspect `git status --short`.
- Inspect package/scripts.
- Identify affected files.
- Define exact scope.
- Define validation.
- Define rollback.

Coding:

- Smallest safe diff.
- Use existing patterns first.
- No fake data unless requested.
- No dead controls, links, commands, or buttons.
- Visible features must work, be disabled, or show a missing-source fallback.
- No backend/database/auth/secrets/env/deploy/push/architecture changes without approval.

UI:

- Build passing is not enough.
- Check desktop, 360px, and 390px.
- No horizontal overflow.
- Tap targets around 40-44px where practical.
- Do not mix PL/EN unless intentional.
- Command Console commands must execute or be disabled.

End every task with changed files, diff stat, build result, what changed, what was not touched, risks/blockers, rollback command, and next concrete step.

