# CBP-838: Update `/status` row — tabbed report with live usage and rate limits (rust-v0.174.0)

## Summary
Codex rust-v0.174.0 changed `/status` from a simple session-config display to a tabbed report covering live usage, rate limits, and the active chat's confirmed permissions. You can copy an individual field or the full report.

## Assessment
The `/status` row in `src/pages/codex.html` at ~line 1033 currently reads:
> Show session config and token usage metrics. For eligible workspaces, also shows estimated thread credits or cost — the same estimate surfaced in status lines and terminal titles (rust-v0.148.0)

This is outdated. The command now opens a tabbed interface. Update the row description.

## Plan
Replace the existing `/status` row content (line ~1033) with updated text that describes the tabbed report, live usage, rate limits, confirmed permissions, and copy capability.

## Acceptance Criteria
- The `/status` row accurately describes the tabbed report.
- The row mentions live usage, rate limits, confirmed permissions, and copy.
- Version tag `(rust-v0.174.0)` is present.
