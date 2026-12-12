# CBP-891: Add plugin uninstall / `/plugin` secrets-not-deleted warning (v2.1.346)

## Summary
v2.1.346 adds a warning to `claude plugin uninstall` and `/plugin` when a plugin's saved options or secrets may not have been deleted, along with what to do next.

## Source
Claude Code v2.1.346

## Assessment
The Plugins section's component list in `src/pages/practices.html` covers `claude plugin configure`, install, and uninstall commands, but says nothing about what happens to a plugin's saved secrets on uninstall.

## Plan
Add a bullet to the Plugins section's component list in `src/pages/practices.html`, right before the `claude plugin configure` bullet:

```html
<li><strong>Uninstall may leave secrets behind (v2.1.346):</strong> <code>claude plugin uninstall</code> and <code>/plugin</code> now warn when a plugin's saved options or secrets may not have been deleted along with it, and say what to do next. Check the plugin's own storage location rather than assuming uninstall clears everything it saved.</li>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The Plugins section notes that uninstall may leave secrets or saved options behind.
- [x] The bullet names both `claude plugin uninstall` and `/plugin`.
- [x] New copy has no em dashes.
