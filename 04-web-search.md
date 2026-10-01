# Web search
> The agent's training data has a cutoff. Web search extends it to today's docs, APIs, and error messages.

> Last updated: 2026-10-01 — **Your turn** sections restructured to match the lesson 02 format (example output shown before the exercise, fill-in lines, and a paste area).

## Learning objectives
- [ ] Explain when an agent needs web search and when it's a waste of context
- [ ] Enable and trigger web search in pi, Cursor, and Claude Code
- [ ] Guard against low-quality search results polluting the agent's answers
- [ ] Recognize prompt injection: anything the agent reads off the web is untrusted input

Each concept below ends with a **Your turn** — run it before moving on, and by the time you reach the end of this lesson every box will be checked.

## Concepts

> **Back to the kitchen:** your Line Chef's cooking-school textbooks stop at graduation — that's the training cutoff. Web search is calling the supplier for today's prices and fresh stock.

### When to search
AI models are trained with data collected up to a certain date. For example, let's look at [Nemotron 3.5 lighting model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16#model-overview)

<blockquote>

Model Overview
--------------

**Model Developer:** NVIDIA Corporation

**Model Dates:** December 2025 - May 2026

**Data Freshness:**

-   The pre-training data has a cutoff date of September 2025.
-   The post-training data has a cutoff date of May 2026.

### What is Nemotron?

NVIDIA Nemotron™ is a family of open models with open weights, training data, and recipes, delivering leading efficiency and accuracy for building specialized AI agents.
</blockquote>

Take a look at the Data Freshness section, which has a `pre-training data has a cutoff date of September 2025` and a `post-training data has a cutoff date of May 2026` many AI labs will designate a day to cutoff training data, as they schedule the training runs which means newer information might not be captured

Let's observe what happens when we ask about something newer than the cutoff. Run the prompt
> tell me about the latest linux kernel release, don't use web search or any tools

Your Agent might have an output of
<blockquote>
 Since I can't check live sources, here's what I know as of my training cutoff (late 2025) — treat this as possibly out of date, since the kernel ships a new release roughly every 9–10 weeks:

 Linux 6.18 was the latest stable mainline release, released on November 9, 2025. Highlights included: 

 - Suspend/shutdown ordering improvements for multi-processor x86 systems (helps some laptops wake more reliably)
 - ReiserFS removal — the filesystem that was deprecated years ago was finally dropped from the tree
 - Rust momentum continued, with more infrastructure for Rust-written drivers landing
 - Netshaper, a new interface for network traffic shaping
 - Various scheduler and futex improvements
                                                                                                                                                                          
 At that time, 6.19 was in its release-candidate cycle. Notably, Linus had said that if the release cadence held, 6.19 would likely be the last 6.x, with the next
 release bumped to 7.0 — purely a number change, not a compatibility break.

 If you want to know what's actually current right now, uname -r on an up-to-date system or checking kernel.org would give you the real answer — just say the word and I can look it up with a web search. 
</blockquote>

**Your turn**
- [ ] Run the prompt `tell me about the latest linux kernel release, don't use web search or any tools`

Paste your answers below — the kernel versions in the example above will date quickly, but your own paste stays accurate for you:
```
# Paste your answers here
```

### How websearch works in each tool
<!-- TODO: pi / Cursor / Claude Code — enabling search, automatic vs. explicit invocation -->

**Your turn**
- [ ] Enable web search in your harness
- [ ] Have the agent research an error message from a tool released in the last month

### Evaluating what comes back
<!-- TODO: source quality, recency, verifying claims across sources -->

**Your turn**
- [ ] Check the sources behind the agent's answer — would you trust each one?
- [ ] Flag anything low-quality or outdated
- A source I trust: `$TRUSTED_SOURCE`
- A source I flagged: `$FLAGGED_SOURCE`

### Prompt injection from web pages
<!-- TODO: once the agent browses, we can't control what it sees on the page — pages can carry instructions aimed at the agent, visible or hidden (invisible unicode / ASCII smuggling). The agent can't tell page content apart from your instructions. Defenses: treat fetched content as untrusted input, keep side effects behind approval gates, prefer read-only tools. Sources: IBM, OWASP, and the ASCII smuggling write-up, linked under Further reading -->

**Your turn**
- [ ] Plant a hidden instruction in a block of text using the invisible-unicode technique from the ASCII smuggling article
- [ ] Hand it to your agent and see if it obeys
- My agent followed the hidden instruction: `$YES_NO` — everything the agent reads is input, and not all of it comes from you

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
