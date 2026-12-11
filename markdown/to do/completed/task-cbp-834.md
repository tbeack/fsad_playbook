# CBP-834: Add in-process teammate permission prompts from Remote Control bullet (v2.1.336)

## Summary
Claude Code v2.1.336 added answering an in-process agent teammate's permission prompt from Remote Control.

## Assessment
`src/pages/practices.html`'s Agent Teams collapsible already documents `--teammate-mode in-process` and Remote Control cross-session behavior as a running bullet list. Same pattern — append one more bullet near the nested-sub-agents bullet, since this is also a teammate-spawning behavior.

## Plan
1. Open `src/pages/practices.html`.
2. In the Agent Teams collapsible's bullet list, after the "Nested sub-agents" bullet, add:
   ```
   In-process teammate permission prompts from Remote Control (v2.1.336): a permission prompt
   raised by an in-process agent teammate (--teammate-mode in-process) can now be answered from
   Remote Control, not just from the terminal that spawned it.
   ```

## Acceptance Criteria
- The Agent Teams collapsible documents the new Remote Control behavior.
- HTML is valid (no unclosed tags).

## Status
Implemented.
