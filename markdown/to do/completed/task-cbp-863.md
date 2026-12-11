# CBP-863 — Update Codex Cloud section: remove `codex cloud`, add `codex exec --cloud` (rust-v0.175.0)

## Summary
Codex CLI rust-v0.175.0 removes the legacy `codex cloud` command. Use `codex exec --cloud` to run non-interactive Cloud tasks from scripts with JSON output streaming. The `codex apply` command is also removed.

## Assessment
The Codex Cloud collapsible section in `src/pages/codex.html` around line 1613 shows `codex cloud` as a command to manage cloud tasks. This command no longer exists. The section needs to replace it with the new `codex exec --cloud` syntax.

## Plan
In `src/pages/codex.html`, find the Cloud section code block and:
1. Remove the `# Manage cloud tasks (web dashboard)\ncodex cloud` lines.
2. Add a `codex exec --cloud` example for non-interactive Cloud runs.
3. Add a note that `codex cloud` and `codex apply` are removed as of rust-v0.175.0.

Replace the existing code block comment section:
```
<span class="cm"># Manage cloud tasks (web dashboard)</span>
codex cloud
```
with:
```
<span class="cm"># Run a non-interactive Cloud task from a script (rust-v0.175.0)</span>
codex exec --cloud "fix all lint errors and run tests"

<span class="cm"># Stream results as JSON</span>
codex exec --cloud --json "analyze this codebase"
```

And add a note below the code block (or as a styled paragraph) that:
"As of rust-v0.175.0, the `codex cloud` and `codex apply` commands are removed. Use `codex exec --cloud` for non-interactive Cloud runs from scripts, or `codex --cloud` for an interactive Cloud chat."

## Acceptance Criteria
- The Cloud section no longer shows `codex cloud` as a management command.
- The section shows `codex exec --cloud` as the way to run Cloud tasks from scripts.
- A removal note is visible for `codex cloud` and `codex apply`.
