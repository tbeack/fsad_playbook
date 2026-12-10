# CBP-865 — Document `--allow-account-switch` / `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` for `claude -p` (v2.1.341)

## Summary
Claude Code v2.1.341 changes `claude -p` behavior: it stops before continuing a session that belongs to a different account or API key. Pass `--allow-account-switch` or set `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` to allow continuing. This rolling-out change matters for CI pipelines that reuse sessions across accounts.

## Assessment
The env-vars table in `src/pages/practices.html` does not list `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1`. The `claude -p` reference at line 2206 also does not mention account-switch behavior. The env-vars table (which begins around line 2822) is the best place to add this.

## Plan
In `src/pages/practices.html`, find the env var row for `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` (line 2831) and add a new row after it:

```html
<tr><td><code>CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1</code></td><td>As of v2.1.341 (rolling out), <code>claude -p</code> stops before resuming a session that belongs to a different account or API key, and waits for confirmation. Set this var (or pass <code>--allow-account-switch</code>) to skip the dialog and let <code>claude -p</code> continue cross-account sessions without pausing — useful in CI pipelines that reuse threads across accounts.</td></tr>
```

## Acceptance Criteria
- `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` appears in the env-vars table.
- The description mentions both `--allow-account-switch` and the env var as ways to bypass the dialog.
- The entry notes this applies to `claude -p` resuming sessions from a different account.
