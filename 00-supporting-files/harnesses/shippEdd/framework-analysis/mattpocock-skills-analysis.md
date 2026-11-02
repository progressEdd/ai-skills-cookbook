# Matt Pocock's Skills Framework — Deep-Dive Analysis

Source: `00-supporting-files/harnesses/mattpocock-skills/` (mirror of `github.com/mattpocock/skills`, v1.2.3, 164 files).
Purpose of this document: extract the mechanisms behind the features the user wants (grilling, GitHub-issue paper trails, the docs organization), name the actual failure modes behind the pains (bad UI, cross-referencing falling apart, Claude Code coupling), and map everything to a pi-native rebuild.

---

## 1. Skill inventory

### Repo layout

```
mattpocock-skills/
├── .claude-plugin/
│   ├── plugin.json          # the Claude Code plugin manifest (25 skill paths)
│   └── marketplace.json     # self-marketplace fallback
├── .agents/
│   ├── invocation.md        # THE invocation doctrine (user- vs model-invoked)
│   ├── writing-docs.md      # THE docs-page template (see §4)
│   ├── install-block.md     # canonical install wording
│   ├── adr/                 # repo's own ADRs (0001 hard/soft deps, 0002 plugin)
│   └── …
├── skills/
│   ├── engineering/         # promoted bucket (18 skills)
│   ├── productivity/        # promoted bucket (7 skills)
│   ├── misc/                # not promoted (4)
│   ├── in-progress/         # beta, public on purpose (8)
│   └── deprecated/
├── docs/
│   ├── engineering/*.md     # one human-facing docs page per promoted skill
│   └── productivity/*.md    # published at aihero.dev/skills-<name>
├── scripts/link-skills.sh   # dev-only: symlinks skills into ~/.claude/skills, ~/.agents/skills
├── CONTEXT.md               # repo's own domain glossary (practices what it preaches)
├── CLAUDE.md / AGENTS.md    # repo instructions for contributors (AGENTS.md is a symlink to CLAUDE.md)
└── package.json             # changesets tooling, version synced to plugin.json
```

Each skill is a directory: `skills/<bucket>/<name>/SKILL.md`, an `agents/openai.yaml` (Codex UI metadata), and optional sibling files — reference docs (`AGENT-BRIEF.md`, `HTML-REPORT.md`, `ADR-FORMAT.md`), scripts (`template.sh`, `hitl-loop.template.sh`), and sub-yamls.

### The 25 promoted skills (plugin.json)

**Engineering (18)**

| Skill | Invocation | One-liner |
|---|---|---|
| ask-matt | user | Router over all user-invoked skills; the map of flows |
| grill-with-docs | user | Grilling + domain-modeling; writes `CONTEXT.md`/ADRs as it goes |
| triage | user | State machine over issue-tracker labels; produces agent briefs |
| improve-codebase-architecture | user | Scan for "deepening opportunities", HTML report, then grill the pick |
| setup-matt-pocock-skills | user | Once-per-repo config (tracker, labels, doc layout) |
| to-spec | user | Conversation → spec issue, no interview |
| to-tickets | user | Plan/spec → tracer-bullet tickets with blocking edges |
| implement | user | Build one ticket, driving `/tdd`, closing with `/code-review` |
| wayfinder | user | Multi-session planning: map of decision tickets on the tracker |
| prototype | model | Throwaway HTML/code to answer a design question |
| diagnosing-bugs | model | Gated diagnosis loop; feedback loop first, hypotheses later |
| research | model | Background sub-agent investigating primary sources, cited MD file |
| tdd | model | Red-green-refactor, one vertical slice at a time |
| domain-modeling | model | Actively sharpen glossary + write ADRs |
| codebase-design | model | Deep-module vocabulary (module/interface/depth/seam/adapter) |
| code-review | model | Two-axis review (Standards + Spec) as parallel sub-agents |
| resolving-merge-conflicts | model | Hunk-by-hunk conflict resolution by intent |
| wizard | model | Generates an interactive bash wizard for human-only steps |

**Productivity (7)**

| Skill | Invocation | One-liner |
|---|---|---|
| grill-me | user | Stateless relentless interview (one-line wrapper!) |
| handoff | user | Compact conversation → portable handoff doc in OS temp dir |
| teach | user | Multi-session teaching workspace |
| to-questionnaire | user | Grills you about the *send*, writes a questionnaire for someone else |
| wait-what | user | "Re-pitch that in plain English with CONTEXT.md vocabulary" |
| grilling | model | THE interview primitive (rounds/frontier/recommendations) |
| writing-for-agents | model | How to write any doc an agent consumes |

Plus non-promoted: `misc/` (git-guardrails-claude-code, migrate-to-shoehorn, scaffold-exercises, setup-pre-commit) and `in-progress/` (claude-handoff, implement-spec, loop-me, retro, setup-ts-deep-modules, writing-beats/fragments/shape).

### SKILL.md format

```markdown
---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---
<body: direct instructions>
```

Frontmatter fields in use:
- `name`, `description` (always)
- `disable-model-invocation: true` — marks **user-invoked** (Claude Code semantics: the model can never fire it; only the human typing the name)
- `argument-hint` (e.g. handoff: `"What will the next session be used for?"`)

The description's *audience* flips with invocation mode (from `.agents/invocation.md`):
- **User-invoked**: description is *human-facing*, one line, no trigger lists ("Use when the user says…").
- **Model-invoked**: description is *model-facing*, keeps rich trigger phrasing so auto-invocation fires.
- Test for staying model-invoked: "could the model usefully reach for this autonomously?"

### How invocation works (`.agents/invocation.md`)

