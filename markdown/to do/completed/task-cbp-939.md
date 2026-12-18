# CBP-939: Update `/code-review` row: `--stack` reviews a branch and its stack, grouped by branch (v2.1.352)

## Summary
v2.1.352 adds `/code-review --stack` to review a branch and the branches it is stacked on in one run, with findings grouped by branch; with `--comment`, each finding is posted to its own branch's pull request.

## Source
Claude Code v2.1.352

## Plan
Append a sentence to the `/code-review` row in `src/pages/practices.html` describing `--stack`, then run both build scripts.

## Acceptance Criteria
- [x] The `/code-review` row documents `--stack` and its interaction with `--comment`.
