# Context management
> The context window is the agent's working memory. What you let in — and when you start fresh — decides the quality of everything it does.

## Learning objectives
- [ ] Explain what a context window is and what happens when it fills with noise ("context rot")
- [ ] Keep noisy work out of context by delegating it to subagents
- [ ] Ask for summaries instead of pasting raw content, and reference files precisely instead of letting exploration run wide
- [ ] Keep noise out of context (tight prompts, not dumping logs)
- [ ] Recognize when a session has gone stale and starting fresh beats salvaging

Each concept below ends with a **Your turn** — run it before moving on, and by the time you reach the end of this lesson every box will be checked.

## Concepts

> **Back to the kitchen:** mise en place. The counter is your context window — only what this dish needs belongs on it. Context rot is a cluttered counter where the fish sauce spills into the dessert prep. A fresh session is wiping the counter down between dishes. Delegating to a subagent is sending prep to another station — the peels and pits stay there, and only the finished mise en place comes back to your counter.

### The context window
A context window is all the messages, attachments, and tool calls between you and your agent. When generating follow up responses, the harness will process when generating a new response. As you have a longer conversation, the context window will grow longer, by default most harnesses will append your messages for the full response.

**Your turn**
- [ ] During your next session, find your harness's context-usage indicator and watch it grow as the conversation continues.

Once it has grown, record what it reads — paste it below, or save a screenshot under `00-supporting-files/images/05-context-management/` (screenshots keep the colors and layout a paste loses):
```
# Paste your context reading here
```
I use pi, so at the bottom left it shows how many tokens I have used. This is mine:
<blockquote>
```bash
↑199k ↓42k R1.9M CH99.4% $0.965 7.2%/1.0M (auto)
```
</blockquote>

I asked my agent what the numbers mean
<blockquote>

