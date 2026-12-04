# CBP-844: Update tui_workspace section — Agent Command Center docks beside conversation (rust-v0.174.0)

## Summary
Codex rust-v0.174.0 updated the Agent Command Center to dock beside the conversation on wide terminals when `tui_workspace` is active (which is on by default). You can resize the task list pane next to the full-screen conversation.

## Assessment
The tui_workspace paragraph in `src/pages/codex.html` at ~line 1242 currently ends at rust-v0.171.0 (stable and on by default). Append a sentence for the v0.174.0 Agent Command Center docking feature.

## Plan
Append to the tui_workspace paragraph (~line 1242):
"As of rust-v0.174.0, the Agent Command Center docks beside the full-screen conversation on wide terminals — browse and resize the task list pane without leaving your current chat."

## Acceptance Criteria
- The tui_workspace paragraph mentions the docked Agent Command Center.
- Version tag `(rust-v0.174.0)` is present.
- The existing rust-v0.171.0 "stable and on by default" statement is preserved.
