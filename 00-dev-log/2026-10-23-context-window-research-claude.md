# Anthropic API — context windows as documented

- **Source:** https://platform.claude.com/docs/en/build-with-claude/context-windows (accessed 2026-10-23, plain fetch succeeded — HTTP 200, server-rendered content)

## The docs' definition

Anthropic defines the context window as the model's "working memory," distinct from training data:

> "The 'context window' refers to all the text a language model can reference when generating a response, including the response itself. This is different from the large corpus of data the language model was trained on, and instead represents a 'working memory' for the model."

Everything in a request counts toward it ("How the context window works"):

> "Everything in the request counts toward the context window: the system prompt, every message in messages (including tool results, images, and documents), and your tool definitions. The output Claude generates for the turn, including its extended thinking, counts too."

The page notes capacity is "up to 1M tokens, depending on the model" (200k on some models); for models with a 1M window, 1M is the default with no beta header needed. Each conversation turn's input contains the full history plus the new user message, and the output becomes part of the next turn's input.

## Seeing context usage

- Every response reports what the request consumed in its `usage` field (section: "How the context window works").
- If prompt caching is used, the input count is split across three fields: `input_tokens`, `cache_read_input_tokens`, and `cache_creation_input_tokens` — "and all three count toward the window." (Note: the page does not separately call out `output_tokens` by name; it only says the output Claude generates counts toward the window. Unverified beyond what's stated.)
- Token estimation: the page points to a token counting API twice — "To estimate a request before you send it, use the token counting API" ("How the context window works") and "To stay within context window limits, use the token counting API to estimate token usage before sending messages to Claude" ("Context window overflow behavior").
- Related feature ("Context awareness" section, applies to Claude Sonnet 5, Sonnet 4.6, Sonnet 4.5 (deprecated), and Haiku 4.5): the API injects a token budget into the system prompt (`<budget:token_budget>200000</budget:token_budget>`) and, after each tool call, injects a system warning like `<system_warning>Token usage: 35000/200000; 165000 remaining</system_warning>` so the model can track its remaining context. Image tokens are included in these budgets. This is automatic; you never send these tags yourself.

## Filling up / overflow

- Degradation / "context rot" ("How the context window works"):
  > "A larger context window allows the model to handle more complex and lengthy prompts, but more context isn't automatically better. As token count grows, accuracy and recall degrade, a phenomenon known as context rot. This makes curating what's in context just as important as how much space is available."
- Intro framing: "As conversations grow, you'll eventually approach context window limits. For long-running conversations and agentic workflows, server-side compaction is the primary strategy for context management."
- Overflow behavior ("Context window overflow behavior"):
  - If the input alone exceeds the context window, the API returns a `400 invalid_request_error` ("prompt is too long") on every model.
  - On Claude 4.5 models and newer, if input tokens plus `max_tokens` exceeds the window, the API accepts the request; if generation reaches the limit, it stops with `stop_reason: "model_context_window_exceeded"`. Earlier models return a validation error instead; you can opt in to the newer behavior with the `model-context-window-exceeded-2025-08-26` beta header.
- **95% warning threshold: not present on this page** (could not verify; the only warning-style mechanic documented here is the injected `system_warning` token-usage update in the Context awareness section).

## Compaction / summarization / fresh sessions

- **Server-side compaction** ("Manage context with compaction"):
  > "Compaction automatically summarizes earlier parts of the conversation on the server, so the conversation can continue past the context window limit. It is available in beta for Claude 4.6 and later models and Claude Mythos Preview."
- **Context editing** is listed for "more specialized needs," with two strategies:
  - Tool result clearing: "Clear old tool results in agentic workflows"
  - Thinking block clearing: "Manage thinking blocks from earlier turns"
- **Fresh sessions / multi-session agents** (Context awareness section): "For agents that span multiple sessions, design your state artifacts so that context recovery is fast when a new session starts. The memory tool's multisession pattern walks through a concrete approach."
- Also: thinking blocks from previous turns are automatically stripped from history on some models ("which preserves token capacity for conversation content"), and the page links out to "Manage tool context" / the tool search tool "to reduce the context consumed by the tool definitions themselves."

## Caching

Yes, prompt caching is mentioned on this page, in two places:

- "How the context window works": "If you use prompt caching, the input count is split across `input_tokens`, `cache_read_input_tokens`, and `cache_creation_input_tokens`, and all three count toward the window."
- "Manage context with compaction": "Cached prompt prefixes still occupy the context window: prompt caching changes what you pay for those tokens, not whether they count."

## Subagents / isolation

Not applicable — the page does not mention subagents, context isolation, or delegation between agents. The closest content is the general "agentic workflows" references, tool result clearing, and the multi-session agent guidance quoted above.

## Quotable lines

1. "The 'context window' refers to all the text a language model can reference when generating a response, including the response itself." — *How the context window works*
2. "As token count grows, accuracy and recall degrade, a phenomenon known as context rot. This makes curating what's in context just as important as how much space is available." — *How the context window works*
3. "Everything in the request counts toward the context window: the system prompt, every message in messages (including tool results, images, and documents), and your tool definitions." — *How the context window works*
4. "Compaction automatically summarizes earlier parts of the conversation on the server, so the conversation can continue past the context window limit." — *Manage context with compaction*
5. "Cached prompt prefixes still occupy the context window: prompt caching changes what you pay for those tokens, not whether they count." — *Manage context with compaction*
6. "If the input alone already exceeds the model's context window, the API returns a 400 invalid_request_error ('prompt is too long') on every model." — *Context window overflow behavior*

## Notes for lesson 05

- **"The context window" concept:** the "working memory vs. training data" distinction is the cleanest teaching definition; the turn-by-turn diagram (history + new message in, response becomes next input) shows *why* conversations grow monotonically toward the limit.
- **"Fresh sessions":** the docs' multi-session advice ("design your state artifacts so that context recovery is fast when a new session starts") maps directly to the lesson's fresh-sessions concept — start clean, persist state outside the window, reload only what's needed. Also useful: on Claude's own chat interface, context is managed "on a rolling 'first in, first out' basis" (footnote), which contrasts with the API's full-history model.
- **"Delegation":** the page never frames subagents as an isolation strategy, but tool result clearing and thinking block clearing are the documented in-window equivalents of "shedding context you no longer need" — a good bridge to the delegation concept.
- **"Context rot"** is the page's own name for degradation; pairs well with "curating what's in context just as important as how much space is available" as the thesis of context management.
- **Prompt caching misconception:** worth flagging for students — caching saves *money*, not *window space*.
- Overflow behavior gives concrete, demoable signals: the 400 "prompt is too long" error vs. `stop_reason: "model_context_window_exceeded"`, plus the token counting API for pre-flight estimation.
- Unverified/absent on this page: the 95% warning threshold (not stated here), and per-model window sizes (deferred to the model comparison table, which this page links to but which we did not fetch).
