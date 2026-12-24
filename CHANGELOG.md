## Changes in This Version

### v4.1.112 — 2026-12-24

**Codex CLI rust-v0.180.0 auto-update (CBP-972 to CBP-980)**

- **CBP-972 — [Codex] Automatic approval review by default.** rust-v0.180.0 changes who reviews approval requests. In eligible `workspace-write` sessions, a separate AI reviewer now approves or denies them by default. Set `approvals_reviewer = "user"` to review them yourself. Older text on the page that said Codex always asks you is corrected.
- **CBP-973 — [Codex] Effort, verbosity and reasoning summary flags.** rust-v0.180.0 adds `--effort` to `codex exec` and `codex review`. Local runs also get `--verbosity` and `--reasoning-summary`.
- **CBP-974 — [Codex] New `codex exec` controls.** rust-v0.180.0 adds flags to local `codex exec` runs: `--service-tier`, `--approvals-reviewer`, `--web-search`, and `--read-memories` or `--no-read-memories`. The `web_search` config row now also lists the `indexed` mode.
- **CBP-975 — [Codex] Long-running MCP tasks.** rust-v0.180.0 follows long-running MCP tasks until they finish and shows live progress in the TUI and in `codex exec`. The connection must use MCP 2026-07-28. Codex checks eligible local stdio servers for it by default. HTTP servers need the `mcp_2026_07_28` feature, which is off by default.
- **CBP-976 — [Codex] Switch sessions and open settings during a turn.** rust-v0.180.0 lets you start a new session, resume a thread by name or ID, or open settings while a turn is running. The `/new` and `/clear` row no longer calls the two commands equivalent, because `/clear` still waits for the turn to end.
- **CBP-977 — [Codex] Open file links from either chat.** rust-v0.180.0 opens file links from either chat in split view. Local documents and media open in their desktop apps. Source locations stay in the sidebar.
- **CBP-978 — [Codex] `/export` no longer drops messages silently.** rust-v0.180.0 fixes `/export` leaving out messages without telling you. If Codex can't load the full history, it asks you to retry and leaves your clipboard and files unchanged.
- **CBP-979 — [Codex] Shared OpenTelemetry labels.** rust-v0.180.0 adds `[otel.resource_attributes]`. Use it to put the same labels, such as team or environment, on exported logs, traces and metrics.
- **CBP-980 — [Codex] TUI diagnostic logs on by default.** rust-v0.180.0 writes rotating TUI diagnostic logs by default and adds recent session logs to diagnostic reports.

### v4.1.111 — 2026-12-24

**Claude Code v2.1.358 updates (CBP-971)**

- **CBP-971 — [Claude] Windows auto mode checks non-literal Git Bash `rm` targets.** Updated the dangerous-`rm` paragraph in the Sandboxing section: auto mode's Windows Git Bash check now also covers a target that isn't written out literally — such as after a `cd`, or a glob like `cd out && rm -rf *` — and can approve the command once checked, instead of defaulting to asking or refusing (v2.1.358).

### v4.1.110 — 2026-12-22

**Claude Code v2.1.354 updates (CBP-961 to CBP-970)**

- **CBP-961 — [Claude] Claude Opus 5.6 released.** Added Opus 5.6 to the model comparison table and updated the `best`/`opus` alias row: Opus 5.6 is now the default Opus model on most plans and providers. 1M context; $4/$20 per MTok. A saved Opus 5.5 pick moves to `opus` automatically — on Pro and Max at once, on Team and Enterprise once an admin allows it. On Enterprise, Opus 5.6 is off at first and the default stays on Opus 5.5 until an admin turns it on (v2.1.354).
- **CBP-962 — [Claude] Claude Sonnet 5.6 released.** Added Sonnet 5.6 to the model table and updated the `sonnet` alias row: now the default Sonnet model on most plans and providers. 1M context; $2/$10 per MTok. On most Bedrock regions and Claude Platform on AWS, `sonnet` and `opusplan` now resolve to Sonnet 5.6, was 4.5 / 4.6 (v2.1.354).
- **CBP-963 — [Claude] Effort defaults to medium on Opus 5.6/Sonnet 5.6.** Updated the Default Effort by Model callout: effort now starts at `medium` on both, and a saved effort level or `/autocompact` window from Opus 5.5 or Sonnet 5.5 doesn't carry over — set it again (v2.1.354).
- **CBP-964 — [Claude] Key Dates: Opus 5.6 / Sonnet 5.6 release.** Added a Key Dates bullet for the December 21, 2026 release of both models, their pricing, and the v2.1.354 requirement (v2.1.354).
- **CBP-965 — [Claude] Fast mode for Opus 5.6 on Vertex/GCP.** Updated the `/fast` row: fast mode is now available for Opus 5.6 on Google Cloud's Agent Platform (Vertex) and Claude Models on Google Cloud, not yet on Bedrock's Mantle endpoint; new terminal/VS Code sessions stay on Opus 5.5 where Opus 5.6 can't run fast (v2.1.354).
- **CBP-966 — [Claude] `Shift+Up`/`Shift+Down` effort shortcut.** Added a Keyboard Shortcuts row: raise or lower effort by one step, on cloud sessions and the newest models only (`Ctrl+X` then `=`/`-` on Apple Terminal) (v2.1.354).
- **CBP-967 — [Claude] Sending local files to connectors.** Updated the `/mcp` row: Claude can now send local files to a supporting connector and save files it offers under `connector-downloads` in `~/.claude/projects` — terminal, VS Code, and desktop app only (v2.1.354).
- **CBP-968 — [Claude] `sandbox.filesystem.ask`.** Added this setting to the sandbox filesystem table: paths that stay blocked until you allow them on a prompt, a middle ground between always-allowed and never-allowed paths (v2.1.354).
- **CBP-969 — [Claude] `MEMORY.md` load-limit warning.** Updated the "Ignoring MEMORY.md" card: Claude Code now warns at start-up and in `/status` when a project's `MEMORY.md` is over its 200-line or 25KB load limit (v2.1.354).
- **CBP-970 — [Claude] To-do tools off by default on Bedrock/AWS Sonnet.** Updated the Todo Tools card: `sonnet` and `opusplan` now resolve to Sonnet 5.6 on most Bedrock regions and Claude Platform on AWS, which turns the to-do list off there unless `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` is set (v2.1.354).

### v4.1.109 — 2026-12-19

**Claude Code v2.1.353 updates (CBP-953 to CBP-960)**

- **CBP-953 — [Claude] Skills from MCP servers, now GA.** Updated the Skills from MCP servers note: this is now generally available, no longer a beta feature (v2.1.353).
- **CBP-954 — [Claude] `earlier_results` in JSON output.** Updated the `--output-format json` row: the response now adds `earlier_results` — the answers of earlier turns — when a background task or another session's message starts a later turn (v2.1.353).
- **CBP-955 — [Claude] `Ctrl+X d` to deny and continue.** Updated the blocked-action prompt note: press `Ctrl+X` then `D` to deny a blocked site or command and move straight to the next prompt (v2.1.353).
- **CBP-956 — [Claude] Opus 4.1 retirement dates.** Added a Key Dates bullet: Opus 4.1 retires on Amazon Bedrock on January 8, 2027, having already retired on Vertex AI on September 14, 2026; Claude Code now warns when a session is still pinned to it (v2.1.353).
- **CBP-957 — [Claude] `claude doctor` Claude in Chrome section.** Updated the Claude in Chrome note: `claude doctor` now shows when your organization's policy disables it and names the policy key (v2.1.353).
- **CBP-958 — [Claude] Settings precedence for `disableAllHooks` and siblings.** Updated the `disableAllHooks` entry: it, `disableSkillShellExecution`, and `skipWebFetchPreflight: false` set in user settings now win over a project's checked-in `settings.json`, but not over `settings.local.json` (v2.1.353).
- **CBP-959 — [Claude] Auto mode shows block rules up front.** Updated the auto mode settings note: introduces `autoMode.soft_deny` alongside `hard_deny`, and auto mode now shows Claude your `permissions.deny`, `soft_deny`, and `hard_deny` rules on every provider so it runs into fewer blocks (v2.1.353).
- **CBP-960 — [Claude] Workflows resume after a restart.** Added a Dynamic Workflows note: in cloud and Remote Control sessions, a workflow can continue by itself after a restart without rerunning agents that had already finished (v2.1.353).

### v4.1.108 — 2026-12-18

**Codex CLI rust-v0.179.0 auto-update (CBP-947 to CBP-952)**

- **CBP-947 — [Codex] Conversation only shortcut.** Added a Keyboard Shortcuts row: press `Ctrl+X` then `o` to hide both sidebars and focus on the conversation. Your draft stays (rust-v0.179.0).
- **CBP-948 — [Codex] `/tui` transcript select mode.** Updated the `/tui` row: in select mode, copy transcript text with Vim-style motions and press `Enter` to open a link. You can also expand one command inside a grouped transcript entry (rust-v0.179.0).
- **CBP-949 — [Codex] `/mcp login` autocomplete.** Updated the `/mcp login` row: the command now autocompletes MCP server names (rust-v0.179.0).
- **CBP-950 — [Codex] Pin Cloud tasks in the Agents overview.** Updated the `codex agents` row: you can pin Cloud tasks in the Agents overview. When shared sections aren't available, the pins stay on this device only (rust-v0.179.0).
- **CBP-951 — [Codex] Open files from the TUI sidebar.** Added a Terminal Workspace note: on macOS and Linux, you can open a file from the TUI sidebar or show it in your desktop file manager (rust-v0.179.0).
- **CBP-952 — [Codex] Separate approval for unsandboxed retries.** Added a Permission Profiles callout: when Codex retries a sandboxed command without sandbox restrictions, it asks you to approve the retry separately (rust-v0.179.0).

### v4.1.107 — 2026-12-18

**Claude Code v2.1.352 updates (CBP-939 to CBP-946)**

