# CBP-925: [Codex] Add `codex exec --json` note: tool calls, hook prompts, subagent activity, warning labels (rust-v0.178.0)

## Summary
In rust-v0.178.0, `codex exec --json` reports tool calls, hook prompts and subagent activity that it used to leave out. It also labels warnings so scripts can tell them apart from errors.

## Source
Codex CLI rust-v0.178.0 (#66906): https://github.com/openai/codex/releases/tag/rust-v0.178.0

## Assessment
The CI/CD Integration collapsible has a "More JSON events (rust-v0.176.0)" note (pre-edit, line ~1342). It doesn't cover the rust-v0.178.0 additions. Update existing.

## Plan
1. After the rust-v0.176.0 JSON note (pre-edit, line ~1342), add:
   `<p style="margin-top:0.5rem; font-size:0.88rem; color:var(--text-secondary);"><strong>Fuller JSON output (rust-v0.178.0):</strong> <code>codex exec --json</code> now reports tool calls, hook prompts and subagent activity that it used to leave out. It also labels warnings, so scripts can tell them apart from errors.</p>`
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The CI/CD collapsible has the rust-v0.178.0 JSON note right after the rust-v0.176.0 one.
- [x] The note names tool calls, hook prompts, subagent activity and warning labels.
- [x] New copy has no em dashes.
