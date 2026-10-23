# AGENTS.md and the `.agents` folder
> Teach the agent your conventions once, so you stop repeating them in every prompt.

## Learning objectives
- [ ] Explain what AGENTS.md is and which tools read it (pi, Cursor, Codex CLI, Windsurf, Hermes, Opencode — and Claude Code, natively since v2.1.277 or via a one-line import)
- [ ] Write a concise, effective AGENTS.md for your own project
- [ ] Describe what belongs in project instructions vs. what belongs in a prompt
- [ ] Use the `.agents/` folder pattern for harness-agnostic assets (skills, with each skill's scripts living beside it)

Each concept below ends with a **Your turn** — run it before moving on, and by the time you reach the end of this lesson every box will be checked.

## Concepts

> **Back to the kitchen:** AGENTS.md is the house-rules card laminated on the wall — every chef reads it at the start of the shift, so nobody repeats the rules per order. The `.agents/` folder is the recipe binder every station can reach, whichever kitchen format you run.

### What is AGENTS.md?
The [agents.md GitHub page](https://github.com/agentsmd/agents.md) has a great explanation — let's read it:
> Think of AGENTS.md as a README for agents: a dedicated, predictable place to provide context and instructions to help AI coding agents work on your project.

It's the closest thing the ecosystem has to a shared standard: pi reads it natively, and so do Codex CLI, Cursor, Windsurf, GitHub Copilot's agent mode, Hermes, and Opencode — and, since v2.1.277, Claude Code. Cursor's [rules docs](https://cursor.com/docs/rules) describe it as "Agent instructions in markdown format. Simple alternative to `.cursor/rules`."

Claude Code used to be the notable exception, reading its own `CLAUDE.md` only — the old fix was a one-line `CLAUDE.md` containing `@AGENTS.md` so both stayed in sync. Recent versions read `AGENTS.md` natively through a built-in plugin, with two caveats from the [memory docs](https://code.claude.com/docs/en/memory):

- **`CLAUDE.md` wins by default.** Claude reads `AGENTS.md` only when the repo has no `CLAUDE.md` or `CLAUDE.local.md` in the working directory or above it (switch *Project instructions* to `claude-md-and-agents-md` in `/config` to read both). The `@AGENTS.md` import never loads the file twice, so it's safe to keep alongside.
- **[Some sessions can't read `AGENTS.md`](https://code.claude.com/docs/en/memory#when-agents-md-support-is-unavailable)**: Claude Code before v2.1.277, the built-in agents-md plugin disabled in `/plugin`, sometimes your first session after upgrading from v2.1.276 or earlier, and — before v2.1.281 — Amazon Bedrock or telemetry-disabled sessions. There Claude reads `CLAUDE.md` files only, so importing `AGENTS.md` from a `CLAUDE.md` is the workaround.

Here's the `AGENTS.md` Edd defined for this project — short enough to take in at a glance:
<blockquote>
# Agent Instructions

1. **Use relative directories** — Always use `~/` instead of absolute paths like `/home/user/...`. This ensures portability across different machines and environments.

2. **Screenshots and images** — When adding screenshots or other images, place them in:
   ```
   00-supporting-files/images/${fileBasenameNoExtension}/${datetime|yyyyMMddHHmmss}
   ```
   For example, a screenshot from `feature-demo.md` would go in:
   ```
   00-supporting-files/images/feature-demo/20260524153000.png
   ```

3. **Worktrees** — If a `02-worktrees` folder exists in the project root, create git worktrees by default when branching. Follow the conventions described in the `02-worktrees/README.md` for naming, structure, and usage.

4. Reusable agent assets live in `.agents/` — skills in `.agents/skills/`, and any scripts a skill needs should stay inside that skill's own folder (e.g. `.agents/skills/log-sessions/scripts/`).
</blockquote>

Two details worth pausing on:

- The `${fileBasenameNoExtension}` and `${datetime|yyyyMMddHHmmss}` tokens aren't literal text to type — they're template variables in the style of [Foam](https://foambubble.github.io/)/VS Code snippets (this repo's `.foam/templates/` uses the same ones). The first stands for "the note's filename without its extension," the second for "the current date and time formatted as `yyyyMMddHHmmss`." When the agent follows the rule it substitutes real values — `00-supporting-files/images/feature-demo/20260524153000.png` is a filled-in example.
- Rule 4 plants the seed for this lesson's second half: when reusable assets outgrow a README-style file, they move into `.agents/`. OpenAI's harness-engineering team learned that lesson at scale — we'll read their conclusions in [The `.agents` folder](#the-agents-folder) below.

**Your turn**
- [ ] Read the [`AGENTS.md`](https://github.com/progressEdd/ai-skills-cookbook/blob/master/AGENTS.md) at the root of this repo — after [01](01-git-crash-course.md)'s rebase it's also sitting right in your worktree
- [ ] Skim one harness's own agent instructions under [`00-supporting-files/harnesses/`](https://github.com/progressEdd/ai-skills-cookbook/tree/master/00-supporting-files/harnesses) and compare what it chooses to tell agents. For a compact example, read Matt Pocock's [`AGENTS.md`](https://github.com/mattpocock/skills/blob/main/AGENTS.md) — the upstream of this repo's `mattpocock-skills` submodule
- [ ] If you use Claude Code (v2.1.277+), run `/context` in this repo — with no `CLAUDE.md` at the root, you should see `AGENTS.md` listed under Memory files

### What belongs in AGENTS.md — and what belongs in the prompt?
Knowing *where* instructions live is half the battle — the other half is knowing *what* goes in them. The dividing line is **durability**: AGENTS.md is loaded at the start of *every* session in this repo, while a prompt is written for one task. So ask of every candidate rule: *will this still be true next month?*

| Belongs in **AGENTS.md** — true every session | Belongs in the **prompt** — true for this task |
| :--- | :--- |
| "Screenshots go in `00-supporting-files/images/<note>/<timestamp>`" | "Add a screenshot to the login section" |
| "Create a worktree when branching in this repo" | "Branch off a new `export-csv` feature" |
| "Commit messages follow conventional-commits style" | "While you're in there, also fix the flaky login test" |
| Where things live, how to build, how to test | Task goals, task-specific constraints, feedback on the agent's last attempt |

Getting this wrong costs you both ways. A task detail parked in AGENTS.md rides along with every future session, crowding out room for the actual task — and a durable convention re-typed into every prompt is exactly the repetition AGENTS.md exists to eliminate.

**Your turn**
- [ ] Classify each of these as AGENTS.md or prompt, then say why in a few words: ① "Use TypeScript strict mode everywhere in this repo" ② "Rename that function we just looked at to `parseConfig`" ③ "Always run the test suite before committing"

### Writing good instructions
Everyone has their own preferences when writing instructions for agents. If you want to write them manually, you can! Some people prefer that — they find models are very verbose and add unnecessary details. I and many others prefer to let the model take a first pass, and if the outcome isn't desirable, manually edit the instructions or give feedback and let the model implement the changes.

Everything in this section applies to both your AGENTS.md and the prompts you type each day — both are instructions the model has to follow.

You should understand that a Large Language Model (LLM) is, at its core, advanced autocomplete trained on a huge slice of the internet. Certain words and phrases will activate portions of its neural networks. When writing your instructions, you want to give enough detail to steer the model toward activating the relevant portions — concrete nouns beat vague adjectives ("place screenshots under `00-supporting-files/images/`" beats "keep things tidy").

If you want to go deeper on prompting technique, the guides linked in [Further reading](#further-reading) are the ones I'd start with.

**Your turn**
- [ ] Draft an AGENTS.md for a project of your own — 3–5 rules max (a real project if you have one, otherwise sketch one you'd like to build; keep it out of this repo's history)
- [ ] Paste your draft into your agent and ask: "Which of these rules are ambiguous, and what would you guess they mean?" — the cheapest feedback loop you'll ever run

### The `.agents` folder
As you accumulate more instructions, your AGENTS.md will grow with them. Using Markdown headers and sections can help the agent organize and index the content, but at a certain point you'll want to split instructions out into separate files. The `.agents` folder is an emerging convention many harnesses support for exactly that — and you can host your skills there too, under `.agents/skills/`. (Each harness still has its own folder it auto-detects: `.pi/`, `.claude/`, `.codex/`, `.cursor/`, `.opencode/` — Hermes is the exception, keeping everything under the global `~/.hermes/` instead.) In this repo, any scripts a skill needs live inside the skill's own folder — like `.agents/skills/log-sessions/scripts/` — rather than a shared scripts dump, so each skill stays self-contained and portable.

| Feature | **.pi/** | **.claude/** | **.codex/** | **.cursor/** | **~/.hermes/** | **.opencode/** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Tool** | pi | Claude Code | Codex CLI | Cursor IDE | Hermes | Opencode |
| **Main Instruction File** | `AGENTS.md` | `CLAUDE.md` or `AGENTS.md` (v2.1.277+) | `AGENTS.md` | `.cursor/rules/*.mdc` | `AGENTS.md` (priority: `.hermes.md` → `AGENTS.override.md` → `AGENTS.md` → `CLAUDE.md` → `.cursorrules`) | `AGENTS.md` (fallback `CLAUDE.md`; `/init` scaffolds it) |
| **Skills Location** | `.pi/skills/` or `.agents/skills/` | `.claude/skills/` | `.agents/skills/` or `.codex/skills/` | `.cursor/skills/` | `~/.hermes/skills/` — or register `.agents/skills/` under `skills.external_dirs` | `.opencode/skills/`, `.agents/skills/`, or `.claude/skills/` |
| **Config Format** | JSON (`.pi/settings.json`) | JSON (`settings.json`) | TOML (`config.toml`) | JSON (VS Code-style User `settings.json`; agent config in `.cursor/` e.g. `mcp.json`) | YAML (`~/.hermes/config.yaml`) | JSON/JSONC (`opencode.json`) |
| **Cross-Tool Support** | Reads `AGENTS.md` natively; can load Claude/Codex skills | Reads `AGENTS.md` natively (default when no `CLAUDE.md` exists); fallback: `@AGENTS.md` import or symlink | `CLAUDE.md` fallback, opt-in via `config.toml` | Reads `AGENTS.md` and `CLAUDE.md` | Reads `AGENTS.md` natively (git-root → cwd chain); `CLAUDE.md`/`.cursorrules` fallbacks; agentskills.io-standard skills | Reads `AGENTS.md` natively; `CLAUDE.md` fallback; loads `.agents/` and Claude skills |
| **Documentation** | [Customization](https://pi.dev/docs/latest#customization) · [Skills](https://pi.dev/docs/latest/skills) · [Prompt templates](https://pi.dev/docs/latest/prompt-templates) | [.claude directory](https://code.claude.com/docs/en/claude-directory) · [Memory (CLAUDE.md)](https://code.claude.com/docs/en/memory) · [Skills](https://code.claude.com/docs/en/skills) | [Customization](https://learn.chatgpt.com/docs/customization/overview) · [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [Build skills](https://learn.chatgpt.com/docs/build-skills) · [Config file](https://learn.chatgpt.com/docs/config-file/config-basic) | [Customize Cursor](https://cursor.com/docs/customize-cursor) · [Rules](https://cursor.com/docs/rules) · [Skills](https://cursor.com/docs/skills) | [Context files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files) · [Skills](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) · [Configuration](https://hermes-agent.nousresearch.com/docs/user-guide/configuration) | [Rules](https://opencode.ai/docs/rules) · [Skills](https://opencode.ai/docs/skills) · [Config](https://opencode.ai/docs/config) |

> **The practical upshot:** an `AGENTS.md` at the repo root plus `.agents/skills/` gets you read by pi, Codex, Cursor, Windsurf, Opencode, and Claude Code with zero configuration — exactly what this repo does (no `CLAUDE.md` here). Hermes reads the same `AGENTS.md` natively (and scans it for injected payloads before loading it); to adopt shared skills too, point `skills.external_dirs` at `.agents/skills/` in `~/.hermes/config.yaml`. Only if you keep a `CLAUDE.md` or hit one of the fallback sessions above does the one-line `@AGENTS.md` import come in, keeping every harness in this table on the same rules.

OpenAI's harness-engineering team ran this experiment at scale, and their post — [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) — is worth a full read. The core lesson:
<blockquote>
Context management is one of the biggest challenges in making agents effective at large and complex tasks. One of the earliest lessons we learned was simple: **give Codex a map, not a 1,000-page instruction manual.**

We tried the "one big [`AGENTS.md`⁠(opens in a new window)](https://agents.md/)" approach. It failed in predictable ways:

-   **Context is a scarce resource.** A giant instruction file crowds out the task, the code, and the relevant docs---so the agent either misses key constraints or starts optimizing for the wrong ones.
-   **Too much guidance becomes** ***non-guidance*****.** When everything is "important," nothing is. Agents end up pattern-matching locally instead of navigating intentionally.
-   **It rots instantly.** A monolithic manual turns into a graveyard of stale rules. Agents can't tell what's still true, humans stop maintaining it, and the file quietly becomes an attractive nuisance.
-   **It's hard to verify.** A single blob doesn't lend itself to mechanical checks (coverage, freshness, ownership, cross-links), so drift is inevitable.

So instead of treating `AGENTS.md` as the encyclopedia, we treat it as **the table of contents**.
</blockquote>

**Your turn**
- [ ] Explore this repo's `.agents/` folder — find where the `codebase-onboarding` skill lives, and notice there's no harness-specific copy of it: the same file serves any harness that reads `.agents/skills/`

## Checkpoint
Every exercise above sits right next to the concept that taught it — if all boxes are checked, you're ready for [04-web-search.md](04-web-search.md). Commit your progress:
```
git add -A
git commit -m "03 project instructions complete"
```

## Further reading
[AGENTS.md the standard](https://agents.md/)
[Cursor's rules — including AGENTS.md](https://cursor.com/docs/rules)
[pi's AGENTS.md](https://github.com/earendil-works/pi/blob/main/AGENTS.md)
[Codex's AGENTS.md](https://github.com/openai/codex/blob/main/AGENTS.md)
[OpenAI's Learnings for AGENTS.md](https://openai.com/index/harness-engineering/)
[Prompting techniques - Agentic Engineering](https://agentic-engineering.swmansion.com/becoming-productive/prompting-techniques/)
[Prompting Guide](https://www.promptingguide.ai/)