- **CBP-939 — [Claude] `/code-review --stack`.** Updated the `/code-review` row: `--stack` reviews a branch and the branches it's stacked on in one run, with findings grouped by branch; with `--comment`, each finding goes to its own branch's pull request (v2.1.352).
- **CBP-940 — [Claude] Deny/ask rules on one MCP tool parameter.** Updated the `Tool(param:value)` note: deny and ask rules can now target one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)` (v2.1.352).
- **CBP-941 — [Claude] `sandbox.network.allowLocalPorts`.** Added this setting to the sandbox network table (macOS only): lets sandboxed commands connect to specific localhost ports, such as a local dev server or database (v2.1.352).
- **CBP-942 — [Claude] Fast mode on Claude Models on Google Cloud.** Updated the `/fast` row: fast mode is now available there for Opus 5.5 and the newest Fable, except in Claude Desktop, falling back to standard speed if refused (v2.1.352).
- **CBP-943 — [Claude] `OTEL_LOG_TOOL_NAMES`.** Added this env var to the Opt-in Detail Levels callout: logs MCP, skill, and plugin names — without tool inputs — on the tool, `skill_activated`, and `plugin_loaded` events (v2.1.352).
- **CBP-944 — [Claude] `pluginRedirects` managed setting.** Added a row to the Turn mods off table: administrators can move everyone from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options (v2.1.352).
- **CBP-945 — [Claude] `/diff` repository tabs.** Updated the `/diff` row: shows a tab per repository in your session — including one added with `/add-dir` — and works in sessions started in a folder holding several repositories (v2.1.352).
- **CBP-946 — [Claude] Rust support in `/claude-api`.** Added a row to the `/claude-api` skill table: in Rust projects, the skill now reaches for the Anthropic SDK for Rust instead of suggesting cURL (v2.1.352).

### v4.1.106 — 2026-12-17

**Claude Code v2.1.349 updates (CBP-929 to CBP-938)**

- **CBP-929 — [Claude] Default subagent concurrency raised to 64.** Updated the `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` row: the default is now `64`, or `32` on a machine with 4 GB of memory or less, up from `20` (v2.1.349).
- **CBP-930 — [Claude] `CLAUDE_CODE_WEB_SEARCH_MODEL`.** Added this env var to the hardening table: it chooses the model that runs web searches and summarizes the results (v2.1.349).
- **CBP-931 — [Claude] Subscribe to MCP server events (beta).** Updated the `/mcp` row: Claude Code can now subscribe to events an MCP server sends during a session, not just respond to tool calls — opt-in beta on Pro, Max, and Ultra (v2.1.349).
- **CBP-932 — [Claude] Sign-in prompt for MCP/connector auth mid-call.** Updated the `/mcp` row: an MCP server or claude.ai connector that asks for authentication during a tool call now shows a sign-in prompt at once instead of the call failing silently (v2.1.349).
- **CBP-933 — [Claude] New built-in mod: Claude Platform.** Added a row to the Built-in Mods table: it searches the Claude API docs as you build, on Pro, Max, and Ultra in interactive terminal sessions; turn it off in `/plugin` (v2.1.349).
- **CBP-934 — [Claude] `git status`/`diff`/`log` ask first outside auto mode.** Updated the auto mode callout: these commands now ask first outside auto mode; in auto mode they still run without asking, but only inside a trusted folder (v2.1.349).
- **CBP-935 — [Claude] Sandbox network prompt moves after the turn.** Updated the `sandbox.network.allowedDomains` row: a command to a site you haven't allowed now fails at once, and a card asks about it after the turn — `Ctrl+X O` allows it for the session, `Ctrl+X Y` allows it always (v2.1.349).
- **CBP-936 — [Claude] Auto mode re-asks about a subagent's blocked command.** Updated the auto mode callout: it now asks about a command it blocked in a subagent once that subagent has finished, instead of leaving the block unresolved (v2.1.349).
- **CBP-937 — [Claude] Background commands can keep waiting past the 2-hour limit.** Updated the Monitor tool note: in cloud, `-p`, and Agent SDK sessions, Claude can keep waiting for a long background job at its two-hour limit, or resume it later (v2.1.349).
- **CBP-938 — [Claude] Memory-pressure-stopped background commands can restart.** Updated the `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP` row: Claude can now restart a background command stopped for low memory to keep waiting or resume the job (v2.1.349).

### v4.1.105 — 2026-12-16

**Codex CLI rust-v0.178.0 updates (CBP-920 to CBP-928)**

- **CBP-920 — [Codex] GPT-6.3 Astra is the default for new chats.** Updated the OpenAI provider row: eligible consumer and business accounts with no model configured now start new chats on GPT-6.3 Astra. **Try in this thread** switches models without changing your saved default (rust-v0.178.0).
- **CBP-921 — [Codex] New `/persistent` command.** Added a `/persistent` row: it turns Persistent mode on or off in supported chats, and `Tab` steers the current turn, even while it sleeps (rust-v0.178.0).
- **CBP-922 — [Codex] Run `/goal` on its own.** Updated the `/goal` row and the goals note in Workflows: in supported chats you can run `/goal` by itself, then send your task (rust-v0.178.0).
- **CBP-923 — [Codex] Custom MCP footer from `/statusline`.** Updated the `/statusline` row: in local chats you can pick a custom MCP footer without an experimental setting or a restart (rust-v0.178.0).
- **CBP-924 — [Codex] `/status` shows monthly spending.** Updated the `/status` row: it shows monthly spending for supported providers and gateways, and Codex warns you at 70% and 85% of your spending limit (rust-v0.178.0).
- **CBP-925 — [Codex] Fuller `codex exec --json` output.** Added a CI/CD note: `codex exec --json` now reports the tool calls, hook prompts and subagent activity it used to leave out. It also labels warnings, so scripts can tell them apart from errors (rust-v0.178.0).
- **CBP-926 — [Codex] `codex exec resume` and `fork` keep model settings.** Added a CI/CD note: both commands keep the saved model, provider and reasoning effort unless you override them. They also add piped input to the end of an explicit prompt (rust-v0.178.0).
- **CBP-927 — [Codex] `codex exec` waits for active goals.** Added a CI/CD note: when a goal is active, `codex exec` waits for the goal's follow-up turns before it returns the final answer (rust-v0.178.0).
- **CBP-928 — [Codex] Cloud chats on Windows and a `$` skill picker.** Updated the Codex Cloud section: Windows users can open Cloud chats through the experimental `/agents` integration. In a Cloud chat, type `$` to pick uploaded skills, built-in ChatGPT skills or skills from installed plugins (rust-v0.178.0).

### v4.1.104 — 2026-12-16

**Claude Code v2.1.348 updates (CBP-912 to CBP-919)**

- **CBP-912 — [Claude] `/code-review` hides minor findings by default.** Updated the `/code-review` row: in the terminal and cloud, on Opus 5.5 and on Fable below max effort, it now looks for missed bugs and hides minor findings; `--include-nits` or `--include-pre-existing` shows them (v2.1.348).
- **CBP-913 — [Claude] Windows home-folder `rm` refusal (narrower scope).** Updated the sandbox/`rm` safety note: Windows now refuses an `rm` of your home folder typed directly into a Git Bash command, but not one inside a script, `bash -c`, or PowerShell (v2.1.348).
- **CBP-914 — [Claude] Blocked-command prompt can allow pipes/`&&` for the session.** Updated the auto mode blocked-action note: the allow prompt can now always-allow a blocked command that uses pipes or `&&` for the rest of the session, not just once (v2.1.348).
- **CBP-915 — [Claude] `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`.** Added this env var to the hardening table: with it set, `claude -p` restores a damaged `~/.claude.json` from its newest good backup instead of exiting (v2.1.348).
- **CBP-916 — [Claude] `MEMORY.md` is no longer a strict instruction.** Updated the auto-memory anti-pattern note: `MEMORY.md` is now weighed like a preference rather than an instruction Claude must follow exactly — put rules Claude must always obey in `CLAUDE.md` (v2.1.348).
- **CBP-917 — [Claude] OTel now names third-party plugins/skills by default.** Updated the Opt-in Detail Levels note: cost/token/API request data now names third-party plugins and their skills by default when signed in to Claude; set `OTEL_LOG_TOOL_DETAILS=0` to keep those names out (v2.1.348).
- **CBP-918 — [Claude] `UserPromptSubmit` hook gets `attachments`.** Updated the hook events table: `UserPromptSubmit` input now includes `attachments` — the images and documents sent with the prompt, with a file path for each image (v2.1.348).
- **CBP-919 — [Claude] Fullscreen shortcuts: select-from-cursor and open-link.** Added two keyboard shortcuts: `Shift+Left` at an empty prompt shows a cursor to select text from, and `Ctrl+]` opens the link under it (v2.1.348).

### v4.1.103 — 2026-12-15

**Claude Code v2.1.347 updates (CBP-903 to CBP-911)**

- **CBP-903 — [Claude] `/desktop` for API key and Console accounts.** Updated the `/desktop` row: it and the new `claude --desktop` flag now work for people signed in with an API key or a Console account, not just Claude app accounts. `/desktop` asks before it copies your session to Claude Desktop (v2.1.347).
- **CBP-904 — [Claude] Prompt to allow a blocked action.** Added a note: when auto mode stops without permission to act, Claude Code now shows a prompt to allow it. In the terminal, `Ctrl+X` then `Y` always allows it, `Ctrl+X` then `O` allows it once (v2.1.347).
- **CBP-905 — [Claude] Hard refusal on dangerous `rm` targets.** Updated the sandbox/`rm` safety note: macOS, Linux, and WSL now refuse outright to `rm` your home folder, the whole disk, or a top-level system folder, even from inside a script. Not on self-hosted runners or with a temporary config folder (v2.1.347).
- **CBP-906 — [Claude] `/logout` names un-revoked MCP logins.** Updated the `/logout` row: it and `claude auth logout` now name any MCP server logins they couldn't revoke, instead of leaving a stale server-side session unmentioned (v2.1.347).
- **CBP-907 — [Claude] Plugin marketplace removal can leave secrets behind.** Added a note: removing a plugin marketplace, or running `claude plugin prune`, now warns when it can't delete a dropped plugin's saved options or secrets, the same way plugin uninstall already does (v2.1.347).
- **CBP-908 — [Claude] Skills from MCP servers (beta).** Added a note to the `/mcp` row: Claude Code can load skills directly from an MCP server on Bedrock, Vertex, Foundry, and other clouds (not in `claude -p`), once an admin sets `disableDirectMcpSkills` to `false` in managed settings (v2.1.347).
- **CBP-909 — [Claude] MCP tasks reach forks and more apps.** Updated the `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` row: backgrounded MCP tool calls (MCP tasks) now also work in forks, in subagents in VS Code and Claude Desktop, and in both apps on Bedrock, Vertex, and Foundry. `CLAUDE_CODE_DISABLE_MCP_TASKS=1` turns them off (v2.1.347).
- **CBP-910 — [Claude] OTel HTTP retries, IPv6, basic auth.** Added a note: OpenTelemetry exports over HTTP now retry when the collector can't be reached, and `OTEL_EXPORTER_OTLP_ENDPOINT` accepts IPv6 addresses and a `user:password@` prefix (v2.1.347).
- **CBP-911 — [Claude] Device-management sign-in and expiry warnings.** Updated the `/login` row: organizations can set up company sign-in through device management with `inferenceIdpOidc` and `ANTHROPIC_BASE_URL` in managed settings, with no `apiKeyHelper` script needed. Claude Code also warns in the last 7 days before an Enterprise Admin Console sign-in expires, including in `claude auth status` (v2.1.347).

### v4.1.102 — 2026-12-12

**Codex CLI rust-v0.177.3 updates (CBP-900 to CBP-902)**

- **CBP-900 — [Codex] GPT-6.3 Astra is the new default model.** Added `gpt-6.3-astra` to the OpenAI row. It's now the default model in the bundled catalog (rust-v0.177.3).
- **CBP-901 — [Codex] GPT-6.3 Astra on Amazon Bedrock.** Added it to the Bedrock row and the Amazon Bedrock section. Bedrock Runtime gets global and US cross-region profiles for it (rust-v0.177.3).
- **CBP-902 — [Codex] GPT-6.3 Astra on Vertex AI.** Added it to the Google Cloud Vertex AI row. Codex hides Fast mode on Vertex AI, since Vertex AI doesn't support it (rust-v0.177.3).

### v4.1.101 — 2026-12-12

**Claude Code v2.1.346 updates (CBP-889 to CBP-899)**

- **CBP-889 — [Claude] `sandbox.allowNewRepositories`.** Added this macOS setting to the sandbox table: with it on, sandboxed commands can clone or create a git repository inside your project (v2.1.346).
- **CBP-890 — [Claude] Plugin `bin/` check is now a note.** Updated the `bin/` bullet: `claude plugin validate` reports files in a plugin's `bin/` folder as a note instead of a warning, so `--strict` no longer fails validation over it (v2.1.346).
- **CBP-891 — [Claude] Plugin uninstall may leave secrets behind.** Added a note: `claude plugin uninstall` and `/plugin` now warn when a plugin's saved options or secrets may not have been deleted, with what to do next (v2.1.346).
- **CBP-892 — [Claude] More on OTel trace spans.** Added a note: spans now carry the request's settings and the names of the tools offered to the model, and get `error.type` more broadly. A failed turn now has the status `error` on its span (v2.1.346).
- **CBP-893 — [Claude] `OTEL_LOG_SYSTEM_PROMPTS`.** Added this env var to Distributed Traces: it puts your custom and appended system prompts on trace spans in terminal and SDK sessions. Off by default (v2.1.346).
- **CBP-894 — [Claude] `cc_entrypoint` gateway metadata.** Added a note to Enterprise Configuration: requests through an LLM gateway now carry `cc_entrypoint`, the Claude Code app in use, inside `metadata.user_id`. `CLAUDE_CODE_ATTRIBUTION_HEADER=0` leaves it out (v2.1.346).
- **CBP-895 — [Claude] Linux sandbox: `bwrap`/`socat` PATH precedence (breaking).** Updated the `sandbox.bwrapPath` and `sandbox.socatPath` rows: the sandbox now starts your system's `bwrap` and `socat` even if others come first on `PATH`; these keys pick a different binary (v2.1.346).
- **CBP-896 — [Claude] Sandbox keeps Claude Code's own program read-only.** Added a sandbox note: if your project installs Claude Code or the Agent SDK as a dependency, run `npm ci` or update that package outside the sandbox (v2.1.346).
- **CBP-897 — [Claude] Auto mode checks hook script edits.** Added a note: auto mode now also checks Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run (v2.1.346).
- **CBP-898 — [Claude] `claude -p` exit status on a failed prompt build.** Added a note: `claude -p` with text or JSON output now exits with status 1, not 0, when a skill or custom command can't build its prompt (v2.1.346).
- **CBP-899 — [Claude] Background MCP tool results saved to a file.** Added a note: a backgrounded MCP tool's result over 50,000 characters is now saved to a file instead of staying in context; a tool can raise this with `anthropic/maxResultSizeChars` (v2.1.346).

### v4.1.100 — 2026-12-11

**Claude Code v2.1.345 and Codex CLI rust-v0.176.0 to rust-v0.177.1 updates (CBP-866 to CBP-888)**

- **CBP-866 — [Claude] `/release-notes` is now `/changelog`.** Renamed the `/release-notes` row to `/changelog`. It shows what's new since your last update, and you can search it. The old name still works (v2.1.345).
- **CBP-867 — [Claude] `/login` sign-in options.** Updated the `/login` row: orgs managed in the Enterprise Admin Console can sign in with Workforce Identity (Vertex AI) or Microsoft Entra ID (Foundry) instead of gcloud or az. Workforce Identity admins must register a redirect address ending in `/gateway-sign-in/callback` before people update. `claude login` and `claude logout` now point to `claude auth login` and `claude auth logout` (v2.1.345).
- **CBP-868 — [Claude] Resume workflows with `p`.** Updated the `/workflows` row: press `p` to resume a workflow that failed or that you stopped. Agents that already finished don't run again (v2.1.345).
- **CBP-869 — [Claude] New hook input fields.** Tool, permission and Stop hooks now get `model` and `context_window.context_window_size` in their input (v2.1.345).
- **CBP-870 — [Claude] Background hook failures show up.** Updated the async hooks note: you now see when a background hook fails, and Claude gets the message from an `async` hook that exits with code 2 (v2.1.345).
- **CBP-871 — [Claude] `sandbox.autoAllowBashIfSandboxed` in auto mode.** Auto mode now checks sandboxed Bash commands like any other command. This setting no longer approves them in auto mode, and an ask rule on all of `Bash` asks for them too (v2.1.345).
- **CBP-872 — [Claude] Auto mode ignores approvals from skill, command and agent hooks.** Added an auto mode note: approvals from hooks in skills, commands and agents don't count. Hooks in your settings and plugins can still approve (v2.1.345).
- **CBP-873 — [Claude] `permissions.webFetchAllowRulesSkipAsk`.** Added this managed setting to Notable settings.json Keys. With it, Claude fetches the sites you allow without asking, even when a rule makes it ask about all other sites (v2.1.345).
- **CBP-874 — [Claude] `sandbox.allowManagedExcludedCommandsOnly`.** Added this managed setting to the sandbox table. With it, only admins can exclude commands from the sandbox (v2.1.345).
- **CBP-875 — [Claude] Sandbox: invalid managed values apply, runtime on PATH.** Added a sandbox note. Managed `sandbox` settings with an invalid value are no longer ignored, so they can restrict commands or stop startup. `claude doctor` lists most of them. The sandbox also looks for `@anthropic-ai/sandbox-runtime` on your PATH. If Java tools lose network access, reinstall it with `--prefix ~/.npm-global` (v2.1.345).
- **CBP-876 — [Claude] OpenTelemetry additions.** Added an OTel note: `canonical_model` names a model the same way on every provider, OTel now reports each request's cost and context window size, and a new event fires when a plugin doesn't load (v2.1.345).
- **CBP-877 — [Claude] Self-hosted runner changes.** Added a list of self-hosted runner changes, several of them breaking: `--base-dir` edit rules, `--hooks-dir` start failures, git wrapper scripts, `GIT_SSL_CAINFO` behind TLS proxies, `--push-outcome-on-release` timing and kept disks, on-demand runner health checks, background hooks that can run twice, and new log lines for alerts. The `--system-prompt-file` row now says that wrapper `--system-prompt` text adds to the server's prompt (v2.1.345).
- **CBP-878 — [Claude] `claude purge` exit status.** Updated the `claude purge` row: it exits with status 1 and lists what to delete by hand when `~/.claude/projects`, or a project folder in it, is a symlink. On Windows it does the same in a few setups, such as `~/.claude` linked to a network share (v2.1.345).
- **CBP-879 — [Claude] Plan mode picks its own agents.** Updated the Plan Mode card: Claude now decides whether to use Explore and Plan agents, and suggests plan mode only when the right approach is unclear (v2.1.345).
- **CBP-880 — [Claude] Shift-click selection.** Added a shortcut row: in fullscreen mode, click where the text starts, then Shift-click where it ends to select it without dragging. It works in terminals that pass Shift-clicks to Claude Code (v2.1.345).
- **CBP-881 — [Claude] `/fast` usage credits and Remote Control switch.** Updated the `/fast` row: subscribers see a notice that fast mode uses usage credits, at startup when it's on and in `/fast`. Remote Control gets a Fast mode switch in the model menu at claude.ai/code where fast mode is available. It needs Claude Code v2.1.340 or later (v2.1.345).
- **CBP-882 — [Codex] `codex agents`: archived chats, state kept on switch.** Updated the `codex agents` row: search archived chats from the Agents overview, browse their history, and press `R` to restore one. Archived chats open read-only (rust-v0.176.0). Switching between conversations, side chats and Command Center tasks now keeps live output and editor state (rust-v0.177.0).
- **CBP-883 — [Codex] Attach several images at once.** Updated the Image attach row: you can paste several image files at once and view images in the transcript pager (rust-v0.176.0).
- **CBP-884 — [Codex] `config_tools` session settings.** Added a note: with `config_tools` on, you can edit and approve proposed reasoning effort and subagent limits for the current session, or save them as defaults (rust-v0.176.0).
- **CBP-885 — [Codex] `codex exec --json` events.** `codex exec --json` now reports message phases and subagent creation events (rust-v0.176.0).
- **CBP-886 — [Codex] `/plugins` in Cloud.** Updated the `/plugins` row: in Cloud, `/plugins` searches your installed ChatGPT plugins, and you can mention them with autocomplete (rust-v0.177.0).
- **CBP-887 — [Codex] `/vim` counts and new bindings.** Updated the `/vim` row: Vim mode takes counts such as `3w` and `2dd`, and adds the `P`, `X` and `S` bindings (rust-v0.177.0).
- **CBP-888 — [Codex] OTel through a managed gateway.** Added a note: Codex can export OpenTelemetry signals through your managed gateway with the credentials you already use (rust-v0.177.0).

### v4.1.99 — 2026-12-10

**Claude Code v2.1.341 and Codex CLI rust-v0.175.0 updates (CBP-861 to CBP-865)**

- **CBP-861 — [Claude] `customHeadersHelper` gateway setting.** Added a bullet to Notable settings.json Keys: `customHeadersHelper` runs a command that adds HTTP headers to model requests, for gateways that need a short-lived token (v2.1.341).
- **CBP-862 — [Claude] `sandbox.credentials.preset` default change.** Updated the `sandbox.credentials` row: sandboxed commands no longer read saved SSH keys, cloud credentials, and similar login files by default as of v2.1.341; set `sandbox.credentials.preset` to `"none"` to restore access, or use `sandbox.filesystem.allowRead` for a single file.
- **CBP-863 — [Codex] Removed `codex cloud` and `codex apply`; added `codex exec --cloud`.** Updated the Codex Cloud section: the legacy `codex cloud` and `codex apply` commands are removed; use `codex exec --cloud` for non-interactive Cloud runs from scripts (rust-v0.175.0).
- **CBP-864 — [Codex] `tui.max_conversation_width` config key.** Added a row to the Codex config table: set this to a column count to limit conversation and prompt-box width on wide terminals (rust-v0.175.0).
- **CBP-865 — [Claude] `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1`.** Added an env var row: as of v2.1.341 (rolling out), `claude -p` stops before resuming a session that belongs to a different account or API key; set this var or pass `--allow-account-switch` to skip the dialog in CI pipelines (v2.1.341).

### v4.1.98 — 2026-12-09

**Claude Code v2.1.340 updates (CBP-856 to CBP-860)**

- **CBP-856 — [Claude] `acceptEdits` mode: `mv` ask behavior.** Added a note to the Permission Modes section: as of v2.1.340, `acceptEdits` mode asks for approval before every `mv` command; headless, background, and scheduled runs in that mode need a `Bash(mv *)` allow rule.
- **CBP-857 — [Claude] `lockedEffortLevel` managed setting.** Added a bullet after `maxEffortLevel` in Notable settings.json Keys: `lockedEffortLevel` pins the effort level for all org sessions (users cannot change it), distinct from `maxEffortLevel` which only caps the maximum (v2.1.340).
- **CBP-858 — [Claude] Auto mode blocks MCP browser/simulator actions.** Appended a note to the auto mode paragraph: auto mode now blocks browser and simulator actions from MCP servers — such as Playwright clicks — when the safety check flags them, even if an allow rule would otherwise permit the action (v2.1.340).
- **CBP-859 — [Claude] 64 KB frontmatter size limit.** Added a note to the Frontmatter Reference section: skills, commands, and agents from a project or plugin do not load when their frontmatter exceeds 64 KB; run `/status` to find rejected files (v2.1.340).
- **CBP-860 — [Claude] `managed.require_loaded_settings` Gateway setting.** Added a bullet after `requiredMinimumVersion`/`requiredMaximumVersion`: the Gateway refuses requests from Claude Code sessions that have not loaded the organization's managed settings (v2.1.340).

### v4.1.97 — 2026-12-08

**Claude Code v2.1.339 updates (CBP-851 to CBP-855)**

- **CBP-851 — [Claude] Code Mode: Remote Control, `/background`, `/fork`, live output.** Updated the Code Mode paragraph: Remote Control, `/background`, and `/fork` are now available in Code Mode; running commands in a Remote Control session also offer a "View live output" action (v2.1.339).
- **CBP-852 — [Claude] Mods API: `messages`, `tools`, `from` on `$.model.complete`/`.stream`.** Updated the mods API paragraph: `$.model.complete` and `$.model.stream` now accept `messages`, `tools`, and a `from` option; pass `from` to continue a conversation from its cached prefix (v2.1.339).
- **CBP-853 — [Claude] Hooks: `built_in` field in MCP server hook input.** Added a note after the MCP observability code block: the MCP server object in hook input now includes a `built_in` boolean; Claude Desktop sets it on its own servers, some of which run commands or control the computer (v2.1.339).
- **CBP-854 — [Claude] Remote Control: opt-in ask behavior and `disableRemoteControl` change.** Added two bullets to the Remote Control section: Remote Control now asks in the terminal before it turns on by default; and to restore Remote Control where `disableRemoteControl: true` turned it off, remove that key from your settings files (v2.1.339).
- **CBP-855 — [Claude] Auto mode safety check ending warning.** Appended a note to the auto mode paragraph: sessions that connect to Anthropic directly or through a gateway — and do not get the server-side safety check that replaces it — see a warning that auto mode's built-in safety check is ending; sessions with hooks that edit tool input also receive a notice (v2.1.339).

### v4.1.96 — 2026-12-05

**Claude Code v2.1.337 updates (CBP-847 to CBP-850)**

- **CBP-847 — [Claude] Mods API: `overflowY`, `ui.key` chords, `Progress` spinner, clickable Markdown paths, picture cards.** Updated the mods API paragraph: a pane can set `overflowY="scroll"`, `ui.key` accepts previously-unbound chords, a running `Progress` component shows a spinner, file paths in a mod's Markdown are clickable, and a `Button` can hold `Box` and `Image` elements as a picture card (v2.1.337).
- **CBP-848 — [Claude] `/plugin install <git address>`.** Added a plugin-install bullet: type or paste a `git@`, `https://`, or `owner/repo` address in the terminal to install a plugin straight from it and use it right away, with no marketplace registration step first (v2.1.337).
- **CBP-849 — [Claude] UI "Run in background" for any running skill.** Updated the `background` frontmatter row: you can now also move an already-running skill to the background from the UI in Desktop, cloud, and Remote Control sessions (not on third-party providers); `background: false` keeps it from being moved there (v2.1.337).
- **CBP-850 — [Claude] `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR`.** Added an env var row: `claude -p` and SDK runs now end with `is_error: true` and exit code 1 when auto mode couldn't check whether an action needed approval; this var opts back out (v2.1.337).

### v4.1.95 — 2026-12-04

**Codex CLI rust-v0.173.0 and rust-v0.174.0 updates (CBP-837 to CBP-846)**

- **CBP-837 — [Codex] `codex --cloud` and `--env`.** Added a CLI flags table row and updated the Codex Cloud code block: start a Cloud chat from the terminal with `codex --cloud`, reopen one with `codex resume --cloud`, and select a Cloud environment with `--env <ENV_ID>` (rust-v0.174.0).
- **CBP-838 — [Codex] `/status` tabbed report.** Updated the `/status` row: the command now opens a tabbed report covering live usage, rate limits, and confirmed permissions; copy any field or the full report (rust-v0.174.0).
- **CBP-839 — [Codex] Hook `onFailure = "block"`.** Updated the hooks configuration paragraph and code example: synchronous command and MCP tool hooks now accept `onFailure = "block"` so a failed `PreToolUse` check can block the tool without needing exit code 2 (rust-v0.173.0).
- **CBP-840 — [Codex] `/diff` panel and file citations.** Updated the `/diff` row: the diff opens in a panel beside the chat, file citations show the cited line range highlighted, and supported terminals preview Markdown images in replies (rust-v0.174.0).
- **CBP-841 — [Codex] Reasoning summaries in `/config`.** Updated the `/config` row: a reasoning summary picker under Sessions lets you choose Auto, Concise, Detailed, or None (rust-v0.174.0).
- **CBP-842 — [Codex] Status line row alignment.** Updated the `/statusline` row: each status line row now supports alignment — left, center, right, or spread (rust-v0.173.0).
- **CBP-843 — [Codex] MCP connection sharing by default.** Added an MCP section paragraph: Codex shares MCP connections by default, and older local servers that need `initialize` as their first request also work (rust-v0.173.0).
- **CBP-844 — [Codex] Agent Command Center docks beside conversation.** Updated the Terminal Workspace paragraph: the Agent Command Center now docks beside the full-screen conversation on wide terminals (tui_workspace, on by default) (rust-v0.174.0).
- **CBP-845 — [Codex] Vertex AI terminal sign-in on by default.** Updated the Vertex AI provider row: terminal sign-in is on by default for Vertex AI and custom gateways — no need to enable `gcp_setup_wizard`; compatible HTTPS gateways fill the model picker from their `/models` endpoint (rust-v0.174.0).
- **CBP-846 — [Codex] `codex exec` approval policy.** Added a Headless Execution paragraph: `codex exec` honors configured approvals for new chats and inherits the saved approval policy and reviewer when you resume or fork a session (rust-v0.174.0).

### v4.1.94 — 2026-12-04

**Claude Code v2.1.336 updates (CBP-831 to CBP-836)**

