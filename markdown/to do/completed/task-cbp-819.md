# CBP-819: Claude can stop one running workflow agent while others continue (v2.1.333)

## Summary
Claude Code v2.1.333 added the ability for Claude to stop one running agent of a (Dynamic) Workflow while the other agents keep running, instead of stopping or continuing the whole run.

## Assessment
`src/pages/practices.html`'s `/workflows` cheat-sheet row (~line 1850) is the existing home for workflow-run management capabilities (viewing/managing dynamic workflow runs, the v2.1.265 agent detail view). This new capability belongs there as another version-dated sentence.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the `/workflows` row's description (~line 1850), after the v2.1.265 sentence:
   ```
   As of v2.1.333, Claude can also stop a single running agent of a workflow on its own, while the rest of the run continues.
   ```

## Acceptance Criteria
- The `/workflows` cheat-sheet row documents the v2.1.333 single-agent-stop capability.
- HTML is valid (no unclosed tags).

## Status
Implemented.
