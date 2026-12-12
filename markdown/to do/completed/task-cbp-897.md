# CBP-897: Add auto mode note — checks edits to PreToolUse/PermissionRequest hook scripts (v2.1.346)

## Summary
v2.1.346 changes auto mode to check Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run, not just the scripts themselves at the time the hook was installed.

## Source
Claude Code v2.1.346

## Assessment
The auto mode paragraph in `src/pages/practices.html` already tracks a string of version-by-version auto mode behavior changes (safety-check warnings, MCP browser/simulator blocking, etc.) but says nothing about hook script edits.

## Plan
Append a sentence to the end of the auto mode paragraph in `src/pages/practices.html`:

```html
As of v2.1.346, auto mode also checks Claude's edits to scripts that your <code>PreToolUse</code> and <code>PermissionRequest</code> hooks run, not just the scripts themselves at hook-install time.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The auto mode paragraph notes it checks edits to hook scripts.
- [x] The sentence names both `PreToolUse` and `PermissionRequest`.
- [x] New copy has no em dashes.
