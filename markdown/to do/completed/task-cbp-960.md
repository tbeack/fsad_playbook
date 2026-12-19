# CBP-960: Add Dynamic Workflows resume-after-restart note (v2.1.353)

## Summary
v2.1.353 improves workflows: in cloud and Remote Control sessions they can continue by themselves after a restart, and a resumed one no longer reruns agents that had finished out of order.

## Source
Claude Code v2.1.353

## Plan
Add a new paragraph to the Dynamic Workflows collapsible in `src/pages/practices.html`, after the workflow size guideline note, then run both build scripts.

## Acceptance Criteria
- [x] A new paragraph documents the resume-after-restart behavior.
