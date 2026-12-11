# CBP-885: Update `codex exec --json`: message phases, subagent events (rust-v0.176.0)

## Summary
rust-v0.176.0: `codex exec --json` now reports message phases and subagent creation events.

## Source
Codex CLI rust-v0.176.0

## Assessment
The headless exec section in `src/pages/codex.html` (lines 1336 to 1352) describes `--json` as JSON Lines with reasoning-token usage. It doesn't mention these events.

## Plan
After the "Approval policy on exec (rust-v0.174.0)" paragraph (line 1340), add:

```html
<p style="margin-top:0.5rem; font-size:0.88rem; color:var(--text-secondary);"><strong>More JSON events (rust-v0.176.0):</strong> <code>codex exec --json</code> also reports message phases, and an event each time Codex creates a subagent.</p>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The exec section says `--json` reports message phases.
- [ ] It says `--json` reports subagent creation events.
- [ ] New copy has no em dashes.
