# Context management
> The context window is the agent's working memory. What you let in — and when you start fresh — decides the quality of everything it does.

## Learning objectives
- [ ] Explain what a context window is and what happens when it fills with noise ("context rot")
- [ ] Choose deliberately between `@`-referencing a file and letting the agent explore a folder
- [ ] Keep noise out of context (ignore rules, tight prompts, not dumping logs)
- [ ] Keep noisy work out of context by delegating it to subagents
- [ ] Recognize when a session has gone stale and starting fresh beats salvaging

Each concept below ends with a **Your turn** — run it before moving on, and by the time you reach the end of this lesson every box will be checked.

## Concepts

> **Back to the kitchen:** mise en place. The counter is your context window — only what this dish needs belongs on it. Context rot is a cluttered counter where the fish sauce spills into the dessert prep. A fresh session is wiping the counter down between dishes. Delegating to a subagent is sending prep to another station — the peels and pits stay there, and only the finished mise en place comes back to your counter.

### The context window
A context window is all the messages, attachments, and tool calls between you and your agent. When generating follow up responses, the harness will process when generating a new response. As you have a longer conversation, the context window will grow longer, by default most harnesses will append your messages for the full response.

**Your turn**
- [ ] During your next session, find your harness's context-usage indicator and watch it grow as the conversation continues. 

Once it has grown, record what it reads — paste it below, or save a screenshot under `00-supporting-files/images/context-management/` (screenshots keep the colors and layout a paste loses):
```
# Paste your context reading here
```

### What goes in, what stays out
<!-- TODO: single file vs. folder exploration; exclusions (.gitignore-style); summarizing instead of pasting -->

**Your turn**
- [ ] Review `00-supporting-files/harnesses/` without dumping everything into context — start with each README, then `@` only the files you need to compare workflows

### Delegation to subagents
Some work is worth doing but not worth *watching*: reading five vendor docs, grepping a 400 MB log, auditing a fetched page for payloads. Every harness can hand that to a **subagent** — a separate agent run with its own context window, spawned from your session, that returns only its final summary to the main thread:

| Harness | How you delegate | What the docs promise |
|---|---|---|
| pi | subagent extension — `single`, `parallel`, `chain` modes | "Isolated context: each subagent runs in a separate pi process" — the parent sees the report, not the browsing |
| Claude Code | Agent tool, agents in `.claude/agents/` (`/agents`) | "The parent doesn't see the subagent's intermediate tool calls or outputs, only that final result" |
| Codex | subagents — built-in `worker`/`explorer`, custom in `.codex/agents/` | "moving noisy work off the main thread… return summaries from subagents instead of raw intermediate output" |
| Cursor | subagents — built-in Explore, custom in `.cursor/agents/` | "Each subagent has its own context window. Long research or exploration tasks don't consume space in your main conversation" |
| Hermes | `delegate_task` tool — single tasks or parallel batches (10 concurrent by default, configurable) | "Subagents start with a completely fresh conversation… only its final summary enters the parent's context" |
| Opencode | Task tool — built-in `general` and `explore`, custom agents in `.opencode/agents/*.md` (`mode: subagent`); `@mention` to invoke manually | subagents "run multiple units of work in parallel" — each spawns a child session you can inspect |

This is the context-management half of the injection defense from [04-web-search.md](04-web-search.md): pages the subagent reads land in *its* window, and only the digest crosses into yours. Just don't mistake it for a sandbox — Codex's docs are blunt about it: "Subagents inherit the parent turn's current sandbox and approval settings." Hermes is just as direct: `delegate_task` spawns "child AIAgent instances with isolated context, inherited tool access, and their own terminal sessions." A subagent quarantines *content*, not *authority*; it still acts with your tools and your approvals, so keep last lesson's approval gates in place.

The tell that a task wants delegating: its inputs are huge, its output is small, and you'll never need the intermediate steps — research, audits, "read all of this and tell me X." The tell that it doesn't: the reasoning *is* the point. If you'd only ever read a summary of the thinking you wanted to watch, keep it on the main thread.

**Your turn**
- [ ] Delegate a noisy read to a subagent (e.g. "read <docs URL> and summarize the auth options") and check your context-usage reading before and after — the summary should cost a fraction of the pages
- What I delegated, and what it saved: `$DELEGATED_TASK`

### Fresh sessions
<!-- TODO: compaction, clearing, session summaries; when to restart instead of steering harder -->

**Your turn**
- [ ] Notice a degrading session, start fresh with a concise summary of where you left off, and compare the results

## Checkpoint
Every exercise above sits right next to the concept that taught it — if all boxes are checked, you're ready for [06-customizing-skills.md](06-customizing-skills.md). Commit your progress:
```
git add -A
git commit -m "05 context management complete"
```

## Further reading
<!-- TODO: context engineering links -->