- **CBP-831 — [Claude] `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS`.** Added a retry-watchdog env var row: unattended retry mode can now end a subagent's wait at some usage limits instead of sleeping until they reset (v2.1.336).
- **CBP-832 — [Claude] `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`.** Updated the Monitor Tool collapsible: this new env var lengthens the default time limit of background shell commands in the Agent SDK and cloud sessions, leaving foreground timeouts alone (v2.1.336).
- **CBP-833 — [Claude] Notice when automatic compaction gives up.** Updated the Context Management collapsible: Claude Code now says explicitly when automatic compaction gives up (v2.1.336).
- **CBP-834 — [Claude] In-process teammate permission prompts from Remote Control.** Updated the Agent Teams collapsible: a permission prompt from an in-process agent teammate can now be answered from Remote Control (v2.1.336).
- **CBP-835 — [Claude] `claude plugin validate` `bin/` warning.** Updated the plugin structure bullet: validate now warns on a plugin with files in its `bin/` folder, which claude.ai refuses, and `--strict` fails such a plugin (v2.1.336).
- **CBP-836 — [Claude] Mods API: `$.process.open` and `view.isScrolledBack`.** Updated the mods API paragraph: a new call holds a long-lived child process for a mod, and a new property tells a mod when the fullscreen transcript is scrolled away from the bottom (v2.1.336).

### v4.1.93 — 2026-12-03

**Claude Code v2.1.335 updates (CBP-826 to CBP-830)**

- **CBP-826 — [Claude] `claude mcp add --web`.** Updated the `/mcp` cheat-sheet row: a new CLI flag adds a remote MCP server as a claude.ai connector straight from the terminal, on paid plans (v2.1.335).
- **CBP-827 — [Claude] Cloud sessions load `.claude/skills` plugins/mods.** Updated the "Auto-load from `.claude/skills/`" bullet: cloud sessions now also load plugins and mods placed this way, with a gotcha — a hook that reaches out of its plugin's folder with `../` fails there and can block shell commands (v2.1.335).
- **CBP-828 — [Claude] `/login` org-gateway SSO over SSH / no display.** Updated the `/login` cheat-sheet row: you can now finish signing in to your organization's gateway through its identity provider over SSH or on Linux with no display (v2.1.335).
- **CBP-829 — [Claude] `Interrupt` hook event.** Added a Core hooks table row: this new hook fires when a turn is interrupted and reports whether a person, another session, or the system stopped it; bumped the hook event count to 32 (v2.1.335).
- **CBP-830 — [Claude] `/access` command.** Added a cheat-sheet row: view the verification programs your claude.ai account is enrolled in, such as the Cyber Verification Program (v2.1.335).

### v4.1.92 — 2026-12-02

**Claude Code v2.1.334 updates (CBP-821 to CBP-825)**

- **CBP-821 — [Claude] `/model` search box.** Updated the `/model` cheat-sheet row: when the list has more than 25 models, the picker now also gets a search box matching names and model IDs (v2.1.334).
- **CBP-822 — [Claude] `/config` Auto-compact window row.** Updated the `/config` cheat-sheet row: a new row lets you see and change the token size at which `/autocompact` triggers compaction, without setting `CLAUDE_CODE_AUTO_COMPACT_WINDOW` by hand (v2.1.334).
- **CBP-823 — [Claude] Lower default auto-compact window on 1M models.** Updated the Context Management collapsible: the default auto-compact window on most current 1M-context models is dropping to near 400K tokens, in interactive, `-p`, and Agent SDK sessions alike, rolling out and already on for third-party providers and telemetry-off sessions (v2.1.334).
- **CBP-824 — [Claude] Folder-level REVIEW.md for local reviews.** Updated the `/code-review` cheat-sheet row: local reviews now also follow `REVIEW.md` files in folders above a committed change, not just the repo root (v2.1.334).
- **CBP-825 — [Claude] PostToolUse rewrite-mismatch error.** Updated the PostToolUse output replacement note: a managed `PostToolUse` hook's rewrite that a tool can't use now reaches Claude as an error saying so, instead of failing silently (v2.1.334).

### v4.1.91 — 2026-12-01

**Claude Code v2.1.333 updates (CBP-818 to CBP-820)**

- **CBP-818 — [Claude] `/code-review` follows REVIEW.md from the default branch.** Updated the `/code-review` cheat-sheet row: a local review now also follows a root `REVIEW.md` from the repository's default branch, so it applies even when the current branch has no copy of its own checked out (v2.1.333).
- **CBP-819 — [Claude] Stop one workflow agent, keep the rest running.** Updated the `/workflows` cheat-sheet row: Claude can now stop a single running agent of a workflow on its own while the rest of the run continues (v2.1.333).
- **CBP-820 — [Claude] Notice when a held cross-session message expires.** Updated the cross-session `SendMessage` paragraph: Claude now shows a notice when a held message from another session expires unanswered, instead of it silently disappearing (v2.1.333).

### v4.1.90 — 2026-11-25

**Claude Code v2.1.332 updates (CBP-814 to CBP-817)**

- **CBP-814 — [Claude] `PreSkillShellCommand` hook.** Added a Tool & permission hooks table row: this new hook fires before a skill or command's inline shell commands run as it loads and can refuse them; a settings file naming it on v2.1.331 and older opens a compatibility dialog at start (v2.1.332).
- **CBP-815 — [Claude] Skills from MCP servers (beta).** Added a skills note: an MCP server can now expose skills directly, shown as `server:skill` in the `/` menu, the same namespacing pattern as plugin skills (v2.1.332).
- **CBP-816 — [Claude] Code Mode worktree/artifact safety.** Updated the Code Mode collapsible: Code Mode now confirms before discarding worktree changes, reads an artifact's file before publishing it, and updates an existing artifact instead of creating a second one (v2.1.332).
- **CBP-817 — [Claude] "Always deliver" for held cross-session messages.** Updated the cross-session `SendMessage` paragraph: the held-message approval dialog now offers "Always deliver" to stop asking for further messages from that sender (v2.1.332).

### v4.1.89 — 2026-11-24

**Claude Code v2.1.331 + Codex CLI rust-v0.172.0 updates (CBP-804 to CBP-813)**

- **CBP-804 — [Claude] Code Mode on more platforms + richer tool search.** Updated the Code Mode collapsible: Code Mode now also works in terminal sessions on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, and the Claude Platform on AWS, and its tool search shows more of each MCP tool's description, including limits, formats, and defaults (v2.1.331).
- **CBP-805 — [Claude] `/doctor` API connectivity section.** Updated the `/doctor` cheat-sheet row: it now also reports whether the API can be reached — the HTTP status or error, or why it wasn't tested (v2.1.331).
- **CBP-806 — [Claude] Plugin `optionalDependencies`.** Updated the Dependency enforcement bullet: a plugin manifest can now also list `optionalDependencies` — plugins that install alongside it but can be disabled or uninstalled on their own (v2.1.331).
- **CBP-807 — [Claude] Shorter Console sign-in link.** Updated the `/login` cheat-sheet row: the Console sign-in link shown by `/login` and `claude auth login --console` is now also much shorter (v2.1.331).
- **CBP-808 — [Claude] Managed marketplaces auto-update by default.** Added a Plugins bullet: starting November 30, 2026, plugin marketplaces registered via managed `extraKnownMarketplaces` auto-update by default; set `"autoUpdate": false` on an entry to opt it out (v2.1.331).
- **CBP-809 — [Codex] Tab-completes slash command arguments.** Added a keyboard shortcuts table row: `Tab` now completes arguments for supported slash commands, e.g. `/mcp lo` → `/mcp login` (rust-v0.172.0).
- **CBP-810 — [Codex] Command center task-group navigation.** Updated the Interactive dashboard paragraph: `Shift+Up` / `Shift+Down` jump between task groups in the agent command center (rust-v0.172.0).
- **CBP-811 — [Codex] Lazy startup for optional stdio MCP servers.** Added an MCP section note: an optional stdio MCP server with a cached tool list now starts on its first tool call by default instead of at session start (rust-v0.172.0).
- **CBP-812 — [Codex] Per-tool approval reviewers.** Updated the Permission Profiles paragraph: you can now set a dedicated approval reviewer for individual connected app tools in `config.toml`, independent of the profile's overall approval mode (rust-v0.172.0).
- **CBP-813 — [Codex] `codex exec resume` restores sandbox + workspace.** Updated the CI/CD Integration section: resuming headlessly now restores the saved sandbox permissions, working directory, and workspace roots from the original session unless explicitly overridden (rust-v0.172.0).

### v4.1.88 — 2026-11-21

**Claude Code v2.1.330 updates (CBP-798 to CBP-803)**

- **CBP-798 — [Claude] `easel` built-in chart mod.** Added a Built-in Mods table row: `easel` draws charts when asked, and under MCP metrics results, on Pro, Max, and — where available — Team and Enterprise, on macOS and Linux; turn off automatic charts in `/config` (v2.1.330).
- **CBP-799 — [Claude] Scheduled tasks and `/loop` run up to 30 days.** Updated the `/schedule` cheat-sheet row and added a Loop callout: recurring scheduled tasks and `/loop` now run for up to 30 days while their session keeps running instead of 7, and say when they end; tasks made before this release still end at 7 days (v2.1.330).
- **CBP-800 — [Claude] Wider dangerous-`rm` coverage.** Updated the Subprocess Sandboxing paragraph: more `rm` commands aimed at the root, home, a top-level folder, or the working folder now ask for approval; where nobody can answer, they're refused (v2.1.330).
- **CBP-801 — [Claude] Subagent fallback model carries to forks.** Updated the `fallbackModel` bullet: an agent with no `model:` override, and any fork it then starts, now run on the fallback model too, using its Bedrock region (v2.1.330).
- **CBP-802 — [Claude] Skill `model` override scope narrowed.** Updated the skill frontmatter reference's `model` row: for skills other than `context: fork` skills, the override no longer changes the model subagents, forks, compaction, or `/recap` run on — those stay on the session's own model (v2.1.330).
- **CBP-803 — [Claude] Shorter sign-in link.** Updated the `/login` cheat-sheet row: the sign-in link shown by `/login`, `claude auth login`, and `claude setup-token` is now much shorter; set `CLAUDE_CODE_FULL_SIGN_IN_LINK=1` to print the full link instead (v2.1.330).

### v4.1.87 — 2026-11-20

**Claude Code v2.1.329 + Codex CLI rust-v0.171.0 updates (CBP-789 to CBP-797)**

- **CBP-789 — [Claude] Scheduled tasks exit/resume lifecycle.** Updated the `/schedule` cheat-sheet row: "Exit and stop tasks" now ends the session's scheduled tasks so they don't run again on resume, unless you exit while Claude is still responding; most scheduled tasks saved by earlier versions need to be scheduled again in a new signed-in session, though `--resume` of their own session still runs them (v2.1.329).
- **CBP-790 — [Claude] `/tasks` now lists scheduled tasks, `/loop` wakeups, goal, and forks.** Updated the `/tasks` cheat-sheet row: it also lists this session's scheduled tasks, `/loop` wakeups, the active `/goal`, and this conversation's forks; pressing `x` on one stops it after asking (v2.1.329).
- **CBP-791 — [Claude] `/code-review` default scope widened.** Updated the `/code-review` cheat-sheet row: with no target, on most models it now reviews the whole branch against the default branch instead of just the current diff, and no longer loses the diff on multi-commit branches (v2.1.329).
- **CBP-792 — [Claude] Auto mode `git status` frequency.** Updated the "Auto Mode Is Now the Default Starting Mode" callout: auto mode now runs `git status` less often so most requests wait less in large repositories; a git command that would discard changes may still be blocked until the working tree is checked (v2.1.329).
- **CBP-793 — [Claude] Code Mode + OpenTelemetry.** Updated the Code Mode collapsible: Code Mode can now be turned on while OpenTelemetry events and metrics are enabled — each tool call the code makes sends its events; tracing still keeps Code Mode off (v2.1.329).
- **CBP-794 — [Codex] GPT-6.2 Sol and Astra models.** Updated the OpenAI provider row: GPT-6.2 Sol and GPT-6.2 Astra were added to the bundled model catalog, with GPT-6.2 Sol as the new default model (rust-v0.171.0).
- **CBP-795 — [Codex] Terminal workspace stable and on by default.** Updated the Terminal Workspace section: the workspace is now stable and enabled by default, with no config needed, and adds searchable document previews, image previews, and subagent transcripts alongside the main conversation (rust-v0.171.0).
- **CBP-796 — [Codex] Non-Vim composer undo/redo.** Added a keyboard shortcuts table row: undo and redo now work in the non-Vim prompt composer too, including restoring attachments and large pastes, with shortcuts configurable via `/keymap` (rust-v0.171.0).
- **CBP-797 — [Codex] `/rc`/`/remote` and `codex exec --remote`.** Updated the `codex remote-control` cheat-sheet row: `/rc` and `/remote` manage local remote control and show device pairing codes from inside the TUI, and `codex exec --remote <ADDR>` starts or resumes a noninteractive session on an existing app server (rust-v0.171.0).

### v4.1.86 — 2026-11-19

**Claude Code v2.1.328 updates (CBP-785 to CBP-788)**

- **CBP-785 — [Claude] Auto mode for Opus 4.6/Sonnet 4.6 on more platforms.** Updated the "Auto Mode Is Now the Default Starting Mode" callout: auto mode is now available for Claude Opus 4.6 and Sonnet 4.6 on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, and the Claude apps gateway; interactive sessions with no permission mode configured start in it there too (v2.1.328).
- **CBP-786 — [Claude] `/code-review` scope + severity labels.** Updated the `/code-review` cheat-sheet row: on most models it now reports only bugs and CLAUDE.md violations — reuse, simplification, and efficiency cleanups are exclusive to `/simplify` — and marks each finding `Important`, `Pre-existing`, or `Nit`, ending every summary with a suggested fix; a clean review's list now reads "Code review found no issues." (v2.1.328).
- **CBP-787 — [Claude] `mcp_tool` hooks support `onFailure: "block"`.** Updated the hooks reference's `onFailure: "block"` note: `mcp_tool` hooks now fail closed too, matching `command` and `http` hooks (v2.1.328).
- **CBP-788 — [Claude] `/list-agents` is private.** Updated the cross-session messaging paragraph: `/list-agents` now shows its list to you alone — Claude lists reachable sessions itself via `ListAgents` when it needs to (v2.1.328).

### v4.1.85 — 2026-11-18

**Claude Code v2.1.327 + Codex CLI rust-v0.170.0 updates (CBP-778 to CBP-784)**

- **CBP-778 — [Claude] `/status` diagnostics list.** Updated the `/status` cheat-sheet row: it now also lists broken agent, skill, command, and output style files, keybinding errors, an unavailable sandbox, ignored permission settings, and hook matchers that never match (v2.1.327).
- **CBP-779 — [Claude] `/tui classic` alias.** Updated the `/tui` cheat-sheet row: the non-fullscreen renderer can now also be named explicitly with `/tui classic`; `/tui default` still works too (v2.1.327).
- **CBP-780 — [Claude] `/install-github-app` confirmation.** Updated the `/install-github-app` cheat-sheet row: it now asks for confirmation before changing a repository (v2.1.327).
- **CBP-781 — [Claude] `claude mcp add-json <name> -`.** Updated the `/mcp` cheat-sheet row: a new stdin form reads a server's JSON config without putting tokens on the command line; not available inside a running session (v2.1.327).
- **CBP-782 — [Claude] `ExitWorktree` confirmation.** Updated the worktree lifecycle paragraph: `ExitWorktree` now asks before removing a worktree that may hold unsaved work, refused outright in don't-ask mode or with nobody to answer (v2.1.327).
- **CBP-783 — [Codex] WebRTC voice calls.** Updated the Voice Conversations collapsible: voice calls now negotiate over WebRTC in the TUI for lower-latency realtime audio (rust-v0.170.0).
- **CBP-784 — [Codex] Identically named MCP servers.** Added a note to the MCP section: Codex experimentally keeps same-named MCP server entries from different environments separate instead of one silently overriding the other (rust-v0.170.0).

### v4.1.84 — 2026-11-17

**Claude Code v2.1.326 updates (CBP-774 to CBP-777)**

- **CBP-774 — [Claude] Code Mode + agent teams.** Updated the Code Mode collapsible: Code Mode can now be turned on while agent teams are enabled, and sessions with teams on start in Code Mode automatically if you'd already turned it on (v2.1.326).
- **CBP-775 — [Claude] `/status` provider/env var feature-off row.** Updated the `/status` cheat-sheet row: a new row shows when your provider or an environment variable such as `DISABLE_TELEMETRY` has turned a feature off (v2.1.326).
- **CBP-776 — [Claude] `Ctrl+O` hidden startup notices.** Updated the `Ctrl+O` keyboard shortcut row: as of v2.1.326, `Ctrl+O` also shows hidden startup notices.
- **CBP-777 — [Claude] `plugin.json` malformed-field warning.** Added a bullet to the Plugins collapsible's `plugin.json` warnings list: `/plugin` and `claude plugin list` now note when a malformed field such as `author` or `homepage` is ignored (v2.1.326).

### v4.1.83 — 2026-11-14

**Claude Code v2.1.325 updates (CBP-771 to CBP-773)**

- **CBP-771 — [Claude] `sandbox.autoAllowBashIfSandboxed` setting.** Updated the Subprocess Sandboxing collapsible: sandboxed Bash commands now follow the normal permission flow by default instead of running without prompts; set `sandbox.autoAllowBashIfSandboxed: true` to keep the previous no-prompt behavior, including in managed settings that turn the sandbox on (v2.1.325).
- **CBP-772 — [Claude] Unattended skills need explicit permission.** Added a callout to the `/loop` collapsible and a note to the `/schedule` cheat-sheet row: scheduled tasks and `/loop` now ask before running a skill that declares `allowed-tools` or hooks; add `Skill(name)` to `permissions.allow` to run it unattended (v2.1.325).
- **CBP-773 — [Claude] MCP task awaiting-input hint.** Updated the `/tasks` cheat-sheet row: Claude is now told when an MCP task is waiting on your answer and can point you to `/tasks` to answer it (v2.1.325).

### v4.1.82 — 2026-11-13

**Codex CLI rust-v0.168.0 + rust-v0.169.0 updates (CBP-766 to CBP-770)**

- **CBP-766 — [Codex] Terminal Workspace.** Added a new Terminal Workspace collapsible to Power Usage: enable `features.tui_workspace = true` in config.toml for a persistent side pane beside the main chat; use `leader z` to zoom the focused pane. As of rust-v0.169.0, the workspace supports multiple side-chat tabs with keyboard/mouse navigation and local tab persistence (rust-v0.168.0 + rust-v0.169.0).
- **CBP-767 — [Codex] Agent command center task search.** Updated the `codex agents` table row and the Interactive dashboard paragraph: search older tasks by name, prompt preview, or working directory from the command center (rust-v0.169.0).
- **CBP-768 — [Codex] Model provider browser and custom provider editing from TUI + `tui.notification_method`.** Added a note to the Multi-Provider Models section: browse providers and set the default under Sessions → Model providers (rust-v0.168.0); add or edit custom providers from the terminal with device-code gateway sign-in for SSH/headless environments (rust-v0.169.0). Added `tui.notification_method` to the config.toml table: set to `"osc777"` for OSC 777 terminal notifications (rust-v0.168.0).
- **CBP-769 — [Codex] `codex exec / codex review --trust` in untrusted dirs.** Added a note to the CI/CD Integration section: in untrusted directories, project config and MCP servers stay disabled even with `--sandbox workspace-write`; add `--trust` to save project trust for the directory (rust-v0.169.0).
- **CBP-770 — [Codex] Audio recording attachment.** Added a note to the Voice Conversations section: attach audio recordings when using an audio-capable model; Codex skips rejected recordings and uses clip duration to keep more short recordings in context (rust-v0.168.0).

### v4.1.81 — 2026-11-13

**Claude Code v2.1.323 updates (CBP-763 to CBP-765)**

- **CBP-763 — [Claude] Code Mode.** Added a new collapsible to the Power Usage section: Code Mode is an experimental, opt-in execution mode in which Claude writes JavaScript to call its tools instead of making one tool call per turn; off by default, with an org-wide off switch (v2.1.323).
- **CBP-764 — [Claude] `plugin.json` `engines["claude-code"]`.** Added a bullet to the Plugins collapsible: a plugin can declare a Claude Code semver version range it supports — outside that range it is not installed, updated, or loaded, and install/update now pick the newest version that fits (v2.1.323).
- **CBP-765 — [Claude] Bash allow-rule wildcard-in-variable-value warning.** Added a bullet to the Notable `settings.json` Keys callout, next to the existing wildcard-before-subcommand warning: Claude Code now also warns at startup on a Bash allow rule with a wildcard inside a variable's value, such as `Bash(PORT=* npm run dev)` (v2.1.323).