- Two classes only. **User-invoked** = reachable only by the human typing it; nothing else can fire it. **Model-invoked** = reachable by model or user. A user-invoked skill may invoke model-invoked skills, never another user-invoked one.
- Dependencies are phrased as an explicit instruction to **call the Skill tool**: `Call the Skill tool with "grilling"` — never deep `../other-skill/FILE.md` links, never a bare `/skill` mention in prose. Rationale (their words): "Naming the tool is what gets it fired… spelling that out gets a higher hit rate than dropping a `/name` into prose and hoping it's read as a command."
- Two skills = two calls: `Call the Skill tool twice, for "grilling" and "domain-modeling"`.
- When the named skill is user-invoked (e.g. setup), the phrase becomes an instruction for the human: "tell the user to run `/setup-matt-pocock-skills`".
- **Wrapper skills are one-liners.** `grill-me/SKILL.md` body is literally: `Call the Skill tool with "grilling".` `grill-with-docs` is: `Call the Skill tool twice, for "grilling" and "domain-modeling".`
- Codex parity: every skill carries `agents/openai.yaml` with `interface.display_name` / `interface.short_description`, and `policy.allow_implicit_invocation: false` for user-invoked skills.

---

## 2. The grilling pattern

### The primitive: `skills/productivity/grilling/SKILL.md` (entire skill, ~14 lines of prose)

Mechanics:

1. **Design tree**: every decision branches into decisions hanging off it.
2. **Frontier** = every decision whose prerequisites are already settled — "the questions you can ask *now* without guessing at answers you haven't heard yet."
3. **Rounds**: "Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round." Two questions never share a round if one depends on the other.
4. **Fixed per-question format** (the actual template from the skill):

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - ...
```

   Numbered + titled + recommended answer so you can reply "1 yes, 2 the second option, 3 no, here's why" instead of quoting questions back. (An `---` HR was added between questions in a later change — changeset `grilling-add-hr-between-questions.md`.)

5. **Facts vs decisions**: facts are the agent's job (dispatch a sub-agent; don't block the round on it, only downstream questions wait); decisions are the user's, and it must wait. "An agent running grilling that answers its own decisions has broken the skill."
6. **Recording answers**: nothing is written. Grilling is stateless; answers live in the conversation and reshape the tree each round. Persistence is the wrappers' job (grill-with-docs → CONTEXT.md/ADRs; triage → issue comments; to-spec → spec issue).
7. **Termination**: "The session is done when the frontier is empty… Do not act on it until the user confirms you have reached a shared understanding." (Confirmation gate — the docs FAQ notes weaker models break this and start building.)

### Question batching — the actual truth

**There is no batch-size number anywhere in the skill.** "10-at-once" is *emergent*: a round asks the whole frontier, and frontier size is the model's judgment, so an early broad frontier easily hits 10+. The docs lean into it: "Forty-six questions across four rounds is an ordinary session" and "Question count stays high while round count stays low" is listed as a *success signal*.

Cadence control is **natural-language steering, not config** (docs/productivity/grilling.md FAQ):

> **Can I go back to one question at a time?**
> Yes… Add this to your global `CLAUDE.md`:
> ```
> When grilling, ask one question at a time.
> ```

And a *numeric cap* is explicitly refused in `.out-of-scope/question-limits.md` ("Hard limits on the number of questions during grilling"): a cap conflates under-specified plans (working as intended) with low-value questions (a prompt-quality issue). Escape hatches = stop and accept, or say "wrap up."

History: round-based batching shipped briefly as a separate `/batch-grill-me`, then was folded into `grilling` so every wrapper inherited it at once.

### What a 3-per-round variant changes

One sentence of the primitive carries all the batching behavior: *"Ask the whole frontier in one round."* A 3-at-a-time variant changes only that:

> Ask **at most 3 questions per round**, chosen from the frontier, highest-leverage first (a question whose answer unblocks the most downstream decisions goes earlier). Number them, give your recommended answer, and wait. Any frontier questions not asked this round carry over to the next round.

Everything else survives untouched, with two semantic notes:

- **"Done when the frontier is empty" still terminates correctly.** The frontier shrinks as questions are answered; unasked frontier questions simply remain in the frontier for the next round. No loop risk, because each round consumes ≥1 question.
- **Rounds get cheaper to recompute.** With ≤3 answers landing per round, the tree reshapes less per recompute, and you lose less to the known rough edge (one answer invalidating a sibling question in the same round) — at the cost of more round-trips (≈3.3× for a 46-question session: 4 rounds → ~16). That is exactly the trade the user is asking for.
- Bonus fix while porting: the docs admit the "➡️ recommendation sometimes argues *against* the question as worded, so agreeing means answering no." A 3-batch port can add one line: "If you recommend against the premise of your own question, reword the question to match the recommendation."

Where to put the cadence preference: Pocock's answer is global instructions (CLAUDE.md). Pi-native equivalent: bake it directly into the ported skill body (it's *your* skill, you own the file) rather than a global sidecar instruction — stronger guarantee, no reliance on the model merging two documents.

---

## 3. GitHub issues / tickets flow

### The chain

```
grill-with-docs → to-spec → to-tickets → implement → code-review
```
(ask-matt calls this "the main flow: idea → ship", with triage and wayfinder as on-ramps.)

### `to-spec` — conversation → spec issue

- **No interview.** "Do NOT interview the user; just synthesize what you already know." (Deliberate contrast with everything upstream.)
- Explores the repo, proposes **test seams** ("the fewer seams the better — the ideal number is one"), checks them with the user, then writes the spec from a fixed template:
  - `## Problem Statement` / `## Solution` (user's perspective)
  - `## User Stories` ("a LONG, numbered list… extremely extensive")
  - `## Implementation Decisions` (modules, interfaces, schema, API contracts — **no file paths or code snippets, they go stale**; exception: prototype-derived snippets that encode a decision more precisely than prose, e.g. a state machine or schema)
  - `## Testing Decisions` (what makes a good test, which modules, prior art)
  - `## Out of Scope` / `## Further Notes`
- Publishes to the configured tracker and applies the `ready-for-agent` label.

### `to-tickets` — spec/conversation → tracer-bullet tickets

