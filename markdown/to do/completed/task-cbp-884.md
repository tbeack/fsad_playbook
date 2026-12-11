# CBP-884: Add `config_tools` session settings note (rust-v0.176.0)

## Summary
rust-v0.176.0: with `config_tools` turned on, you can edit and approve proposed reasoning effort and subagent limits for the current session, or save them as defaults.

## Source
Codex CLI rust-v0.176.0

## Assessment
The multi-agent section of `src/pages/codex.html` covers per-sub-agent model and reasoning (line 1149) but not `config_tools`. The release notes don't name the config key that turns the feature on, so the copy must not invent one.

## Plan
After the code block that follows the "Per-sub-agent model and reasoning (v0.145.0)" paragraph (line 1149), add:

```html
<p style="margin-top:1rem;"><strong>Proposed session settings (rust-v0.176.0):</strong> With the <code>config_tools</code> feature turned on, Codex can propose a reasoning effort and subagent limits. You can edit and approve them for the current session, or save them as defaults.</p>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The multi-agent section mentions `config_tools`.
- [ ] It says you can apply the proposals to the session or save them as defaults.
- [ ] No invented config key appears.
- [ ] New copy has no em dashes.
