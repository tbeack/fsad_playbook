# CBP-882: Update `codex agents` row: archived chat search, switching keeps state (rust-v0.176.0, rust-v0.177.0)

## Summary
rust-v0.176.0 lets you search archived chats from the Agents overview, browse their history, and press `R` to restore them. Archived chats open read-only. rust-v0.177.0 keeps live output and editor state when you switch between conversations, side chats and Command Center tasks.

## Source
Codex CLI rust-v0.176.0 and rust-v0.177.0

## Assessment
The `codex agents` row in `src/pages/codex.html` (line 1069) covers rust-v0.149.0 to rust-v0.169.0. It doesn't mention archived chats or switching.

## Plan
Append to the end of the `codex agents` row description (line 1069):

```html
 As of rust-v0.176.0, search archived chats from the Agents overview, browse their history, and press <code>R</code> to restore one. Archived chats open read-only. As of rust-v0.177.0, switching between conversations, side chats and Command Center tasks keeps live output and editor state.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The `codex agents` row mentions archived chat search and `R` to restore.
- [ ] The row mentions that switching keeps live output and editor state.
- [ ] New copy has no em dashes.
