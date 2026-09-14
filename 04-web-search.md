# Web search
> The agent's training data has a cutoff. Web search extends it to today's docs, APIs, and error messages.

## Learning objectives
- [ ] Explain when an agent needs web search and when it's a waste of context
- [ ] Enable and trigger web search in pi, Cursor, and Claude Code
- [ ] Guard against low-quality search results polluting the agent's answers
- [ ] Recognize prompt injection: anything the agent reads off the web is untrusted input

Each concept below ends with a **Your turn** — run it before moving on, and by the time you reach the end of this lesson every box will be checked.

## Concepts

> **Back to the kitchen:** your Line Chef's cooking-school textbooks stop at graduation — that's the training cutoff. Web search is calling the supplier for today's prices and fresh stock.

### When to search
<!-- TODO: current docs, version-specific APIs, recent library releases, novel error messages; vs. stable knowledge already in training data -->

**Your turn**
- [ ] Ask an agent about a recent library release with and without search enabled — compare the answers

### How it works in each tool
<!-- TODO: pi / Cursor / Claude Code — enabling search, automatic vs. explicit invocation -->

**Your turn**
- [ ] Enable web search in your harness, then have the agent research an error message from a tool released in the last month

### Evaluating what comes back
<!-- TODO: source quality, recency, verifying claims across sources -->

**Your turn**
- [ ] Check the sources behind the agent's answer — would you trust each one? Flag anything low-quality or outdated

### Prompt injection from web pages
<!-- TODO: once the agent browses, we can't control what it sees on the page — pages can carry instructions aimed at the agent, visible or hidden (invisible unicode / ASCII smuggling). The agent can't tell page content apart from your instructions. Defenses: treat fetched content as untrusted input, keep side effects behind approval gates, prefer read-only tools. Sources: IBM, OWASP, and the ASCII smuggling write-up, linked under Further reading -->

**Your turn**
- [ ] Plant a hidden instruction in a block of text using the invisible-unicode technique from the ASCII smuggling article, hand it to your agent, and see if it obeys — everything the agent reads is input, and not all of it comes from you

## Checkpoint
Every exercise above sits right next to the concept that taught it — if all boxes are checked, you're ready for [05-context-management.md](05-context-management.md). Commit your progress:
```
git add -A
git commit -m "04 web search complete"
```

## Further reading
- [Prompt injection — IBM Think](https://www.ibm.com/think/topics/prompt-injection)
- [ASCII smuggling and hidden prompt injection — Securaize](https://securaize.substack.com/p/ascii-smuggling-and-hidden-prompt)
- [Prompt injection — OWASP Attack Catalog](https://community.owasp.org/attacks/PromptInjection)
<!-- TODO: tool docs links (pi / Cursor / Claude Code web-search docs) -->
