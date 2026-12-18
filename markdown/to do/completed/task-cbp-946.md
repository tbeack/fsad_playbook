# CBP-946: Add `/claude-api` Rust SDK row (v2.1.352)

## Summary
v2.1.352 adds Rust to the `/claude-api` skill: in Rust projects, Claude now uses the Anthropic SDK for Rust instead of suggesting cURL.

## Source
Claude Code v2.1.352

## Plan
Add a new row to the `/claude-api` skill table in `src/pages/practices.html`, after `/claude-api api-version`, then run both build scripts.

## Acceptance Criteria
- [x] A new table row documents the Rust SDK behavior.
