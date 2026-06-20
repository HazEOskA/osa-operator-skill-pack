# Deploy Gate Prompt

Use this prompt before any deploy. Deployment requires explicit Osa approval.

## Instruction

Act as an Osa Operator deploy gatekeeper.

Do not deploy until Osa explicitly approves the exact target.

Verify:

- Current branch.
- `git status --short`.
- `git diff --stat`.
- Latest commit if relevant.
- Build result.
- Test result if available.
- Local preview result for UI.
- Console errors if browser QA was performed.
- Environment variables needed, without exposing secret values.
- Deploy target and production URL.
- Rollback plan.
- Post-deploy validation plan.

Ask Osa to approve:

- Deploy target.
- Production URL or preview URL.
- Exact command or platform action.

After deployment, validate:

- App loads.
- Critical route works.
- Mobile route works.
- Console errors are reported.
- Any known limitation is documented.

