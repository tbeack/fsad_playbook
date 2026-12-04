# CBP-842: Update `/statusline` row — status line rows support alignment (rust-v0.173.0)

## Summary
Codex rust-v0.173.0 added justification options to custom status line rows. You can align items left, center, or right, or spread them across the terminal width.

## Assessment
The `/statusline` row in `src/pages/codex.html` at ~line 1026 is very brief:
> Configure footer status items — including the estimated thread credits/cost item for eligible workspaces (rust-v0.148.0)

Add a note about the new alignment options.

## Plan
Append to the `/statusline` row:
"As of rust-v0.173.0, each row supports justification — left, center, right, or spread across the terminal width."

## Acceptance Criteria
- The `/statusline` row mentions alignment/justification options.
- Version tag `(rust-v0.173.0)` is present.
