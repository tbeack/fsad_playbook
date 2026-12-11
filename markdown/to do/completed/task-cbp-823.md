# CBP-823: Default auto-compact window drops to ~400K on most 1M models (v2.1.334)

## Summary
Claude Code v2.1.334 changed the auto-compact per-model auto setting to near 400K tokens on most current 1M-context models, in interactive, `-p`, and Agent SDK sessions alike. Rolling out; already on with third-party providers or telemetry off. See `/autocompact`.

## Assessment
This directly updates the figures already documented in the Context Management collapsible (`src/pages/practices.html`, ~line 2706–2724), which currently says Sonnet 5 auto-compacts at ~967K and Opus/Fable shortly before the 1M limit (v2.1.247/v2.1.260). Rather than rewriting those historical bullets, add a new bullet noting the v2.1.334 change, consistent with how prior version-dated changes were appended as new bullets rather than edited in place.

## Plan
1. Open `src/pages/practices.html`.
2. After the existing Opus/Fable bullet (~line 2723), add a new list item:
   ```
   As of v2.1.334, the default auto-compact window on most current 1M-context models is dropping to near 400K tokens — in interactive sessions, -p, and the Agent SDK alike, and already on for third-party providers and telemetry-off sessions as it rolls out elsewhere. Check or override the active threshold via /autocompact.
   ```

## Acceptance Criteria
- The Context Management collapsible documents the v2.1.334 default auto-compact window change.
- HTML is valid (no unclosed tags).

## Status
Implemented.
