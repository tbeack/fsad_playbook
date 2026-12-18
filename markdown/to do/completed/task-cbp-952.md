# CBP-952: [Codex] Add Permission Profiles callout: separate approval for unsandboxed retries (rust-v0.179.0)

## Summary
rust-v0.179.0 requires a separate approval when Codex retries a sandboxed command without sandbox restrictions.

## Source
Codex CLI rust-v0.179.0 (#67933, "Require fresh approval for command retries outside the sandbox"): https://github.com/openai/codex/releases/tag/rust-v0.179.0

## Assessment
The release lists this under Bug Fixes, but users see a new approval prompt. The Permission Profiles collapsible (~lines 1434-1482) has approval callouts (rust-v0.158.0 terminal input approval, rust-v0.167.0 patch details). None covers retries outside the sandbox. New callout.

## Plan
1. After the "Expand patch details during approval (rust-v0.167.0)" callout, before the "Enterprise: requirements.toml" callout, add a `callout callout-tip`:
   - Title: "Separate approval for unsandboxed retries (rust-v0.179.0)"
   - Body: "When Codex retries a sandboxed command without sandbox restrictions, it asks you to approve the retry separately. Approving the sandboxed run doesn't cover the retry."
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The new callout sits between the rust-v0.167.0 callout and the Enterprise callout.
- [x] It uses the same `callout callout-tip` markup as its neighbors.
- [x] New copy has no em dashes.
