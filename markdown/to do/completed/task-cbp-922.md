# CBP-922: [Codex] Update `/goal` row and /goal Workflows: run `/goal` on its own, then send the task (rust-v0.178.0)

## Summary
In supported chats, rust-v0.178.0 lets you run `/goal` on its own and then send your task.

## Source
Codex CLI rust-v0.178.0 (#67314, #67315): https://github.com/openai/codex/releases/tag/rust-v0.178.0

## Assessment
The `/goal` row (pre-edit, line ~1000) and the /goal Workflows collapsible (pre-edit, line ~1508) describe creating and browsing goals. Neither says you can run `/goal` alone and send the task next. The release notes don't say `/goal` turns on Persistent mode (only PR titles do), so the copy doesn't claim it. Update existing.

## Plan
1. At the end of the `/goal` row's Action cell, add: "As of rust-v0.178.0, in supported chats you can run <code>/goal</code> on its own, then send your task."
2. In the /goal Workflows collapsible, after the intro paragraph (pre-edit, line ~1508), add a note paragraph in the house style:
   `<p style="margin-top:0.75rem; font-size:0.88rem; color:var(--text-secondary);"><strong>Start a goal, then send the task (rust-v0.178.0):</strong> In supported chats, run <code>/goal</code> on its own, then send your task as the next message. Use <code>/persistent</code> to turn Persistent mode on or off.</p>`
3. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The `/goal` row mentions running `/goal` on its own in supported chats (rust-v0.178.0).
- [x] The /goal Workflows collapsible has the new note and points to `/persistent`.
- [x] No claim that `/goal` enables Persistent mode. New copy has no em dashes.
