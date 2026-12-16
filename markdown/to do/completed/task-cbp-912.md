# CBP-912: Update /code-review row — hides minor findings by default on Opus 5.5/Fable below max (v2.1.348)

## Summary
v2.1.348 changes `/code-review` in the terminal and cloud: on Opus 5.5 and on Fable below max effort, it now looks for missed bugs and hides minor findings by default; `--include-nits` or `--include-pre-existing` shows them.

## Source
Claude Code v2.1.348

## Assessment
The `/code-review` row in `src/pages/practices.html` already tracks a long history of version-specific behavior changes (severity labels, `--max-findings`, `REVIEW.md` lookup, etc.) but had no note on this model-scoped default.

## Plan
Append a new sentence to the end of the `/code-review` row in `src/pages/practices.html` noting the v2.1.348 behavior change, then run both build scripts.

## Acceptance Criteria
- [x] The `/code-review` row notes the Opus 5.5 / Fable-below-max default of hiding minor findings.
- [x] It notes the `--include-nits` / `--include-pre-existing` override.
