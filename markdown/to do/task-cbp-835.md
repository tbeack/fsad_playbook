# CBP-835: Add `claude plugin validate` `bin/` folder warning note (v2.1.336)

## Summary
Claude Code v2.1.336 added a `claude plugin validate` warning for a plugin with files in its `bin/` folder, which claude.ai refuses; `--strict` now fails on such a plugin.

## Assessment
`src/pages/practices.html`'s plugin-structure bullet list already has a bullet noting that executables under `bin/` are invokable as bare commands. Same spot — append the new validate/claude.ai-refusal gotcha there, following the precedent set by the nearby `monitors` field's `claude plugin validate` warning note.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the "Executables under `bin/` are invokable as bare commands" bullet:
   ```
   As of v2.1.336, claude plugin validate warns on a plugin with files in its bin/ folder,
   since claude.ai refuses such a plugin; --strict now fails validation for one.
   ```

## Acceptance Criteria
- The plugin structure bullet documents the new validate warning and claude.ai restriction.
- HTML is valid (no unclosed tags).

## Status
Implemented.
