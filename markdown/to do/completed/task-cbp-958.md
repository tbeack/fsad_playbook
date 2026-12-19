# CBP-958: Update settings precedence note for `disableAllHooks` et al. (v2.1.353)

## Summary
v2.1.353 changes `disableAllHooks`, `disableSkillShellExecution`, and `skipWebFetchPreflight: false` in user settings to win over a project's checked-in `settings.json`, but not over `settings.local.json`.

## Source
Claude Code v2.1.353

## Plan
Update the `disableAllHooks` entry in `src/pages/practices.html`'s Notable settings.json Keys callout, then run both build scripts.

## Acceptance Criteria
- [x] The entry documents the new precedence order for these three keys.
