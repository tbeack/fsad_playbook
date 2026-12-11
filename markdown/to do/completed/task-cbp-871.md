# CBP-871: Update `sandbox.autoAllowBashIfSandboxed` row: no effect in auto mode (v2.1.345)

## Summary
v2.1.345 changes auto mode to check sandboxed Bash commands like any other. `sandbox.autoAllowBashIfSandboxed` no longer approves them in auto mode, and an ask rule on all of `Bash` asks for them too.

## Source
Claude Code v2.1.345

## Assessment
The sandbox settings table in `src/pages/practices.html` (line 2790) says the setting lets sandboxed commands run without prompts. It doesn't mention auto mode.

## Plan
Append to the end of the `sandbox.autoAllowBashIfSandboxed` description (line 2790):

```html
 As of v2.1.345, this setting no longer approves sandboxed commands in auto mode. Auto mode checks them like any other Bash command, and an ask rule on all of <code>Bash</code> asks for them too.
```

Also, in the sandbox intro paragraph (line 2771), after "for managed settings that turn the sandbox on.", add:

```html
 As of v2.1.345, this setting no longer approves sandboxed commands in auto mode.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The row says the setting no longer approves sandboxed commands in auto mode.
- [ ] The sandbox intro paragraph notes the auto mode change.
- [ ] The row doesn't claim the setting stopped working outside auto mode.
- [ ] New copy has no em dashes.
