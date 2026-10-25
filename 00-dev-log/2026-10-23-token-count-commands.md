# Token-count / context-usage commands per harness
> Research for lesson 05 ("find your harness's context-usage indicator"). Six parallel worker subagents, live docs fetched 2026-10-23. Verbatim quotes as printed in each source; anything not doc-verified is marked.

## Summary table

| Harness | Command / mechanism | What it shows | Where documented |
|---|---|---|---|
| pi | `/session` (in-session); footer (passive) | "session file, ID, message count, token usage, and cost"; footer shows live token/cache usage, cost, context usage | pi.dev/docs/latest/sessions, /usage; local docs/sessions.md |
| Claude Code | `/context [all]`; `/usage` (aliases `/cost`, `/stats`) | colored-grid context breakdown by category + optimization suggestions; `/usage` = cumulative tokens/cost per model | code.claude.com/docs/en/commands, /context-window, /costs, /statusline |
| Cursor | **no command** — "context ring" UI → "breakdown tray" | "how full the window is at a glance"; tray shows "total tokens used split by category" (8 categories) | cursor.com/docs/agent/prompting#context-usage |
| Codex | `/status`; footer (`100% context left`); `/statusline` to configure | "session configuration and token usage… remaining context capacity" | developers.openai.com/codex/developer-commands, /cli, /config-reference |
| Hermes | `/context [all]` (alias `/ctx`), `/usage`, `/status`; status bar | 5×20 glyph grid + per-category table + context-files listing; status bar `12.4K/200K │ [██████░░░░] 6% │ $0.06` | hermes-agent.nousresearch.com/docs/reference/slash-commands, /user-guide/cli |
| OpenCode | **no slash command** — TUI footer `30.0K (15%)` + sidebar Context panel (`Ctrl+X B`); API for programmatic | current session tokens + % of model context limit; sidebar "{tokens} tokens / {percent}% used" | opencode.ai/v2/docs (source-verified: anomalyco/opencode repo) |

## Per-harness detail

### pi — `/session`
- "Run /session to verify the current session file, ID, message count, token usage, and cost." (pi.dev/docs/latest/sessions)
- Footer: "working directory, session name, token/cache usage, cost, context usage, and current model. Totals include assistant responses, usage reported by tools, and summary generation." (local docs/usage.md "Interactive Mode")
- Programmatic / outside a session: **no CLI subcommand** — `pi --help` has no token-printing command (session access is via flags: `--resume`, `--session`, `--fork`). RPC mode fills the gap: `pi --mode rpc [--session <path|id>]` + `{"type": "get_session_stats"}` returns JSON with `tokens {input, output, cacheRead, cacheWrite, total}`, `cost`, and `contextUsage {tokens, contextWindow, percent}` (local docs/rpc.md).
- Unverified: exact on-screen layout of the `/session` panel and footer format string (docs-only research; would need a live session).

### Claude Code — `/context` and `/usage`
- **`/context [all]`** — "Visualize current context usage as a colored grid. Shows optimization suggestions for context-heavy tools, memory bloat, and capacity warnings. When the conversation exceeds the context window, the output includes a warning showing how far over the limit you are and which command frees space." (docs/en/commands)
- **`/usage`** — "Show session cost, plan usage limits, and activity stats… `/cost` and `/stats` are aliases." Sample output includes `Usage by model: claude-sonnet-4-6: 1.2k input, 5.3k output, 940.0k cache read…` (docs/en/costs). Cumulative accounting, not window fill.
- **`/autocompact`** (no args) — "opens a dialog that shows the current window" (the auto-compact threshold).
- Status line scripts receive JSON `context_window` with `used_percentage`, `context_window_size`, per-turn `current_usage` (docs/en/statusline).
- Headless: `claude -p --output-format json` result includes `usage` / `modelUsage`; caveat: "`usage`: main agent loop only. Excludes subagent and auxiliary model calls."
- Unverified: current `/context` panel category names (older docs enumerated them; live docs no longer do).

