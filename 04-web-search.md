# Web search
> The agent's training data has a cutoff. Web search extends it to today's docs, APIs, and error messages.

> Last updated: 2026-10-01 — filled in the per-tool web-search comparison (pi / Cursor / Claude Code / Codex) with sourced doc links under Further reading.

## Learning objectives
- [ ] Explain when an agent needs web search and when it's a waste of context
- [ ] Enable and trigger web search in pi, Cursor, Claude Code, and Codex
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
Every harness answers the same two questions differently: **who turns search on** (you, in config — or nobody, because it ships built in), and **who decides to search** (you explicitly, or the agent automatically when it notices it's out of date). Here's the tour, harness by harness.

**pi — bring your own.** pi ships minimal on purpose: read, write, edit, bash — no built-in web search. For this course I didn't write one from scratch — I found [SchneiderDaniel/cheasee-pi's web-search extension](https://github.com/SchneiderDaniel/cheasee-pi/tree/main/.pi/extensions/web-search) (MIT) and had my agent adapt it; the result lives at [`.pi/extensions/web-search/`](../../.pi/extensions/web-search/) in this repo. The agent kept the DuckDuckGo engine (Python `ddgs` library) and hardened it for the course: the Python venv moved out of the repo into `~/.cache/pi-web-search/` (built once and moved into place with an atomic rename, so concurrent sessions don't fight over it), and temp run dirs went to the OS temp folder instead of cluttering the project. It also added a second engine: when DuckDuckGo fails or gets rate-limited, a circuit breaker (3 strikes → 10-minute cooldown) routes searches to GLM automatically, and `glm_web_search` (premium GLM with domain and recency filters — needs `/login` for the zai provider) is available directly. Extensions like this are just TypeScript files that call `pi.registerTool()`, living in `.pi/extensions/` (this project) or `~/.pi/agent/extensions/` (all projects) — copy the folder and you're enabled. The first call bootstraps that venv, so `python3` must be on your PATH. Invoking is model-driven: the extension ships `promptGuidelines` ("use web_search when you need current information…") that pi injects into the system prompt, so the agent reaches for the tool on its own. pi has no permission popups by design — if you want a gate, run it in a container or build one with the `tool_call` extension event; you can also scope a run with `--tools web_search`.

**Cursor — built in, `@Web`.** No keys, no setup — web search ships with the editor. Type `@Web` in the agent composer to force a search on your query (explicit), or let the agent decide: Agent mode "automatically searches the web when it needs up-to-date information" — toggle it under Settings › Chat › Web Search Tool. Searches ride along inside the request and consume its credits, and answers come back with clickable source citations.

**Claude Code — built-in `WebSearch`, permission-gated.** `WebSearch` runs on Anthropic's server-side search backend (not configurable — for a different engine you'd add an MCP search server). In Manual permission mode every search asks your approval, and "don't ask again" saves a bare `WebSearch` rule to `permissions.allow` — unlike `WebFetch(domain:example.com)`, the rule takes no domain specifier. Claude decides autonomously when to search (one `WebSearch` call can fan out into several backend queries), and you can force it with "search the web for…". Watch the limits: 200 searches per session (raise it with `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`), unavailable on Amazon Bedrock (no server-side tools), and your queries go to Anthropic's search provider.

**Codex — hosted tool, four modes.** Codex's `web_search` is a hosted tool that runs on OpenAI's servers, outside your local sandbox — it works even when network access for commands is disabled. Configure it in `~/.codex/config.toml`:

```toml
web_search = "disabled" # or "cached" (default), "indexed", "live"
```

`"cached"` (the default) searches an OpenAI-maintained index; under `--yolo` it upgrades to `"live"`. For a single session, use `codex --search "..."`. If a tutorial shows the old boolean form `[tools] web_search = true`, it's outdated. Like the others, Codex decides autonomously when to search.

| Tool | Built in? | How you enable it | How it gets invoked |
|---|---|---|--- |
| pi | No — bring your own extension | drop `web-search` in `.pi/extensions/` (`python3` required) | model-driven via `promptGuidelines`; force with "search the web for…" |
| Cursor | Yes | nothing — Settings › Chat toggle | explicit `@Web`, or agent decides automatically |
| Claude Code | Yes | on by default; approve once or allowlist `WebSearch` | Claude decides; force with "search the web for…" |
| Codex | Yes — hosted | `web_search = "cached"` is the config.toml default | Codex decides; force with `codex --search` |

Now ask the same question from the top of this lesson — but this time with search enabled:
> tell me about the latest linux kernel release

