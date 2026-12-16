# CBP-926: [Codex] Add `codex exec resume`/`fork` note: saved model settings kept; piped input appended (rust-v0.178.0)

## Summary
In rust-v0.178.0, `codex exec resume` and `codex exec fork` keep the saved model, provider and reasoning effort unless you override them. Both append piped input to an explicit prompt.

## Source
Codex CLI rust-v0.178.0 (#66960, #67523): https://github.com/openai/codex/releases/tag/rust-v0.178.0

## Assessment
The CI/CD Integration collapsible says `codex exec resume` restores sandbox, working directory and workspace roots (rust-v0.172.0, pre-edit line ~1340). It also says resume and fork inherit the approval policy (rust-v0.174.0, line ~1341). It doesn't mention model, provider or reasoning effort, or piped input. Update existing.

## Plan
1. After the rust-v0.174.0 approval-policy note (pre-edit, line ~1341), add:
   `<p style="margin-top:0.5rem; font-size:0.88rem; color:var(--text-secondary);"><strong>Resume and fork keep model settings (rust-v0.178.0):</strong> <code>codex exec resume</code> and <code>codex exec fork</code> keep the saved model, provider and reasoning effort unless you override them. If you pass an explicit prompt, both commands add piped input to the end of it.</p>`
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The CI/CD collapsible has the rust-v0.178.0 resume/fork note.
- [x] The note names model, provider and reasoning effort, and the override exception.
- [x] The note says piped input is appended to an explicit prompt.
- [x] New copy has no em dashes.
