# CBP-933: Add Claude Platform built-in plugin (API docs search) to Built-in Mods table (v2.1.349)

## Summary
v2.1.349 adds Claude Platform, a built-in plugin that searches the Claude API docs as you build, on Pro, Max, and Ultra in interactive terminal sessions. Turn it off in `/plugin`.

## Source
Claude Code v2.1.349

## Assessment
The Built-in Mods table in `src/pages/practices.html` lists each built-in mod by its `/plugin` name and what it does (`cc-plugin-agents-md`, `easel`, etc.). This new built-in plugin belongs as a new row.

## Plan
Add a new row to the Built-in Mods table after `easel`, then run both build scripts.

## Acceptance Criteria
- [x] A new row documents the Claude Platform built-in plugin, its availability, and how to turn it off.
