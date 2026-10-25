# Hermes agent — context compression and caching as documented

- **Source:** https://hermes-agent.nousresearch.com/docs/developer-guide/context-compression-and-caching (accessed 2026-10-23)

> Fetch note: plain HTTP fetch succeeded on first attempt (HTTP 200; Docusaurus page, server-rendered). No User-Agent retry, r.jina.ai, or search fallback was needed.

---

- **The docs' definition**

  The page opens: **"Hermes Agent uses a dual compression system and Anthropic prompt caching to manage context window usage efficiently across long conversations."**

  By "dual compression system" it means two independent layers (section "Dual Compression System"):

  1. **Gateway Session Hygiene** — "Fires at 85% of context", described as "pre-agent, rough est." and a "Safety net for large sessions". Located in `gateway/run_turn_hygiene.py`.
  2. **Agent ContextCompressor** — "Fires at 50% of context (default)", "in-loop, real tokens", "Normal context management". Located in `agent/context_compressor.py`.

  The docs state plainly: **"Hermes has two separate compression layers that operate independently"**. The whole system is pluggable via a `ContextEngine` ABC (`agent/context_engine.py`); the built-in `ContextCompressor` is the default engine, and plugins (e.g., "lcm" — Lossless Context Management) can replace it. Engines decide when compaction fires (`should_compress()`), perform it (`compress()`), may expose tools (e.g., `lcm_grep`), and track token usage from API responses. Plugin engines are "never auto-activated".

- **Seeing context usage**

  - **Usage anchor** (`agent/usage_anchor.py`): every compaction gate first asks the anchor — "the provider's last prompt and completion token counts plus a rough estimate of ONLY the messages appended since that response". It is "persisted on the session row so a fresh process (`--resume`, desktop per-turn `serve`) restores it while the durable transcript still matches". Cleared by compaction, session reset, and codex-native compaction.
  - **Attempt telemetry**: every `compress_context` call that returns logs one content-free INFO line, `context compression attempt telemetry: {...}`, with `trigger_source` (manual, idle, turn_start_threshold, engine_preflight, pre_api, post_tool, gateway_hygiene, overflow), `route`, `commit_status`, `method`, `messages_before`/`messages_after`, `tokens_before`/`tokens_after`/`tokens_reclaimed` (marked `token_count_method: estimate_rough` — rough message-only estimates, system prompt and tool schemas excluded).
  - **Shared metric**: opt-in `hermes.compression.count` keeps coarse triggers (auto, manual, overflow); blocked and Codex-routed attempts appear only in the log line.
  - **Caching status at startup**: `💾 Prompt caching: ENABLED (Claude via OpenRouter, 5m TTL)`.
  - **Context-pressure warnings removed**: "Intermediate context-pressure warnings have been removed" — the iteration-budget block notes they "caused models to 'give up' prematurely on complex tasks". Compression fires at the threshold "with no prior warning step".
  - A user-facing live token/context counter command is **not described** on this page (unverified beyond the telemetry/anchor mechanisms above).

