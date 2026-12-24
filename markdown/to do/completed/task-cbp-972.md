# CBP-972: [Codex] Correct approval-review text: eligible `workspace-write` sessions default to automatic review (rust-v0.180.0)

## Summary
rust-v0.180.0 changes who reviews approval requests. In eligible `workspace-write` sessions, a separate AI reviewer now approves or denies them by default. Set `approvals_reviewer = "user"` to review them yourself. Older text on the page that said Codex always asks you is corrected.

## Source
Codex CLI rust-v0.180.0: https://github.com/openai/codex/releases/tag/rust-v0.180.0
#68884. Conditions confirmed in `codex-rs/core/src/config/mod.rs` and `codex-rs/ext/guardian-reviewer/src/routing.rs` at the release tag. The `codex exec` rejection of manual approvals is in `codex-rs/exec/src/approval_warning.rs`.

## Assessment
Update existing. "Eligible" means all of these: no reviewer is set; the OpenAI provider uses its default endpoint or a recognized OpenAI API URL; `guardian_approval` is on (the default); the effective approval policy is `on-request` or `granular`; the effective permissions resolve to `workspace-write`. If any condition other than an explicit reviewer fails, the default is manual review. Managed requirements still apply.

These statements are now wrong or too narrow: the `--approve-for-me` row, the "Review Isn't Only Manual" callout, the "Guardian review (opt-in)" paragraph, the terminal input callout, the unsandboxed retry callout and the exec approval note. The page has no `approvals_reviewer` row.

The official config reference still says the CLI uses `user` by default. The release notes, the PR and the tagged source disagree with it, so this task follows the release.

## Plan
1. "Review Isn't Only Manual" callout (`src/pages/codex.html`, pre-edit line ~617).
2. `--approve-for-me` row (`src/pages/codex.html`, pre-edit line ~1055).
3. New `approvals_reviewer` row after `approval_policy` (`src/pages/codex.html`, pre-edit line ~1088).
4. Guardian paragraph in Multi-Agent Workflows (`src/pages/codex.html`, pre-edit line ~1179).
5. "Approval policy on exec" note (`src/pages/codex.html`, pre-edit line ~1344).
6. Terminal input callout (`src/pages/codex.html`, pre-edit line ~1473).
7. Unsandboxed retry callout, plus a new callout after it (`src/pages/codex.html`, pre-edit line ~1481).
8. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The Permission Profiles section lists all five eligibility conditions and the opt-out.
- [x] No text on the page says Codex always asks you, or that automatic review itself is opt-in.
- [x] The Configuration Reference has an `approvals_reviewer` row.
- [x] New copy names rust-v0.180.0 and has no em dashes.
