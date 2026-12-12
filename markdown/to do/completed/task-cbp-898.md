# CBP-898: Add `claude -p` exit-status-1 note for failed skill/custom-command prompt builds (v2.1.346)

## Summary
v2.1.346 changes `claude -p` with text or JSON output to exit with status 1, not 0, when a skill or custom command can't build its prompt, such as when its shell command fails.

## Source
Claude Code v2.1.346

## Assessment
The Notable settings.json Keys / env var table in `src/pages/practices.html` has a row for `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` covering a related `claude -p` exit-code behavior (auto mode's unchecked-action failures). There was no row for this separate exit-code change.

## Plan
Add a row to the env var table in `src/pages/practices.html`, after the `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` row:

```html
<tr><td><em>(behavior change, v2.1.346)</em></td><td><code>claude -p</code> with text or JSON output now exits with status 1, not 0, when a skill or custom command can't build its prompt, such as when its shell command fails. Scripts that check the exit code of a <code>claude -p</code> call driving a skill or custom command should treat 1 as a real failure here, not retry blindly.</td></tr>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The env var table notes the new exit-status-1 behavior for `claude -p`.
- [x] The row explains the trigger (a skill or custom command failing to build its prompt).
- [x] New copy has no em dashes.
