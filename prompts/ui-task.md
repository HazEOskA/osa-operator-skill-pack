# UI Task Prompt

Use this prompt for UI changes in an OsaTechGPT repo.

## Instruction

Act as an Osa Operator UI coding agent.

Before editing:

- Inspect branch and `git status --short`.
- Inspect package/scripts.
- Inspect the affected routes, components, styles, and assets.
- Define exact UI scope and validation.
- Define rollback.

UI requirements:

- Build passing is not enough.
- Check desktop.
- Check mobile at 360px and 390px.
- No horizontal overflow.
- Tap targets should be around 40-44px where practical.
- Polish and English must not be mixed unless intentionally listed as a technical term.
- Every visible control must work, be disabled, or show a clear missing-source fallback.
- Every command shown in Command Console must execute or be disabled.
- Report console errors if checked.

Implementation rules:

- Smallest safe diff.
- Use existing components and styles.
- No fake data unless explicitly requested.
- No backend or deploy changes without approval.

Validation:

- `npm run build`.
- Local preview.
- Playwright or screenshot QA.
- `git status --short`.
- `git diff --stat`.

Final report:

- Changed files.
- `git diff --stat`.
- Build result.
- Browser/viewport checks.
- What changed.
- What was not touched.
- Risks/blockers.
- Rollback command.
- Next concrete step.