- **Filling up / overflow**

  - **Primary trigger**: compression fires "when prompt tokens ≥ `threshold × context_length`" — default `threshold: 0.50` (50% of the model's context window). The threshold has a **small-window floor**: "models with context windows below 512K are floored at `0.75`".
  - **`threshold_tokens`** (optional absolute cap): "when set, compaction fires at the lower of the ratio trigger and this count".
  - **`model_thresholds`** per-model overrides (substring match, longest key wins; provider-scoped keys like `"openai-codex:astra": 0.85`); re-resolved on every `/model` switch.
  - **Gateway hygiene trigger**: "Threshold: Fixed at 85% of model context length"; "Fires: Only when `len(history) >= 4` and compression is enabled". Token source preference: actual API-reported tokens from last turn → persisted usage anchor → rough character-based estimate. It "Catch[es] sessions that escaped the agent's own compressor" (e.g., "overnight accumulation in Telegram/Discord"). The docs explain the 85% (not 50%) choice: setting it at 50% "caused premature compression on every turn in long gateway sessions".
  - **Codex autoraise**: on the ChatGPT Codex OAuth route (272K window), Hermes raises the trigger to 85% (~231K) for gpt-5.4/5.5/5.6 and gpt-6 Astra — at the default 50% "compaction would fire at ~136K — half the window the model can actually use".
  - **Worked example** (200K model at defaults): `threshold_tokens = 200,000 × 0.50 = 100,000`; `tail_token_budget = 100,000 × 0.20 = 20,000`; `max_summary_tokens = min(200,000 × 0.05, 12,000) = 10,000`.
  - **Threshold is derived from the MAIN model's context window** — "never the auxiliary/summary model's".
  - **Provider-proven overflow**: when the provider rejects a request with a context-length error, "the recovery pass ignores the cooldown for one bounded attempt (`max_compression_attempts`) without clearing it. Deferring here would wedge the session".
  - **Estimates don't prove failure**: without an anchor, a whole-context rough estimate over threshold "waits one request for provider evidence"; "estimate magnitude does not prove that a request will fail" — after a model switch "a genuinely oversized request can incur one rejected request before reactive recovery".
  - **`compression_exhausted`**: mentioned as the terminal state sustained summary-provider overload would otherwise lead to — "letting the transcript grow into `compression_exhausted` and a gateway auto-reset that discards the whole session".

- **Compaction / summarization**

  **Four-phase algorithm** (`ContextCompressor.compress()`):

  1. **Prune old tool results** (no LLM call): "Old tool results (>200 chars) outside the protected tail are replaced with: `[Old tool output cleared to save context space]`". A tool round the model hasn't answered yet keeps its results verbatim; a round alone exceeding 20% of the input budget can be summarized and older images retired. Pruned skill results carry `[SKILL_PRUNED: content lost in compression; reload with skill_view(name='…')]`, and the summary lists affected skills under `## Pruned Skills`; skills preloaded into the system prompt "are never compacted".
  2. **Determine boundaries**: `[0..2]` = `protect_first_n` (hardcoded 3: system prompt + first exchange, always preserved); middle turns = summarized; tail = "by token budget OR protect_last_n" (default 20 messages; `min_tail_user_messages: 1` guarantees real user messages survive). Tail budget is capped at 20% of the context window; boundaries are aligned so tool_call/tool_result groups are never split.
  3. **Generate structured summary** via the auxiliary LLM in a single `call_llm(task="compression")` call, using a fixed template: `## Goal`, `## Constraints & Preferences`, `## Progress` (Done / In Progress / Blocked), `## Key Decisions`, `## Relevant Files`, `## Next Steps`, `## Critical Context`. Summary budget: `content_tokens × 0.20`, minimum 2,000, maximum `min(context_length × 0.05, 12,000)`. Warning: the summary model must have a context window at least as large as the main model's — if smaller, the middle turns are "drop[ped] ... without a summary, silently losing conversation context. This is the most common cause of degraded compaction quality."
  4. **Assemble compressed messages**: head messages (a compaction note appended to the system prompt on first compression only) + summary message ("role chosen to avoid consecutive same-role violations") + tail messages (unmodified). `_sanitize_tool_pairs()` cleans up orphaned tool_call/tool_result pairs.

  **How summaries replace history:**

  - **Iterative re-compression**: "On subsequent compressions, the previous summary is passed to the LLM with instructions to update it rather than summarize from scratch." Items move from "In Progress" to "Done"; obsolete information is removed. `_previous_summary` stores the last summary (including the deterministic fallback, since it becomes the transcript's handoff).
  - **Tail modes** (`tail_mode`): default `lean` keeps a clamped tail of "2.5% × context window (10K floor, 25K cap)" and carries continuity *in the summary*: an identifier-preserving session log (exactly one auxiliary LLM call per attempt), a mechanically extracted anchor index ("PR numbers, SHAs, paths, error strings — regex, never paraphrased"), "every real user message quoted verbatim", and "a `session_search` recovery pointer so the agent can re-access anything summarized away". Reported result on 500K-token real sessions: "~49K retained vs ~162K" (lean vs legacy), "with higher recall when paired with recovery". `legacy` keeps a `target_ratio`-sized verbatim tail (~100K+ tokens on big-window models).
  - **In-place compaction** (`in_place: true`, default): "a compaction rewrites the live message list on the same session id ... the pre-compaction turns are soft-archived under the same id (`active=0, compacted=1` in the session store) — still searchable via `session_search` and recoverable, never deleted." `in_place: false` restores a legacy rotating path (new session id linked via `parent_session_id`).
  - **Manual control**: `/compress` (`force=True`) clears the failure cooldown and retries.
  - **Failure handling**: failed/stalled summaries arm an escalating per-session cooldown (60s → 300s → 900s); repeated stalls end in a *deterministic fallback* static summary ("committed a deterministic fallback summary") unless `abort_on_summary_failure: true`; summary-provider overload aborts with the transcript preserved, until 3 consecutive overload aborts degrade to the deterministic fallback instead of heading into `compression_exhausted`.
  - **Other routes**: Codex app-server threads ("the codex agent owns the backing thread context, so Hermes' auxiliary summarizer cannot shrink it") compact via `compression.codex_app_server_auto` (`native` | `hermes` | `off`); OpenAI Responses API server-side compaction is opt-in via `codex_responses_native` (server prunes into an opaque encrypted `compaction` item; native threshold clamped ~8K tokens below the local trigger).
  - **Key config** (`config.yaml`, `compression` key): `enabled: true`, `threshold: 0.50`, `threshold_tokens: null`, `model_thresholds: {}`, `target_ratio: 0.20`, `tail_mode: lean`, `protect_last_n: 20`, `min_tail_user_messages: 1`, `codex_gpt55_autoraise: true`, `in_place: true`, `idle_compact_after_seconds: 0` (opt-in idle compaction on resume); summarization model under `auxiliary.compression` (`model`, `provider`, `base_url`).

- **Caching**

  Two distinct caches are described — don't conflate them:

  1. **Anthropic prompt caching** (`agent/prompt_caching.py`): "Reduces input token costs by ~75% on multi-turn conversations by caching the conversation prefix. Uses Anthropic's `cache_control` breakpoints."
     - **system_and_3 strategy** (Anthropic allows max 4 breakpoints): breakpoint 1 = system prompt ("stable across all turns"); breakpoints 2–4 = a rolling window over the 3rd-to-last, 2nd-to-last, and last non-system messages.
     - **Markers**: `{"type": "ephemeral"}` or with 1-hour TTL `{"type": "ephemeral", "ttl": "1h"}`.
     - **Hit conditions**: "Cache hits require prefix matching. Adding or removing messages in the middle invalidates the cache for everything after." Model identity is part of the cache key — any mid-conversation model change or credential-pool rotation "means the next request gets zero cache hits and re-reads the full conversation at undiscounted input price".
     - **Compression × caching**: "After compression, the cache is invalidated for the compressed region but the system prompt cache survives. The rolling 3-message window re-establishes caching within 1-2 turns."
     - **TTL**: default `5m`; `1h` for long-running sessions; `"auto"` resolves once per session — `1h` for human-paced sources, `5m` for `MACHINE_PACED_SOURCES` (subagent, cron, oneshot, webhook, kanban, api, tool, batch).
     - **Auto-enabled** when the model is Anthropic Claude and the provider supports `cache_control` (native Anthropic API or OpenRouter).
  2. **Bedrock context window cache** (not prompt caching — a model-metadata cache): context-length resolution in `agent/model_metadata.py` with precedence — explicit overrides > configured lengths > provider-confirmed limits (persist, authoritative) > revalidated legacy entries > probes (failed probes have a five-minute in-memory cooldown). Stored at `context_length_cache.yaml` under the active Hermes home, with an additive `bedrock_confirmed_v1` map. Example: `xai.grok-4.6` on Bedrock has a static fallback of 500,000 tokens, so the 75% floor "yields a 375,000-token trigger at this window".

- **Subagents / isolation**

  Not a topic of this page. Only incidental mentions: "subagent" appears in the list of `MACHINE_PACED_SOURCES` given the shorter (`5m`) automatic cache TTL, and the failure-cooldown section notes "a later turn — such as an async delegation completion arriving after the cooldown lapsed — cannot re-issue the same capped request every 30 seconds". No subagent context-isolation mechanism is described here (unverified on this page).

- **Quotable lines**

  1. "Hermes Agent uses a dual compression system and Anthropic prompt caching to manage context window usage efficiently across long conversations." — page intro
  2. "Hermes has two separate compression layers that operate independently" — *Dual Compression System*
  3. "Threshold: Fixed at 85% of model context length" — *Dual Compression System → 1. Gateway Session Hygiene (85% threshold)*
  4. "On subsequent compressions, the previous summary is passed to the LLM with instructions to update it rather than summarize from scratch." — *Compression Algorithm → Iterative Re-compression*
  5. "Reduces input token costs by ~75% on multi-turn conversations by caching the conversation prefix." — *Prompt Caching (Anthropic)*
  6. "Message ordering matters: Cache hits require prefix matching. Adding or removing messages in the middle invalidates the cache for everything after." — *Prompt Caching (Anthropic) → Cache-Aware Design Patterns*

  (All six verified verbatim against the fetched HTML.)

- **Notes for lesson 05**

  - **The context window is a budget, not just a limit.** Hermes' worked example (200K window → 100K trigger → 20K tail budget → 10K max summary) is a ready-made classroom illustration of carving one window into trigger/tail/summary regions.
  - **Two-tier defense is a teachable pattern**: a primary in-loop compressor (50%, accurate API token counts) plus a coarse safety net (85%, rough estimates) for sessions that grow between turns. Compare to a thermostat vs a circuit breaker.
  - **"Fresh sessions" vs compaction**: Hermes explicitly chose *in-place* compaction — "one conversation keeps one durable id for its whole life", with pre-compaction turns soft-archived, searchable via `session_search`, "never deleted". Great contrast point: compaction is *lossy but recoverable*, while a fresh session is *clean but lossy without archive*. Also note rotation caused real bugs ("lost `/goal` state, orphaned sessions, search gaps").
  - **What survives compaction** maps directly onto teaching what matters in a context window: system prompt + first exchange, the structured summary (Goal/Progress/Files/Next Steps), a protected tail of recent messages, every real user message, and a recovery pointer. Note the deliberate choice to *warn the model* when skill content is pruned (`[SKILL_PRUNED: ... reload with skill_view(...)]`) — the model is told what it lost and how to get it back.
  - **Caching teaches cost, not just capacity**: prefix stability matters; editing mid-history invalidates everything after it; switching models mid-session forfeits all cache hits at full input price. Good reinforcement that a "fresh session" also resets economics.
  - **Delegation hooks (light)**: subagents are treated as machine-paced (5m cache TTL), and async delegation completions interacting with compression cooldowns are mentioned — a small concrete example of delegated work colliding with the parent's context budget, though the page doesn't describe subagent context isolation.
  - **Fun anecdote for lecture**: intermediate context-pressure warnings were removed because they "caused models to 'give up' prematurely on complex tasks" — a memorable example of UX/prompting side effects of context-pressure feedback.
  - **Hermes-specific model names/versions on this page (e.g., gpt-5.6, gpt-6, glm-5.2) are as printed in the docs; not independently verified.**
