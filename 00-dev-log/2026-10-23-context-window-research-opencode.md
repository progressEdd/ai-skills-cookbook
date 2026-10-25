# OpenCode — compaction as documented

- **Source:** https://opencode.ai/v2/docs/compaction/ (accessed 2026-10-23)

## The docs' definition

The page opens with a one-sentence definition (section "Compaction", intro paragraph):

> "Compaction makes room in a long session by replacing older conversation with a summary, so the session can keep going past the model's context limit."

And under "How it works":

> "When a session approaches the model's context limit, OpenCode summarizes the entire current conversation. It also keeps the most recent conversation, about 15,000 tokens by default, beside the summary so exact recent details remain available."

Context is treated as a hard limit the session must work around; compaction is the mechanism that lets a session "keep going past" it. Note the page explicitly warns: "Compaction is lossy." (section "Start").

## Seeing context usage

**Not covered on this page.** The compaction page describes no TUI context/token usage indicator, percentage display, or status bar. (It does expose an event stream you can follow — "Follow `session.compaction.*` events to learn when it finishes" — but that is for compaction completion, not a usage gauge.) Any claim about an OpenCode context-usage indicator is unverified from this source.

## Filling up / overflow

- **Auto-compact is on by default** (`compaction.auto: true`). Its documented behavior: "Compact automatically near the context limit, and recover once when a provider rejects a request as too long. Manual compaction always works." (Settings table)
- **No percentage fill threshold is stated directly.** The trigger is expressed as a *buffer below the limit*, not a fill percentage. The `buffer` field's documented default is **"15% of the limit, at least 16k"**, with behavior: "Tokens to keep free below the model's limit. Larger values start automatic compaction earlier. A buffer at least as large as the model's limit is ignored." (Settings table). This implies auto-compaction effectively starts around ~85% of the limit, though the page does not phrase it that way — the only explicit "85%" figure appears in the *experimental* background-compaction diagram (see below).
- **Overflow recovery** (Limits table): "A request rejected as too long is compacted and retried once. A second rejection is returned as an error."
- **When compaction can't help** (Limits table): "Compaction needs older conversation to replace. It cannot create room when a request is mostly fixed instructions and tool schemas." The page gives the example: `128k context = 120k fixed instructions and tools + 8k conversation`.
- **Experimental background compaction** (warning: "Experimental. This may change, break, or be removed in any release without notice."): with `experimental.background_compaction: true`, the summary is written ahead of time — at "85% of the threshold" a background summary starts (session keeps going, summary held), and at the "threshold" the held summary is swapped in. Falls back to normal compaction "if too much conversation arrived since the held summary, or if the model, instructions, or start of the conversation changed." Skipped "for native compaction, in sessions under about 64k tokens, right after a model switch, or when a provider rejects a request as too long." Held summaries "live in memory and are lost on restart."

## Compaction / summarization / fresh sessions

- **Manual compaction — API, not a slash command.** The page documents no `/compact` TUI command. The documented manual path is the CLI/API:

  ```
  opencode api post /api/session/ses_example/compact --data '{}'
  ```

  "Request compaction at any time, even for a short history" (section "Manual"). The API response "confirms the request was accepted; it does not wait for the summary. Follow `session.compaction.*` events to learn when it finishes." Manual requests work "at the next safe point, before prompts that are still waiting", merge with a pending request, and "Works when `compaction.auto` is `false`." An `id` can be passed "to make an exact retry idempotent."
- **Who writes the summary** (section "Model"): "By default OpenCode writes the summary itself, using the session's model. Set `agents.compaction.model` to use another model for summaries." If that model "cannot be resolved, OpenCode falls back to the session's model." There is no separate summarizer persona/agent described — just a model override.
- **What survives compaction:**
  - The structured summary (see below) plus the most recent ~15k tokens of conversation (`keep.tokens`, default 15000): "Approximate recent conversation kept beside the summary. Larger values preserve more detail but leave less room for new work."
  - Compaction shape: `before [ system prompt ][ older conversation ][ recent 15k ][ pending work ]` → `after [ system prompt ][ summary of older + recent ][ recent 15k ][ pending work ]`.
  - Within the kept recent window, "long tool output is shortened and attachment data is replaced by a short description." (section "Summaries")
  - "After compaction, the current versions of your instruction files become the session's baseline" (links to the Instructions page).
  - "Earlier messages remain stored even when they are no longer sent to the model." (Limits table)
  - Repeated compactions are incremental: "Later compactions update the existing summary using the conversation since that checkpoint." (How it works)
