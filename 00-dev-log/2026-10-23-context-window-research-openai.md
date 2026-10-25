# OpenAI Responses/conversation-state — context windows as documented

- **Source:** https://developers.openai.com/api/docs/guides/conversation-state?site_locale=en&api-mode=responses#managing-the-context-window (accessed 2026-10-23)

  Fetch method: plain `curl` succeeded (HTTP 200); no browser-UA or r.jina.ai fallback needed. Page title: "Conversation state | OpenAI API", api-mode=Responses.

## The docs' definition

The page frames everything around **conversation state**: "OpenAI provides a few ways to manage conversation state, which is important for preserving information across multiple messages or turns in a conversation." Each text generation request is "independent and stateless" by default, and state is something you manage either manually (resend message history), semi-automatically (chain responses with `previous_response_id`), or automatically (the Conversations API, "a long-running object with its own durable identifier" usable "across sessions, devices, or jobs").

Under **Managing the context window**, the definition is:

> "The context window is the maximum number of tokens that can be used in a single request. This max tokens number includes input, output, and reasoning tokens."

And restated in the token-limit prose: "A context window describes the total tokens that can be used for both input and output tokens (and for some models, reasoning tokens)." Example given: gpt-4o-2024-08-06 has a total context window of 128k tokens and a max of 16,384 output tokens. Separate output-token limits exist per model; the context window is the combined input + output (+ reasoning) budget for one request.

## Seeing context usage

The only measurement tool documented on this page is the **tokenizer tool**: "Use the tokenizer tool, built with the tiktoken library, to see how many tokens are in a particular string of text," and "You can estimate the number of tokens your messages will use with the tokenizer tool." The page enumerates what counts toward the window (for both Chat Completions and Responses API, with a reasoning model like o1): input tokens, output tokens, and reasoning tokens.

No API response `usage` object or token-counter fields are described in this page's body. The site sidebar links to related pages titled "Counting tokens", "Observability and usage", and "Prompt cache diagnostics", but their contents are **unverified** (navigation links only, not part of this page).

## Filling up / overflow

What the page says happens as the window fills:

- "If you create a large prompt—often by including extra context, data, or examples for the model—you run the risk of exceeding the allocated context window for a model, which might result in truncated outputs."
- "Tokens generated in excess of the context window limit may be truncated in API responses."

**Not documented on this page:** any truncation *strategy* — there is no statement about which items get dropped first (oldest turns, tool outputs, etc.), no host-side trimming recipe, and no automatic eviction policy. The page also documents **no numeric limit on `previous_response_id` chain length**; the only chaining constraint given is economic: "Even when using previous_response_id, all previous input tokens for responses in the chain are billed as input tokens in the API." In WebSocket mode, if an uncached ID can't be resolved, the documented recovery is: "send a new turn with previous_response_id set to null and pass full input context."

## Compaction / summarization / fresh sessions

The page has a short **Compaction** subsection that mostly defers to dedicated docs:

- "Detailed compaction guidance now lives in Compaction."
- "For /responses with context_management and compact_threshold, see Server-side compaction." (i.e., server-side compaction is available via `context_management` and a `compact_threshold` parameter)
- "For explicit compaction control, see Standalone compact endpoint and the /responses/compact API reference."

Summarization as a state-management technique is **not mentioned** on this page (the page never uses the word "summarize").

Other state/freshness mechanisms documented:

- **Manual host-side truncation is implied by manual state management**: you choose which messages to resend — "By using alternating user and assistant messages, you capture the previous state of a conversation in one request to the model." For reasoning models, the page says to "preserve every item in the response's output array" when replaying state, and mentions `reasoning.context: "all_turns"` for models that support persisted reasoning.
- **Conversations API (fresh sessions without losing state):** "After creating a conversation object, you can keep using it across sessions, devices, or jobs." Conversation items "can be messages, tool calls, tool outputs, and other data."
- **Retention/`store`:** "Response objects are saved for 30 days by default... You can disable this behavior by setting store to false when creating a Response." And: "Conversation objects and items in them are not subject to the 30 day TTL. Any response attached to a conversation will have its items persisted with no 30 day TTL."

## Caching

**Not documented on this page.** "Prompt caching" appears only as a left-sidebar navigation link (its content is unverified and it is a different page). The one "cache" mentioned in the body is unrelated to prompt caching — it's the WebSocket-mode "connection-local cache" that "keeps recent previous responses in memory for low-latency continuation."

## Subagents / isolation

Not applicable — the page does not mention subagents, agent isolation, or per-task context isolation.

## Quotable lines

1. "The context window is the maximum number of tokens that can be used in a single request. This max tokens number includes input, output, and reasoning tokens." — *Managing the context window*
2. "If you create a large prompt—often by including extra context, data, or examples for the model—you run the risk of exceeding the allocated context window for a model, which might result in truncated outputs." — *Managing the context window*
3. "Tokens generated in excess of the context window limit may be truncated in API responses." — *Managing the context window / Managing context for text generation*
4. "Another way to manage conversation state is to share context across generated responses with the previous_response_id parameter. This parameter lets you chain responses and create a threaded conversation." — *Passing context from the previous response*
5. "Even when using previous_response_id, all previous input tokens for responses in the chain are billed as input tokens in the API." — *Data retention for model responses*
6. "The Conversations API works with the Responses API to persist conversation state as a long-running object with its own durable identifier. After creating a conversation object, you can keep using it across sessions, devices, or jobs." — *Using the Conversations API*

## Notes for lesson 05

- **The context window concept, cleanly defined:** "maximum number of tokens... in a single request," and — a great teaching point — the budget includes *reasoning tokens*, not just input and output. Invisible token categories (reasoning) are a nice "hidden occupant of the window" example.
- **Fresh sessions:** the API is stateless by default ("each text generation request is independent and stateless"), so a "fresh session" is literally just a new request — all continuity is something you or the platform re-add. Three tiers of state persistence map neatly onto lesson concepts: manual history resend (you own truncation), `previous_response_id` (server replays the chain, but bills every historical input token again — a concrete cost argument for fresh sessions), and Conversations API objects that survive "across sessions, devices, or jobs."
- **Delegation/compaction:** compaction is a first-class API feature now (`context_management` / `compact_threshold`, plus an explicit `/responses/compact` endpoint) — a real-world parallel to agents summarizing or compacting their own context. The details live on separate pages (unverified here), so cite this page only for the existence/pointers of compaction.
- **Overflow behavior is vague in the docs:** "may be truncated" — the docs notably do *not* promise which items are dropped first, which is itself a useful lesson point: don't rely on provider-side truncation; manage the window yourself.
- **Measurement:** tiktoken / the tokenizer tool is the documented way to estimate usage before a request; this connects the abstract "token" to something students can count.
