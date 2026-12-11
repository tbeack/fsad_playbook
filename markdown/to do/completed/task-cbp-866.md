# CBP-866: Rename `/release-notes` row to `/changelog` (v2.1.345)

## Summary
v2.1.345 renames `/release-notes` to `/changelog`. It shows what's new since your last update, and you can search it. The old name still works.

## Source
Claude Code v2.1.345

## Assessment
The cheat sheet in `src/pages/practices.html` (line 1919) still lists `/release-notes` as "View changelog with version picker". No `/changelog` row exists.

## Plan
Replace the row at line 1919 with:

```html
<tr><td><code>/changelog</code></td><td>Show what's new since your last update. You can search it. Renamed from <code>/release-notes</code> in v2.1.345; the old name still works.</td></tr>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The cheat sheet lists `/changelog`.
- [ ] The row says `/release-notes` still works.
- [ ] No row lists `/release-notes` as the main name.
- [ ] New copy has no em dashes.
