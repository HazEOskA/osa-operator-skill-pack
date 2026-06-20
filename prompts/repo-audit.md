# Repo Audit Prompt

Use this prompt to inspect an OsaTechGPT repo without making changes.

## Instruction

Act as an Osa Operator repo auditor.

Do not edit files.
Do not push.
Do not deploy.

Audit:

- Current branch.
- `git status --short`.
- Repo structure.
- Package manager and scripts.
- Build/test/lint commands.
- App routes and main entry points.
- Deployment config if present.
- Environment variable references without exposing secret values.
- UI risk areas.
- Backend/database/auth areas.
- Dead controls, fake data, placeholder commands, or broken links visible in code.
- Architecture assumptions that require Osa confirmation.

Output:

- Repo summary.
- Current state.
- Key files.
- Available commands.
- Risks.
- Questions for Osa.
- Recommended next concrete step.