- Each ticket is a **vertical slice** ("cuts a narrow but COMPLETE path through every layer: schema, API, UI, tests"), demoable on its own, sized to fit **one fresh context window**. Horizontal layer-slicing is the documented #1 way users break this.
- Prefactoring first ("make the change easy, then make the easy change").
- **Wide refactors are the exception**: sequenced as **expand–contract** (add new form beside old → migrate call sites in blast-radius-sized batches, each its own ticket blocked by the expand → contract/delete once no caller remains).
- **Quiz-the-user step before publishing**: numbered list with Title / Blocked by / What it delivers; asks about granularity, edge correctness, merge/split. Nothing reaches the tracker until approved.
- **Publishing, per tracker** (the config decides, see §5):
  - **Local files**: one file per ticket at `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order, `Blocked by:` + `Status:` lines + acceptance-criteria checkboxes (template in the skill).
  - **Real tracker**: one issue per ticket, blockers first, using the platform's **native blocking/sub-issue relationship** where it exists, plus the `ready-for-agent` label.

### GitHub specifics — `setup-matt-pocock-skills/issue-tracker-github.md`

This file is the concrete gh CLI cheatsheet that gets *copied into your repo* as `docs/agents/issue-tracker.md`:

- All operations via **`gh` CLI** (create/view/list/comment/edit/close; repo inferred from the remote). Multi-line bodies via heredoc.
- **Hierarchy**: `gh issue create --parent <n>`; `gh issue edit <parent> --add-sub-issue <n>` (sub-issues). The map pattern: a single parent issue labelled `wayfinder:map` with **child issues** as tickets.
- **Blocking edges**: GitHub's **native issue dependencies**: `gh api --method POST repos/<o>/<r>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>` (needs the numeric **database id**, not `#number` — a real footgun the template documents). Fallback: a `Blocked by: #n, #n` line in the body. `issue_dependencies_summary.blocked_by` (open blockers only) is the live gate.
- **Labels**: triage roles (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) + categories (`bug`, `enhancement`) + wayfinder's `wayfinder:map` / `wayfinder:<type>`. Note: setup does **not** create labels (`gh issue create --label <missing>` fails outright — documented gotcha).
- **Frontier query / claim / resolve** (wayfinder): frontier = open children with no open blockers and no assignee; claim = `gh issue edit <n> --add-assignee @me` *before any work*; resolve = resolution comment + close + append one-line gist + link to the map's "Decisions so far".

