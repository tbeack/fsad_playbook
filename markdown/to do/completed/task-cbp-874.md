# CBP-874: Add `sandbox.allowManagedExcludedCommandsOnly` to sandbox table (v2.1.345)

## Summary
v2.1.345 adds the managed setting `sandbox.allowManagedExcludedCommandsOnly`. With it, only admins can exclude commands from the sandbox.

## Source
Claude Code v2.1.345

## Assessment
The sandbox settings table in `src/pages/practices.html` (lines 2789 to 2804) has no row for this key. The `sandbox.allowUnsandboxedCommands` row (line 2802) mentions `excludedCommands`.

## Plan
After the `sandbox.allowUnsandboxedCommands` row (line 2802), add:

```html
<tr><td><code>sandbox.allowManagedExcludedCommandsOnly</code></td><td>Managed setting. With it, only admins can exclude commands from the sandbox (v2.1.345).</td></tr>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The sandbox table has a `sandbox.allowManagedExcludedCommandsOnly` row.
- [ ] The row says only admins can then exclude commands.
- [ ] New copy has no em dashes.
