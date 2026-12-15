# CBP-907: Add plugin marketplace removal / `claude plugin prune` secrets warning (v2.1.347)

## Summary
v2.1.347 adds a warning when removing a plugin marketplace, or running `claude plugin prune`, that it can't delete a dropped plugin's saved options or secrets — the same warning `claude plugin uninstall` already got in v2.1.346 (CBP-891).

## Source
Claude Code v2.1.347

## Assessment
`src/pages/practices.html` already has a bullet (added for CBP-891) covering the v2.1.346 uninstall warning, right next to the `claude plugin prune` command example. This is a direct extension of that same warning to marketplace removal and `prune`.

## Plan
Add a new bullet directly after the existing "Uninstall may leave secrets behind" bullet in `src/pages/practices.html`, covering marketplace removal and `claude plugin prune`.

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] A new bullet covers plugin marketplace removal.
- [x] It names `claude plugin prune`.
- [x] It cross-references that this mirrors the uninstall warning.
