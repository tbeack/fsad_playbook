# CBP-877: Add self-hosted runner changes, update `--system-prompt-file` row (v2.1.345)

## Summary
v2.1.345 has many self-hosted runner changes, several of them breaking: `--base-dir` edit rules, `--hooks-dir` start failures, git wrapper scripts, wrapper `--system-prompt` text that now adds to the server's prompt, `GIT_SSL_CAINFO` behind TLS proxies, `--push-outcome-on-release` timing and kept disks, on-demand runner health checks, background hooks that can run twice, and new log lines for alerts.

## Source
Claude Code v2.1.345

## Assessment
The Self-Hosted Runner collapsible in `src/pages/practices.html` (lines 2524 to 2548) covers flags up to v2.1.311. It has none of these changes. The `--system-prompt-file` row (line 2018) describes the old v2.1.281/v2.1.283 behavior.

## Plan
1. After the "Once registered..." paragraph in the Self-Hosted Runner collapsible (line 2546), add a short heading paragraph and a list:

```html
<p style="margin-top:0.75rem; font-size:0.88rem; color:var(--text-secondary);"><strong>Changes to check before you update runners to v2.1.345:</strong></p>
<ul style="padding-left:1.25rem; color:var(--text-secondary); font-size:0.88rem; line-height:2; margin-top:0.5rem;">
  <li>Breaking: on macOS and Linux, other sandboxed sessions can edit a runner's <code>--base-dir</code> only if they start in it, or allow it in user or managed settings.</li>
  <li>Breaking: with <code>--hooks-dir</code>, the runner or a session can fail to start if that folder hangs or errors for 60 seconds.</li>
  <li>Breaking: Claude Code changes what it passes to git. A custom <code>git</code> script that blocks what it doesn't know can make sessions and plugin installs fail.</li>
  <li>Breaking since v2.1.283: a wrapper's <code>--system-prompt</code> or <code>--append-system-prompt</code> text adds to the server's prompt. To replace the prompt, use the flag's <code>-file</code> form.</li>
  <li>Breaking since v2.1.283: behind a proxy that inspects TLS, set <code>GIT_SSL_CAINFO</code> to the proxy's CA file for Anthropic-managed git. <code>GIT_SSL_NO_VERIFY</code> may no longer be enough.</li>
  <li><code>--push-outcome-on-release</code>: a slow push can hold its session for up to 15 minutes, so give a runner at least 110 seconds to stop. On a kept disk, old copies of files in a resumed session can undo a teammate's work when you commit. Use a new disk for each session.</li>
  <li>On-demand runners keep trying to register, and <code>/healthz</code> doesn't answer meanwhile. Give a liveness probe two minutes or more.</li>
  <li>Background hooks in the host's <code>settings.json</code> run even if a project lists the same hook. List each hook in one place, or it can run twice.</li>
  <li>Log lines for alerts: look for <code>account workload drained</code> when a runner exits, and for <code>RefreshToken call:</code> and <code>IssueSessionToken call:</code>.</li>
</ul>
```

2. Append to the end of the `--system-prompt-file` row description (line 2018). The changelog dates this change to 2.1.283, so the row says "As of v2.1.283". Leave the `--append-system-prompt-file` row alone: "use the -file form to replace" doesn't fit an append flag.

```html
 As of v2.1.283, a self-hosted runner wrapper's <code>--system-prompt</code> text adds to the server's prompt. Use this <code>-file</code> form to replace it.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The Self-Hosted Runner collapsible lists the v2.1.345 changes, with breaking ones marked.
- [ ] The `--system-prompt-file` row says wrapper `--system-prompt` text now adds to the server's prompt.
- [ ] Log line strings appear exactly as in the changelog.
- [ ] New copy has no em dashes.
