# CBP-890: Update plugin `bin/` validate note — note, not warning, under `--strict` (v2.1.346)

## Summary
v2.1.346 changes `claude plugin validate` to report files in a plugin's `bin/` folder as a note instead of a warning, so `--strict` no longer fails validation over it.

## Source
Claude Code v2.1.346

## Assessment
The Plugins section in `src/pages/practices.html` has a bullet (added for v2.1.336) saying `claude plugin validate` warns on `bin/` files and that `--strict` fails validation for one. That statement is now out of date.

## Plan
Update the existing `bin/` bullet in the Plugins section's component list in `src/pages/practices.html`:

```html
<li>Executables under <code>bin/</code> are invokable as bare commands. As of v2.1.336, <code>claude plugin validate</code> warns on a plugin with files in its <code>bin/</code> folder, since claude.ai refuses such a plugin. As of v2.1.346, this is reported as a note instead of a warning, so <code>--strict</code> no longer fails validation over it.</li>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The `bin/` bullet says the `bin/` check is now a note, not a warning.
- [x] The bullet says `--strict` no longer fails validation over it.
- [x] New copy has no em dashes.
