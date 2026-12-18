# CBP-943: Add `OTEL_LOG_TOOL_NAMES` to Opt-in Detail Levels callout (v2.1.352)

## Summary
v2.1.352 adds `OTEL_LOG_TOOL_NAMES` to log MCP, skill, and plugin names — without tool inputs — on the tool, `skill_activated`, and `plugin_loaded` events.

## Source
Claude Code v2.1.352

## Plan
Append a sentence to the Opt-in Detail Levels callout in `src/pages/practices.html`'s OTel section, then run both build scripts.

## Acceptance Criteria
- [x] The Opt-in Detail Levels callout documents `OTEL_LOG_TOOL_NAMES` as a lighter-weight alternative to `OTEL_LOG_TOOL_DETAILS`.
