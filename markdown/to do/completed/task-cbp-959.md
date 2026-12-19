# CBP-959: Update auto mode block-rules visibility note (v2.1.353)

## Summary
v2.1.353 changes auto mode to show Claude the block rules from your settings (`permissions.deny`, `autoMode.soft_deny`, `autoMode.hard_deny`) on every provider, so it runs into them less often.

## Source
Claude Code v2.1.353

## Plan
Update the `settings.autoMode.hard_deny` entry in `src/pages/practices.html`'s Notable settings.json Keys callout to introduce `autoMode.soft_deny` and the new visibility behavior, then run both build scripts.

## Acceptance Criteria
- [x] The entry documents `autoMode.soft_deny` and the v2.1.353 visibility change.
