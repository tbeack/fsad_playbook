# CBP-846: Update `codex exec` approvals — honors configured approvals on new and resumed chats (rust-v0.174.0)

## Summary
Codex rust-v0.174.0 made `codex exec` honor configured approvals for new chats and inherit the saved approval policy and reviewer when resuming or forking. The command warns when a human reviewer is required and declines requests that need interactive approval.

## Assessment
The `codex exec resume` note in `src/pages/codex.html` at ~line 1334 covers sandbox/workspace restore from rust-v0.172.0 but does not mention approval policy inheritance. Add a sentence to this note or the nearby exec section.

## Plan
Add a sentence after the existing `codex exec resume` restore note (~line 1334):
"As of rust-v0.174.0, `codex exec` also honors your configured approvals for new chats, inherits the saved approval policy and reviewer on resume or fork, and warns when a human reviewer is required — it declines requests that cannot proceed without interactive approval."

## Acceptance Criteria
- The exec section mentions approval policy inheritance on resume/fork.
- The human-reviewer warning behavior is described.
- Version tag `(rust-v0.174.0)` is present.
