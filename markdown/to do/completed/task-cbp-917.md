# CBP-917: Add OTel third-party plugin/skill naming default + opt-out (v2.1.348)

## Summary
v2.1.348 changes OpenTelemetry cost, token, and API request data: when signed in to Claude, it now names third-party plugins and their skills by default (previously this was limited). Set `OTEL_LOG_TOOL_DETAILS=0` to keep those names out.

## Source
Claude Code v2.1.348

## Assessment
The "Opt-in Detail Levels" callout in `src/pages/practices.html` already documents `OTEL_LOG_TOOL_DETAILS=1` including real agent/skill/plugin/MCP server names on cost and token metrics (as of v2.1.273). This change extends that to third-party plugins specifically and makes it a default rather than purely opt-in, with a new opt-out.

## Plan
Append a sentence to the "Opt-in Detail Levels" callout in `src/pages/practices.html` noting the v2.1.348 default and the `OTEL_LOG_TOOL_DETAILS=0` opt-out, then run both build scripts.

## Acceptance Criteria
- [x] The callout notes third-party plugin/skill names are included by default when signed in to Claude.
- [x] It notes `OTEL_LOG_TOOL_DETAILS=0` as the opt-out.
