# CBP-848: Add `/plugin install <git address>` bullet (v2.1.337)

## Summary
Claude Code v2.1.337 added `/plugin install <git address>` in the terminal: type or paste a `git@`, `https://` or `owner/repo` address to install a plugin and use it right away.

## Assessment
`src/pages/practices.html`'s plugin-install bullet list (under the `claude plugin configure` / `--marketplace` install bullets) already documents each install variant one bullet at a time, in version order. Add one more bullet in the same style, right after the existing `/plugin install <plugin> --marketplace <source>` bullet (v2.1.275).

## Plan
1. Open `src/pages/practices.html`.
2. After the `/plugin install <plugin> --marketplace <source>` bullet, add:
   ```html
   <li><strong><code>/plugin install &lt;git address&gt;</code>:</strong> type or paste a <code>git@</code>,
   <code>https://</code>, or <code>owner/repo</code> address in the terminal to install a plugin straight
   from it and use it right away — no marketplace registration step first (v2.1.337).</li>
   ```

## Acceptance Criteria
- The plugin-install bullet list documents the new git-address install shortcut.
- HTML is valid (no unclosed tags).

## Status
Implemented.