### Cursor — context ring (no command)
- "The context ring next to your prompt input shows how full the window is at a glance. Click the ring to open the breakdown tray, which shows the total tokens used split by category: System prompt… Tools… Rules… Skills… MCP… Subagents… Summarized conversation… Conversation." (cursor.com/docs/agent/prompting#context-usage)
- No slash command in editor chat (the `/` menu invokes skills only) and none in the CLI table; closest CLI command is `/summarize` ("`/compress` is an alias").
- Caveats: the task's older URLs (`/docs/agent/chat/overview`, `/chat/context`) are 404 — docs restructured to `/docs/agent/prompting`. Docs don't state an absolute window size or % — community claims it lacks real-window fill (forum, unverified).

### Codex — `/status`
- "Display session configuration and token usage. Confirm the active model, approval policy, writable roots, and remaining context capacity." (developers.openai.com/codex/developer-commands)
- Default footer shows `100% context left`; `/statusline` lets you "Pick and reorder footer items (model/context/limits/git/tokens/session)" — source-verified item ids include `context-remaining` ("Context N% left"), `used-tokens`, `context-window-size` (config key `tui.status_line`).
- **`/usage` here is account-level, not session**: "View account token usage or use a rate-limit reset" (`/usage daily`, `/usage weekly`, `/usage cumulative`).
- Headless: `codex exec --json` emits `turn.completed` events with `{"usage":{"input_tokens":…,"cached_input_tokens":…,"output_tokens":…}}`; `codex exec resume <SESSION_ID>` reuses it.
- Unverified: default `tui.status_line` value; exact `/status` card labels (source-code-derived: "Billed tokens", "Thread usage").

### Hermes — `/context` (alias `/ctx`), `/usage`, `/status`
- **`/context [all]`** — "a 5×20 glyph block grid (each cell ≈ 1% of the model window) plus an estimated per-category table — system prompt, tool definitions, rules, skills index, MCP, subagents, memory, conversation — versus free space… ends with a per-file Context files listing… showing each file's token estimate and whether it was loaded, truncated… shadowed… blocked by the injection scan… Read-only and computed locally — no LLM call, no prompt-cache impact." `/context all` adds per-skill and per-toolset costs. (docs/reference/slash-commands)
- **`/usage`** — "token usage, cost breakdown, session duration, and… an Account limits section" (mixes session tokens with provider quota).
- **`/status`** — session info including "token totals" + local Session recap.
- Status bar sample: `☤ claude-sonnet-4-20250514 │ 12.4K/200K │ [██████░░░░] 6% │ $0.06 │ 15m`; compression counter `🗜️ N` appears "once the first compression fires"; `~` prefix marks local estimates. Desktop has a "% full" gauge + category popover.
- Outside a session: `hermes usage [--json]` (account limits only); one-shot `hermes -z "…" --usage-file report.json` writes full token/cost JSON.

### OpenCode — TUI footer + sidebar (no slash command)
- No `/context`, `/usage`, or `/tokens` command exists in the built-in registry (source-verified: `packages/tui/src/app.tsx`).
- **Prompt footer counter**: `30.0K (15%)` — `formatContextUsage()` renders `tokens (percent%)`, where tokens = `input + output + reasoning + cache.read + cache.write` and percent is vs. `model.limit.context` (source-verified, not in prose docs).
- **Sidebar "Context" panel** (`Ctrl+X B`): `"{tokens.toLocaleString()} tokens"`, `"{percent}% used"`, `"$X.XX spent"` (source-verified).
- Settings: `debug.turn_tokens` — "Shows per-turn token usage; verbose also includes tool call inputs"; `session.tps` — tokens/sec.
- Aggregate only: `opencode stats --cost` ("Show cost and token details") — usage poster, not per-session.
- Programmatic: `opencode api GET /api/session/{id}/message` (messages carry `tokens {input, output, reasoning, cache{read,write}}`); `GET /api/session/{id}/context`; experimental `GET /api/experimental/session/stats`.
- Caveat: a `/context` command seen in third-party plugin listings is **not official**.

## Pattern worth teaching
Three shapes of answer across six harnesses: (1) **slash command** — pi `/session`, Claude Code `/context`, Codex `/status`, Hermes `/context`+`/usage`+`/status`; (2) **passive UI indicator** — everyone's footer/status bar, Cursor's context ring, OpenCode's footer+sidebar (Cursor and OpenCode have *no* command at all); (3) **programmatic** — RPC/JSON/API surfaces for scripts (`pi --mode rpc` get_session_stats, `claude -p --output-format json`, `codex exec --json`, `hermes -z --usage-file`, `opencode api GET /api/session/{id}/message`). Also note the `/usage` split: in Claude Code it's session tokens/cost; in Codex it's account-level quota; in Hermes it's both.
