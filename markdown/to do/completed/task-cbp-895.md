# CBP-895: Note Linux sandbox breaking change — `bwrap`/`socat` PATH precedence (v2.1.346)

## Summary
v2.1.346 changes (breaking, Linux) the sandbox to start your system's `bwrap` and `socat` even if others come first on `PATH`. Managed `sandbox.bwrapPath` and `sandbox.socatPath` can pick a different binary.

## Source
Claude Code v2.1.346

## Assessment
The sandbox settings table in `src/pages/practices.html` already has `sandbox.bwrapPath` and `sandbox.socatPath` rows describing them as custom paths for non-standard installs. Neither mentions the new default PATH-precedence behavior.

## Plan
Update both rows in the sandbox settings table in `src/pages/practices.html`:

```html
<tr><td><code>sandbox.bwrapPath</code></td><td>(Linux/WSL only) Custom path to the <code>bwrap</code> (bubblewrap) binary — use when bubblewrap is installed in a non-standard location on managed systems or container base images. As of v2.1.346, the sandbox starts your system's <code>bwrap</code> even when another one comes first on <code>PATH</code> (a breaking change); set this key to point at a different binary.</td></tr>
<tr><td><code>sandbox.socatPath</code></td><td>(Linux/WSL only) Custom path to the <code>socat</code> binary — use when socat is installed in a non-standard location on managed systems or container base images. As of v2.1.346, the sandbox starts your system's <code>socat</code> even when another one comes first on <code>PATH</code> (a breaking change); set this key to point at a different binary.</td></tr>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] Both rows note the sandbox now starts the system binary regardless of `PATH` order.
- [x] Both rows call this a breaking change and name v2.1.346.
- [x] New copy has no em dashes.
