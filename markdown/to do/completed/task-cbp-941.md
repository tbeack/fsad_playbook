# CBP-941: Add `sandbox.network.allowLocalPorts` setting row (macOS only) (v2.1.352)

## Summary
v2.1.352 adds `sandbox.network.allowLocalPorts` (macOS) to let sandboxed commands connect to specific localhost ports.

## Source
Claude Code v2.1.352

## Plan
Add a new row to the sandbox network settings table in `src/pages/practices.html`, after `sandbox.network.strictAllowlist`, then run both build scripts.

## Acceptance Criteria
- [x] A new table row documents `sandbox.network.allowLocalPorts` and its macOS-only scope.