- **Summary structure** (section "Summaries"): "The summary is structured so another agent could pick the work up from it" — headings like `## Objective` and `## Next Move`. "It covers the objective and requirements, decisions, completed and active work, blockers and next moves, and relevant files."
- **Pinned messages: not mentioned on this page.** **Undoing a compact: not mentioned on this page.** Both unverified from this source.
- **Fresh sessions** as an alternative strategy are not discussed on this page — the page's philosophy is the opposite: keep one session going past the limit.
- **Provider-side ("native") compaction** (section "Providers"): `settings.compaction: { "type": "native" }` (per provider or model; "A model setting overrides the provider setting"). "With native compaction, OpenCode sends the conversation to the provider's compaction endpoint. The provider returns an opaque, encrypted item that stands in for the older conversation." Support: "OpenAI Responses models." Portability: "An encrypted checkpoint only works with the same provider and model. If you switch models, the session continues from the original conversation instead." A native compaction rejected as too long is "retried with a smaller request. It does not switch to a summary."

## Caching

**Mentioned.** Prompt caching interacts with compaction in two documented ways:

1. (How it works) "Sending the full conversation lets the summary request reuse the normal request's prompt cache when the provider supports it."
2. (Background compaction table) "The summary request reuses the prompt cache. A summary that is never used still costs tokens."

## Subagents / isolation

**Not covered on this page.** No subagent, task-delegation, or context-isolation mechanism is described. The closest line is about handoff, not isolation: "The summary is structured so another agent could pick the work up from it" (Summaries).

## Quotable lines

1. "Compaction makes room in a long session by replacing older conversation with a summary, so the session can keep going past the model's context limit." — section *Compaction* (intro)
2. "Compaction is lossy. Increase `keep.tokens` when exact recent details matter, or request compaction yourself before the automatic one." — section *Start*
3. "Compact automatically near the context limit, and recover once when a provider rejects a request as too long. Manual compaction always works." — section *Settings* (table, `auto` row)
4. "Tokens to keep free below the model's limit. Larger values start automatic compaction earlier." — section *Settings* (table, `buffer` row)
5. "The summary is structured so another agent could pick the work up from it." — section *Summaries*
6. "Compaction needs older conversation to replace. It cannot create room when a request is mostly fixed instructions and tool schemas." — section *Limits* (table, History row)

## Notes for lesson 05

- **The context window as a budget.** OpenCode's model is a great teaching example: system prompt + conversation + pending work must fit under the model's limit, and the `buffer` setting ("tokens to keep free below the model's limit", default 15% of the limit, min 16k) makes the "leave headroom" idea concrete and configurable.
- **Lossiness trade-off.** "Compaction is lossy" is a clean, quotable admission. The `keep.tokens` dial (default 15k) is a tunable trade-off between fidelity ("exact recent details") and room ("leave less room for new work") — a nice concrete knob for the "context is finite" discussion.
- **Fresh sessions vs. compaction.** OpenCode's documented stance is the opposite of "start a fresh session": compaction exists so "the session can keep going past the model's context limit." Good contrast for teaching when to summarize-in-place vs. start over. Note the summary format (`## Objective`, `## Next Move`) is explicitly designed for handoff — "so another agent could pick the work up from it" — which bridges into delegation: a compaction summary is effectively a handoff document, the same artifact you'd give a fresh session or another agent.
- **Delegation angle.** The page itself covers no subagents/isolation, but the "handoff-ready summary" concept is directly usable when teaching delegation: what survives a context reset (objective, decisions, next moves, relevant files) is exactly what you'd put in a delegated task prompt.
- **Limits worth teaching.** The `128k context = 120k fixed instructions and tools + 8k conversation` example shows that summarization only reclaims *conversation* tokens — if fixed overhead (system prompt, tool schemas, instructions) eats the window, compaction is powerless. Also: overflow recovery is bounded — one compact-and-retry, then an error.
- **Migration footnote:** "V1 used tail-turn and pruning behavior. V2 uses summaries and `compaction.keep.tokens`" — a nice example of approaches evolving from crude truncation toward structured summarization.
