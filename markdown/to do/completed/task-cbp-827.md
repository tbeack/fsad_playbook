# CBP-827: Cloud sessions load `.claude/skills` plugins/mods; hook `../` traversal gotcha (v2.1.335)

## Summary
Claude Code v2.1.335 added support for cloud sessions loading the plugins and mods placed in a repository's `.claude/skills`. A hook that reaches out of its own plugin's folder with `../` fails there and can block shell commands.

## Assessment
`src/pages/practices.html`'s Plugins section already has an "Auto-load from `.claude/skills/`" bullet documenting that plugin directories placed there load automatically. This is a direct extension (cloud sessions now included) plus a safety gotcha worth flagging since it can silently block shell commands in a cloud session.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the "Auto-load from `.claude/skills/`" bullet:
   ```
   As of v2.1.335, cloud sessions also load plugins and mods placed this way; a hook that reaches out of its plugin's folder with ../ fails there and can block shell commands — keep hook paths inside the plugin's own directory.
   ```

## Acceptance Criteria
- The bullet documents cloud-session loading and the `../` hook-path gotcha.
- HTML is valid (no unclosed tags).

## Status
Implemented.
