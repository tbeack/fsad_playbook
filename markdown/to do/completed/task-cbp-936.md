# CBP-936: Add auto mode note: re-asks about a subagent's blocked command once it finishes (v2.1.349)

## Summary
v2.1.349 improves auto mode, when connected to Anthropic directly, to also ask you about a command it blocked in a subagent, once the subagent has finished.

## Source
Claude Code v2.1.349

## Assessment
Same "Auto Mode Is Now the Default Starting Mode" callout paragraph in `src/pages/practices.html` as CBP-934 — both v2.1.349 auto mode changes anchored to the same paragraph.

## Plan
Append a second sentence to the auto mode callout paragraph describing the subagent blocked-command follow-up, then run both build scripts.

## Acceptance Criteria
- [x] The auto mode callout notes that it asks about a subagent's blocked command once the subagent finishes.
