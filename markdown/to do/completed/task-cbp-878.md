# CBP-878: Update `claude purge` row: exit status 1 when it can't delete everything (v2.1.345)

## Summary
v2.1.345 makes `claude purge` exit with status 1 and list what to delete by hand when `~/.claude/projects`, or a project's folder in it, is a symlink. On Windows it does the same in a few setups, such as `~/.claude` linked to a network share.

## Source
Claude Code v2.1.345

## Assessment
The `claude purge` row in `src/pages/practices.html` (line 1927) covers flags and the v2.1.288 rename. It doesn't mention the exit status.

## Plan
Append to the end of the `claude purge` row description (line 1927):

```html
 As of v2.1.345, it exits with status 1 and lists what to delete by hand when it can't remove everything. This happens when <code>~/.claude/projects</code>, or a project's folder in it, is a symlink. On Windows it also happens in a few setups, such as <code>~/.claude</code> linked to a network share.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The `claude purge` row says it exits with status 1 and lists leftovers.
- [ ] The row names the symlink case and the Windows network share case.
- [ ] New copy has no em dashes.