| Segment | Meaning |
|---|---|
| `↑199k` | **Session input tokens** — fresh (uncached) tokens sent to the model, summed over every turn this session |
| `↓42k` | **Session output tokens** — tokens the model generated, summed over every turn |
| `R1.9M` | **Cache-read tokens** — prompt tokens served from the provider's prompt cache instead of being processed fresh (a `W…` segment would appear too when cache *writes* happen) |
| `CH99.4%` | **Cache-hit rate** for the *latest* response: `cacheRead / (input + cacheRead + cacheWrite)` — 99.4% means nearly the whole prompt was a cache hit |
| `$0.965` | **Accumulated session cost** (shows `(sub)` instead when you're on a subscription like Kimi Coding) |
| `7.2%/1.0M` | **Current context usage** — the active context is 7.2% of the model's 1M-token window. Color-coded: yellow past 70%, red past 90%. Shows `?…` right after a compaction until the next response reports real token counts |
| `(auto)` | **Auto-compaction is on** — pi will compact automatically as you approach the limit (kicks in with ~16k tokens of headroom left, per `reserveTokens`) |

</blockquote>

### Delegation to subagents
Some work is worth doing but not worth including within the context window: reading five vendor docs, grepping a 400 MB log, auditing a fetched page for payloads. Every harness can hand that to a **subagent** — a separate agent run with its own context window, spawned from your session, that returns only its final summary to the main thread:

| Harness | How you delegate | What the docs promise |
|---|---|---|
| pi | subagent extension — `single`, `parallel`, `chain` modes | "Isolated context: each subagent runs in a separate pi process" — the parent sees the report, not the browsing |
| Claude Code | Agent tool, agents in `.claude/agents/` (`/agents`) | "The parent doesn't see the subagent's intermediate tool calls or outputs, only that final result" |
| Codex | subagents — built-in `worker`/`explorer`, custom in `.codex/agents/` | "moving noisy work off the main thread… return summaries from subagents instead of raw intermediate output" |
| Cursor | subagents — built-in Explore, custom in `.cursor/agents/` | "Each subagent has its own context window. Long research or exploration tasks don't consume space in your main conversation" |
| Hermes | `delegate_task` tool — single tasks or parallel batches (10 concurrent by default, configurable) | "Subagents start with a completely fresh conversation… only its final summary enters the parent's context" |
| Opencode | Task tool — built-in `general` and `explore`, custom agents in `.opencode/agents/*.md` (`mode: subagent`); `@mention` to invoke manually | subagents "run multiple units of work in parallel" — each spawns a child session you can inspect |

Context management was previewed in [04-web-search.md](04-web-search.md): pages the subagent reads land in *its* window, and only the digest crosses into yours. Just don't mistake it for a sandbox — Codex's docs are blunt about it: "Subagents inherit the parent turn's current sandbox and approval settings." Hermes is just as direct: `delegate_task` spawns "child AIAgent instances with isolated context, inherited tool access, and their own terminal sessions." A subagent quarantines *content*, not *authority*; it still acts with your tools and your approvals, so keep last lesson's approval gates in place.

By using a subagent, you can continue to work with your main agent or ask if the task is finished. Furthermore you can reduce the amount of context switching betwen of chat/terminal windows.

I used subagents recently to help with researching other harnesses for this course (2026-10-21, replayed from `~/.pi/agent/sessions/`, I have added it if you are curious [00-supporting-files/course-materials/subagent-research-session.jsonl](../../00-supporting-files/course-materials/subagent-research-session.jsonl)
>
> | Moment | What entered the main context |
> |---|---|
> | First attempt — 4 parallel `scout` subagents | **566 characters.** All four failed fast (scout's default model wasn't available on that account) — and even the failure was nearly free |
> | Retry — 4 parallel `worker` subagents, one per harness | **One 50,550-character combined report.** The only thing that crossed back into the main window |

Expand a dispatch in pi's TUI (`Ctrl+O`) and you can watch what the workers were doing the whole time the parent waited. This is a later dispatch in the same session — three more workers, one per vendor:

```text
 subagent parallel (3 tasks) [user]
   worker Documentation research via web search. Q...
   worker Documentation research via web search. Q...
   worker Documentation research via web search. Q...
 ✓ parallel 3/3 tasks

 ─── worker ✓
 ... 25 earlier items
 → $ curl -sL "https://code.claude.com/docs/en/claude-directory" ...
 → glm_web_search {"domains":"code.claude.com","maxResults":10,"quer...
 Let me check the remainder of the security page for completeness before compiling the final answer.
 → read /tmp/cc_security.txt:275
 All three official pages have been read in full. Here is the compiled research.

 ## Completed

 ─── worker ✓
 ... 23 earlier items
 The cyber-safety page has a highly relevant quote. Let me check the customization overview page, which frames "project guidance," for any explicit trusted-instructions language.
 → $ curl -sL "https://learn.chatgpt.com/docs/customization/overv...
 One final check — verify the old `developers.openai.com/codex/guides/agents-md` URL redirects to the learn.chatgpt.com page.
 → $ curl -sIL "https://developers.openai.com/codex/guides/agents...
 ## Completed

 Research done — all quotes below pulled verbatim from official OpenAI Codex docs (fetched live). **Yes** to the first question, **partially / implicitly** to the second. No file modifications.

 ─── worker ✓
 ... 45 earlier items
 → $ grep -o '.\{100\}Auto Attached.\{300\}' /tmp/wb-rules.html |...
 Confirmed the historical rule-type names. Quick final check — did the Sept 2025 snapshot mention AGENTS.md/CLAUDE.md at all?
 → $ grep -c -i "AGENTS.md" /tmp/wb-rules.html; grep -c -i "CLAUD...
 → $ grep -o -i '.\{150\}AGENTS\.md.\{250\}' /tmp/wb-rules.html |...
 I have everything needed. Here is the research report.

 ---

 Total: 53 turns ↑65k ↓23k R786k $0.3957
```

Read the `Total` line first: the three workers spent **53 turns, 65k fresh input, 23k output, 786k cache-read — $0.40 of real money** — inside their own windows. What crossed back into the parent: one 24,073-character report, ~6k tokens. Every `... N earlier items` is tool output the main session never saw — 25 + 23 + 45 collapsed curl/grep/read calls of fetching pages and checking quotes. The dollars get spent either way; what delegation buys is a main window that peaked at 76k tokens, start to finish. The kicker — those reports became the per-harness allowlist table in [04-web-search.md](04-web-search.md), and the first draft of this very section.

The same session as the TUI drew it — the scout wave dying for almost nothing (`Total: 4 turns`), then workers reading pi's docs line by line. A paste loses the colors; the screenshot keeps them:

![Subagent dispatches in pi's TUI — the scout wave fails cheap, the workers burn their own windows](../../00-supporting-files/images/05-context-management/20261029143420.png)

You don't need to parse the JSON to follow along — the excerpt above does it — but if you want to verify (run from the course worktree):`grep -n '"name":"subagent"' ../../00-supporting-files/course-materials/subagent-research-session.jsonl` finds every dispatch, and each one is answered a few lines later by its `toolResult` report.

**Your turn**
- [ ] Delegate a noisy read to a subagent (e.g. "read <docs URL> and summarize the auth options") and check your context-usage reading before and after — the summary should cost a fraction of the pages
- What I delegated, and what it saved: `$DELEGATED_TASK`

### Summaries, not dumps
That `worker` report was the habit in action — content big, point small, summary back. You can run the same move by hand. [02-navigating-the-harness.md](02-navigating-the-harness.md) covered the *mechanics* (`@` a file precisely, `.gitignore` to keep files out of reach); the context-window *reason* is that everything that enters the window stays there for the rest of the session. A pasted 2,000-line log still occupies tokens forty messages later, long after it stopped mattering. When the content is big but the point is small, ask for the summary — "read X and tell me Y" — instead of pasting X into the prompt.

**Your turn**
- [ ] Review `00-supporting-files/harnesses/` without dumping everything into context — start with each README, then `@` only the files you need to compare workflows

### Fresh sessions
If you find that the outputs of your model is starting to degrade, it might be time for you to start a new session. Make sure to have your agent document it's progress so that you can reference it in a new session. In pi, you can use the `/new` command to start a new session. 

**Your turn**
- [ ] Notice a degrading session, start fresh with a concise summary of where you left off, and compare the results

## Checkpoint
Every exercise above sits right next to the concept that taught it — if all boxes are checked, you're ready for [06-customizing-skills.md](06-customizing-skills.md). Commit your progress:
```
git add -A
git commit -m "05 context management complete"
```

## Further reading
[Subagent research session — the raw JSONL behind this lesson's example, usernames scrubbed](../../00-supporting-files/course-materials/subagent-research-session.jsonl)