### v4.1.80 — 2026-11-12

**Codex CLI rust-v0.167.2 update (CBP-762)**

- **CBP-762 — [Codex] Incremental tool updates on Vertex AI.** Updated the Google Cloud Vertex AI row in the Multi-Provider Models table: Codex now sends tool updates incrementally by default on Vertex AI; set `incremental_tools_legacy_gcp = false` under `[features]` in `config.toml` to opt out (rust-v0.167.2).

### v4.1.79 — 2026-11-10

**Claude Code v2.1.321 / v2.1.322 updates (CBP-758 to CBP-761)**

- **CBP-758 — [Claude] Claude Fable 5.2 released.** Updated the model lineup table, model aliases table, Key Dates callout, and the `ultrathink` comment: Fable 5.2 (`claude-fable-5-2`) is now the default Fable model, superseding Fable 5.1 — 1M context, $8/$40 per MTok, $0.20/Mtok cache reads. A saved Fable 5.1 pick moves to `fable` automatically (v2.1.321).
- **CBP-759 — [Claude] `claude remote-control --settings`.** Added a cheat-sheet row and a Remote Control & Cross-Device bullet: `--settings <file>` applies a settings file to every session `claude remote-control` starts; changing the file takes effect on the next restart (v2.1.321).
- **CBP-760 — [Claude] Fast mode on Vertex AI.** Updated the `/fast` cheat-sheet row: fast mode is now available on Google Vertex AI in the global, us, and eu regions, falling back to standard speed if Vertex refuses the request (v2.1.322).
- **CBP-761 — [Claude] Mods get fewer permission prompts.** Added a callout to the Mods — Install, Trust, and Turn Off section: a mod Claude writes now turns on without asking in auto and bypass modes, and a mod's own tool calls raise no permission prompt, even under ask rules, `dontAsk`, or `-p` runs — deny rules and organization policy still apply (v2.1.321).

### v4.1.78 — 2026-11-07

**Claude Code v2.1.319 updates (CBP-753 to CBP-757)**

- **CBP-753 — [Claude] `permissions.denyInsteadOfPrompting` setting.** Added a bullet to the Notable `settings.json` Keys callout: a tool call that would otherwise wait on a permission prompt is denied outright and the turn continues, in terminal sessions, subagents, and teammates (v2.1.319).
- **CBP-754 — [Claude] `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` env var.** Added a row to the environment variables table: stops feature-flag fetching without turning off telemetry, so every flag falls back to its built-in default (v2.1.319).
- **CBP-755 — [Claude] MCP tasks move to the background immediately.** Added a row to the environment variables table next to `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`: when an MCP server runs a tool call as a task, Claude Code now backgrounds it right away instead of waiting on the elapsed-time timeout; `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` opts out (v2.1.319).
- **CBP-756 — [Claude] Self-paced `/loop` ends when idle.** Added a callout to the `/loop` collapsible: a self-paced (dynamic) loop now ends when a turn finishes without rescheduling itself, instead of always scheduling a fallback wakeup; `CLAUDE_CODE_LOOP_KEEPALIVE=1` restores the previous behavior (v2.1.319).
- **CBP-757 — [Claude] `/tasks` "Earlier in this session" row.** Updated the `/tasks` cheat-sheet row: an "Earlier in this session" row now lists finished subagents, reopenable even after they leave the main list or the session restarts (v2.1.319).

### v4.1.77 — 2026-11-06

**Codex CLI rust-v0.167.0 updates continued (CBP-751 to CBP-752)**

- **CBP-751 — [Codex] System proxy opt-in via `/experimental`.** Added a note after the environment variables table: macOS and Windows users can opt into native OS proxy settings from the `/experimental` panel inside the TUI (rust-v0.167.0).
- **CBP-752 — [Codex] Expand patch details during approval.** Added a callout to the Permission Profiles collapsible: users can now expand patch details in the transcript while an approval prompt is open, reviewing the exact diff before approving or denying (rust-v0.167.0).

### v4.1.76 — 2026-11-06

**Codex rust-v0.167.0 updates (CBP-746 to CBP-750)**

- **CBP-746 — [Codex] `Ctrl+L` behavior update.** Updated the `Ctrl+L` keyboard shortcut row to describe the new behavior: it clears the terminal display while keeping earlier messages accessible via `Ctrl+T`. Added a new `Ctrl+T` row immediately below (rust-v0.167.0).
- **CBP-747 — [Codex] `codex agents --no-daemon` and unread results.** Updated the `codex agents` CLI table row and the agent management paragraph: pass `--no-daemon` to open the command center without starting a background daemon; both the command center and the session picker now mark unread results so you can spot new activity at a glance (rust-v0.167.0).
- **CBP-748 — [Codex] GCP Vertex AI setup wizard.** Updated the Google Cloud Vertex AI row in the Multi-Provider Models table: enable `gcp_setup_wizard` to run a guided setup from the TUI under "Sign in another way" — supports Application Default Credentials or a credential file (rust-v0.167.0).
- **CBP-749 — [Codex] Cross-backend session switching.** Added a sentence to the Session Management collapsible: as of rust-v0.167.0, you can switch between connected backends from the terminal session picker without losing drafts (rust-v0.167.0).
- **CBP-750 — [Codex] Local image attachment preview.** Added a new "Image attach" row to the keyboard shortcuts table: paste or drag a local image into the composer to preview it inline on supported terminals; viewed image paths appear as clickable links in the transcript (rust-v0.167.0).

### v4.1.75 — 2026-11-04

**Claude Code v2.1.318 updates (CBP-743 to CBP-745)**

