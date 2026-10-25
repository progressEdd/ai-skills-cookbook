# pi — context windows as documented

- **Source:** https://pi.dev/docs/latest/sessions (accessed 2026-10-23)
  - Page title: "Sessions and Context" (Latest). Fetched successfully as static HTML (HTTP 200); no browser User-Agent or r.jina.ai fallback was needed.
  - Scope note: this file reports **only** what this one page says. The page links out to related docs (How Pi Works, Settings, Keybindings, Session Format, Compaction Reference); those were not fetched — anything about them below is marked unverified.

## The docs' definition

The page's opening sentences (no heading — page intro):

> "Pi saves a conversation as a session. The active branch of that session supplies conversation history for the next model request. Use session commands to continue work, explore another branch, or reduce the amount of history sent to the model."

So pi's mental model: a **session** is the saved conversation, stored as a **tree** of entries. The **active branch** of that tree is what becomes conversation history (context) for the next model request. Under **Manage conversation context**:

> "The model receives the active branch, not every branch in the session file. Pi combines that history with the system prompt, discovered context files, available tools, and loaded skill descriptions."

That second sentence enumerates everything that fills the context window besides chat history: system prompt, context files (e.g. AGENTS.md-style discovered files), tool definitions, and skill descriptions.

## Seeing context usage

Two concrete indicators are documented:

1. **Footer usage indicator** (Manage conversation context): "The footer shows current context usage." (No further detail on the page about the exact format — percentage/counter unverified.)
2. **The `/session` command** (Continue or switch sessions): "Run /session to verify the current session file, ID, message count, token usage, and cost."

The session picker (`--resume` / `/resume`) additionally "lets you search, rename, and delete sessions" and "can also show paths, change sorting, and limit results to named sessions."

## Filling up / overflow

The page does **not** describe hard errors, truncation of the middle of the window, or quality degradation as the window fills. What it describes instead is **automatic compaction before the limit** (Manage conversation context):

> "When the active context approaches the model's limit, Pi normally compacts older history automatically. Compaction adds a summary and keeps recent messages. It does not delete the original session entries."

One failure mode is documented — compaction itself can fail, not overflow: "Compaction can fail if the provider is unavailable or cannot accept the summarization request. Correct the provider problem and run /compact again."

Exact compaction thresholds / retained boundaries are deferred to a separate "Compaction Reference" page (unverified — not fetched).

## Compaction / summarization / fresh sessions

Mechanisms named on this page:

- **Automatic compaction** — kicks in when context "approaches the model's limit"; produces a summary plus recent messages; original entries stay in the session file. "Configure automatic compaction and retained history through Settings." Also: "Disabling automatic compaction does not disable the manual command."
- **`/compact` (manual)** — "Run /compact to compact manually. You can add instructions when the summary should preserve a particular topic or decision." (i.e., you can steer the summary.)
- **Branch summaries** (Choose how to branch) — "When you leave a branch, Pi can summarize it and attach that summary to the branch you enter. This preserves relevant work from the abandoned path without including every message from it."
- **Fresh sessions** — `pi --continue` (most recent session for the cwd), `pi --resume` / interactive `/resume` (session picker), and `/new` "starts a new session". CLI: `--session <path-or-ID>`, `--fork` to "create a new session from an existing session before interactive mode starts", `--no-session` for an ephemeral run ("An ephemeral session cannot be resumed after Pi exits"). Naming: `/name` or `--name`.
- **Branching instead of deleting history** (Choose how to branch) — "Pi stores entries as a tree, so returning to an earlier point does not erase the branch you leave." The table gives three commands: `/tree` (move within the current session file; selecting a user message puts its text back in the editor to edit and resubmit as a new branch), `/fork` (create a new session from an earlier user message), `/clone` (copy the active branch into a new session).
- **Shrinking without compaction** — the page intro frames all session commands as ways to "reduce the amount of history sent to the model" (via branching to a shorter path).

## Caching

Not documented on this page. The words "cache"/"caching" do not appear anywhere in the fetched HTML (checked with grep). Whether pi or its providers support prompt/context caching is unverified from this source.

## Subagents / isolation

Not documented on this page. "Subagent(s)" is not mentioned anywhere in the fetched HTML (checked with grep). The site navigation does list a separate guide called **"Isolate Pi"** (under Guides → Run Pi), which by its title may cover isolation of runs, but its contents were not fetched — unverified. This page's isolation story is limited to the session tree (each branch is its own context path) and per-cwd session grouping.

## Quotable lines

1. **(page intro, before first heading)** — "Pi saves a conversation as a session. The active branch of that session supplies conversation history for the next model request."
2. **Manage conversation context** — "The model receives the active branch, not every branch in the session file."
3. **Manage conversation context** — "When the active context approaches the model's limit, Pi normally compacts older history automatically. Compaction adds a summary and keeps recent messages. It does not delete the original session entries."
4. **Choose how to branch** — "Pi stores entries as a tree, so returning to an earlier point does not erase the branch you leave."
5. **Choose how to branch** — "When you leave a branch, Pi can summarize it and attach that summary to the branch you enter. This preserves relevant work from the abandoned path without including every message from it."
6. **Manage conversation context** — "The footer shows current context usage."

## Notes for lesson 05

- **Great definition of "the context window" for teaching:** context = "the active branch" of a session tree, combined with "the system prompt, discovered context files, available tools, and loaded skill descriptions." That enumeration is a ready-made checklist of *everything besides chat* that eats tokens — very useful for students who think context is just the conversation.
- **Observable usage:** pi gives students a live readout ("The footer shows current context usage") plus `/session` for message count, token usage, and cost — ideal for a live demo of the window filling up.
- **Fresh sessions:** `/new`, `--no-session` (ephemeral, non-resumable), and the `--continue`/`--resume`/`/resume` picker give a clean three-way demo of fresh vs. resumed sessions. Note the cwd-scoped default: sessions are saved under `~/.pi/agent/sessions/`, "grouped by working directory."
- **Delegation → branch summaries:** the "leave a branch, get a summary attached to the branch you enter" behavior is a nice model for delegation — the *outcome* of an abandoned exploration path survives in compressed form without its full token cost. Pairs well with the tree metaphor: "returning to an earlier point does not erase the branch you leave."
- **Compaction as safety net, not magic:** compaction keeps "a summary and ... recent messages" and "does not delete the original session entries" — lossy for the model's view, lossless on disk. Also teachable: `/compact` accepts instructions to preserve a topic/decision, and disabling auto-compaction doesn't disable the manual command.
- **Forking vs. cloning** (`/fork` = new session from an earlier user message; `/clone` = copy of the current state) maps neatly onto "try an alternative approach without polluting the main thread."
- **Gaps to flag honestly in the lesson:** this page says nothing about prompt caching or subagents; both would need other pi docs pages (e.g. "Isolate Pi", "Compaction Reference") — unverified here.
