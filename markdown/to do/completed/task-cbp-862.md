# CBP-862 — Update `sandbox.credentials` row: preset default change (v2.1.341)

## Summary
Claude Code v2.1.341 changes the default behavior: sandboxed commands no longer read saved SSH keys, cloud credentials, and similar login files by default. To restore access to all saved logins, set `sandbox.credentials.preset` to `"none"`. To allow a specific file, use `sandbox.filesystem.allowRead`. This is a breaking change for users who rely on sandboxed commands reading credentials.

## Assessment
The `sandbox.credentials` row exists at line 2803 in `src/pages/practices.html`. It documents the `false` toggle and the masking feature, but does not mention `sandbox.credentials.preset` or the new default of hiding credentials.

## Plan
Update the `sandbox.credentials` row in `src/pages/practices.html` (line 2803). Append this sentence to the end of the existing cell text, before the closing `</td>`:

```
 As of v2.1.341, sandboxed commands no longer read saved SSH keys, cloud credentials, and similar login files by default. To allow all saved logins, set <code>sandbox.credentials.preset</code> to <code>"none"</code>. To allow one specific file, use <code>sandbox.filesystem.allowRead</code>.
```

## Acceptance Criteria
- The sandbox.credentials row mentions the new default (creds hidden) and the `sandbox.credentials.preset = "none"` option to restore access.
- The row still mentions the existing `false` block and masking behavior.
