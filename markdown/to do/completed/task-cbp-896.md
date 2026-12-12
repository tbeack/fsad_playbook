# CBP-896: Note sandbox keeps Claude Code's own program read-only; run `npm ci` outside it (v2.1.346)

## Summary
v2.1.346 changes the sandbox on macOS and Linux to keep Claude Code's own program files read-only. A project that installs Claude Code or the Agent SDK as a dependency should run `npm ci` or update that package outside the sandbox.

## Source
Claude Code v2.1.346

## Assessment
The main sandbox paragraph in `src/pages/practices.html` (the long paragraph covering Bash permission checks, dangerous-`rm` prompts, and sandboxed Bash defaults) has no mention of the sandbox's own program files being read-only.

## Plan
Append a sentence to the end of the main sandbox paragraph in `src/pages/practices.html`:

```html
As of v2.1.346, the sandbox on macOS and Linux keeps Claude Code's own program files read-only. If your project installs Claude Code or the Agent SDK as a dependency, run <code>npm ci</code> or update that package outside the sandbox.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The sandbox paragraph notes Claude Code's own program files are read-only under the sandbox.
- [x] The paragraph tells readers to run `npm ci`/updates to Claude Code or the Agent SDK outside the sandbox.
- [x] New copy has no em dashes.
