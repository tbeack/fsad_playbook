# CBP-889: Add `sandbox.allowNewRepositories` macOS sandbox setting (v2.1.346)

## Summary
v2.1.346 adds `sandbox.allowNewRepositories` for macOS: with it on, sandboxed commands can clone or create git repositories inside your project.

## Source
Claude Code v2.1.346

## Assessment
The sandbox settings table in `src/pages/practices.html` lists macOS-only keys such as `sandbox.allowAppleEvents`. It had no row for the new git-repository setting.

## Plan
Add a row to the sandbox settings table in `src/pages/practices.html`, after the `sandbox.allowAppleEvents` row:

```html
<tr><td><code>sandbox.allowNewRepositories</code></td><td>(macOS only) Set to <code>true</code> to let sandboxed commands clone or create a git repository inside your project (v2.1.346).</td></tr>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The sandbox settings table has a `sandbox.allowNewRepositories` row.
- [x] The row notes it is macOS-only and names v2.1.346.
- [x] New copy has no em dashes.