- **CBP-743 — [Claude] `deniedMcpServers` URL matching.** Extended the `managedMcpServers`/`deniedMcpServers` bullet in the enterprise managed settings list: a `deniedMcpServers` URL entry now also blocks any Anthropic-provided server whose upstream URL matches it, plus connectors in cloud sessions and on self-hosted runners (where the session is given the connector's own URL) — deny a connector by name instead when you don't have its URL (v2.1.318).
- **CBP-744 — [Claude] Auto-backgrounded subagent shell commands.** Added a new row to the Prompt Caching & KV Cache TTL configuration table: a background subagent's long-running shell command now moves to the background after 3 minutes on all providers, so the wait doesn't let the subagent's own prompt cache expire mid-command (v2.1.318).
- **CBP-745 — [Claude] `managed-agents-onboard` default permission policy.** Updated the `/claude-api managed-agents-onboard` cheat-sheet row: a new agent's built-in tools, and a quickstart template's MCP tools, now default to the `auto` permission policy ("Judge risky actions"), matching the Claude Console; say "run without asking" to opt out (v2.1.318).

### v4.1.74 — 2026-11-03

**Claude Code v2.1.317 updates (CBP-738 to CBP-742)**

- **CBP-738 — [Claude] OTel account attributes.** Added a note to the Metrics collapsible: metrics, events, and trace spans now also carry `anthropic.plan`, `anthropic.seat_type`, `anthropic.provider`, and `anthropic.custom_base_url` — segment any OTel view by plan tier, seat type, model provider, or custom base URL without a secondary join (v2.1.317).
- **CBP-739 — [Claude] `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID`.** Added a new env var table row: a nested `claude -p` run on a self-hosted runner now gets its own session ID and transcript by default; set this var to `1` to restore reusing the parent session's, matching behavior from before v2.1.317.
- **CBP-740 — [Claude] `/schedule` connector warning.** Updated the `/schedule` cheat-sheet row: it now warns when a new scheduled task would get connectors you did not ask for, and tells you how to remove them before the task starts running unattended (v2.1.317).
- **CBP-741 — [Claude] Network email check.** Added a bullet to the Privacy & Security list, next to the existing OAuth-email bullet: Claude Code now asks before a web or shell tool call would send your account email address to the network (v2.1.317).
- **CBP-742 — [Claude] Per-model subagent effort.** Updated the Agent-tool-effort bullet in the Cost Optimization Checklist: a subagent or teammate running on a different model than the main conversation now uses that model's own saved `/effort` level instead of inheriting the session's effort (v2.1.317).

### v4.1.73 — 2026-10-31

**Claude Code v2.1.316 updates (CBP-735 to CBP-737)**

- **CBP-735 — [Claude] `CLAUDE_CODE_SUBAGENT_EFFORT`.** Added a new row to the env var reference table and updated the Cost Optimization Checklist's Agent-tool-effort bullet: this var sets the default effort subagents run at when nothing else names one, overridden by an agent's own frontmatter or an explicit per-spawn effort (v2.1.316).
- **CBP-736 — [Claude] `CLAUDE_CODE_DISABLE_ULTRATHINK`.** Added a note under the `ultrathink` keyword example and a new env var table row: set this to `1` to turn the `ultrathink` keyword shortcut off entirely — typing it no longer raises effort or shows the rainbow highlight (v2.1.316).
- **CBP-737 — [Claude] Opus 4.8 fast mode deprecation.** Added a new top entry to the Key Dates callout and a note on the `/fast` cheat-sheet row: fast mode on Opus 4.8 is deprecated as of October 30, 2026 and will be removed November 30, 2026 with no fallback to standard Opus 4.8 — migrate to Opus 5.5 (v2.1.316).

### v4.1.72 — 2026-10-30

**Claude Code v2.1.314 and Codex rust-v0.166.0 updates (CBP-730 to CBP-734)**

- **CBP-730 — [Claude] `permissions.blockWritesOutsideWorkingDirectories`.** Added a new bullet to the settings reference: set this key to `true` to make the Write, Edit, and NotebookEdit tools refuse paths outside the working directories in every permission mode (v2.1.314).
- **CBP-731 — [Claude] Idle compaction in VS Code and Claude Desktop's Code tab.** Both idle compaction bullets (settings list and Power Usage section) now note that idle compaction also runs in VS Code and Claude Desktop's Code tab as of v2.1.314.
- **CBP-732 — [Claude] PreCompact hook output limit.** Added an "Output limit" note below the PreCompact blocking table: a PreCompact hook's stdout is cut at 10,000 characters, and output past that limit is dropped. This prevents compaction failures from verbose hook output (v2.1.314).
- **CBP-733 — [Codex] `codex queue --resume`.** Updated the `codex queue` CLI Commands table row to note that `--resume` also resumes an unloaded thread after queueing the message (rust-v0.166.0).
- **CBP-734 — [Codex] `codex doctor --network-only`.** Updated the `codex doctor` CLI Commands table row to note that `--network-only` runs focused configuration, connectivity, and WebSocket diagnostics (rust-v0.166.0).

### v4.1.71 — 2026-10-28

**Codex rust-v0.164.0 and rust-v0.165.0 updates (CBP-725 to CBP-729)**

- **CBP-725 — [Codex] `/presets` slash command.** Added a new `/presets` row to the Codex Cheat Sheet slash commands table: ten numbered slots for saving reusable prompts and slash commands with a keyboard shortcut menu for quick access (rust-v0.164.0).
- **CBP-726 — [Codex] Inline `/model` and `/permissions` arguments.** Updated both Cheat Sheet rows to mention inline argument syntax — e.g. `/model gpt-6.1-sol` or `/permissions suggest` — which sets the value immediately without opening a picker (rust-v0.164.0).
- **CBP-727 — [Codex] Google Cloud Vertex AI built-in provider.** Added a new row for Google Cloud Vertex AI to the Multi-Provider Models table, configured with `model_provider = "gcp"` and GCP application default credentials (rust-v0.165.0).
- **CBP-728 — [Codex] GPT-6.1 Terra in model catalogs.** Added `gpt-6.1-terra` to the OpenAI row in the Multi-Provider Models table and noted its addition to the bundled model catalog (rust-v0.165.0).
- **CBP-729 — [Codex] Amazon Bedrock setup wizard enabled by default.** Updated the Amazon Bedrock collapsible to note that the Bedrock setup wizard is now enabled by default — Codex surfaces it automatically when AWS credentials are detected, with API key entry grouped alongside other AWS sign-in methods (rust-v0.164.0).

### v4.1.70 — 2026-10-28

**Claude Code v2.1.312 updates (CBP-721 to CBP-724)**

- **CBP-721 — [Claude] Write read-before-overwrite protection for large CLAUDE.md/rules files.** "Pillar 5: Local CLAUDE.md for Risky Modules" now notes that as of v2.1.312, Write refuses to overwrite a very large CLAUDE.md, rules file, or @-included file after seeing only its truncated start — it asks Claude to read the whole file or edit in place instead (v2.1.312).
- **CBP-722 — [Claude] Hooks concurrency limit raised to 24, plus 12 past-timeout grace slots.** The Hooks section intro paragraph now says prompt and agent hooks run at most 24 of the same event at a time per session, sub-agents included, plus up to 12 more that have waited past their event's timeout (a `timeout` under 1 second counts as 1 second), superseding the flat 12-concurrent limit from v2.1.302 (v2.1.312).
- **CBP-723 — [Claude] Removed `claude_code.safety_event` OTel row.** The Monitoring OTel log-events table no longer lists `claude_code.safety_event` — Claude Code stopped sending it (v2.1.312).
- **CBP-724 — [Claude] `CLAUDE_CODE_AUTO_COMPACT_WINDOW` subagent behavior.** The `CLAUDE_CODE_AUTO_COMPACT_WINDOW` row now notes that for a subagent's own window, this var can only lower it, never raise it — previously it had no effect on subagents at all (v2.1.312).

### v4.1.69 — 2026-10-27

**Claude Code v2.1.311 updates (CBP-718 to CBP-720)**

- **CBP-718 — [Claude] `self-hosted-runner` `--hold-idle-file` / `--max-hold-min`.** New examples added to the Self-Hosted Runner code block, after `--client-label`. Keeps the runner marked idle while the host reports processes it left running, up to N minutes (v2.1.311).
- **CBP-719 — [Claude] Typed `ultrathink` mid-turn effort raise.** The Model & Effort section now documents the `ultrathink` keyword shortcut: typing it runs that turn at `xhigh` effort on Opus 5.5, Sonnet 5.5, Haiku 5.5, and Fable 5.1 via Anthropic's API; typed while Claude is already working, it raises the rest of the current turn instead of only the next one. Also notes the rainbow highlight now only appears where the keyword can actually raise effort, not when quoted or part of a file path (v2.1.311).
- **CBP-720 — [Claude] `[1m]` suffix dropped where redundant.** The `opus[1m]` / `sonnet[1m]` alias row now notes the suffix is dropped from display for any model that already defaults to 1M context (Opus 5.5, Sonnet 5.5 included), generalizing the fable-specific v2.1.173 behavior. The suffix is still accepted if typed (v2.1.311).

### v4.1.68 — 2026-10-24

**Claude Code v2.1.310 updates (CBP-717)**

- **CBP-717 — [Claude] Outside-working-directory read prompt explains shell-command tradeoff.** The `permissions.blockReadsOutsideWorkingDirectories` row now notes that as of v2.1.310, the one-time prompt also explains that blocking these reads makes shell commands ask for permission too (v2.1.310).

### v4.1.67 — 2026-10-24

**Claude Code v2.1.310 updates (CBP-716)**

- **CBP-716 — [Claude] Monitor Tool on Bedrock, Vertex, and Foundry.** The Monitor Tool collapsible now notes that as of v2.1.310, the Monitor tool and plugin monitors also work on Bedrock, Vertex, and Foundry, and in sessions with telemetry or nonessential traffic disabled; long foreground sleeps are blocked on those platforms too (v2.1.310).

### v4.1.66 — 2026-10-23

**Claude Code v2.1.309 updates (CBP-713 to CBP-715)**

- **CBP-713 — [Claude] `/ultrareview` workspace trust.** The `/ultrareview` cheat sheet row now notes that non-interactive/CI use requires `--trust-workspace` (or `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1`) — it asks on a terminal, else refuses (v2.1.309).
- **CBP-714 — [Claude] Bypass-mode `rm`/`rmdir` denial in Desktop/VS Code.** The Bypass Permissions card and the sandboxing section's dangerous-`rm` history now note that the Desktop app and VS Code deny a dangerous `rm`/`rmdir` at once in bypass permissions mode, skipping the 2-minute prompt wait (v2.1.309).
- **CBP-715 — [Claude] Nested CLAUDE.md size limit.** "Pillar 5: Local CLAUDE.md for Risky Modules" now notes that an oversized nested CLAUDE.md used to cause repeated compaction, and as of v2.1.309 loads only its start instead — keep these files small (v2.1.309).

### v4.1.65 — 2026-10-22

**Claude Code v2.1.307 and v2.1.308 updates (CBP-710 to CBP-712)**

- **CBP-710 — [Claude] `/claude-api api-version`.** New subcommand row added after `/claude-api managed-agents-secure`. Moves a project's Claude API code to the current API version (`2026-10-21`) (v2.1.307).
- **CBP-711 — [Claude] `claude_code.safety_event` OTEL event.** New log event row added after `claude_code.tool_decision` in the Monitoring section. Fires for each tool call a permission rule, auto mode, a safety check, a hook, or the sandbox stopped, prompted, or sent back (v2.1.307).
- **CBP-712 — [Claude] Code Review PR comment commands.** New "PR Comment Commands" table added to the Code Review Agent section. Documents `@claude review`, `@claude review always`, and the new `@claude review stop` / `off` / `pause` commands that end an `@claude review always` subscription (v2.1.307).

### v4.1.64 — 2026-10-21

**Claude Code v2.1.305 and v2.1.306 updates (CBP-705 to CBP-709)**

- **CBP-705 — [Claude] `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS`.** New env var row added after `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS`. Sets how often (in milliseconds) the retry watchdog rechecks whether a usage limit has lifted before its scheduled reset, so unattended sessions can resume sooner when a limit clears early (v2.1.305).
- **CBP-706 — [Claude] `sandbox.allowNestedUserNamespaces`.** New sandbox config row added after `sandbox.socatPath`. Set to `true` on Linux to allow sandboxed commands to create user namespaces, which Chromium and rootless podman require (v2.1.305).
- **CBP-707 — [Claude] `/usage` per-source warnings and `f` shortcut.** The `/usage` cheat sheet row now notes that each inline warning is a one-line fix naming its source, and that pressing `f` applies all fixes at once. The same fixes appear in VS Code and `/doctor` (v2.1.305).
- **CBP-708 — [Claude] `allowedMcpServers` and `managed-mcp.json` `${VAR}` servers.** The `managedMcpServers` settings note now documents the v2.1.305 change: stdio servers in `managed-mcp.json` that use `${VAR}` only in `env` are no longer filtered by `allowedMcpServers`; use `deniedMcpServers` to keep such a server off (v2.1.305).
- **CBP-709 — [Claude] `CLAUDE_CODE_AUTO_COMPACT_WINDOW`.** New env var row added after `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT`. Sets a custom token threshold for auto-compaction; accepts `k`/`M` suffixes (e.g. `200k`, `1M`) and warns when the value is out of range or ignored (v2.1.305).

### v4.1.63 — 2026-10-20

**Claude Code v2.1.304 updates (CBP-701 to CBP-704)**

- **CBP-701 — [Claude] `/auto-mode-setup`.** New slash command row added to the cheat sheet, after `claude auto-mode reset`. Guided setup that reads your project and recent sessions to teach auto mode about your environment; also available on Bedrock, Vertex, Foundry, the Claude apps gateway, and telemetry-disabled sessions (v2.1.304).
- **CBP-702 — [Claude] `/claude-api managed-agents-secure`.** New subcommand row added after `managed-agents-onboard`. Compares a Managed Agents agent's settings against Anthropic's published security guide, without changing anything (v2.1.304).
- **CBP-703 — [Claude] Code Review levels and org-wide repo selection.** The Code Review Agent setup guide now documents that admins can choose to review every repository in a GitHub organization automatically, and that owners set a Quick/Standard/Deep review level for the organization with a per-repository override (v2.1.304).
- **CBP-704 — [Claude] Usage-limit warning on `/resume`.** The `/resume` row now notes that resuming an inactive conversation on Pro/Max plans warns when it would use a noticeable share of the 5-hour usage limit, offering to resume anyway or start fresh (v2.1.304).

### v4.1.62 — 2026-10-17

**Claude Code v2.1.302 updates (CBP-696 to CBP-700)**

- **CBP-696 — [Claude] `CLAUDE_CODE_AUTO_MODE_MODEL`.** New env var row added to the env vars table after `CLAUDE_CODE_AUTO_MODE_SERVER=0`. Sets the model for the client-side auto mode classifier. Applies only when the local classifier is active (v2.1.302).
- **CBP-697 — [Claude] Permission mode default for `claude -p` and Agent SDK.** The "Auto Mode Is Now the Default Starting Mode" callout is updated: `claude -p` and Agent SDK sessions on third-party providers, with telemetry off, or on a fresh install now start in **default** mode instead of auto mode (v2.1.302 reversal of v2.1.285). Use `--permission-mode auto` to keep auto mode.
- **CBP-698 — [Claude] Fork subagents on by default in more contexts.** The subagent forking bullet now documents that `subagent_type: "fork"` is on by default in `claude -p`, the Agent SDK, the desktop app, and VS Code (v2.1.302). Includes `CLAUDE_CODE_FORK_SUBAGENT=0` opt-out, the `claude mcp serve` exclusion, and the new foreground/background behavior for subagent-spawned agents.
- **CBP-699 — [Claude] Max 12 concurrent prompt/agent hooks.** The hooks section intro paragraph now notes that prompt and agent hooks run at most 12 of the same event at a time; additional concurrent firings wait their turn. This limit does not apply to command or HTTP hooks (v2.1.302).
- **CBP-700 — [Claude] Idle compaction `/config` toggle.** The idle compaction bullet in Context Management and the `idleCompaction` entry in the settings list now note that `/config` shows an "Idle compaction" row to toggle it off or on without editing settings.json (v2.1.302).

### v4.1.61 — 2026-10-16

**Claude Code v2.1.301 and Codex rust-v0.163.0 updates (CBP-691 to CBP-695)**

- **CBP-691 — [Claude] `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS`.** New env var row added to the unattended/CI table in the env vars section. Set to a millisecond threshold; the retry watchdog ends the request instead of waiting when a usage-limit reset is that far away (v2.1.301).
- **CBP-692 — [Claude] `tool_decision` OTel attributes.** The `claude_code.tool_decision` event row now lists `classifier_verdict` and `permission_mode`. `classifier_category` is noted as available with `OTEL_LOG_TOOL_DETAILS=1` (v2.1.301).
- **CBP-693 — [Codex] `/config` preferences panel.** New row added to the Codex slash commands cheat sheet. Opens a searchable TUI panel to find settings, apply supported changes immediately, and see which need a restart (rust-v0.163.0).
- **CBP-694 — [Codex] `/keymap` leader key.** The `/keymap` row now documents the configurable leader key (default `Ctrl+X`). Shortcut hints stay open until you choose or cancel; voice mute moves to `F9` (rust-v0.163.0).
- **CBP-695 — [Codex] Daybreak default-on.** The `features.cli_daybreak` config row now shows a default of `true (eligible accounts)`. Set `features.cli_daybreak=false` to opt out (rust-v0.163.0).

### v4.1.60 — 2026-10-15

**Claude Code v2.1.300 updates (CBP-686 to CBP-690)**

- **CBP-686 — [Claude] `/advisor` on AWS + `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1`.** The `/advisor` cheat sheet row now notes it is available on Claude Platform on AWS as of v2.1.300. No advisor runs until you pick one; set `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1` to disable the advisor tool entirely.
- **CBP-687 — [Claude] `prompt.change` mod hook.** The mods "What a Mod Is" section now documents the `prompt.change` event, fired when the prompt box's text changes without a typed edit (recalled history, clear, undo, plugin fill) (v2.1.300).
- **CBP-688 — [Claude] `$.ui.view({ agentId })` mod API.** The mods API note now covers `$.ui.view({ agentId })` to open an agent's transcript in the main view, and `$.ui.view({})` to return to the previous view (v2.1.300).
- **CBP-689 — [Claude] `virtualText` prompt decorations.** A new bullet in the mods capabilities list explains that `virtualText` draws hint text inside the prompt box that is visible but never enters the draft or the submitted prompt (v2.1.300).
- **CBP-690 — [Claude] OTel `api_request` cache lifetime fields.** The `claude_code.api_request` event row now lists `cache_creation_5m_tokens` and `cache_creation_1h_tokens`. A note documents the OpenAI GenAI semantic-convention span attributes added in v2.1.300: `gen_ai.provider.name`, `gen_ai.conversation.id`, `gen_ai.tool.name`, and `error.type`.

### v4.1.59 — 2026-10-14

**Claude Code v2.1.299 follow-up updates (CBP-684 to CBP-685)**

- **CBP-684 — [Claude] Agent-view `/effort` and `/fast`.** Updated `claude agents` row: `/effort` and `/fast` now work inside the agent view to set what new sessions start with. A bare `/model`, `/effort`, or `/fast` opens a picker (v2.1.299).
- **CBP-685 — [Claude] `/usage` inline warnings.** Updated `/usage` row: v2.1.299 adds inline warnings when you approach or reach limits for max effort, workflows, always-on context, and large tool results (v2.1.299).

### v4.1.58 — 2026-10-14

**Claude Code v2.1.299 updates (CBP-682, CBP-683)**

- **CBP-682 — [Claude] Idle compaction added to context management.** A new bullet in the Context Management collapsible explains that sessions with 200K+ tokens are auto-compacted after ~54 minutes idle, before the 1-hour prompt cache expires. The settings.json list gains an `idleCompaction` entry with `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` (v2.1.299).
- **CBP-683 — [Claude] `CLAUDE_CODE_DISABLE_FILE_MENTIONS` added to env vars table.** When set, Claude receives only file paths of @-mentioned files rather than their contents, letting it read each file via its file tools (v2.1.299).

### v4.1.57 — 2026-10-11

**Collapsible and resizable left nav (CBP-680)**

- **CBP-680 — The left nav collapses and resizes.** Drag the edge of the sidebar to change its width (220-520px). Double-click the edge to reset it. The arrow keys resize it from the keyboard. The « button hides the sidebar and the » button brings it back. The playbook remembers both choices between visits. Mobile layout is unchanged.
- **CBP-681 — The theme toggle no longer fails when browser storage is blocked.** The playbook now starts normally and follows the OS theme when `localStorage` throws an error.

### v4.1.56 — 2026-10-11

**Harness Engineering page opens with the Agentic Harness Blueprint (CBP-679)**

- **CBP-679 — Harness page opens with the Agentic Harness Blueprint.** The Blueprint replaces the old hero neighbours and the Model vs Harness section. It has 11 clickable components, an animated agent loop and a searchable detail panel for each component. Each panel links to the section that covers it in depth. The CBP-677 worked example and turn-budget paragraph are removed because the Blueprint holds them.

### v4.1.55 — 2026-10-11

**Harness Engineering page revised from the Agentic Harness Blueprint (CBP-677)**

- **CBP-677 — Harness page revised from the Agentic Harness Blueprint.** The thesis section gains the line "Agent = Model + Harness". The Graph & Loop Engineering section gains a worked example that fixes a failing checkout test in 8 ordered steps, and the turn-budget rule that stops a loop and leaves a report.

### v4.1.54 — 2026-10-10

**Claude Code v2.1.296 updates (CBP-673 to CBP-676)**

- **CBP-673 — [Claude] Sonnet 5.5 cache read price $0.10/MTok.** The model table, `sonnet` alias row, and model news item now show $0.10/MTok cache reads (reduced from $0.20 in v2.1.296).
- **CBP-674 — [Claude] `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL`.** New env var row: sets the model for every workflow agent while other subagents keep their configured model (v2.1.296).
- **CBP-675 — [Claude] `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS`.** New env var row: caps the maximum delay for the exponential backoff when retrying overloaded (529) requests (v2.1.296).
- **CBP-676 — [Claude] MCP description default cap raised to 4,096.** The `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` row now says the default cap is 4,096 characters (raised from 2,048 in v2.1.296), with an updated example value.

### v4.1.53 — 2026-10-09

**Claude Code v2.1.295 and Codex CLI rust-v0.162.0 updates (CBP-668 to CBP-672)**

- **CBP-668 — [Claude] `onFailure: "block"` for hooks.** The hooks section documents the new fail-closed option for `command` and `http` hooks, and the HTTP Hooks callout notes when the fail-open default applies (v2.1.295).
- **CBP-669 — [Claude] `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS`.** New env var row: limits how long the retry watchdog waits between 429 and 529 retries in unattended sessions (v2.1.295).
- **CBP-670 — [Claude] MCP tool-search cap raised to 16,384.** The `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` row notes that descriptions loaded through tool search are cut at 16,384 characters by default instead of 2,048 (v2.1.295).
- **CBP-671 — [Codex] `/copy` block navigation.** The `/copy` cheat sheet row notes transcript block navigation, `Ctrl+Insert` for copying selections, and the `tui.mouse_scroll_speed` config option (rust-v0.162.0).
- **CBP-672 — [Codex] Managed worktrees and Command Center pinning.** The `/worktree` row and Worktree Sessions section document managed Git worktree tools from trusted local projects and the `p` keybinding for pinning tasks in the Command Center (rust-v0.162.0).

### v4.1.52 — 2026-10-08

**Claude Code v2.1.294 and Codex CLI rust-v0.161.0 updates (CBP-663 to CBP-667)**

- **CBP-663 — [Claude] Haiku 5.5 is the default Haiku model.** The `haiku` alias row names Claude Haiku 5.5 (`claude-haiku-5-5`) with $0.10/$0.50 per MTok (v2.1.293).
- **CBP-664 — [Codex] `/mcp login <name>`.** New cheat sheet row: sign in to an MCP server from the active terminal session (rust-v0.161.0).
- **CBP-665 — [Codex] Voice microphone and speaker selection.** The `/voice` row and the Voice Conversations section cover microphone, speaker and input-channel choice (rust-v0.161.0).
- **CBP-666 — [Codex] `cli_daybreak` and `--cyber-access-program`.** New config row for the opt-in `cli_daybreak` feature and new CLI row for the `codex exec --cyber-access-program` flag (rust-v0.161.0).
- **CBP-667 — [Codex] GPT-6.1 Sol default model.** GPT-6.1 Sol is the default in the bundled and Bedrock catalogs; Bedrock supports multi-agent V2 and Ultra reasoning, and Mantle accepts AWS GovCloud regions (rust-v0.161.0).

### v4.1.51 — 2026-10-07 (`fsad-harness` plugin 0.2.0)

**Skill library re-sync from tb_skills (CBP-658)**

- **CBP-658 — Re-synced the `fsad-harness:` skill library.** The 15 skills that have a tb_skills source (`ac`, `add-task`, `code-review-team`, `do-task`, `estimate`, `init`, `next`, `plan`, `plan-review`, `prd`, `prompt-improver`, `sec-review-team`, `set-context`, `ship`, `ship-it`, `spec-review`, `sync`) are back in step with tb_skills, with the `fsad-harness:` names and fsad-only content kept. Adds the TBS-112 frontmatter fix, the refuter gates, `.acs.json` AC status files, and the `decision-tracker` question logging. Removes the `.pmon-session-task` badge writes and the `/tmp/tb-session-summary-*` step. `browser-verify` is now an optional step. The project registry moves to `${CLAUDE_PLUGIN_ROOT}/skills/add-task/add-task-projects.yaml`, so no file in `~/.claude/commands/` is needed. All `skills/*/SKILL.md` frontmatter now parses (`scripts/check-frontmatter.sh`). The Skills Library page (`src/pages/skills.html`) drops the same badge and session-summary steps from its `do-task` copy. New `scripts/resync-skills.sh` repeats the re-sync. Plugin version 0.1.0 to 0.2.0.

### v4.1.50 — 2026-10-07

**Claude Code v2.1.292 cheat sheet updates (CBP-659, CBP-660, CBP-661)**

- **CBP-659 — [Claude] `claude plugin install --marketplace`.** New plugins bullet: adds the marketplace if needed, then installs the plugin from it in one command (v2.1.292).
- **CBP-660 — [Claude] Overloaded retry delay.** New `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` env var row sets the base backoff delay for overloaded (529) retries (v2.1.292).
- **CBP-661 — [Claude] Agent tool `effort` parameter.** New cost tip: Claude can run a sub-agent at a chosen effort level without changing the session effort (v2.1.292).

### v4.1.49 — 2026-10-06

**Claude Code v2.1.290 cheat sheet updates (CBP-655, CBP-656, CBP-657)**

- **CBP-655 — [Claude] `/claude-api managed-agents-onboard` slash command.** Added a new cheat sheet row after `/claude-api cost-optimize` documenting the two forms: `<url>` to apply a Managed Agents pattern from a docs page as `ant apply` files, and `<quickstart-name>` to build a Console quickstart template (e.g., `deep-researcher`) with the `ant` CLI (v2.1.290).
- **CBP-656 — [Claude] WebSearch refill budget.** Updated the `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` row to note that the budget now refills over time. Added a new `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR` env var row: default 100 calls/hour; set to `0` to make the session cap a hard lifetime limit (v2.1.290).
- **CBP-657 — [Claude] Partial name support for `claude attach / logs`.** Updated the row header from `<id>` to `<id|name>` and noted that a partial session name works in place of the full id for the `attach` and `logs` sub-commands (v2.1.290).

### v4.1.48 — 2026-10-05

**Search landing, leaf highlight and assistant index fixes (CBP-651, CBP-653, CBP-654)**

- **CBP-651 — Assistant index version stays current.** `build-assistant-index.py` rewrote `meta.json` on every build, so the "revert `meta.json`" rule also threw away the new `playbook_version` after a bump. The script now rewrites `meta.json` only when `playbook_version` or `chunk_count` changes. `CLAUDE.md` now says to commit the change.
- **CBP-653 — Search clicks keep the target URL.** A search result click scrolled smoothly while the scroll spy rewrote the hash on the way, for example to `#practices/monitoring/backends`. Search clicks now land instantly like a deep link and set `#page/section`. One `settleRoute()` helper holds off the scroll spy for every programmatic navigation.
- **CBP-654 — Leaf highlight clears when its collapsible leaves view.** When the last collapsible left the detection band, its sidebar leaf stayed highlighted. The scroll spy now clears it.

### v4.1.47 — 2026-10-05

**Sidebar, page order and playground fixes (CBP-648, CBP-649, CBP-652)**

- **CBP-648 — No stale leaf highlight.** A sidebar leaf stayed highlighted after a page change, or after a section entered the detection band with none of its collapsibles in view. The scroll spy now clears the leaf highlight in both cases.
- **CBP-649 — No script errors on page load.** `build-dist.py` passed the playground iframe markup to `re.subn` as a string, so Python expanded the `\n` escapes in the playground JavaScript. Each of the two inlined playgrounds threw "Invalid or unexpected token". The script now passes a function, so the markup goes in unchanged.
- **CBP-652 — Operations order matches the sidebar.** Guidelines (`#best-practices`) rendered first in the Operations topic, but the sidebar lists it last. The section now sits at the end of the topic, and the topic is one container.

### v4.1.46 — 2026-10-05

**Build guard fix after worktree merges (CBP-650)**

- **CBP-650 — No false divergence error after a worktree merge.** `src/.build-stamp` is now local and gitignored, so a merge can no longer change it. Before, a merged stamp made `build-source.py` report a hand edit that did not happen. The stamp now has a second line with a hash of every file under `src/`. `build-dist.py` refuses to build when `fsad-playbook.html` does not match the stamp, or when the content of `src/` changed since the last `build-source.py` run. A stale intermediate can no longer reach `dist/`. The check compares content, not file times, so a checkout or merge does not trigger it.

### v4.1.45 — 2026-10-05

**Session Review section and two Claude sidebar fixes (CBP-045, CBP-646, CBP-647)**

- **CBP-045 — Session Review & Refinement.** Added `#session-review` (16.5) to the Operations topic, after Monitoring. The section links live rewind, `/recap`, and post-hoc transcript review into one learning loop. It has 4 collapsibles: the three review modes, a review checklist, a table that shows where each lesson should land (CLAUDE.md, skill, hook, feedback memory, permissions), and a meta-review prompt for a fresh Claude instance. Added a `Session Review` sidebar item under Operations, the `session-review` route in `sectionToPageMap`, and cross-links from the Cheat Sheet `/rewind` row and the Power Usage Session Logs card.
- **CBP-646 — Topic footer at the end of split topics.** The "Next topic" footer of a split topic ("Skills, Hooks, Mods" and "Operations") rendered in the first container, in the middle of the page. The footer now goes in the last container.
- **CBP-647 — One sidebar sub-item per section.** The scroll spy lit every sub-item whose `onclick` text contained the section id. So `#monitoring` also lit Production Monitoring, and `#building-skills` also lit the Codex item. The scroll spy now matches the section id exactly against the item's href.

### v4.1.44 — 2026-10-05

**Scroll spy fix for tall and split-topic Claude sections (CBP-645)**

- **CBP-645 — Scroll spy highlights every Claude section.** The scroll spy watched only the first container of a topic. The second containers of "Skills, Hooks, Mods" and "Operations" were never watched. So `#hooks-deep-dive`, `#cloud-integrations`, `#mods`, `#monitoring` and `#production-monitoring` never highlighted their sidebar item. The scroll spy now watches every visible container. The observer threshold changed from `0.1` to `0`, so tall sections such as `#getting-started` also highlight. When several short collapsibles share the detection band, the leaf highlight and the hash deep link now go to the topmost one, not the last one to enter the band.

### v4.1.43 — 2026-10-04

**New Mods section and "Skills, Hooks, Mods" topic rename (CBP-644)**

- **CBP-644 — Mods section.** Renamed the Claude topic "Skills & Hooks" to "Skills, Hooks, Mods" in the sidebar, the topic label, and the hub card (new `Mods` chip). Added `#mods` (15.6) with the `register(on)` tool-call counter example, the mod / settings hook / skill / MCP server comparison table, install and trust guidance (`claude plugin validate`), off switches (`--safe-mode`, `disableAllHooks`, `allowManagedModsOnly`), the "where mods run" table, and the built-in mods list. Added a `Mods` sidebar item with 5 leaves, a Hooks → Mods cross-link that explains "hook" vs "settings hook", a shorter Claude Mods bullet in the plugins list that links to the new section, the `mods` route in `sectionToPageMap`, and a Mods category in the What's New widget.

### v4.1.42 — 2026-10-04

**Claude Code v2.1.289 auto-update (CBP-643)**

One documentation update covering the new mod SDK additions in v2.1.289: `agent.spawn` for spawning teammates from within a mod/plugin hook, a stable agent id across hook invocations, and idle/waiting states in `$.agent.list()`.

- **CBP-643 — Mod SDK: `agent.spawn` and `$.agent.list()` states.** v2.1.289 added `agent.spawn` for teammates (a mod hook can now launch a teammate directly), ensured one stable agent id across plugin hook events, and exposed idle and waiting states in `$.agent.list()`. Appended as a sentence at the end of the Claude Mods bullet in the Plugins collapsible.

### v4.1.41 — 2026-10-03

**Claude Code v2.1.288 auto-update (CBP-638 through CBP-642)**

Five documentation updates covering the `--max-findings` flag for `/code-review`, the `claude purge` command rename, agents-view Ctrl+F and Alt+↑/↓ shortcuts, the `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` env var, and Ctrl+C draft recovery via the Up key.

- **CBP-638 — `--max-findings` for `/code-review`.** v2.1.288 added `--max-findings <n>|all` to `/code-review` to report more or fewer findings than the default limit; `--max-findings default` resets the choice. The choice persists until reset. Appended as a sentence at the end of the `/code-review` Cheat Sheet row.
- **CBP-639 — `claude purge` rename.** v2.1.288 renamed `claude project purge` to `claude purge`; the old name still works and prints a notice. Updated the row's command cell to `claude purge [path]` and added a backward-compatibility note in the description.
- **CBP-640 — Agents-view Ctrl+F, Alt+↑/↓, best-match Enter.** v2.1.288 added Ctrl+F to open the name-search filter, Alt+↑/↓ to jump between groups, and changed Enter to open the best-match session instead of the top row. Also corrected the v2.1.287 sentence (was "opens the first result"). Appended as a sentence on the `claude agents` Cheat Sheet row.
- **CBP-641 — `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` env var.** v2.1.288 added this variable to fix session titles, memory recall, and prompt hooks failing on Mantle or gateways that reject structured outputs. Added as a new row at the end of the Notable Environment Variables table.
- **CBP-642 — Ctrl+C draft recovery.** v2.1.288 added draft recovery after Ctrl+C: pressing Up on an empty prompt restores the cleared draft, including pasted text and images. Added as a sentence on the Ctrl+C keyboard-shortcuts row.

### v4.1.40 — 2026-10-02

**Claude Code v2.1.287 + Codex rust-v0.160.0 auto-update (CBP-633 through CBP-637)**

Five documentation updates covering the "You Should Know" built-in mod, an agents-view name filter, the `bareElicitationCapability` MCP config flag, Codex Guardian review, and workspace-defaults sessions outside a project.

- **CBP-633 — Claude Mods / "You Should Know" built-in mod.** v2.1.287 introduced Claude Mods — plugins that modify deeper Claude Code behavior. The first built-in mod, "You Should Know", runs as a background side-agent that flags things you or Claude might miss. Added a bullet to the Plugins section with the enable command (`/plugin enable cc-plugin-you-should-know@builtin`) and the telemetry/first-party session requirement.
- **CBP-634 — `n:<text>` agents-view filter.** v2.1.287 added a text filter to the agents view. Typing `n:<text>` matches session names and tasks, shows matches in collapsed sections, and Enter opens the first result. Appended as a note at the end of the `claude agents` Cheat Sheet row.
- **CBP-635 — `bareElicitationCapability` MCP config.** v2.1.287 added URL-prompt support from MCP servers on the 2025-11-25 protocol. Servers that stop connecting after this update need `"bareElicitationCapability": true` in their config entry. Added as a paragraph before the `alwaysLoad` note in the Plugins / MCP section.
- **[Codex] CBP-636 — Guardian review (opt-in).** rust-v0.160.0 added opt-in Guardian review capabilities: Codex retrieves earlier user instructions and includes context from agent handoffs so sub-agents stay aligned across long sessions. Added as a paragraph at the end of the Multi-Agent Workflows collapsible.
- **[Codex] CBP-637 — Workspace-defaults sessions.** rust-v0.160.0 lets users start sessions outside any named project when policy permits, applying workspace defaults and restoring saved permissions on resume. Added as a paragraph between the Configuration Reference table and the Environment Variables heading.

### v4.1.39 — 2026-10-01

**Claude Code v2.1.286 auto-update (CBP-631 through CBP-632)**

Two documentation updates covering commit-time auto-invocation for a project/user skill named `verify`, and expanded `--bare` flag semantics (MCP scoping, system reminders, background tasks, and shell timeout behavior).

- **CBP-631 — `/verify` auto-runs before commit.** v2.1.286 improved commit guidance: when a project or user skills directory includes one named `verify`, Claude is now told to run it right before committing, except for docs-only and tests-only commits. Added as a new sentence on the `/verify` Cheat Sheet row.
- **CBP-632 — `--bare` flag details.** v2.1.286 changed `--bare` to connect only the MCP servers named on the command line, send the model no system reminders, and start no background tasks; a shell command that reaches its timeout under `--bare` now stops instead of moving to the background. Expanded the terse `--bare` row in the CLI flags Cheat Sheet table.

### v4.1.38 — 2026-09-30

**Codex rust-v0.158.0 / rust-v0.159.0 / rust-v0.159.1 auto-update (CBP-626 through CBP-630)**

Five documentation updates covering pre-registered OAuth client secrets for MCP, a new warnings-viewer keyboard shortcut, an instant-interrupt config key, GPT-6.1 Sol in Amazon Bedrock Mantle/Runtime catalogs, and terminal input approval now enabled by default for elevated-permission commands.

- **[Codex] CBP-626 — `codex mcp add --oauth-client-secret`.** rust-v0.158.0 adds support for MCP servers that require a pre-registered OAuth client secret via `codex mcp add --oauth-client-secret <value>`. Added as a version note in the MCP Integrations section (after the Per-tool output token limits note).
- **[Codex] CBP-627 — `k` keyboard shortcut.** rust-v0.159.0 adds a `k` shortcut in the warnings viewer that keeps the current warning for later review instead of dismissing it when the viewer closes. New row added to the Keyboard Shortcuts table.
- **[Codex] CBP-628 — `instant_interrupt` config key.** rust-v0.159.0 adds an opt-in `instant_interrupt` setting that lets new user input immediately steer Codex during model responses or long-running code-mode calls. Added to the Notable config.toml Keys table with default `false`.
- **[Codex] CBP-629 — GPT-6.1 Sol in Amazon Bedrock.** rust-v0.159.1 makes GPT-6.1 Sol the default model in the Mantle and Runtime catalogs. Updated the Amazon Bedrock table row to include `gpt-6.1-sol` and appended a note to the Bedrock description paragraph.
- **[Codex] CBP-630 — Terminal input approval by default.** rust-v0.158.0 enables terminal input approval by default for commands running with elevated permissions; runtime-only grants no longer trigger unnecessary prompts. Added a callout in the Permission Profiles section.

### v4.1.37 — 2026-09-30

**Claude Code v2.1.285 auto-update (CBP-619 through CBP-625)**

Seven documentation updates covering a new WebFetch kill-switch env var, a desktop-app launch flag, plugin install-time and standalone configuration commands, a provider-allowlist managed setting, a non-streaming retry cap, and auto mode's default-starting-mode extending to headless and SDK sessions.

- **CBP-619 — `CLAUDE_CODE_DISABLE_WEB_FETCH`.** v2.1.285 adds an env var that turns off the WebFetch tool entirely for the session, regardless of permission rules. Added to the Notable Environment Variables table.
- **CBP-620 — `claude --desktop`.** v2.1.285 adds a flag that opens the Claude desktop app on the current directory, or on a session opened with `--continue` / `--resume <id>`, instead of starting the terminal session. Added to the Session & resume Cheat Sheet table.
- **CBP-621 — `claude plugin configure <plugin>`.** v2.1.285 adds a subcommand that shows a plugin's options and which are unset, or saves new values read from stdin with `--values-stdin`. Added to the Plugins collapsible.
- **CBP-622 — `claude plugin install --config server.key=value`.** v2.1.285 lets a bundled `.mcpb` MCP server's own settings be set at install time, so the server starts configured without a separate Configure step. Added to the Plugins collapsible.
- **CBP-623 — `allowedProviders` managed setting.** v2.1.285 adds an enterprise managed setting restricting which API providers a machine may use. Added to the Notable settings.json Keys list.
- **CBP-624 — `CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES`.** v2.1.285 adds an env var capping re-sends of a timed-out non-streaming fallback request. Added to the Notable Environment Variables table.
- **CBP-625 — Auto mode default extends to `-p`/SDK sessions.** v2.1.285 changes `claude -p` and Python Agent SDK sessions on third-party providers or with telemetry off to start in auto mode when no permission mode is configured, matching interactive sessions. Updated the Auto Mode Is Now the Default Starting Mode callout.

### v4.1.36 — 2026-09-29

**Codex rust-v0.157.0 auto-update (CBP-614 through CBP-618)**

Five documentation updates covering Amazon Bedrock GPT-6 Sol/Luna model support, fullscreen TUI as the new default, new keyboard shortcuts (Shift-click and `f`), automatic daemon startup, and `/import` availability in remote and background-server sessions.

- **[Codex] CBP-614 — Amazon Bedrock GPT-6 Sol and Luna.** rust-v0.157.0 adds GPT-6 Sol and Luna to the Amazon Bedrock provider. Updated the Amazon Bedrock row in the Multi-Provider Models table and appended a note to the Amazon Bedrock collapsible body.
- **[Codex] CBP-615 — `/tui` fullscreen now default + Shift-click.** rust-v0.157.0 enables fullscreen transcripts by default. Updated the `/tui` cheat sheet row to remove "optional" and note the new default. Added a Shift-click row to the Keyboard Shortcuts table.
- **[Codex] CBP-616 — Automatic daemon startup.** rust-v0.157.0 starts the background server automatically for eligible interactive sessions. Updated the `/daemon` row to note automatic startup and recovery choices; updated `--no-daemon` to note it opts out of automatic startup.
- **[Codex] CBP-617 — `f` shortcut for forking locked conversations.** rust-v0.157.0 adds an `f` keyboard shortcut to fork a conversation locked/open in another app, preserving drafts and queued prompts. New row added to the Keyboard Shortcuts table.
- **[Codex] CBP-618 — `/import` in remote and background-server sessions.** rust-v0.157.0 makes `/import` available in remote sessions and local background-server (daemon) sessions. Updated the `/import` cheat sheet row.

### v4.1.35 — 2026-09-29

**Claude Code v2.1.284 auto-update (CBP-607 through CBP-613)**

Seven documentation updates covering the new Claude Sonnet 5.5 default model, auto mode becoming the default starting permission mode everywhere, a standalone Ultracode toggle, a bulk MCP-reconnect command, and a refined outside-working-directory read prompt.

- **CBP-607 — Claude Sonnet 5.5 added to model comparison.** v2.1.284 added Claude Sonnet 5.5 (`claude-sonnet-5-5`) as the new default Sonnet model on the Anthropic API, with a 1M context window and $2/$10 per Mtok pricing ($0.20/Mtok cache reads). Added a new table column and updated the `sonnet` alias row.
- **CBP-608 — `default` alias row updated for the API tier.** v2.1.284 changed the default model on the Anthropic API from Sonnet 5 to Sonnet 5.5.
- **CBP-609 — Sonnet 5.5 added to Key Dates.** Added the September 29, 2026 release to the Key Dates callout, matching the existing Opus 5.5 / Fable 5.1 entries.
- **CBP-610 — Ultracode is now a standalone `/effort` toggle.** v2.1.284 changed Ultracode into its own toggle (Tab, or `/effort ultracode [on|off]`) — it no longer forces `xhigh` effort and stays on at any effort level.
- **CBP-611 — Auto mode is the new default starting permission mode.** v2.1.284 changed interactive terminal and VS Code sessions to start in auto mode when no permission mode is configured, on every plan and provider — extending the Bedrock/Vertex/Foundry-only default from v2.1.207. `permissions.defaultMode` still overrides it.
- **CBP-612 — `/mcp reconnect all`.** v2.1.284 added a subcommand to retry every MCP server that failed to connect or needs authentication at once, instead of one at a time.
- **CBP-613 — "Ask again next time" for outside-working-directory reads.** v2.1.284 added a third answer to auto mode's prompt before a read outside the working directories, letting you allow one read while staying prompted for later ones.

### v4.1.34 — 2026-09-26

**Claude Code v2.1.283 auto-update (CBP-604 through CBP-606)**

Three documentation updates covering a new CLAUDE.md/skills/agents/commands prompt-audit command, combinable system-prompt text and file flags, and two new model-allowlist managed settings.

- **CBP-604 — `/doctor prompt-audit`.** v2.1.283 added a `/doctor prompt-audit` (also `/checkup prompt-audit`) subcommand that audits your CLAUDE.md files, skills, agents, and commands for prompting patterns written for older models. Updated the `/doctor` Cheat Sheet row.
- **CBP-605 — Combinable system-prompt flags.** v2.1.283 changed `--system-prompt-file`/`--append-system-prompt-file` so they can now be combined with `--system-prompt`/`--append-system-prompt` in the same invocation — the file's text comes first. Updated the System prompt & config table rows.
- **CBP-606 — `availableModelsMatch` / `deniedModels`.** v2.1.283 added two enterprise managed settings extending the `availableModels` allowlist: `availableModelsMatch: "exact"` blocks new model releases until explicitly added, and `deniedModels` blocks specific models outright. Added to the Notable settings.json Keys list.

### v4.1.33 — 2026-09-25

**Claude Code v2.1.282 auto-update (CBP-602 through CBP-603)**

Two documentation updates covering a new terminal prose-width setting and a telemetry-visibility notice surfaced at startup and in `/status`/`claude doctor`.

- **CBP-602 — `maxProseWidth` setting.** v2.1.282 added a setting that caps the width of Claude's prose output in wide terminals, while tables and code blocks keep the full terminal width. Added to the Notable settings.json Keys list.
- **CBP-603 — Telemetry-ignored/disabled visibility.** v2.1.282 added a startup notice, plus matching `/status` and `claude doctor` entries, listing telemetry environment variables in a project's settings files that were ignored (overridden by a higher-precedence source) or that turned telemetry off. Updated the Monitoring section and the `/status`/`/doctor` Cheat Sheet rows.

### v4.1.32 — 2026-09-24

**Claude Code v2.1.281 auto-update (CBP-596 through CBP-601)**

Six documentation updates covering a new top-level attribution setting, wider auto mode classifier coverage, two dangerous-`rm` safety changes, a send-now behavior change, new file-based system-prompt flags for self-hosted runners, and an `/insights` report addition.

- **CBP-596 — `attribution: false` setting.** v2.1.281 added a top-level boolean that hides all commit and PR attribution lines, broader than the existing `attribution.sessionUrl`. Older CLI versions skip a settings file holding the bare boolean, so shared settings files should keep the object form.
- **CBP-597 — Auto mode classifier reviews read-only/sandboxed shell commands.** v2.1.281 extended server-side classifier review to read-only and sandboxed shell commands, which were previously auto-approved without a classifier round-trip.
- **CBP-598 — Dangerous-`rm` timeout + substitution-output prompt.** v2.1.281 made the dangerous-`rm` prompt wait 2 minutes then deny in unattended sessions (`CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1` to disable), and closed a gap where `rm -rf "$(pwd)"`-style command-substitution targets skipped the prompt with a matching allow rule (`CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT=1` to disable).
- **CBP-599 — Send-now backgrounds instead of cancels.** v2.1.281 changed send-now (`Ctrl+Enter` / `Ctrl+X Ctrl+S`) to move the current turn's running tools to the background instead of cancelling them.
- **CBP-600 — `--system-prompt-file` / `--append-system-prompt-file`.** v2.1.281 added file-based system-prompt flags; self-hosted runners now pass system prompts as private files instead of command-line text, so large prompts no longer fail the launch. Wrappers/hooks using `--system-prompt` or `--append-system-prompt` must switch to the file-based forms.
- **CBP-601 — `/insights` auto mode recommendation.** v2.1.281 added an estimate of how many permission prompts auto mode could have handled in your recent sessions to the `/insights` report.

### v4.1.31 — 2026-09-23

**Codex rust-v0.156.0 / rust-v0.156.1 auto-update (CBP-591 through CBP-595)**

Five documentation updates covering voice conversations now enabled by default, the new fullscreen `/tui` command, worktree graduating out of experimental status, the `/daemon` and `--no-daemon` daemon controls, and GPT-6 Sol/Luna model additions.

- **[Codex] CBP-591 — Voice conversations now on by default.** rust-v0.156.0 removed the experimental opt-in: voice works out of the box with `/voice`. Added F8 toggle, `/voice settings` picker, and bundled Linux/Windows audio runtimes. Updated the cheat sheet row and the Voice Conversations collapsible.
- **[Codex] CBP-592 — New `/tui` slash command.** rust-v0.156.0 added `/tui` to switch to a fullscreen TUI on next launch, adding transcript search, mouse text selection, and right-click copying. New row added to the Slash Commands table.
- **[Codex] CBP-593 — Worktree no longer experimental.** rust-v0.156.0 made worktree support default. Removed "(experimental)" from the `/worktree` cheat sheet row and the Worktree Sessions collapsible; added a note about filtering tasks by status and creating worktree sessions from the agent command center.
- **[Codex] CBP-594 — `/daemon` and `--no-daemon`.** rust-v0.156.0 added a `/daemon` TUI command to update the background server in place, and a `--no-daemon` CLI flag to bypass it entirely. New rows added to both tables.
- **[Codex] CBP-595 — GPT-6 Sol and Luna in model picker.** rust-v0.156.1 added GPT-6 Sol and Luna to the model picker; the rate-limit switch prompt now recommends GPT-6 Luna. Updated the OpenAI row in the Multi-Provider Models table.

### v4.1.30 — 2026-09-22

**Claude Code v2.1.280 auto-update (CBP-586 through CBP-590)**

Five documentation updates covering the new Claude Opus 5.5 default model, a Pro/Team Std default-model change, a reverted keyboard shortcut, a new MCP description-length env var, and a `PermissionRequest` hook restriction.

- **[Claude] CBP-586 — `Ctrl+L` / `Cmd+K` transcript-clear revert.** v2.1.280 reverted the v2.1.260 behavior where these keys cleared the transcript view in fullscreen mode — both keys now redraw the screen again (original readline behavior).
- **[Claude] CBP-587 — Claude Opus 5.5 added to model comparison.** v2.1.280 added Claude Opus 5.5 (`claude-opus-5-5`) as the new default Opus model, with a 1M context window, $4/$20 per Mtok pricing (cheaper than Opus 5 at $10/$50), and $0.20/Mtok cache reads.
- **[Claude] CBP-588 — `default` alias row updated for Pro/Team Std.** v2.1.280 changed the default model on Pro and Team Standard plans from Sonnet to Opus, matching Max, Team Premium, and Enterprise.
- **[Claude] CBP-589 — `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` env var.** New in v2.1.280: controls the character cap on MCP tool descriptions and server instructions for every MCP server in the session. The default cap is 2,048 characters.
- **[Claude] CBP-590 — `PermissionRequest` hook restriction.** v2.1.280 changed `PermissionRequest` hooks so an agent-type hook no longer runs there, since its answer could never allow or deny the request — it now shows an error pointing to command or http hooks.

### v4.1.29 — 2026-09-19

**Claude Code v2.1.277/v2.1.278 auto-update (CBP-582 through CBP-585)**

Four documentation updates covering the new server-side auto mode classifier default, a new `/status` indicator row, AGENTS.md fallback support, and a new gateway egress-boundary env var.

- **[Claude] CBP-582 — `/status` "Auto mode server" row.** Claude Code v2.1.278 added an "Auto mode server" row to `/status` output, showing whether the current session's auto mode classifier runs on the server or locally. Updated the Cheat Sheet `/status` row.
- **[Claude] CBP-583 — `CLAUDE_CODE_AUTO_MODE_SERVER` default flip.** As of v2.1.278, the server-side classifier is now the default for Claude API and Enterprise users, and on Bedrock, Vertex, Foundry, and gateways (no billing for classifier overhead); `CLAUDE_CODE_AUTO_MODE_SERVER=0` opts out to the local classifier. Previously (v2.1.273) the local classifier was the default on Bedrock/Vertex/Foundry with `=1` to opt in to server-side. Rewrote the Notable Environment Variables row.
- **[Claude] CBP-584 — AGENTS.md fallback for Claude Code.** As of v2.1.277, Claude Code reads `AGENTS.md` instead of `CLAUDE.md` when no `CLAUDE.md` is present in a project (configurable under "Project instructions" in `/config`; not yet available on Bedrock, Vertex, or Foundry). Updated the Codex Equivalent callout in Project Anatomy.
- **[Claude] CBP-585 — `CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY`.** New v2.1.277 env var for Claude apps gateways whose only egress path is a forward proxy — when set, every outbound request passes the proxy the hostname instead of resolving it locally. Added to the Notable Environment Variables table.

### v4.1.28 — 2026-09-18

**[Codex] Codex CLI rust-v0.155.0 auto-update (CBP-576 through CBP-581)**

Six documentation updates covering a new experimental voice-conversation mode, agents-dashboard task management, worktree ownership details, Touch ID for MCP requests, remote-control daemon update scheduling, and command-sourced Bedrock credentials.

- **[Codex] CBP-576 — Worktree Sessions — ownership details + confirmed deletion.** As of rust-v0.155.0, the worktree browser shows ownership details for each worktree, and deleting a clean, managed worktree now asks for confirmation first. Updated the `/worktree` Cheat Sheet row and the Worktree Sessions collapsible.
- **[Codex] CBP-577 — Agents dashboard — hide, archive, delete.** The `codex agents` interactive dashboard gains task hiding, archiving, and deletion, alongside its existing search/start/open/rename/stop actions. Updated the Multi-Agent Workflows collapsible.
- **[Codex] CBP-578 — Touch ID verification for MCP requests.** On supported Macs, Codex can require Touch ID confirmation before honoring an MCP request in a local TUI session — an extra identity check on top of project trust and managed-auth protections. Updated the Project Trust & Managed Auth callout.
- **[Codex] CBP-579 — `codex remote-control` daemon update scheduling.** The app-server daemon's auto-update schedule is now configurable, `codex app-server daemon update` triggers an update on demand, and saved threads/active goals recover automatically after a daemon restart. Updated the `codex remote-control` Cheat Sheet row.
- **[Codex] CBP-580 — Amazon Bedrock — command-sourced AWS credentials.** Bedrock can now obtain AWS credentials by running a configured command, with the result cached and refreshed automatically as it nears expiration, plus recovery if authentication fails. Updated the Amazon Bedrock collapsible.
- **[Codex] CBP-581 — `/voice` experimental voice conversations.** New experimental mode enabled via `/experimental`: `/voice` starts a live, transcribed voice session with a mute shortcut and recording-activity indicator. Added a Cheat Sheet row and a new Voice Conversations collapsible.

### v4.1.27 — 2026-09-18

**Claude Code v2.1.275/v2.1.276 auto-update (CBP-571 through CBP-575)**

Five documentation updates covering a new send-now key binding, claude.ai skill/plugin sync reaching terminal sessions, a `/plugin install --marketplace` flag, an OTEL headers-helper startup warning, and auto-approved artifact saves from scheduled/Run-now routines.

- **[Claude] CBP-571 — Send-now key binding.** `Ctrl+Enter` / `Ctrl+X` `Ctrl+S` interrupts the current turn and sends all queued messages at once; sent and queued messages show in gray until Claude receives them. Added to the Keyboard Shortcuts table.
- **[Claude] CBP-572 — Terminal sync from claude.ai.** Skills and plugins enabled on your claude.ai account now sync to terminal sessions signed in with that account, the same way they already sync to cloud sessions. Opt out with `syncClaudeAiSkills` / `syncClaudeAiPlugins` in `settings.json`. Updated the Skills page and the Plugins collapsible.
- **[Claude] CBP-573 — `/plugin install --marketplace`.** Install a plugin by name and offer to add its marketplace in the same step, instead of requiring the marketplace to already be registered. Updated the Plugins collapsible.
- **[Claude] CBP-574 — `otelHeadersHelper` startup warning.** Claude Code now logs a startup warning when a configured `otelHeadersHelper` fails, so a session silently exporting no telemetry is noticed. Updated the Notable settings.json Keys entry and the Monitoring collapsible.
- **[Claude] CBP-575 — Scheduled/Run-now routine artifact auto-approval.** A scheduled or Run-now routine run now saves data to, and republishes the page of, an artifact you can already edit without asking each time; a public artifact, a first publish, and any delete still ask. Added to Notable settings.json Keys.

### v4.1.26 — 2026-09-17

**Claude Code v2.1.274 auto-update (CBP-568 through CBP-570)**

Three documentation updates covering a new MCP startup-wait env var, two Bash permission-check tightenings, and a leaner `/code-review` execution path for untuned models.

- **[Claude] CBP-568 — `CLAUDE_CODE_MCP_STARTUP_WAIT_MS`.** New env var bounding how long the first non-interactive (`-p` / headless) turn waits for still-connecting MCP servers; `0` disables the wait entirely. Added to the Subprocess Sandboxing hardening env vars table.
- **[Claude] CBP-569 — Two Bash permission-check tightenings.** As of v2.1.274, commands that loop over or assign certain special shell variables now require approval, and worktree-isolated sessions refuse Bash commands with certain nested shell expansions that were previously accepted. Updated the Subprocess Sandboxing collapsible's opening paragraph.
- **[Claude] CBP-570 — Leaner `/code-review` execution for untuned models.** As of v2.1.274, `/code-review` runs leaner inline review prompts — instead of spawning many review subagents — for any model without its own tuned review settings. Updated the `/code-review` Cheat Sheet row.

### v4.1.25 — 2026-09-15

**Claude Code v2.1.273 auto-update (CBP-564 through CBP-567)**

Four documentation updates covering LLM gateway hint headers, a new auto-mode classifier env var for Bedrock/Vertex/Foundry, session forking from Remote Control, and an expanded OTEL tool-details description.

- **[Claude] CBP-564 — `CLAUDE_CODE_GATEWAY_HINT_HEADERS=1`.** New env var that sends five hint headers (`x-claude-code-request-class`, `x-claude-code-agent-type`, `x-claude-code-prev-tool-durations`, `x-claude-code-compaction`, `x-claude-code-context-compacted`) on every LLM gateway request. Added to the Notable Environment Variables table.
- **[Claude] CBP-565 — `CLAUDE_CODE_AUTO_MODE_SERVER=1`.** As of v2.1.273, auto mode on Bedrock, Vertex AI, and Foundry uses the local classifier by default; set this var to switch back to the platform's server-side classifier. Added to the Notable Environment Variables table.
- **[Claude] CBP-566 — Session forking from Remote Control.** Sessions started with `claude --remote-control` or `/remote-control` can now be forked from the Claude app; the fork runs as a background session on your local machine. Added to the Remote Control & Cross-Device collapsible.
- **[Claude] CBP-567 — Expanded `OTEL_LOG_TOOL_DETAILS=1` coverage.** As of v2.1.273, this env var also surfaces real agent, skill, plugin, and MCP server names on cost and token metrics. Updated the Opt-in Detail Levels callout in the Monitoring collapsible.

### v4.1.24 — 2026-09-15

**Claude Code v2.1.271 auto-update (CBP-558 through CBP-563)**

Six documentation updates covering per-command network allowlisting in auto mode, an agent frontmatter option to skip CLAUDE.md, a scripted plugin-install approval flag, a lowered default Dynamic Workflow size, a Monitor watch deadline change, and fast mode reaching Remote sessions.

- **[Claude] CBP-558 — Per-command `allowed_domains` in auto mode.** As of v2.1.271, auto mode with sandboxing supports per-command `allowed_domains` for Bash, PowerShell, and Monitor — the hosts a command needs are reviewed with it and opened for that command alone. Added to the Subprocess Sandboxing collapsible.
- **[Claude] CBP-559 — `omitClaudeMd` agent frontmatter.** Documented the new v2.1.271 field that lets a custom or plugin subagent run without user, project, and local CLAUDE.md files (managed policy files still load). Added to the Frontmatter Reference collapsible.
- **[Claude] CBP-560 — `--accept-command <sha256>` plugin flag.** Added a bullet for the new v2.1.271 flag on `claude plugin install`/`update` that accepts exactly the command a prior `--json` run displayed, for scripted or CI installs.
- **[Claude] CBP-561 — Lowered default Dynamic Workflow size.** As of v2.1.271, the default workflow size is now `small` on Pro plans, and the `medium` guideline dropped from 15 to 10 agents. Added to the Dynamic Workflows collapsible.
- **[Claude] CBP-562 — Monitor watch deadline change.** As of v2.1.271, Monitor watches always carry a deadline (30 min max, 10 min in `-p` runs) and notify Claude to re-arm, replacing the no-timeout `persistent` option. Added to the Monitor Tool collapsible.
- **[Claude] CBP-563 — Fast mode in Remote sessions.** As of v2.1.271, fast mode works in Claude Code Remote sessions (cloud and self-hosted runners), following the host's fast-mode setting or `/fast` typed in the session. Added to the Remote Control & Cross-Device collapsible.

### v4.1.23 — 2026-09-14

**Claude Code v2.1.265 documentation catch-up (CBP-556 through CBP-557)**

Two documentation updates completing gaps identified in an earlier assessment: the `/workflows` agent detail view and VS Code's auto-archive inactive sessions setting.

- **[Claude] CBP-556 — `/workflows` agent detail view.** As of v2.1.265, the agent detail view marks tool calls running, failed, or done; shows the subagent's task list when it has one; and pressing Enter unfolds calls with their inputs and results. Added to the `/workflows` Cheat Sheet row.
- **[Claude] CBP-557 — VS Code auto-archive inactive sessions.** As of v2.1.265, the VS Code extension automatically archives sessions inactive for a configurable period (default 14 days) via the "Archive inactive sessions" setting. Added to the Remote Control & Cross-Device collapsible.

### v4.1.22 — 2026-09-11

**Claude Code v2.1.269 auto-update (CBP-550 through CBP-555)**

Six documentation updates covering the new plugin eval command, `/output-style` slash command, a higher Workflow tool concurrency ceiling, a Bash-edit-diff setting, an OTel repository-tagging env var, and a gateway model-discovery timeout.

- **[Claude] CBP-550 — `/output-style` Cheat Sheet row.** Added a new Configuration & setup table row for the v2.1.269 `/output-style [name]` command, which lists and switches output styles directly, including over Remote Control and in cloud/headless sessions.
- **[Claude] CBP-551 — `claude plugin eval` in Plugins collapsible.** Documented the new v2.1.269 command that runs a plugin's eval suite against Claude Code and returns a scored, reproducible JSON and HTML report.
- **[Claude] CBP-552 — `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` in Dynamic Workflows.** Added a bullet for the new v2.1.269 env var (accepts 1–256) that raises the Workflow tool's per-run concurrent agent limit for inference-bound fan-outs.
- **[Claude] CBP-553 — `OTEL_METRICS_INCLUDE_REPOSITORY` in Available Metrics.** Added a note for the new v2.1.269 env var that tags OpenTelemetry metrics events with `vcs.*` repository attributes, with the commit-count metric additionally getting `vcs.ref.head.*`.
- **[Claude] CBP-554 — `CLAUDE_CODE_GATEWAY_MODEL_DISCOVERY_TIMEOUT_MS` in the `/model` row.** Documented the new v2.1.269 env var that extends the gateway `/v1/models` discovery timeout beyond its 3-second default.
- **[Claude] CBP-555 — `bashEditDiffEnabled` in Notable settings.json Keys.** Added a bullet for the new v2.1.269 setting that shows a diff of files a Bash command changed directly in the Bash tool result.

### v4.1.21 — 2026-09-11

**Claude Code v2.1.268 auto-update (CBP-545 through CBP-549)**

Five documentation updates covering plugin menu auto-apply behavior, updated task-tracking model scope, a new WebFetch deadline env var, and a new WebFetch/Artifact permission rule note.

- **[Claude] CBP-545 — `/reload-plugins` cheat sheet update.** As of v2.1.268, installing, enabling, or disabling a plugin through the `/plugin` menu takes effect when you close the menu; added a note to the Cheat Sheet row.
- **[Claude] CBP-546 — Plugins collapsible menu auto-apply note.** Added a bullet explaining the v2.1.268 immediate-apply behavior and updated the code block comment to clarify when `/reload-plugins` is still useful.
- **[Claude] CBP-547 — Todo Tools card — precise model list.** Updated to reflect the v2.1.268 model scope: TaskCreate/Get/Update/List and TodoWrite are available by default only on Claude 3.x, Opus 4.0–4.7, Sonnet 4.0–4.6, and Haiku 4.5.
- **[Claude] CBP-548 — `CLAUDE_CODE_WEBFETCH_DEADLINE_MS` env var.** Added a new env vars table row for the v2.1.268 hard-timeout env var (default 300 s; set to `0` to disable).
- **[Claude] CBP-549 — WebFetch/Artifact permission rule separation.** Added a Notable Settings bullet noting that plain `WebFetch` deny/ask rules no longer gate Artifact reads as of v2.1.268; use an `Artifact` rule or `WebFetch(domain:claude.ai)` instead.

### v4.1.20 — 2026-09-10

**CBP-543 — Harness Engineering page refactor**

Restructured the Harness Engineering page from 8 to 12 sections around the Task Contract / Context + State / Capability Plane / Control + Trust / Graph + Loop Engineering / Observe + Improve / Durable Runtime Substrate framework, with 3 new hand-built dual-theme SVG diagrams and an extended 15-item checklist.

- **CBP-543 — New "Harness Engineering — at a Glance" infographic.** Added a hand-coded dual-theme SVG summary figure beneath the page hero, showing the Model vs. Harness split and the 7-chip job row.
- **CBP-543 — Fixed duplicate theme diagrams.** The Graph Engineering, Loop Engineering, and Permission Check diagrams were rendering both dark and light variants at once; each now shows only the PNG matching the active theme.

### v4.1.19 — 2026-09-10

**Codex CLI rust-v0.154.0 auto-update (CBP-537 through CBP-542)**

Six documentation updates covering experimental worktree sessions, inline async questions, Vim replace mode, richer `/copy` behavior, and the full removal of `codex mcp-server`.

- **[Codex] CBP-537 — `/worktree` slash command.** Codex CLI rust-v0.154.0 adds experimental worktree support: a new `/worktree` TUI command (and `--worktree` CLI flag) creates an isolated checkout for a new or forked session, and lets you browse and resume existing worktree sessions. Added a new Cheat Sheet row.
- **[Codex] CBP-538 — Worktree Sessions collapsible.** Beyond the Cheat Sheet row, isolated git-worktree-backed session checkouts, forking into a worktree, and browsing/resuming worktree sessions are substantial enough to warrant their own explanatory collapsible in the Power Usage section. Added a new "Worktree Sessions" collapsible.
- **[Codex] CBP-539 — Inline Async Questions collapsible.** Codex CLI rust-v0.154.0 adds asynchronous inline questions: while Codex keeps working in the background, it can surface a question with suggested-choice or free-text answers, and answering it does not discard whatever reply draft you were already composing. Added a new "Inline Async Questions" collapsible in Power Usage.
- **[Codex] CBP-540 — Vim `R` replace mode.** Codex CLI rust-v0.154.0 adds `R` (multi-character replace mode, distinct from the single-character `r<char>` already documented) to Vim modal editing, with undo and dot-repeat support. Updated the Vim Editing Mode collapsible.
- **[Codex] CBP-541 — `/copy` rich-text formatting + status/field copy.** Codex CLI rust-v0.154.0 extends `/copy`: copied content now preserves formatting when pasted into rich-text applications, and the picker can also copy `/status`-style output or individual session fields, not just response content. Updated the Cheat Sheet `/copy` row.
- **[Codex] CBP-542 — `codex mcp-server` fully removed.** The playbook's "Codex as MCP Server" callout said `codex mcp-server` was deprecated as of 2026-08-24; Codex CLI rust-v0.154.0 has since fully removed the command. Updated the callout's wording from deprecated to removed.

### v4.1.18 — 2026-09-10

**Claude Code v2.1.267 auto-update (CBP-535 through CBP-536)**

Two documentation updates covering the new `maxEffortLevel` settings cap and the `--system-prompt-snapshot off` CLI flag.

- **CBP-535 — `maxEffortLevel` setting.** Claude Code v2.1.267 adds `maxEffortLevel`, a settings.json key that caps the maximum `/effort` level a session can run at — set top-level for a global cap or per model under `modelSettings`, applying across every provider including Bedrock, Vertex, and Foundry. Users can still pick a lower effort level than the cap. Added a new entry to the Notable `settings.json` Keys callout after `modelPricing`.
- **CBP-536 — `--system-prompt-snapshot off` CLI flag.** Claude Code v2.1.267 adds `--system-prompt-snapshot off`, which renders the system prompt fresh on every request instead of reusing the conversation's recorded prompt — useful when iterating on prompt text. Added a new row to the System prompt & config CLI flags table after `--append-system-prompt`.

### v4.1.17 — 2026-09-09

**Claude Code v2.1.266 auto-update (CBP-532 through CBP-534)**

Three documentation updates covering folder-of-plugins support for `--plugin-dir`, the new 1 GB tool-result disk cap, and mid-prompt slash-command autocomplete changes.

- **CBP-532 — `--plugin-dir` folder-of-plugins support.** Claude Code v2.1.265 lets `--plugin-dir` point at a folder containing multiple plugin subfolders, each with its own manifest; folders added or removed while Claude Code is running are picked up live. Updated the CLI plugin-dir example and the Plugins collapsible.
- **CBP-533 — 1 GB tool-result disk cap.** Claude Code v2.1.265 adds a 1 GB cap on tool results saved to disk; the in-conversation preview now says the saved file was truncated once the cap is hit. Updated the `bashOutputMaxChars` / `taskOutputMaxChars` entry in the Notable `settings.json` Keys callout.
- **CBP-534 — Mid-prompt slash-command autocomplete.** Claude Code v2.1.265 changes mid-prompt slash-command matches to show as a full list (`Tab` opens it outside fullscreen) instead of a single suggestion, and plugin skills are now found by their bare name with no `/plugin:` prefix required. Updated the Cheat Sheet `/commands` card.

### v4.1.16 — 2026-09-05

**Claude Code v2.1.261 follow-up (CBP-529)**

One documentation update, filling a gap from the same v2.1.261 cycle: wider dangerous-`rm` detection.

- **CBP-529 — Wider dangerous-`rm` detection.** Claude Code v2.1.261 extends the dangerous-`rm` safety prompt to also catch `rm -rf` on positional parameters and inside double-quoted `sh -c` scripts. Extended the Subprocess Sandboxing paragraph.

### v4.1.15 — 2026-09-05

**Claude Code v2.1.261 + Codex rust-v0.153.4 auto-update (CBP-524 through CBP-528)**

Five documentation updates covering the new `/skill-doctor` command, larger inline output limits, a subagent system-prompt file flag, the Bash keybinding default, and GPT-6-Astra on Amazon Bedrock.

- **CBP-524 — `/skill-doctor` slash command.** Claude Code v2.1.261 added `/skill-doctor`, a new slash command that shows which loaded skills go unused and what they cost in context, so you can prune them. Added a new Cheat Sheet row after `/doctor`.
- **CBP-525 — `bashOutputMaxChars` / `taskOutputMaxChars` settings.** Claude Code v2.1.261 added two new settings, `bashOutputMaxChars` and `taskOutputMaxChars`, which allow raising how much command and background-task output Claude receives inline (before it is saved to a file), up to 128K characters. Added new entries to the Notable `settings.json` Keys callout after `managedMcpServers`.
- **CBP-526 — `--append-subagent-system-prompt-file` CLI flag.** Claude Code v2.1.261 added `--append-subagent-system-prompt-file`, a new CLI flag that reads the subagent system prompt from a file — useful for prompts too large to pass on the command line. Added a new row to the CLI Launch Flags table after `--append-system-prompt`.
- **CBP-527 — Bash-style word-editing keys are now the default.** Claude Code v2.1.261 changed the prompt's word-editing keys to match Bash by default: `Ctrl+W` deletes back to whitespace, `Alt+F` and `Alt+D` stop at word end, punctuation separates words. As a result, `keybindingFlavor` no longer has any effect — the Bash keybinding behavior is now the permanent default. Updated the `keybindingFlavor` settings entry and the `Ctrl+W` keyboard shortcuts row.
- **[Codex] CBP-528 — GPT-6-Astra on Amazon Bedrock.** Codex rust-v0.153.3 added GPT-6-Astra to the Amazon Bedrock model picker for Mantle and Runtime global/US routes. In rust-v0.153.4, Astra was made the default model in the bundled model picker when no model is explicitly configured. Updated the Codex Bedrock provider table and collapsible prose.

### v4.1.14 — 2026-09-04

**Claude Code v2.1.260 auto-update (CBP-515 through CBP-523)**

Nine documentation updates covering the fullscreen live diff panel, prompt-cache miss diagnostics, headless `/advisor` and `/reload-plugins`, fullscreen transcript clearing, the bash-mode sandbox escape, the Chrome org admin setting, 1M auto-compact, longer `/ultrareview` waits, and unlimited subagent background commands. Codex rust-v0.153.1 / 0.153.2 reviewed: no playbook impact.

- **CBP-515 — `/diff` fullscreen live diff panel.** Claude Code v2.1.260 adds a diff panel that opens beside the conversation in fullscreen mode and shows uncommitted changes live as Claude edits, toggled with `/diff`. Updated the `/diff` Cheat Sheet row.
- **CBP-516 — Prompt-cache miss cause on `/cost` and `/effort` cache note.** Claude Code v2.1.260 adds a likely cause for prompt-cache misses (tool definitions or system prompt changed, idle past the TTL) to `/cost` and the status line `prompt_cache` object, and changing `/effort` mid-session on Claude Fable 5.1 no longer invalidates the prompt cache. Updated the `/usage` and `/effort` Cheat Sheet rows.
- **CBP-517 — `/advisor` text form and headless `/reload-plugins`.** Claude Code v2.1.260 adds a text form of `/advisor` (`/advisor <model>`, `/advisor off`) usable from the desktop app, Remote Control and headless (`-p` / Agent SDK) sessions, and makes `/reload-plugins` available in headless sessions. Added a new `/advisor` Cheat Sheet row and a note on the `/reload-plugins` row.
- **CBP-518 — `Ctrl+L` / `Cmd+K` clear transcript in fullscreen.** Claude Code v2.1.260 changes `Ctrl+L` / `Cmd+K` in fullscreen mode to clear the transcript view like a terminal `clear`; scroll up to see earlier messages. Updated the keyboard shortcuts row.
- **CBP-519 — `!` bash-mode escapes strict sandbox.** Claude Code v2.1.260 runs commands typed at the `!` bash-mode prompt outside the sandbox even when `sandbox.allowUnsandboxedCommands: false` is set, like typing into your own terminal. Noted in the sandbox settings table row.
- **CBP-520 — Claude in Chrome follows org admin setting.** Claude Code v2.1.260 makes Claude in Chrome follow the organization's Claude in Chrome admin setting; when an admin turns it off, `--chrome`, `/chrome` and the browser tools are unavailable. Updated the Chrome Integration collapsible.
- **CBP-521 — 1M auto-compact for Opus and Fable.** Claude Code v2.1.260 improves auto-compact on 1M-context models: Opus and Fable sessions now compact shortly before the 1M-token limit, and recovery compaction on very large contexts no longer times out at 10 minutes. Added a bullet to the context-management list.
- **CBP-522 — `/ultrareview` waits up to 45 minutes.** Claude Code v2.1.260 makes `/ultrareview` and `claude ultrareview` wait up to 45 minutes (previously 30) for long-running cloud reviews. Updated the `/ultrareview` Cheat Sheet row.
- **CBP-523 — Subagent background-command time limit removed.** Claude Code v2.1.260 removes the one-hour time limit on background commands started by subagents; they now run until exit or stopped, matching the main session. Updated the Monitor Tool collapsible.

### v4.1.13 — 2026-09-03

**Claude Code v2.1.259 + Codex rust-v0.153.0 auto-update (CBP-510 through CBP-514)**

Five documentation updates covering a new headless permission flag, org-wide managed MCP servers, Vim mode undo/redo, plugin CLI listing, and a new auto-recap config toggle.

- **CBP-510 — `--permission-prompts none` headless flag.** Claude Code v2.1.259 adds `--permission-prompts none`: any action that would display a permission prompt is automatically denied, making it safe for unattended headless hosts. Added as a new row in the Cheat Sheet CLI flags table between `--permission-mode` and `--allowedTools`.
- **CBP-511 — `managedMcpServers` org-level MCP setting.** Claude Code v2.1.259 adds `managedMcpServers` as a managed setting — orgs can push HTTP/SSE MCP servers to every user via org/MDM policy, with the same entry shape as `.mcp.json`. Accompanied by a behavior change: `allowedMcpServers` now governs only user-added servers; use `deniedMcpServers` to block managed ones. Added as a new list item in the Notable `settings.json` Keys callout.
- **CBP-512 — Codex Vim mode undo/redo.** Codex rust-v0.153.0 adds undo (`u`) and redo (`Ctrl+R`) to the Vim mode TUI composer, preserving complete drafts including pasted content and attachments. Updated the Vim section paragraph in the Codex Best Practices page.
- **CBP-513 — `codex plugin list` and remote marketplace CLI.** Codex rust-v0.153.0 makes the plugin CLI able to list, install, and remove plugins from remote marketplaces. Added `codex plugin list` to the plugin CLI code block and a note about remote marketplace CLI support in the plugin section paragraph.
- **CBP-514 — `tui.auto_recap` config row.** Codex rust-v0.153.0 adds `tui.auto_recap = false` to disable automatic recaps while keeping the manual `/recap` command available. Added as a new row in the config.toml reference table.

### v4.1.12 — 2026-09-02

**Claude Code v2.1.258 auto-update (CBP-506 through CBP-509)**

Four documentation updates covering the new default Fable 5.1 model, a subagent model-forcing env var, a session-only effort shortcut, and two new auto-mode safety controls.

- **CBP-506 — Claude Fable 5.1 default model.** Claude Code v2.1.257 added Claude Fable 5.1 (`claude-fable-5-1`), which is now the default Fable model, carrying 1M context, $10/$50 per Mtok, and $0.25/Mtok cache reads — updated from Fable 5 (`claude-fable-5`), which previously showed no pricing.
- **CBP-507 — `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`.** Claude Code v2.1.257 added `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` to apply `CLAUDE_CODE_SUBAGENT_MODEL` (or the main model) to every subagent, ignoring per-spawn and agent-definition `model:` overrides — the forcing escape hatch for the v2.1.251 default-only behavior (CBP-494).
- **CBP-508 — `/effort` session-only `s` shortcut.** Claude Code v2.1.257 added `s` in `/effort` to change effort for the current session only, matching the existing `/model` picker's `s` shortcut.
- **CBP-509 — Auto-mode Containment Escape rule + working-directory read guard.** Claude Code v2.1.257 added a Containment Escape rule to auto mode — cloud metadata-credential fetches, egress evasion, and cross-tenant reach are no longer auto-approved unless the environment marks them expected — plus a one-time prompt before the first file read outside the working directories, with an opt-in hard block via `permissions.blockReadsOutsideWorkingDirectories`.

### v4.1.11 — 2026-09-01

**Rework Harness Engineering diagrams + turn checklist into an actual checklist (CBP-505)**

The model-vs-harness diagram now labels the seven harness jobs with the source reference's own terminology (CONTRACT/CONTEXT/TOOLS/STATE/SENSORS/POLICY/TRACES paired with DEFINE/SELECT/ACT/REMEMBER/VERIFY/AUTHORIZE/EXPLAIN); a new horizontal seven-box pipeline diagram was added directly under "What a Production Harness Actually Does"; and the 12-item self-assessment checklist is now a real interactive checklist with checkbox state persisted via `localStorage`.

- **CBP-505 — Rework Harness Engineering section diagrams + checklist.** Reworked `#model-vs-harness` diagram terminology, added a new seven-box pipeline diagram to `#seven-jobs`, and converted the `#checklist` section's 12 cards into real checkboxes with `localStorage`-backed persistence (new `src/js/harness-checklist.js`).

### v4.1.10 — 2026-09-01

**Remove `fsd-memory-recommend.sh` Stop hook**

Unregisters the memory-recommendation hook from `hooks/hooks.json` and removes the script and its Hooks Library documentation card from the Skills Library page; the plugin now ships only the `context-monitor.js` `PostToolUse` hook.

### v4.1.9 — 2026-09-01

**New "Harness Engineering" section (CBP-500)**

A new left-nav section, positioned between Workflows and Practical Best Practices, makes the case that reliable agents come from the environment built around the model — not from prompt tweaks or bigger models alone — walking through the seven jobs a harness performs (contract, map, tools, memory, sensors, permissions, traces), the bounded-retry-loop pattern, failure-driven system upgrades, the brain/hands/history separation, a four-level maturity ladder, and a 12-item self-assessment checklist.

- **CBP-500 — Add a "Harness Engineering" section to the main left nav.** New `src/pages/harness.html` module wired into the build via `@include`, with two theme-aware inline SVG diagrams (model-vs-harness overview, four-level maturity ladder) matching the playbook's existing diagram convention, full sidebar nav and router registry wiring, and live full-text search coverage.

### v4.1.7 — 2026-09-01

**Codex CLI rust-v0.152.0 auto-update (CBP-501 through CBP-504)**

Four documentation updates covering Vim mode draft search, rate-limit banner inline actions, per-MCP-tool output token limits with resume-consistent truncation, and the planning tool's new disabled-by-default configuration.

- **[Codex] CBP-501 — Vim mode `/` and `?` draft search.** Codex's Vim editing mode gained forward (`/`) and backward (`?`) search within the current draft, with match highlighting and repeat navigation via `n`/`N`.
- **[Codex] CBP-502 — Rate-limit banner inline actions.** Rate-limit banners now offer direct actions to check usage, manage credits, reset limits, or manage the plan, in addition to the existing `/usage` command.
- **[Codex] CBP-503 — Per-MCP-tool `output_token_limit` + resume-consistent truncation.** Individual MCP tools can now be configured with a per-tool `output_token_limit`, and truncation behavior is now consistent across session resumes.
- **[Codex] CBP-504 — `tools.update_plan.enabled` config row.** Codex's internal planning tool is now disabled by default; users who relied on it must opt in via `tools.update_plan.enabled = true` in `config.toml`.

### v4.1.6 — 2026-08-31

**FSAD Harness plugin (CBP-499)**

The playbook's own skill set now ships as an actual installable Claude Code plugin — `.claude-plugin/plugin.json` and `hooks/hooks.json` at the repo root — so skills resolve as `/fsad-harness:<name>` once installed, replacing the previously aspirational `fsd:` references in the README and Skills Library.

- **CBP-499 — Package the playbook's skills as the "FSAD Harness" plugin.** Adds a valid plugin manifest and hook wiring, renames every `fsd:` skill cross-reference across `README.md`, `skills/*/SKILL.md`, and the Skills Library page to `fsad-harness:`, and verifies the new invocation prefix resolves via a live plugin install.

### v4.1.5 — 2026-08-31

**Skills Library — 5 new `fsd:` skills + Hooks Library (CBP-497)**

Documents the 5 new planning/review skills ported by `TBS-083` — `plan`, `set-context`, `prompt-improver`, `spec-review`, `plan-review` — in the Skills Library, plus a new Hooks Library section covering `context-monitor.js` and `fsd-memory-recommend.sh`.

- **CBP-497 — Document 5 new `fsd:` skills and 2 new hooks in the Skills Library.** Adds full `SKILL.md` source embeds for `plan`, `set-context`, `prompt-improver`, `spec-review`, `plan-review` under a new "Planning & Specification" group; nested Specialist Definitions (`spec-review`, 10 lenses) and Lens Definitions (`plan-review`, 7 lenses) sub-sections matching the existing Code/Security Review Team card pattern; inline SVG orchestration diagrams (dark + light) for `plan`'s named-agent resume flow and `plan-review`'s inventory → parallel-lens → verify → adjudicate → completeness-critic pipeline; and a new Hooks Library section with full source embeds for both hooks, including an explicit statusline-dependency caveat on `context-monitor.js`.

### v4.1.4 — 2026-08-29

**Codex CLI rust-v0.151.0 auto-update (CBP-495 through CBP-496)**

Two documentation updates covering a configurable MCP discovery grace period for optional servers, extension-level MCP tool-result interception, and plugin catalog per-repository configuration improvements in Codex CLI rust-v0.151.0.

- **CBP-495 — [Codex] Configurable MCP grace period for optional servers.** Codex rust-v0.151.0 adds a `startup_grace_sec` config key in `~/.codex/config.toml` that controls how long the session waits for an optional MCP server to finish tool discovery before proceeding — pair with `alwaysLoad: true` to pre-load tools from servers that start in time.
- **CBP-496 — [Codex] Extension MCP result interception + plugin catalog per-repo config.** Extensions can now inspect or replace MCP tool results before the model sees them — useful for redacting sensitive output, reformatting responses, or injecting context. Plugin catalogs now also merge per-repository configuration with global and workspace sources, and report invalid project marketplace entries without hiding valid plugins from other catalog sources.

### v4.1.3 — 2026-08-28

**Claude Code v2.1.251 auto-update (CBP-490 through CBP-494)**

Five documentation updates covering two new model-switch hook events (plus a hook-count correction), background-session shell subcommands, live subagent streaming to Remote Control, prompt-cache and per-model effort persistence, and a sub-agent model routing precedence clarification in Claude Code v2.1.251.

- **CBP-490 — [Claude] `PreModelSwitch`/`PostModelSwitch` hook events.** Claude Code v2.1.251 added `PreModelSwitch` and `PostModelSwitch` hook events to block, confirm, or annotate a model switch; `SessionStart` resume hooks now also receive the session's staleness and the estimated re-cache cost. This also corrected a pre-existing stale hook-event count in the Hooks Deep-Dive callout (26 → 30, aligned with the Cheat Sheet).
- **CBP-491 — [Claude] Background-session CLI subcommands.** Claude Code v2.1.251 added `attach`, `logs`, `stop`, `respawn`, and `rm` to `claude --help` for managing a background session directly from the shell; the `--resume` message for a running background session now names the exact `claude attach <id>` command.
- **CBP-492 — [Claude] Live subagent streaming to Remote Control.** As of v2.1.251, a foreground subagent's tool calls and results stream live to Remote Control clients as they happen; background subagents, the default, still show status only.
- **CBP-493 — [Claude] `/usage` prompt-cache line + `/effort` per-model persistence.** As of v2.1.251, a per-session prompt-cache line (hit ratio, misses, tokens re-cached, warm/cold) is shown on `/cost` with a matching `prompt_cache` object for status line scripts; `/effort` now saves your default effort level per model, so each model keeps its own setting when you switch.
- **CBP-494 — [Claude] `CLAUDE_CODE_SUBAGENT_MODEL` precedence.** As of v2.1.251, `CLAUDE_CODE_SUBAGENT_MODEL` sets the default subagent model only — an agent definition's `model:` frontmatter or an explicit per-spawn model now takes precedence over it.

### v4.1.2 — 2026-08-28

**Claude Code v2.1.248 auto-update (CBP-484 through CBP-489)**

Six documentation updates covering a restricted-mode lockdown flag, per-agent prompt cache TTL, cross-session messaging platform expansion, self-hosted runner labeling, `/loop` availability, and Enterprise usage-credit requests in Claude Code v2.1.248.

- **CBP-484 — [Claude] `--restricted` / `CLAUDE_CODE_RESTRICTED=1`.** Claude Code v2.1.248 added a full lockdown mode: removes the built-in tools that run commands or code and `WebFetch` (unless named in `--tools`), keeps file tools inside the working directory, refuses `bypassPermissions`, and ignores user, project, and local settings files.
- **CBP-485 — [Claude] Document `experimental.cacheTtl` agent frontmatter.** Claude Code v2.1.248 added a per-agent prompt cache TTL (`"5m"` or `"1h"`) used when no subagent TTL setting is configured.
- **CBP-486 — [Claude] Cross-session messaging platform expansion.** As of v2.1.248, `SendMessage`/`ListAgents` between sessions on the same machine works on Bedrock, Vertex, and Foundry, and when telemetry is disabled; also, a subagent's `SendMessage` reply is now delivered to the parent session's conversation, not the subagent.
- **CBP-487 — [Claude] Self-hosted runner `--client-label`.** Claude Code v2.1.248 added `claude self-hosted-runner --client-label <label>` (or `SELF_HOSTED_RUNNER_CLIENT_LABEL`) to override the label the runner registers with instead of using the hostname.
- **CBP-488 — [Claude] `/loop` dynamic mode available everywhere.** As of v2.1.248, self-paced dynamic mode and the no-prompt autonomous default for `/loop` are always available, including on Bedrock, Vertex, and Foundry.
- **CBP-489 — [Claude] `/usage-credits` Enterprise expansion.** As of v2.1.248, members of Enterprise organizations billed through AWS Marketplace, self-serve Enterprise, and Enterprise trials can use `/usage-credits` to request a higher usage limit from their admin.

### v4.1.1 — 2026-08-27

**Codex CLI rust-v0.150.1 auto-update (CBP-479 through CBP-483)**

Five documentation updates covering task mentions and terminal task tools, response copying and thread renaming, keybinding and Vim additions, a new hook event, and a trust-model hardening change in Codex CLI rust-v0.150.0/0.150.1.

- **CBP-479 — [Codex] `@` task mentions + terminal task tools.** Codex 0.150.0 extends the `@` unified context picker to tasks: you can `@`-mention other Codex tasks in the composer, and the agent gains TUI tools to read, create, or message tasks directly from the terminal.
- **CBP-480 — [Codex] `/copy` response target picker + `/rename`.** `/copy` now offers a picker to copy the full response, an individual code block, or a blockquote. Unnamed terminal tasks automatically receive descriptive titles, and a new `/rename` command suggests an editable, conversation-based title.
- **CBP-481 — [Codex] Permission-mode-cycling shortcuts + Vim dot-repeat.** You can now bind shortcuts (via `/keymap`) to cycle through TUI permission modes, and Vim mode gains `.` (dot-repeat) to repeat the last edit.
- **CBP-482 — [Codex] New `Interrupt` hook event.** Codex gains a ninth hook event type: `Interrupt`, firing when an active top-level turn is interrupted, able to run commands or MCP handlers.
- **CBP-483 — [Codex] Untrusted projects no longer load project-level AGENTS.md.** As of rust-v0.150.0, a project that has not been explicitly trusted no longer contributes its project-level `AGENTS.md` instructions to the session — closing a prompt-injection path from unfamiliar repos.

### v4.1.0 — 2026-08-27

**Modular source refactor — Option E (CBP-478)**

The playbook's source of truth moved from the 30 MB monolithic `fsad-playbook.html` to a modular `src/` tree, assembled by the new `scripts/build-source.py`. No content or behavior changed — the assembled playbook was byte-identical to v3.3.3 at the point of migration (verified against frozen sha256 baselines at every phase, plus a full 17-point behavior sweep across all 10 pages on both the working copy and the dist artifact).

- **CBP-478 — Decompose the monolith into `src/`.** Template (`src/playbook.tmpl.html`) + 10 page partials (`src/pages/`) + changelog modal partial + 16 JS fragments (`src/js/`) + extracted CSS (`src/styles.css`) + vendored MiniSearch (`src/vendor/`) + 16 PNG diagram assets decoded from base64 (`src/assets/`, re-inlined at build time via `@asset()`). The root `fsad-playbook.html` is now a gitignored generated intermediate with a divergence guard; `dist/fsad-playbook.html` remains the committed, self-contained artifact. The daily auto-updater (local `/cbp-update` skill, `playbook-updater` agent, and the cloud routine) was migrated to edit `src/` and run both build steps, with an abort guard for branches that predate the migration. Merged via PR #196. (Task originally filed as CBP-472; renumbered after the auto-updater reused that ID in PR #197.)


---

Older entries (before v4.1.0) are archived in [CHANGELOG-archive.md](CHANGELOG-archive.md).
