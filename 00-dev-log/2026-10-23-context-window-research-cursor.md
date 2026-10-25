# Cursor — context windows as documented

- **Source:** https://cursor.com/learn/context (accessed 2026-10-23)
  - Fetched successfully on first try (HTTP 200); the page is server-rendered so the full lesson text was available without a browser UA or r.jina.ai fallback.
  - This is lesson 4 ("Context") of Cursor Learn's *AI Foundations* course. It is a conceptual page, not product documentation — it explains context in general, with only light references to what Cursor itself does.

## The docs' definition

Cursor frames context management as **the** core skill for working with AI, using a cooking/soup analogy (ingredients = inputs, recipe = plan, soup = output). Key verbatim framing:

> "You might think to improve the model output you need to write better prompts. And that will certainly help, but it's missing the bigger point: **working with AI models is all about managing the context you provide them.**"

The page's mental model of a context window, from the "System and user prompts" section:

> "Think of the context like a long list, where the AI model keeps a working memory for the conversation."

The list starts with a **system prompt** ("how the tool creator can inject some instructions or style for the model to follow"), followed by the **user message/prompt**, and can include **attached images** ("the underlying AI model can read and understand the contents of the image and include that text representation in the context"). The page includes a multiple-select quiz asking "Which items are part of the model's context during a chat?" — correct answers: the system prompt, the existing conversation history, and attached files and tool outputs; the wrong answer is "Your API key string" (explanation: "Not included as model-readable context.").

## Seeing context usage

- The page does **not** document a specific Cursor UI element such as a context-window fill indicator or @-mentions. Those live in Cursor's product docs, not on this page (unverified on this page).
- What it does say, generically (in "Context limits"): "so many AI tools give the user feedback on how close they are to those limits" — i.e. tools surface proximity-to-limit, but no Cursor-specific indicator is named here.
- Cursor's *automatic* inclusion of context is described in "Including context": "Tools like Cursor can automatically include other relevant information in the input context based on the state of your codebase. For example, your open files, the output from your terminal, linter errors, and more."
- The page embeds an illustration (alt text): "How adding more turns grows the context window of a conversation" — a visual of context growing per turn, but no in-product usage meter.

## Filling up / overflow

- Hard limit behavior ("Context limits" section): "Every AI model also has a different context limit, where it will no longer accept further messages in the conversation" — i.e. the model simply stops accepting new messages when the window is full.
- Quality degradation is explained via a human-memory analogy ("Including context" section), not via a term like "context rot" (that phrase does **not** appear on this page):
  - "The length of this list grows over time. This is important to note! Just like if you were having a conversation with a human, there's only so much context you can keep in your brain at one time."
  - "As the conversation goes on for a while, it gets harder to remember things people might have said 3 hours ago. This is why understanding and managing context will be an important skill to learn."
- Retrieval degradation ("context rot" in the Anthropic sense) is not discussed; the page only makes the memory/limits argument. Anything more specific is unverified on this page.

## Compaction / summarization / fresh sessions

- Only a generic mention, in "Context limits": some AI tools "provide ways to compress and summarize the current conversation to stay under the limit."
- No Cursor-specific features (chat summarization, new-chat resets, `.cursorrules` / Rules files) are named on this page.
- The page explicitly defers specifics: "Later on in the course, we'll cover practical examples for how to manage context inside of Cursor."

## Caching

Not mentioned anywhere on this page. (Prompt caching is a Cursor product-docs/docs-adjacent topic; unverified here.)

## Subagents / isolation

Not mentioned anywhere on this page. Subagents and their context windows are not discussed in this lesson.

## Quotable lines

1. "working with AI models is all about managing the context you provide them." — intro of the **Context** lesson (before any sub-heading; the bolded core claim)
2. "Think of the context like a long list, where the AI model keeps a working memory for the conversation." — **System and user prompts**
3. "At the start of the list is a system prompt. This is how the tool creator can inject some instructions or style for the model to follow." — **System and user prompts**
4. "Tools like Cursor can automatically include other relevant information in the input context based on the state of your codebase. For example, your open files, the output from your terminal, linter errors, and more." — **Including context**
5. "Every message in the conversation, including both inputs and outputs, is stored as part of the working memory in context." — **Including context**
6. "Every AI model also has a different context limit, where it will no longer accept further messages in the conversation, so many AI tools give the user feedback on how close they are to those limits or provide ways to compress and summarize the current conversation to stay under the limit." — **Context limits**

## Notes for lesson 05

- **Great mental models to borrow for teaching "the context window":**
  - "A long list / working memory" — matches how the course can introduce the transcript the model actually sees.
  - The soup/cooking analogy (inputs → recipe/plan → output) is a friendly framing for "context in, completion out."
  - The human-memory analogy ("harder to remember things people might have said 3 hours ago") is a ready-made, vendor-neutral way to explain why long sessions degrade — without needing the jargon of "context rot," which Cursor's page never uses.
- **Implicit vs explicit context:** the page splits context into what *you* control (prompts, attached files/images) and what *the tool* auto-includes (open files, terminal output, linter errors) — a useful contrast for lesson 05's "what's actually in your window" discussion.
- **Quiz idea worth copying:** "Which items are part of the model's context during a chat?" with a decoy ("Your API key string") — checks that learners distinguish credentials/infra from model-readable context.
- **Fresh sessions / compaction:** this page only gestures at it ("compress and summarize the current conversation to stay under the limit") — lesson 05 can go deeper with the compaction docs from other vendors (e.g. Claude Code's `/compact`, new-session resets).
- **Delegation:** not covered here at all — the page ends by pointing to the next lesson ("That's where tool calling comes in."), so subagent isolation must be sourced elsewhere.
- Caveat for slide citations: this is Cursor's *educational* course content (AI Foundations, lesson 4 of 6), not their product documentation — quote it as conceptual explanation, not as a description of Cursor features.
