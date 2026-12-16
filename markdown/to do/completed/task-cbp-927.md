# CBP-927: [Codex] Add `codex exec` goal note: waits for an active goal's follow-up turns (rust-v0.178.0)

## Summary
In rust-v0.178.0, `codex exec` waits for an active goal's follow-up turns before it returns the final answer.

## Source
Codex CLI rust-v0.178.0 (#66928): https://github.com/openai/codex/releases/tag/rust-v0.178.0

## Assessment
The CI/CD Integration collapsible (pre-edit, lines ~1338 to ~1342) doesn't say how `codex exec` behaves when a goal is active. Scripts that read the final answer need this. Update existing.

## Plan
1. After the new rust-v0.178.0 JSON note from CBP-925, add:
   `<p style="margin-top:0.5rem; font-size:0.88rem; color:var(--text-secondary);"><strong>Exec waits for goals (rust-v0.178.0):</strong> When a goal is active, <code>codex exec</code> waits for the goal's follow-up turns before it returns the final answer.</p>`
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The CI/CD collapsible has the rust-v0.178.0 goal-wait note.
- [x] New copy has no em dashes.