Your Agent might have an output of (yours will show whatever is current today):
<blockquote>

 # Latest Stable: Linux 7.2

 Released August 16, 2026 by Linus Torvalds (after 7 release candidates). Highlights:

 - Cache-aware scheduling — Cache Aware Load Balancing improvements for better performance
 - USB4 Stream support and major AMD driver work
 - Intel FRED enabled by default (better exception/interrupt handling)
 - Apple Silicon — battery reporting added, plus initial Apple M3 support
 - New NTFS driver, Btrfs and EXT4 improvements
 - Removal of legacy i486 and PCMCIA support

 # Upcoming: Linux 7.3 (in development)

 The merge window closed recently with 15,267 non-merge changesets and 7.3-rc1 is out for testing. Expected to bring:
 - AMD Zen 6 additions and UALink infrastructure support
 - CXL Type-2 accelerator support
 - sched_ext declared feature complete
 - Memory management performance optimizations
 - Scheduler jitter fixes

 # Latest LTS: Linux 6.18

 Released November 30, 2025, and promoted to long-term support status within days — the recommended choice for enterprise/production deployments.

 Sources: [kernel.org](https://www.kernel.org/), [9to5linux](https://9to5linux.com/linux-kernel-7-2-officially-released-this-is-whats-new), [Phoronix](https://www.phoronix.com/news/Linux-7.3-rc1-Released), [LWN.net](https://lwn.net/Articles/1089791)
</blockquote>

Compare that to the training-cutoff answer at the top of the lesson: back then the agent hedged with "6.18, but check kernel.org" — now it names today's release, the upcoming one, the LTS, and cites sources.

**Your turn**
- [ ] Enable web search in your harness — for pi that's the `.pi/extensions/web-search` folder already in this repo; for the others just confirm it's on
- [ ] Run the prompt `tell me about the latest linux kernel release` and compare it against your earlier no-search answer
- My harness, and how search is enabled in it: `$HARNESS_SEARCH_SETUP`

Paste your answers below — the kernel versions in the example above will date quickly, but your own paste stays accurate for you:
```
# Paste your answers here
```

### Evaluating what comes back
Search makes the agent current — but not automatically correct. Its answer is a blend of whatever the search returned, and search results mix official docs, reputable press, and SEO farms. The agent cites its sources; your job is to judge them.

Take the `Sources:` line from the kernel answer above — four links, and each one backs a *different part* of the answer:

- [kernel.org](https://www.kernel.org/) — primary source, but note what it actually is: a release *index*. It backs the version numbers ("7.2 is stable"), not the highlights
- [9to5linux](https://9to5linux.com/linux-kernel-7-2-officially-released-this-is-whats-new) — a release-day article about 7.2; this is where the highlights list actually comes from
- [Phoronix](https://www.phoronix.com/news/Linux-7.3-rc1-Released) — an article about **7.3-rc1**, so it backs the "Upcoming" section, not the 7.2 claims
- [LWN.net](https://lwn.net/Articles/1089791) — deep coverage of the 7.3 merge window; analysis for the "Upcoming" section

Now spot the gap: the **Latest LTS: 6.18** claim — arguably the most decision-relevant line for production work — has no article behind it. kernel.org's index implies it, but nothing cited *says* it. A good audit doesn't just ask "is each source reputable?" — it maps every claim to the source that backs it, and flags any claim left standing alone.

Rules of thumb: prefer primary sources (the project's own docs and repos over blogs about them), check the publish date — a "latest X" page from two years ago is worse than useless — verify any load-bearing claim in at least two independent sources, and check the claim-to-source mapping: an answer is only as strong as its weakest link between a claim and its citation.

You don't have to audit by hand either — make the agent do a first pass. Run the prompt
> which of the sources in your last answer are primary, does each one actually back the claim it's attached to, and are any dated or low quality?

Your Agent might have an output of
<blockquote>

Good question to ask — here's an honest breakdown.

**Primary vs. secondary**

Only one of my cited sources is truly primary:

| Source | Type | Quality |
|---|---|---|
| kernel.org | Primary — official distribution site operated by the Linux Kernel Organization | Authoritative; the ground truth is Linus's release announcement emails on LKML and the git tags, which kernel.org mirrors |
| LWN.net | Secondary | Highest-quality journalism on kernel development, written by people embedded in the kernel community. Note the "[$]" in my earlier search — it's subscriber content, and I only read the snippet |
| Phoronix | Secondary | Very good — covers every rc release in detail and reads LKML directly. Occasionally clickbaity headlines, but reliable |
| 9to5linux | Secondary, weakest of the four | Blog-style changelog summaries; fine as corroboration, not as a sole source |

Wikipedia (which I used in my first search) is tertiary — fine for a quick version number, but it lags and cites the others.

**Dated or low quality**

- kernel.org snippet was stale — the search result for the releases page was cached from 2026-02-25, roughly 7 months old. The page itself is continuously updated, so the URL is still the best source, but what I saw in the snippet was not current data.
- Lower-quality sources that leaked into my summary: toshost.com (a hosting company's SEO blog), netguide.io, daily.dev, and linuxcompatible.org are all aggregator-grade. They appeared in my search results, and some of the 7.3 details I gave (e.g., "UALink," "CXL Type-2") trace back to them rather than to Phoronix or LWN. The Phoronix/LWN-backed items (rc1 out, 15,267 changesets, Zen 6, Btrfs work) are on much firmer ground.
- Predictive content: anything describing 7.3 "what's coming" is inherently lower confidence than reporting on already-merged changes.
- Toshost's "Linux 7.3 Preview" was the weakest item in the result set — a third-party blog speculating about an unreleased kernel.

</blockquote>

**Your turn**
- [ ] Check the sources behind the agent's answer — would you trust each one?
- [ ] Flag anything low-quality or outdated
- A source I trust: `$TRUSTED_SOURCE`
- A source I flagged: `$FLAGGED_SOURCE`

Paste your source audit below:
```
# Paste your answers here
```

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
- [pi extensions (source + docs) — pi-mono](https://github.com/badlogic/pi-mono)
- [pi-web-search community package — pi.dev packages](https://pi.dev/packages/pi-web-search)
- [@ mentions incl. `@Web` — Cursor docs](https://cursor.com/docs/agent/prompting)
- [Browser tool — Cursor docs](https://cursor.com/docs/agent/tools/browser)
- [WebSearch & WebFetch tools reference — Claude Code docs](https://code.claude.com/docs/en/tools-reference)
- [Permissions — Claude Code docs](https://code.claude.com/docs/en/permissions)
- [Web search — OpenAI Codex docs](https://developers.openai.com/codex/web-search)
- [Config reference — OpenAI Codex docs](https://developers.openai.com/codex/config-reference)