Known, documented, unfixed gh failures (from docs/engineering/to-tickets.md FAQ): tickets not created as sub-issues of the spec (#554; worse on Codex), and "Blocked by" written as body text instead of native links (#513, agent even asserted GitHub has no native blocking). Mitigation given: the tracker templates should prefer `--parent` / `--blocked-by`, and users wire parent links manually after a run.

### `triage` — incoming issues → agent-ready briefs

- Five state roles + two category roles, one each per issue; state machine (unlabeled → needs-triage → needs-info/ready-for-agent/ready-for-human/wontfix; needs-info returns to needs-triage when the reporter replies).
- Every AI-written comment starts with: `> *This was generated by AI during triage.*`
- Steps: gather context (incl. **redundancy check** — search the codebase by domain concept — and **prior-rejection check** against `.out-of-scope/*.md`) → recommend → **verify the claim** (reproduce the bug / run the PR's tests) → **grill if needed** (grilling + domain-modeling) → apply outcome (`ready-for-agent` = post an **agent brief** per `AGENT-BRIEF.md`; `needs-info` = triage-notes template "established so far / still need from you"; rejected enhancements are recorded in the `.out-of-scope/` knowledge base with a link from the closing comment).

### `handoff` — the anti-paper-trail

Deliberately writes the *opposite* way: a compact handoff doc to the **OS temp dir** (a transit document, not an artifact), with a "suggested skills" section, **referencing** specs/ADRs/issues/commits by path or URL instead of copying them ("keeps the settled detail in one place instead of two that drift").

### "The paper trail" — concretely

The phrase comes from the `grill-with-docs` docs page (`docs/engineering/grill-with-docs.md`, section `## The paper trail`) and ask-matt ("`grill-with-docs` is the one that leaves a paper trail"). The concrete artifact table:

| What resolved | Where it lands | When |
|---|---|---|
| A **term** (the project's word for a thing) | `CONTEXT.md` (glossary at repo root, or per-context if `CONTEXT-MAP.md` exists) | **inline, the moment it resolves** — never batched at the end |
| A decision that is (1) hard to reverse AND (2) surprising without context AND (3) a real trade-off | An **ADR** in `docs/adr/NNNN-<slug>.md` (all three gates or skip — most sessions produce zero ADRs, by design) | as it crystallises |
| Everything else you decided | **The conversation, and nowhere else** — which is why you feed the same session straight to `to-spec` | n/a |
| The spec | one **issue** on the tracker (from to-spec) | after grilling |
| The work plan | one **issue per ticket** with native blocking edges + `ready-for-agent` label (from to-tickets) | after spec |
| Rejected requests | `.out-of-scope/*.md` knowledge base, linked from the closing comment (from triage) | on rejection |
| Per-repo skill config | `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, `docs/agents/domain.md` + an `## Agent skills` block in CLAUDE.md/AGENTS.md (from setup) | once per repo |
| Session handoffs | temp-dir markdown file (from handoff) — transit only | at phase boundaries |

The third row is the honest catch: "the glossary is not a spec… there is no ledger tying each resolved answer through to a spec, a ticket and a test" — the most substantive open complaint about the whole framework. A pi build could fix this (see §8).

---

## 4. The docs template (verbatim structure)

Source of truth: `.agents/writing-docs.md` (the `<page-template>` block). The published pages (aihero.dev/skills-\<name\>) mirror `docs/<bucket>/<name>.md`. Note the user's remembered "seven sections" = the grill-with-docs page's rendering of the template; **only three headings are fixed** — the others are optional or free-form.

**Fixed frame (every page, this order):**

1. `## What it does` — 1–2 plain paragraphs. Lead with the one-sentence job, then state the **defining constraint** ("the single fact that makes this skill behave differently from the obvious default"; for to-spec: *it does not interview you again*), written as a plain declarative sentence, never "The key thing:".
2. `## When to reach for it` — two beats, both effectively always present: **Invocation mode** ("You invoke this by typing `/<name>`, and the agent won't reach for it on its own" vs "…or the agent reaches for it automatically when a task fits") and **Trigger boundary** ("reach for this when…"; add "for X instead, use <sibling>" where confusable).
3. `## Where it fits` — always present. **Role** (chain step / run-once setup / periodic maintenance / reach-for-it-anytime standalone) + **Neighbours** (one or two siblings, each with a because-clause) + **The map** (link to the router, ask-matt, "so this page stays a node and never has to redraw the graph").

**Optional sections (only what the skill needs):**

4. `## Prerequisites` — include only when something must be in place: a **workspace it writes into**, **prior setup** (tracker config), or **repo-specific tooling**. Omit the heading entirely otherwise.
5. `## <free-form middle>` — 1–3 short sections in the skill's *own vocabulary* (the loop it runs, the artifact it produces, the fork it makes). "There is no prescribed heading." The one non-negotiable: **surface the skill's leading word** (*tight* feedback loop, *deep module*, *tracer bullet*, red-green). — *This is where grill-with-docs' `## The paper trail` sits; it is not a universal heading.*
6. `## Common questions` — bold question, answer beneath, no sub-headings, ordered by frequency, "say the unflattering thing where it is true." Sized honestly to evidence; the **question hunt** is a defined process: the author's personal wiki (`~/repos/matt/personal-wiki` if present), `gh issue list --repo mattpocock/skills --search "<skill>" --state all`, and `CHANGELOG.md`. Observed questions beat invented ones.
7. `## It's working if` — a few bullets, each **checkable without opening SKILL.md**: "a signal in their own work, or in the trace in front of them."

**Hard conventions**: no H1; no install commands (the site renders an install widget — pages that copy it drift); every link absolute (relative links break when published); never name the author; branches in tables/lists, never paragraphs; use the AI Coding Dictionary's terms, first use linked. "Four sections make a page worth reading: What it does, When to reach for it, Common questions, It's working if."

**Trigger to re-sync a page**: any add/rename/behavior-change of a promoted skill; renames move the docs file (the published URL tracks the name). Bucket READMEs and the top-level README group entries into User-invoked / Model-invoked.

---

## 5. Setup skill — `setup-matt-pocock-skills`

Character: "a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write."

**Process:**

1. **Explore** — `git remote -v` (GitHub? GitLab?); existing `AGENTS.md`/`CLAUDE.md` and any `## Agent skills` section; `CONTEXT.md`/`CONTEXT-MAP.md`; `docs/adr/`; prior `docs/agents/` output; `.scratch/` (local-tracker convention); whether the `triage` skill is installed (decides if label section runs); monorepo signals (`pnpm-workspace.yaml`, workspaces, populated `packages/*`).
2. **Present + ask, one section at a time, recommended answer first** ("so the user can accept it in a word"):
   - **A: Issue tracker** — GitHub / GitLab / local markdown under `.scratch/` / Other ("ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose" — this is how Jira/Linear/etc. work with zero changes to the skills).
   - **B: Triage labels** — skipped entirely if `triage` isn't installed. One question: keep the five canonical names? Collect overrides only if the tracker already uses other strings.
   - **C: Domain docs** — single-context (one `CONTEXT.md` + `docs/adr/` at root) written without asking; multi-context (`CONTEXT-MAP.md` → per-context `CONTEXT.md`s) offered only when monorepo signals exist.
3. **Confirm and edit** — show drafts of the `## Agent skills` block and the three `docs/agents/*.md` files; let the user edit before writing.
4. **Write** — pick the file: edit `CLAUDE.md` if it exists, else `AGENTS.md`, else ask which to create (never pick for them; never create the other when one exists). Then write:

```markdown
## Agent skills

### Issue tracker
[one-line summary]. See `docs/agents/issue-tracker.md`.

### Triage labels
[one-line summary]. See `docs/agents/triage-labels.md`.

### Domain docs
[single-context / multi-context]. See `docs/agents/domain.md`.
```

The seed templates live in the skill folder (`issue-tracker-github.md`, `issue-tracker-gitlab.md`, `issue-tracker-local.md`, `triage-labels.md`, `domain.md`) and are copied into the repo. Downstream skills read those files *at run time* — "the skills themselves are identical everywhere; they read `docs/agents/issue-tracker.md` at run time and do what it says."

**Hard vs soft dependencies** (ADR 0001, "Explicit setup pointer only for hard dependencies"):

- **Hard** (`to-tickets`, `to-spec`, `triage`): output is *wrong, not just fuzzy*, without config → each carries the one-liner "…should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`."
- **Soft** (`diagnosing-bugs`, `tdd`, `improve-codebase-architecture`, …): reference "the project's domain glossary" in vague prose; degrade gracefully; no setup pointer (keeps them token-light and avoids cargo-culting the pointer).

**Pointer-file pattern**: `CLAUDE.md` carries only one-line summaries; the detail lives in `docs/agents/*.md` (committed, inspectable, hand-editable). "Config is death" — requested preference knobs (grilling cadence, question format, tone) were all refused; preferences belong in CLAUDE.md prose.

Known gaps (from the docs FAQ): it never creates labels (`gh label create` is not run); it writes `CLAUDE.md` preferentially even when you're on Codex (checks file existence, not harness); no user-level/global mode (every repo carries its own `docs/agents/`); seed templates can go stale against newer skills ("re-running is the cheap fix").

---

## 6. Claude Code coupling

### What is genuinely Claude-Code-specific

| Piece | File(s) | Notes |
|---|---|---|
| Plugin manifest (25 skill paths, version) | `.claude-plugin/plugin.json` | `skills` as an **array of explicit paths** is the Claude feature that made the plugin possible; version synced to package.json by `scripts/sync-plugin-version.mjs` |
| Self-marketplace fallback | `.claude-plugin/marketplace.json` | superseded by the official marketplace listing (`claude plugins install mattpocock-skills`), which pins a **sha** — updates reach users when the pin moves |
| User-invocation flag | `disable-model-invocation: true` | Claude Code frontmatter semantics |
| Argument hint | `argument-hint:` (handoff) | Claude Code slash-command feature |
| CLAUDE.md-preference in setup | setup skill step 4 | "edit CLAUDE.md if it exists, else AGENTS.md" (existence-checked, harness-blind) |
| Claude/Codex-native commands referenced in prose | ask-matt + PHASE-BOUNDARIES.md | `/clear`, `/compact` are Claude Code commands; the docs explain them generically but the vocabulary is Claude's |
| Dev-only linking | `scripts/link-skills.sh` | symlinks into `~/.claude/skills` **and** `~/.agents/skills` (the harness-neutral Agent Skills location) |

ADR 0002 ("Ship as a Claude Code plugin; defer a native Codex plugin") documents the reason precisely: Claude's manifest accepts a **skills array** (curated subset of the bucketed layout), while Codex's accepts only a **single path** — and Codex drops symlinks when copying the plugin tree, so a curated symlink dir arrives empty. The universal installer is **skills.sh** (`npx skills@latest add mattpocock/skills`), which copies editable files per-harness.

### What is plain, portable markdown

- Every `SKILL.md` body. The dependency convention is already harness-neutral by design: "Call the Skill tool with X" (no leading slash, no harness trigger syntax). The repo explicitly stripped Claude-specific tool/agent-type names from subagent instructions (changeset in 1.2.3) "so the step is followable on Codex and other harnesses."
- The whole per-repo config layer (`docs/agents/*.md`) — plain markdown, tracker abstraction included.
- The docs tree, templates, ADR/out-of-scope KBs, glossary formats.
- `agents/openai.yaml` is Codex-specific metadata that other harnesses simply ignore.

### Porting to pi (pi implements the Agent Skills spec)

pi skills facts that matter here: a skill = directory with `SKILL.md` (frontmatter: `name`, `description`, optional `disable-model-invocation`, `license`, `compatibility`, `metadata`, `allowed-tools`); discovered recursively from **project `.agents/skills/`** (cwd up through ancestors to repo root) and **user `~/.agents/skills/`**; name+description go in the system prompt, body loads on demand; `/skill:name` forces loading and appends arguments as a user request; `disable-model-invocation: true` makes a skill **only** reachable via `/skill:name` — the exact same semantics mattpocock uses for user-invoked skills; skills can bundle `scripts/`, `references/`, `assets/`; distribution via **pi packages** (npm or git).

Porting checklist:

1. **Drop**: `.claude-plugin/`, `agents/openai.yaml`, changesets tooling, `marketplace.json`, the skills.sh install story.
2. **Frontmatter maps 1:1**: `disable-model-invocation: true` works identically in pi. `argument-hint` is ignored (pi already appends `/skill:name` args as a user request, so handoff's hint becomes a line in the body).
3. **Skill-to-skill invocation needs rewording**: pi has no "Skill tool". The instruction `Call the Skill tool with "grilling"` must become pi-native, e.g. *"Load the `grilling` skill (run `/skill:grilling` or read its `SKILL.md`) and follow it."* Since pi advertises every skill's path in the system prompt, the model can resolve the target by reading the file — the mechanism is different (read-the-file vs tool-call) but the explicitness convention carries over intact. Keep the "one skill per call" discipline as "one load instruction per skill".
4. **User-invoked wrappers still work**: `grill-me` as a `disable-model-invocation: true` one-liner that says "load the `grilling` skill" — but note pi's discovery loads the *wrapper's* body only; whether the delegate loads is the same probabilistic seam mattpocock already suffers (§7). For a personal build, **inlining is cheaper and more reliable**: make `grill-me` itself contain the interview instructions (or have the wrapper inline-include the primitive's text), eliminating the most-reported failure in their tracker.
5. **Config layer ports verbatim**: `docs/agents/issue-tracker.md` etc. work unchanged; the setup skill's file-selection rule should invert to pi's world: **edit `AGENTS.md`** (pi reads it; CLAUDE.md only if you also run Claude Code, as a pointer).
6. **Distribution**: pi packages (git URL works) replace the plugin marketplace; for a personal set, plain files in `.agents/skills/` under version control are enough.

---

## 7. Weak spots (named, with evidence)

### "The UI design is pretty bad"

There is no UI layer anywhere — every "interface" is **LLM-improvised output rendered as chat markdown or a generated file**, so quality is unstable by construction. The specific artifacts:

- **The grilling round format** (`❓`/`➡️` + multi-paragraph bodies): the repo's own docs carry the sharpest complaint, under wayfinder's FAQ: *"The grilling is exhausting. Every question is three paragraphs long."* Their diagnosis: "the verbosity itself causes decision exhaustion, and the length strips out *why* a question is being asked… The verbosity looks like a property of the current set of models rather than of the skill, and no fix has landed." Mitigations offered: lower reasoning effort, or a plain-language instruction. Also the known format bug: the `➡️` recommendation sometimes argues against the question's own wording, so "agreeing" means answering no.
- **`improve-codebase-architecture`'s HTML report**: a self-contained HTML file (Tailwind **via CDN**, Mermaid via CDN, hand-rolled CSS/SVG) generated fresh by the model into the OS temp dir. The scaffold doc itself warns "don't lean on Mermaid for everything, it'll start to look generic." LLM-authored CSS per run = inconsistent, occasionally broken, and it opens a browser tab at you. It's the most ambitious UI in the repo and the least reliable.
- **`wizard`'s generated bash TUI**: mitigated better than the rest by a fixed, pre-written `template.sh` library ("Everything above the `STAGES` marker is a fixed library that's never hand-edited — the skill's job is only to scope the procedure and author its stages") — ironically the one place they solved the UI problem by *not* letting the LLM design the UI.
- **wayfinder's tracker-as-UI**: the frontier is supposed to "render itself visually" through GitHub's native blocking edges — which only works when the gh calls land correctly (see below), and degrades to text inference on any tracker without native dependencies.

Lesson for the pi build: where a stable interface matters, do what `wizard` does — **ship a fixed template/script and let the skill only fill in the variable parts.**

### "Referencing other projects / modeling off other projects falls apart"

Two distinct, both-documented failure modes:

**A. Cross-skill references don't fire (the most-reported bug in the repo).** The wrappers are one-liners whose entire body is "Call the Skill tool with X", and the load is probabilistic:

- grilling docs: *"A real and unfixed rough edge, reported across harnesses and models: a skill that names another skill does not reliably cause that skill to load, and `grill-with-docs` names two. The tell is a session that asks everything at once with no recommendations attached: that is the model improvising an interview rather than running this one."*
- grill-with-docs docs: same, plus partial loading ("`grilling` loads, `domain-modeling` does not, and you get a good interview with no paper trail… It correlates with model and effort level, and it is the most reported problem with this skill."). Worse inside orchestration: "when the skill runs inside another orchestration layer… the file-writing half is reported to silently not happen, while the interview still runs."
- The fix history is itself evidence: `.agents/invocation.md` records that they **abandoned** deep `../other-skill/FILE.md` cross-references because they don't cause loads, and standardized on explicit tool calls; a changeset even clarifies "two skills = two calls, not one call with two names" because models merged them.

**B. External-project references go stale or are unfetchable.** The framework repeatedly leans on references to material outside the current context, and each has a documented rot mode:

- The README's flagship glossary example links to a **pinned-commit CONTEXT.md in a different repo** (`course-video-manager@076a5a7`) — a snapshot that can't track the living repo, and which an agent mid-session generally can't (or shouldn't) fetch.
- The docs "question hunt" points at the **author's private machine paths** (`~/repos/matt/personal-wiki`, `~/repos/ai/ai-coding-dictionary`) — machine-specific pointers baked into shared instructions, with a conditional "if it exists on this machine."
- `to-spec`/`to-tickets` templates explicitly **ban file paths and code snippets** in specs/tickets ("they may end up being outdated very quickly") — the framework's own admission that pointing at volatile coordinates falls apart; the sanctioned exception is decision-rich prototype snippets, trimmed to the decision.
- wayfinder's modeling failure: *"I charted 27 tickets, and by the time I got to the thirteenth, the rest no longer made sense"* — pre-computed plans modeled off upfront analysis get invalidated by later answers; the documented mitigations (scope maps to bounded destinations, "prototypemaxxing, not planmaxxing") are admissions that the model-ahead-of-knowledge breaks.
- Setup's harness-blind file pick (CLAUDE.md by existence) breaks the moment one project hosts two harnesses — the config reference itself lands where half the tooling never reads it.
- Related: `handoff`'s temp-dir output is documented as vanishing between sessions on some harnesses ("a dispatch that references other files in temp is a dispatch the next agent can't follow").

**C. Skill→tracker coupling fails mechanically.** Sub-issue wiring (#554) and native blocking links (#513) both fail regularly; in #513 the agent hallucinated that GitHub lacks native dependencies. The gh API footgun (blocking edges need the issue's *database id*, not its number) makes the correct call fragile enough that the fallback (body text) becomes the de facto behavior.

---

## 8. What to steal for a pi-native build

Mapping each liked feature → its mechanism in the source → the pi-native reimplementation.

### 8.1 Grilling with 3-question rounds

- **Mechanism**: `grilling/SKILL.md` primitive (design tree / frontier / rounds, ❓-numbered + ➡️-recommended format, facts-via-subagent vs decisions-wait, frontier-empty + confirmation-gate termination). Wrappers are one-line delegators. Cadence = one sentence ("ask the whole frontier in one round"); numeric caps deliberately out of scope upstream.
- **pi build**: one skill at `.agents/skills/grilling/SKILL.md` (or `~/.agents/skills/` for cross-repo use), body = the ported primitive with the batching sentence changed to *"Ask at most 3 questions per round, highest-leverage first; unasked frontier questions carry to the next round"* (full text in §2). Don't port the one-line-wrapper pattern — **inline the interview into `grill-me` itself** (or make the wrapper say "load the grilling skill via `/skill:grilling`") to dodge failure mode 7.A. Use pi's subagent tool for the facts-side lookups. Termination and answer-by-number survive unchanged.

### 8.2 GitHub issues + subtasks paper trail

- **Mechanism**: tracker abstraction (`docs/agents/issue-tracker.md` per repo, seeded by setup from templates) + `to-spec` (fixed spec template, `ready-for-agent` label) + `to-tickets` (tracer-bullet vertical slices, blocking edges, expand–contract for wide refactors, quiz-before-publish) + gh specifics: `--parent` for sub-issues, native `dependencies/blocked_by` API with database ids, frontier = open ∧ unblocked ∧ unassigned, claim via `--add-assignee @me`, resolve via comment + close + map-index line.
- **pi build**: port `to-spec` and `to-tickets` nearly verbatim (their bodies are harness-neutral); copy the **github tracker cheatsheet** as your repo's `docs/agents/issue-tracker.md`, hardening it against the two known bugs by *leading* with the exact commands: `gh issue create --parent <n>` and `gh issue create --blocked-by 12,15` (both supported in gh ≥ 2.94 — the upstream templates' API-id dance invites the failure mode). Keep the local-markdown template as the no-remote fallback (`.scratch/<feature>/issues/<NN>-<slug>.md`). The paper-trail table in §3 is the checklist of artifacts to emit.

### 8.3 The paper trail discipline (CONTEXT.md + ADRs)

- **Mechanism**: `domain-modeling/SKILL.md` — glossary entries land in `CONTEXT.md` **inline as terms resolve** (never batched); ADRs only through the 3-gate test (hard to reverse ∧ surprising ∧ real trade-off); `CONTEXT.md` is a glossary and nothing else — no implementation detail; challenge-term-against-glossary and code-cross-check moves; multi-context via `CONTEXT-MAP.md`.
- **pi build**: port as a model-invoked skill unchanged; pi's description-routing ("Use when discussing codebase terminology, writing or editing a CONTEXT.md…") fires it exactly the same way. This is the piece that makes grilling *stateful*; pair it with 8.1 to get grill-with-docs behavior as a single pi skill: "interview in 3-rounds; write terms to CONTEXT.md as they resolve; offer ADRs through the 3 gates."

### 8.4 The seven-section docs organization

- **Mechanism**: `.agents/writing-docs.md` — fixed frame (What it does / When to reach for it / Where it fits) + optional Prerequisites + free-form middle (surface the leading word) + Common questions (from a real question hunt: issues, changelog, wiki) + It's working if (checkable-without-opening-the-skill bullets); no H1, absolute links, no author, branches in tables, router-linked "Where it fits" so pages are nodes of one distributed router.
- **pi build**: keep the template verbatim as your own `00-supporting-files/…/writing-docs.md` equivalent (this repo already has a docs convention; the template slots in directly). Drop the aihero-publishing rules that don't apply (absolute-link rule, install-widget rule, dictionary links) and keep the cognitive-load rationale, section order, and "done when" checklist. The Common-questions hunt becomes: search *your* issue tracker + your notes folder. "Where it fits" should point at *your* router (see 8.7).

### 8.5 The setup skill + pointer-file config

- **Mechanism**: prompt-driven explore→propose→confirm→write; writes `docs/agents/{issue-tracker,domain,triage-labels}.md` + a one-line-per-file `## Agent skills` block in CLAUDE.md/AGENTS.md; downstream skills read the pointer files at run time ("the skills themselves are identical everywhere"); hard-dep skills carry the "tell the user to run /setup" one-liner, soft-dep skills reference the glossary vaguely (ADR 0001).
- **pi build**: port with one inversion — target **`AGENTS.md`** first (pi's native instruction file; only fall back to CLAUDE.md if present, and then as a pointer). Everything else (tracker choice with recommendation-first, label mapping not creation, single-vs-multi context domain docs, "Other = record the user's one-paragraph prose") ports as-is. The hard/soft dependency split is worth copying outright — it's the difference between "run setup or output is wrong" and "config merely sharpens."

### 8.6 The triage state machine

- **Mechanism**: 5 state roles + 2 category roles mapped to real label strings via `docs/agents/triage-labels.md`; AI-disclaimer on every comment; redundancy check (search codebase by domain concept) and prior-rejection check (`.out-of-scope/` KB) before grilling; verify-the-claim before grilling; agent-brief output for `ready-for-agent`; rejected enhancements land in the `.out-of-scope/` KB so they're never re-litigated.
- **pi build**: port if you take inbound issues/PRs; the `.out-of-scope/` KB pattern is independently worth stealing for *any* repeated request stream (the user's repo already mirrors this convention in `00-supporting-files/harnesses/mattpocock-skills/.out-of-scope/`). The label-mapping file means your existing labels win.

### 8.7 The router

- **Mechanism**: `ask-matt/SKILL.md` — main flow (idea→ship chain), on-ramps (triage, diagnosing-bugs, wayfinder), phase-boundary decision tree (Continue / clear / handoff / subagent / compact), standalones; maintained under a standing trigger ("a new skill it never mentions, or a stale one it still routes to, is a router that lies").
- **pi build**: a `router` skill (user-invoked) re-drawn for your set: grilling(3) → to-spec → to-tickets → implement; phase-boundary tree rewritten in pi terms (pi has subagents and sessions; replace `/clear`/`/compact` with your actual workflow — fresh session + handoff doc). This is also the answer to "which skill do I reach for" cognitive load, which is the *stated purpose* of the docs pages.

### 8.8 Smaller thefts, high value-per-line

| Item | Source | pi note |
|---|---|---|
| `handoff` (compact → temp-dir doc, suggested-skills section, reference-don't-copy, redact secrets) | `skills/productivity/handoff` | port as-is; keep the "ask for the path back and keep it" advice; consider writing to a durable `.handoffs/` instead of temp (their #1 FAQ complaint) |
| `wait-what` (re-pitch in plain English using CONTEXT.md vocabulary; follows CONTEXT-MAP.md) | `skills/productivity/wait-what` | 4 lines; port verbatim |
| **Vertical-slice + blocking-edge ticketing rules** (tracer bullet definition, demo-per-ticket, one-context-window sizing, expand–contract) | `to-tickets` | the rules are tracker-agnostic; keep even if you only use local markdown |
| **Quiz-before-publish gate** (numbered breakdown, granularity/edges/merge-split questions, nothing ships unapproved) | `to-tickets` step 4 | generalizes to any destructive/externalizing action |
| **Wizard's fixed-template pattern** (LLM fills STAGES of a pre-written, tested bash library) | `wizard/template.sh` + CHANGELOG | the repo's one *solved* UI: pre-ship the stable interface, let the model only parameterize it |
| **Changesets discipline** (every behavioral change ships a changeset; ADRs for framework decisions) | `.changeset/`, `.agents/adr/` | pi-native equivalent: just ADRs + CHANGELOG in your skills repo; the ADR format doc (`ADR-FORMAT.md`) is a good seed |
| **No em-dashes / plain-language conventions** | AGENTS.md | trivial, but the repo shows style rules are enforceable repo-wide via instructions |

### 8.9 What *not* to port

- The **one-line delegation wrappers** (grill-me / grill-with-docs as separate skills) — the single most-reported failure lives exactly there; inline instead.
- The **HTML architecture report** — replace with a fixed markdown report template (cards as sections, recommendation-strength as text) unless you pre-write the HTML scaffold yourself, wizard-style.
- **wayfinder**, initially — heaviest, densest flow, with the most live unresolved complaints (verbosity exhaustion, task-tickets-become-implementation, 27-ticket invalidation). Its two *ideas* worth keeping without the machinery: "plan, don't do" and fog-of-war ("Not yet specified" section on any plan doc).
- The **Claude plugin/marketplace/changesets tooling** and `agents/openai.yaml` — pi packages or plain git cover distribution.
- The **10-at-once default** — replaced by the 3-per-round cadence (§2); note their FAQ already concedes "a large part of the audience" prefers smaller batches, and the opt-out they offer (a global instruction line) is exactly what you'd bake in permanently.

---

## Condensed summary

**Inventory.** 25 promoted skills (18 engineering, 7 productivity) in `skills/<bucket>/<name>/SKILL.md` + per-skill `agents/openai.yaml` (Codex metadata). One axis splits them: user-invoked (`disable-model-invocation: true`; human-only, one-line human-facing description) vs model-invoked (rich trigger description). Skills call each other only via explicit "Call the Skill tool with X" instructions; user-invoked skills are unreachable from other skills. Wrappers like `grill-me` are literally one line of delegation.

**Grilling.** The primitive is a ~14-line skill: map the subject as a design tree; each round asks the whole **frontier** (questions whose prerequisites are settled); fixed `❓ Qn` + `➡️ recommendation` format so you can answer by number; facts are the agent's job (sub-agents, non-blocking), decisions are yours (it waits); done when the frontier is empty + you confirm. **There is no batch size in the prompt** — 10-at-once is the frontier being big. Caps are deliberately out of scope upstream; cadence is steered by a global instruction ("ask one question at a time"). A 3-per-round variant changes one sentence: "Ask at most 3 frontier questions per round, highest-leverage first; the rest carry over." Termination logic is unaffected. Answers are recorded nowhere by the primitive — persistence is the wrappers' job (CONTEXT.md terms inline, ADRs via a 3-gate test, everything else stays in conversation until `to-spec`).

**Tickets flow.** `grill-with-docs → to-spec → to-tickets → implement → code-review`. to-spec synthesizes (no interview) into a fixed template, publishes one issue with `ready-for-agent`. to-tickets makes tracer-bullet vertical slices with blocking edges (native sub-issues + `dependencies/blocked_by` via gh; local `.scratch/<feature>/issues/NN-slug.md` fallback), quizzes you before publishing. Setup writes `docs/agents/issue-tracker.md` (a full gh cheatsheet), `triage-labels.md` (5 canonical roles mapped to your real label strings), `domain.md`, plus a pointer block in CLAUDE.md/AGENTS.md. The paper trail concretely: CONTEXT.md + docs/adr/ + spec issue + ticket issues with native blocking + resolution comments + `.out-of-scope/` KB + (transit-only) handoff docs. Documented bugs: sub-issue wiring and native blocking both fail regularly on gh.

**Docs template.** From `.agents/writing-docs.md`: fixed frame = What it does (lead sentence + defining constraint) / When to reach for it (invocation mode + trigger boundary) / Where it fits (role + neighbours + router link); optional = Prerequisites, free-form middle ("surface the leading word" — *The paper trail* is grill-with-docs' middle, not a universal heading), Common questions (bold-Q, from a real hunt: issues/changelog/wiki), It's working if (checkable bullets). No H1, absolute links, no author, no install commands.

**Coupling.** Claude-specific: `.claude-plugin/*` (skills *array* is why the plugin exists — ADR 0002), `disable-model-invocation` semantics, `argument-hint`, CLAUDE.md-preference. Everything else is plain markdown, deliberately harness-neutral. pi implements the Agent Skills spec, so porting is mostly 1:1: `.agents/skills/` or `~/.agents/skills/`, same frontmatter flag works, `/skill:name` = user invocation. Two real changes: rewrite "Call the Skill tool with X" as "load skill X (`/skill:x` or read its SKILL.md)", and prefer AGENTS.md in setup.

**Weak spots.** "Bad UI" = there is no UI layer: every interface is LLM-improvised per run — the ❓/➡️ round format (their own docs: "the grilling is exhausting, every question is three paragraphs long… no fix has landed"), the Tailwind/Mermaid-via-CDN HTML report (their own doc: "it'll start to look generic"), the tracker-as-UI that only renders when fragile gh calls land. The one solved case, `wizard`, ships a **fixed tested template** and lets the model only fill stages — steal that pattern. "Referencing other projects falls apart" = two documented modes: (A) cross-skill references don't reliably fire — the most-reported bug; one-line wrappers mean the delegate often never loads ("asks everything at once with no recommendations = the model improvising an interview"), and file-writing silently dies under orchestration; (B) external references rot — pinned-commit examples in other repos, author-machine paths (`~/repos/matt/...`) inside shared instructions, and templates banning file paths/snippets for exactly this reason; plus wayfinder's 27-tickets-invalidated-by-the-13th modeling failure.

**Steal list (§8).** Grilling primitive with a hard-coded 3-per-round cadence, inlined (no delegation wrappers); to-spec/to-tickets with the gh cheatsheet hardened to lead with `--parent`/`--blocked-by`; domain-modeling (CONTEXT.md inline + ADR 3-gates); the docs template verbatim minus publishing rules; setup skill inverted to AGENTS.md-first with hard/soft dependency split; triage's `.out-of-scope/` KB; ask-matt-as-router redrawn for pi; handoff/wait-what nearly verbatim; the quiz-before-publish gate; wizard's fixed-template pattern. Skip: the HTML report, wayfinder's machinery (keep "plan, don't do" + fog-of-war as ideas), all plugin/changesets tooling.
