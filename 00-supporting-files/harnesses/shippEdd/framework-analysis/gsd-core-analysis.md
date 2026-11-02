# GSD Core — Deep-Dive Analysis for a pi-Native Port

> Analyzed: `00-supporting-files/harnesses/gsd-core/` — `@opengsd/gsd-core` v1.11.0 (OpenGSD community continuation of the original GSD by TÂCHES/glittercowboy).
> Purpose: extract everything worth porting into a pi-native customization, and identify exactly what is Claude Code-specific (port hazards).
> All file paths below are relative to the gsd-core repo root unless noted.

---

## Table of Contents

1. [Executive summary](#1-executive-summary)
2. [Architecture map](#2-architecture-map)
3. [Workflow mechanics — the phase loop](#3-workflow-mechanics--the-phase-loop)
4. [`.planning/` folder anatomy](#4-planning-folder-anatomy)
5. [Todo → phase flow](#5-todo--phase-flow)
6. [Research & UI phase toggles](#6-research--ui-phase-toggles)
7. [Subagent architecture — and what is Claude Code-specific](#7-subagent-architecture--and-what-is-claude-code-specific)
8. [Known weaknesses](#8-known-weaknesses)
9. [Secondary: gsd-pi](#9-secondary-gsd-pi)
10. [What to steal for a pi-native build](#10-what-to-steal-for-a-pi-native-build)

---

## 1. Executive summary

GSD Core is a **meta-prompting framework**, not software that runs your project. Its entire substance is:

- **71 slash commands** (`commands/gsd/*.md`) — thin prompt wrappers
- **88 workflow orchestrators** (`gsd-core/workflows/*.md`) — long markdown "programs" the main agent reads and executes step by step
- **35 subagent definitions** (`agents/gsd-*.md`) — Claude Code agent-format markdown files
- **107 reference docs** (`gsd-core/references/*.md`) — lazily-read knowledge
- **~36 templates** (`gsd-core/templates/`) — planning artifact scaffolds
- **A Node CLI, `gsd-tools.cjs`** (`gsd-core/bin/`) — the only real *code*; it parses/updates `.planning/` state (ROADMAP.md, STATE.md, phases), never touches the LLM
- **Hooks** (`hooks/`) — Claude Code settings.json hook scripts (statusline, context monitor, guards)

The design thesis (docs/explanation/context-engineering.md, multi-agent-orchestration.md): **context rot is the enemy**; keep the main session thin by doing all heavy work in fresh-context subagents, and persist everything to human-readable markdown in `.planning/` so state survives `/clear`, restarts, and sessions.

The five-step loop per phase: **Discuss → (UI design) → Plan → Execute → Verify → Ship**.

**Critically for this analysis: GSD Core already has an official pi port — but it is CLI-tools-only.** `--pi` installs a single extension (`~/.pi/agent/extensions/gsd.js`, from `pi/gsd.cjs`) that registers a `/gsd` command + `gsd_invoke` tool dispatching to `gsd-tools.cjs` subprocesses. **None of the workflows, agents, or skills are installed for pi** — the capability descriptor (`capabilities/pi/capability.json`) declares `pluginOnlyInstall: true`, `installSurface: "profile-marker-only"`, no skills/commands/agents layout. So in pi you get the state-management CLI but **not the phase loop itself**. That is exactly the gap a pi-native build should fill.

---

## 2. Architecture map

### 2.1 Where the prompts live

| Layer | Location | Count | Format |
|---|---|---|---|
| Slash commands | `commands/gsd/*.md` | 71 | YAML frontmatter (`name: gsd:plan-phase`, `description`, `allowed-tools`, `effort`, `requires`) + short prompt body that `@`-imports a workflow |
| Skills | `skills/gsd-*/SKILL.md` | 71 | 1:1 mirror of commands for skill-based runtimes (Codex, Cursor, Copilot, etc.) |
| Workflows | `gsd-core/workflows/*.md` (+ `workflows/<name>/modes/`, `/steps/`, `/templates/` subdirs) | 88 | The real orchestrator prompts — XML-ish tagged sections (`<purpose>`, `<step name="...">`), loaded verbatim into context on command invocation |
| Subagents | `agents/gsd-*.md` | 35 | Claude Code agent format: frontmatter `name`, `description`, `tools` (tool allow-list), `color` |
| References | `gsd-core/references/*.md` | 107 | Shared knowledge read lazily via `@~/.claude/gsd-core/references/...` imports |
| Templates | `gsd-core/templates/` (+ `codebase/`, `research-project/`) | ~36 | Markdown scaffolds for every planning artifact |
| Contexts | `gsd-core/contexts/` (`dev.md`, `research.md`, `review.md`) | 3 | Context presets |
| Hooks | `hooks/*.js`, `hooks/*.sh` (+ `hooks/lib/`) | ~21 | Node/shell hook scripts for Claude-Code-style hook buses |
| CLI | `gsd-core/bin/gsd-tools.cjs` + `bin/lib/*.cjs` (~40 modules) | — | Pure state engine: parses ROADMAP/STATE, scaffolds phases, resolves models, commits docs |
| Capabilities | `capabilities/<runtime>/capability.json` (+ feature capabilities like `research`, `ui`, `tdd`) | ~50 | Declarative per-runtime install descriptors |
| pi adapter | `pi/gsd.cjs` | 1 | pi ExtensionAPI extension (the only pi-specific code) |
| Plugin manifest | `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | — | Claude Code plugin marketplace packaging |

### 2.2 The three-layer indirection (key to understanding GSD)

```
/gsd:plan-phase 3            ← user types this (commands/gsd/plan-phase.md, ~120 lines)
   ↓ @-imports
workflows/plan-phase.md      ← the actual orchestrator prompt (1,621 lines) — read verbatim
   ↓ spawns via Agent() tool
agents/gsd-phase-researcher.md, gsd-planner.md, gsd-plan-checker.md
   ↓ each agent calls
gsd-tools.cjs (Bash: `gsd_run query init.plan-phase 3`)  ← deterministic state I/O
```

Commands are disposable routing shims; workflows are the product; agents are fresh-context workers; gsd-tools.cjs is deterministic glue. Everything the orchestrator "knows" comes from JSON emitted by `gsd-tools query init.*` at step 1 — the model never hand-parses state files (except when the CLI is missing).

### 2.3 How install works (`bin/install.js`, ~10,700 lines)

- `npx @opengsd/gsd-core@latest` → interactive runtime picker; flags `--claude|--opencode|--codex|--copilot|--cursor|--windsurf|--kimi|--kilo|--antigravity|--qwen|--trae|--cline|--augment|--hermes|--codebuddy|--pi` × `--global|--local`.
- For each runtime the installer: copies commands/skills/agents/workflows/references/templates, **rewrites tool names and paths per runtime** (e.g. Claude `Bash` → Copilot `execute`; `~/.claude/` → `~/.codex/`; Antigravity hook event `PostToolUse` → `AfterTool`), registers hooks in the runtime's settings file, writes a `gsd-file-manifest.json` for clean uninstall, and stages backups of user-modified files (`gsd-local-patches/`).
- Workflows are written in **Claude Code's native dialect** and transformed at install time (ARCHITECTURE.md §Runtime Abstraction: "Workflows and agents are written in Claude Code's native format and transformed during deployment").
- Runtime contract matrix lives in `docs/ARCHITECTURE.md` §Runtime Install Contract Matrix and `docs/reference/host-integration-capability-matrix.md`.

### 2.4 What gets written into a user project

Installation writes nothing into the project. The **project** gets a `.planning/` directory created lazily by the first GSD command run there (`/gsd-new-project` or `/gsd-onboard`), containing PROJECT.md, REQUIREMENTS.md, ROADMAP.md, STATE.md, config.json, and `phases/`. Optionally a `.claude/CLAUDE.md` bootstrap (template `templates/claude-md.md`, path configurable via `claude_md_path`). Everything else (commands/agents/engine) lives in the runtime's config dir (e.g. `~/.claude/` or `./.claude/`).

For pi specifically: `--pi --global` writes `~/.pi/agent/extensions/gsd.js` + the `gsd-core/` engine payload + a `gsd-hooks/` bundle (named `gsd-hooks`, not `hooks`, because pi reserves `hooks/` as a deprecated extension dir and warns on startup — issue #3023). **No skills/, commands/, or agents/ are installed for pi** (`hostBehaviors.pluginOnlyInstall: true` in `capabilities/pi/capability.json`).

---

## 3. Workflow mechanics — the phase loop

Docs: `docs/explanation/the-phase-loop.md` (excellent short read), `docs/how-to/*.md`.

```
Discuss ──► (UI design) ──► Plan ──► Execute ──► Verify ──► Ship ─┐
   ▲                                                              │
   └──────────────────── next phase ◄─────────────────────────────┘
```

### 3.1 Which commands/agents drive each phase

| Step | Command | Workflow | Agents spawned | Output artifact |
|---|---|---|---|---|
| Project setup (greenfield) | `/gsd-new-project` | `workflows/new-project.md` (1,411 lines) | 4× `gsd-project-researcher` parallel (stack/features/architecture/pitfalls) → `gsd-research-synthesizer` → `gsd-roadmapper` | `.planning/` root docs: PROJECT, REQUIREMENTS, ROADMAP, STATE |
| Onboarding (brownfield) | `/gsd-onboard` | `workflows/onboard.md` (thin router) → `map-codebase` | 4× `gsd-codebase-mapper` parallel (tech/arch/quality/concerns) | `.planning/codebase/{STACK,ARCHITECTURE,STRUCTURE,CONVENTIONS,TESTING,INTEGRATIONS,CONCERNS}.md` + `onboarding/SUMMARY.md` |
| Discuss | `/gsd-discuss-phase N` | `workflows/discuss-phase.md` (519 lines + `modes/` subdir: default/power/all/auto/chain/text/batch/analyze/advisor) | optionally `gsd-advisor-researcher`, `gsd-assumptions-analyzer` | `phases/NN-slug/NN-CONTEXT.md` (locked decisions `D-01...`, deferred ideas) + `NN-DISCUSSION-LOG.md` |
| UI design (optional) | `/gsd-ui-phase N` | `workflows/ui-phase.md` | `gsd-ui-researcher` → `gsd-ui-checker` (revision loop ≤3) | `NN-UI-SPEC.md` |
| Plan | `/gsd-plan-phase N` | `workflows/plan-phase.md` (1,621 lines) | `gsd-phase-researcher` → (optional `gsd-pattern-mapper`) → `gsd-planner` → `gsd-plan-checker` (verify loop ≤3) | `NN-RESEARCH.md`, then `NN-YY-PLAN.md` per plan (wave/depends_on precomputed) |
| Execute | `/gsd-execute-phase N` | `workflows/execute-phase.md` (1,545 lines) | `gsd-executor` per plan (parallel per wave) → `gsd-verifier` at end | code + atomic commits + `NN-YY-SUMMARY.md` per plan + `NN-VERIFICATION.md` |
| Verify (UAT) | `/gsd-verify-work` | `workflows/verify-work.md` (934 lines) | mainly orchestrator-driven; gap closure respawns `gsd-planner` + `gsd-plan-checker` | `NN-UAT.md`; fix plans if gaps |
| Ship | `/gsd-ship` | `workflows/ship.md` (610 lines) | optional ship-time capability agents | PR created, phase archived, STATE/ROADMAP updated |
| Smart router | `/gsd-next` | `workflows/smart-entry.md` | none | reads `gsd-tools smart-entry --json`, presents menu, dispatches one command |
| Status | `/gsd-progress` | `workflows/progress.md` | none | dashboard of ROADMAP/STATE |
| Lighter paths | `/gsd-quick`, `/gsd-fast` | `workflows/quick.md`, `fast.md` | optional researcher | `.planning/quick/YYMMDD-slug/{PLAN,SUMMARY}.md` — the loop *below* the loop's threshold |
| Milestone close | `/gsd-complete-milestone` | `workflows/complete-milestone.md` (940 lines) | `gsd-integration-checker` etc. | MILESTONES.md archive, retrospective |

### 3.2 State transitions

There is no state machine in code. State = files:

- **ROADMAP.md** is the source of truth for phase list + status (`- [ ]`/`- [x]`, `### Phase N:` headers with Goal/Depends on/Requirements/Success Criteria/Plans). Parsed by `gsd-core/bin/lib/roadmap-parser.cjs`.
- **STATE.md** (`.planning/STATE.md`) is the living pointer: YAML frontmatter (`status`, `active_phase`, `next_action`, `next_phases`, `progress{}`) + markdown body. Written only through `gsd-tools state update/patch/advance-plan` with file locking (`STATE.md.lock`, O_EXCL, stale detection) because parallel executors race. Frontmatter is re-derived from body on every write with per-field preservation policies (ADR-3408).
- **Phase directory existence/status** is itself state: `roadmap.analyze` returns the next phase by `disk_status` (`no_directory | empty | discussed | researched | planned | ...`) — i.e., the presence of `NN-CONTEXT.md` / `NN-RESEARCH.md` / `NN-*-PLAN.md` / `NN-*-SUMMARY.md` files marks loop position. This "filesystem as state machine" is the cleanest idea in GSD.
- Status values in STATE.md flow `initializing → discussing → planning → executing → verifying → shipping → ...` (normalized by `state.cjs`); `next_action` always names the next command to run, which is what `/gsd-next` and the resume flows consume.

### 3.3 The orchestrator pattern inside a workflow

Every workflow follows the same skeleton (see `workflows/discuss-phase.md`, `plan-phase.md`):

1. `<step name="initialize">` — resolve the `gsd-tools.cjs` binary via a long shell shim (probes local `.gsd-core/`, `.claude/gsd-core/`, then every runtime's global dir), run `gsd_run query init.<workflow> <args>` → JSON context blob (project info, config, state, phase paths, resolved models, flags).
2. Parse/validate arguments (per `references/phase-argument-parsing.md`).
3. Gates (config-conditional skips, closed-phase gate, blocking-antipattern checks).
4. Spawn subagent(s): `Agent(subagent_type="gsd-planner", prompt=..., model="{planner_model}")` — literal Claude Code Task-tool syntax in the workflow text. Includes "ORCHESTRATOR RULE": after spawning, do nothing until the result returns.
5. Match the agent's completion sentinel (`## PLANNING COMPLETE`, `## RESEARCH BLOCKED`, ...) or check the artifact on disk (agent-contracts.md defines three kinds: `sentinel-match`, `artifact+query`, `structured-return`).
6. Update state via gsd-tools, update ROADMAP/STATE, print the branded "GSD ►" banner, offer next command (`references/offer-next.md`).

Wave execution (`execute-phase.md`): plans grouped by precomputed `wave:` frontmatter; all wave-N executors spawned in parallel (Claude Code `run_in_background=true`), merged, tests run once per wave, then wave N+1. Executors commit with `--no-verify`; the orchestrator runs pre-commit hooks once per wave to avoid lock contention.

---

## 4. `.planning/` folder anatomy

Authoritative reference: `docs/reference/planning-artifacts.md`. Full layout:

```
.planning/
├── PROJECT.md              # project identity, constraints, decisions, evolution rules
├── REQUIREMENTS.md         # numbered acceptance criteria (AUTH-01...), scoped v1/v2/out-of-scope
├── ROADMAP.md              # milestones + phases, goals, req IDs, success criteria, plan checklist
├── STATE.md                # living position tracker (frontmatter + body, <100 lines)
├── config.json             # workflow config (toggles, models, gates — see §6)
├── MILESTONES.md           # completed milestone archive
├── research/               # greenfield research (SUMMARY, STACK, FEATURES, ARCHITECTURE, PITFALLS)
├── codebase/               # brownfield map (STACK, ARCHITECTURE, STRUCTURE, CONVENTIONS,
│                           #   TESTING, INTEGRATIONS, CONCERNS) — YAML frontmatter carries
│                           #   last_mapped_commit for the post-execute drift gate
├── onboarding/SUMMARY.md   # onboarding index + next recommended command
├── phases/
│   └── NN-slug/            # ONE DIRECTORY PER PHASE  ← the part the user loves
│       ├── NN-CONTEXT.md        # discuss output: <domain>, <decisions> D-01…, <specifics>,
│       │                        #   <canonical_refs>, <code_context>, <deferred>
│       ├── NN-DISCUSSION-LOG.md # human-readable audit trail
│       ├── NN-RESEARCH.md       # phase research, confidence-tagged ([VERIFIED]/[CITED]/[ASSUMED])
│       ├── NN-UI-SPEC.md        # optional UI design contract
│       ├── NN-YY-PLAN.md        # executable plan(s) — see below
│       ├── NN-YY-SUMMARY.md     # per-plan completion summary — see below
│       ├── NN-VERIFICATION.md   # post-execution verification report
│       ├── NN-VALIDATION.md     # test coverage mapping
│       └── NN-UAT.md            # user acceptance test results
├── quick/                  # quick tasks (YYMMDD-slug/{PLAN,SUMMARY}.md)
├── todos/{pending,completed}/   # captured todos (one md file each)
├── seeds/                  # forward-looking ideas w/ trigger conditions (SEED-NNN-slug.md)
├── threads/                # persistent context threads
├── debug/                  # debug sessions + knowledge-base.md
└── continue-here.md        # pause-work handoff
```

(This matches the user's LAND.E `.planning/` example — GSD's native layout; phase dirs with per-artifact files.)

### 4.1 How code-change snippets with file paths get recorded

The **PLAN.md template** (`gsd-core/templates/phase-prompt.md`, the file that defines the format) is the mechanism. Each plan carries:

- **Frontmatter**: `phase, plan, type, wave, depends_on[], files_modified[], files_deleted[], autonomous, requirements[], must_haves{truths,artifacts,key_links}`.
- **`<objective>`** — what/why/output.
- **`<context>`** — explicit `@path` imports (PROJECT/ROADMAP/STATE + only the genuinely-needed prior SUMMARYs + relevant source files). The template explicitly warns against "reflexive chaining" of prior summaries.
- **`<tasks>`** — each task:
  ```xml
  <task type="auto">
    <name>Task 1: Action-oriented name</name>
    <files>path/to/file.ext, another/file.ext</files>
    <read_first>path/to/reference.ext</read_first>
    <action>Specific implementation — concrete values, exact identifiers, why</action>
    <verify>Command or check to prove it worked</verify>
    <acceptance_criteria>- grep-verifiable condition</acceptance_criteria>
  </task>
  ```
  plus `checkpoint:decision` / `checkpoint:human-verify` task types with `<resume-signal>`.
- **`<verification>`** / **`<success_criteria>`** sections.

So "code snippets + file paths to change" = **task blocks inside PLAN.md with `<files>` + `<action>` containing the concrete change**, sized 2–3 tasks per plan, ~50% context usage max.

### 4.2 The phase-completion summary

Template `gsd-core/templates/summary-standard.md` (granularity-aware variants: `summary-minimal.md`, `summary.md`, `summary-complex.md`, selected by `gsd-tools template fill`): YAML frontmatter with `phase, plan, subsystem, tags, provides[], affects[], actuals{tokens,tasks,commits}, tech-stack{added,patterns}, key-files{created,modified}, key-decisions[], duration, completed, status(complete|halted)` then a body:

```markdown
# Phase [X]: [Name] Summary
**[Substantive one-liner]**
## Performance          (duration / tasks / files)
## Accomplishments      (key outcomes)
## Task Commits         (per-task commit hashes)
## Files Created/Modified  (`path` — what it does)
## Decisions & Deviations
## Next Phase Readiness
```

At phase level, ship/complete write `VERIFICATION.md`, update ROADMAP checkboxes and STATE progress; `milestone-summary.md` template covers milestone close.

---

## 5. Todo → phase flow

Chain of commands (all thin wrappers over workflows):

1. **Capture**: `/gsd-capture "Add auth token refresh"` (`commands/gsd/capture.md`) — a mode router:
   - no flag → `workflows/add-todo.md` → structured todo file in `.planning/todos/pending/`
   - `--note` → timestamped note; `--backlog` → `workflows/add-backlog.md`; `--seed` → `workflows/plant-seed.md`; `--list` → `workflows/check-todos.md`; `--list-seeds` → `list-seeds.md`
2. **add-todo.md** — extracts title/problem/solution/files from the conversation (or takes them as arguments), infers an `area` (api/ui/auth/database/testing/docs/tooling) from file-path patterns, infers a **suggested** severity (blocker/major/minor/cosmetic) from the user's wording and *confirms* it before writing; writes the todo file; updates STATE todo count.
3. **Review/triage**: `/gsd-capture --list` → `workflows/check-todos.md` — lists pending todos (title, area, age), user picks one, loads its full context, then **checks ROADMAP for phase overlap** (area match or file-scope match) and offers actions:
   - todo maps to a roadmap phase → "Work on it now" / "Add to phase plan" / "Brainstorm" / "Put it back"
   - no match → same list but with **"Create a phase" → `/gsd-add-phase [description from todo]`**
   - executing "Work on it now" = `mv` the file from `pending/` to `completed/`, update STATE, git-commit the move via `gsd_run query commit`
4. **Become a phase**: `/gsd-add-phase` (`workflows/add-phase.md`) — registers a new `### Phase N` in ROADMAP.md, creates the phase directory, updates STATE.
5. **Backlog alternative**: `/gsd-capture --backlog` → `add-backlog.md` — parks the idea as a **999.x pseudo-phase** in a `## Backlog` section of ROADMAP.md (`gsd_run query phase.next-decimal 999` → 999.1, 999.2…), creates its phase dir immediately (so discuss/plan work on it), promotion to the active milestone via `/gsd-review-backlog` (`workflows/review-backlog.md`).
6. **Seeds alternative**: `plant-seed.md` — forward-looking ideas with trigger conditions in `.planning/seeds/SEED-NNN-slug.md`.

So todos → phases is *deliberately manual/interactive*: the human confirms each promotion; GSD never auto-promotes a todo into the roadmap.

---

## 6. Research & UI phase toggles

Both are booleans in `.planning/config.json` under `workflow` (template `gsd-core/templates/config.json`; full schema in `docs/CONFIGURATION.md`). GSD's convention: **absent = enabled**; you opt *out*.

| Key | Default | Effect |
|---|---|---|
| `workflow.research` | `true` | Gates the `gsd-phase-researcher` spawn in plan-phase. When false (or `--skip-research` flag), planning proceeds without RESEARCH.md. plan-phase also supports `--research` (force re-research) and `--research-phase N` (research-only mode, no planner — replaced a separate command, #3042). |
| `workflow.ui_phase` | `true` | Gates UI-SPEC *generation* — whether `/gsd-ui-phase` runs and whether plan-phase auto-spawns the UI step hook for detected frontend phases. |
| `workflow.ui_safety_gate` | `true` | Separate key gating the planning *block* (plan-phase refuses to plan a frontend phase without UI-SPEC unless `--skip-ui`). Split from `ui_phase` so `{ui_phase:true, ui_safety_gate:false}` = generate but don't block. |
| `workflow.plan_check` | `true` | plan-checker verification loop on/off. |
| `workflow.verifier` | `true` | post-execution verifier on/off. |
| plus | | `nyquist_validation`, `security_enforcement`, `pattern_mapper`, `discuss_mode`, `research_before_questions`, `auto_advance`, `cross_ai_execution`, parallelization block (`max_concurrent_agents: 3`, `min_plans_for_parallel: 2`), gates block (per-step confirmations), `granularity` (coarse/standard/fine → phase count), model blocks. |

Mechanics: every workflow reads these at init (`gsd_run query config-get workflow.research` or from the init JSON) and the workflow text contains explicit conditional branches ("**Skip if:** `--skip-research` flag or `workflow.research` is false"). Per-invocation flags override config. A `FileChanged` hook on `config.json` injects an `additionalContext` summary into a running session so toggles take effect live.

---

## 7. Subagent architecture — and what is Claude Code-specific

### 7.1 The roster (35 agents, `agents/gsd-*.md`)

| Category | Agents | Parallelism |
|---|---|---|
| Researchers | `gsd-project-researcher` (4 parallel probes: stack/features/architecture/pitfalls), `gsd-phase-researcher`, `gsd-ui-researcher`, `gsd-advisor-researcher`, `gsd-domain-researcher`, `gsd-ai-researcher` | 4-way parallel at project start |
| Synthesizers | `gsd-research-synthesizer` | sequential after researchers |
| Planners | `gsd-planner` (+ modular refs `planner-gap-closure/-reviews/-revision.md`, `planner-chunked.md`, `planner-mvp-mode.md`), `gsd-roadmapper` | sequential |
| Checkers | `gsd-plan-checker`, `gsd-ui-checker`, `gsd-integration-checker`, `gsd-nyquist-auditor` | verify loops ≤3 iterations |
| Executors | `gsd-executor` | parallel per wave |
| Verifiers | `gsd-verifier` | sequential post-execution |
| Mappers | `gsd-codebase-mapper` | 4 parallel probes (tech/arch/quality/concerns) |
| Debug | `gsd-debugger`, `gsd-debug-session-manager` | sequential |
| Review/fix | `gsd-code-reviewer`, `gsd-code-fixer` | sequential |
| Auditors | `gsd-ui-auditor`, `gsd-security-auditor`, `gsd-eval-auditor`, `gsd-dom-verifier` | sequential |
| Docs | `gsd-doc-writer`, `gsd-doc-verifier`, `gsd-doc-classifier`, `gsd-doc-synthesizer` | writer→verifier |
| Misc | `gsd-pattern-mapper`, `gsd-framework-selector`, `gsd-user-profiler`, `gsd-assumptions-analyzer`, `gsd-intel-updater`, `gsd-mempalace-curator`, `gsd-eval-planner` | — |

Agent file anatomy (e.g. `agents/gsd-executor.md`): Claude Code agent frontmatter (`name`, `description`, `tools:` allow-list like `Read, Write, Edit, Bash, Grep, Glob, Skill, mcp__context7__*`, `color`), then `<role>` (with lazy `@`-imports of references), `<documentation_lookup>` (Context7 MCP with `ctx7` CLI fallback — noting *custom subagents can't see project-scoped .mcp.json servers*), `<project_context>` (read CLAUDE.md, self-load skills), `<execution_flow>` with named steps calling `gsd_run ...`, deviation rules (auto-fix scope, git-stash prohibition), completion sentinels (`## PLAN COMPLETE` / `## CHECKPOINT REACHED`), and the SUMMARY.md output contract.

**Dispatch**: orchestrator workflows literally instruct the model to call the Claude Code **Task/Agent tool**: `Agent(subagent_type="gsd-planner", prompt="...", model="{planner_model}")`, with `run_in_background=true` for parallel waves, and a follow-up rule to wait idle until results return. Completion detection per `gsd-core/references/agent-contracts.md`: ALL-CAPS H2 sentinels (`## RESEARCH COMPLETE`), artifact-on-disk checks (`artifact+query`), or inline structured returns. Model tiers resolved per agent via `gsd-tools resolve-model` (opus/sonnet/haiku/inherit; profiles in `references/model-profiles.md`).

**Research subagents specifically** (the user's pain point): `gsd-phase-researcher` is a WebSearch/WebFetch/MCP-heavy agent (tools list includes `WebSearch, WebFetch, mcp__context7__*, mcp__firecrawl__*, mcp__exa__*, mcp__tavily__*, ...`) with an elaborate claim-provenance discipline (`[VERIFIED]`/`[CITED]`/`[ASSUMED]` tagging, package-legitimacy gates, absent-evidence rules) and an L2-hybrid research store (`gsd-tools query research-plan | research-store`, cache in `~/.gsd/research-cache` + `.planning/research/.cache`). All of that assumes Claude Code's tool surface and MCP config inheritance — in pi none of those tool names exist, which is why the port struggles.

### 7.2 Port-hazard inventory (Claude Code-specific vs portable)

| Mechanism | Claude Code-specific? | Notes for pi |
|---|---|---|
| **Task/Agent tool with `subagent_type`** | **Yes — the big one.** Workflows hard-code `Agent(subagent_type="gsd-planner", ...)` | pi's equivalent is its own `subagent` tool + agent definitions in `.pi/agents/` / `~/.pi/agent/agents/`. GSD's own capability matrix records pi dispatch as `undocumented`/`maxDepth: 0` — authored without live doc access, and never revisited. A pi port must re-express every spawn as the pi subagent tool shape. |
| **Agent `.md` format** (frontmatter `name/description/tools/color`) | Yes (Claude format; installer converts per runtime) | pi agents are also markdown files in `.pi/agents/` — close but different frontmatter conventions; mechanical conversion. |
| **`@`-path imports** (`@~/.claude/gsd-core/workflows/...`, `@.planning/PROJECT.md`) | Yes — Claude Code prompt syntax | In pi, workflows must *instruct* `Read <path>` instead. The installer already rewrites `~/.claude/` per runtime, so path rewriting is a solved pattern. |
| **Slash commands** (`commands/gsd/*.md`, `name: gsd:plan-phase`, `$ARGUMENTS`, `argument-hint`, `allowed-tools`, `effort`, `requires`) | Yes (Claude custom-command format) | pi: skills in `.agents/skills/` or `.pi/skills/` auto-discovered; or `registerCommand` from an extension. `$ARGUMENTS` has a direct pi equivalent concept. |
| **`AskUserQuestion` tool** (structured option menus) | Yes (Claude Code tool) | Every interactive workflow branches on it; GSD already ships a `--text` mode fallback (plain numbered lists) for runtimes without it — reuse that pattern (it's how pi must do it anyway, or via extension UI). |
| **Hooks bus** (`settings.json` `PreToolUse/PostToolUse/SessionStart/statusLine`) | Yes | pi: no settings-file hook surface (`hooksSurface: none` in GSD's own descriptor); pi equivalent is `pi.on(event, handler)` in an extension — GSD's `pi/gsd.cjs` already bridges `session_start`/`before_agent_start`/`session_before_compact`/`tool_call` to the staged hook scripts as fail-open subprocesses. |
| **statusline** (`gsd-statusline.js`) | Yes | pi has TUI/statusline extension APIs; needs a rewrite, not a reuse. |
| **`Skill` tool + skills layout** | Yes (Claude skills) | pi auto-discovers SKILL.md in `.agents/skills/` and `.pi/skills/` — direct conceptual match; GSD's `skills/` mirror converts almost 1:1. |
| **MCP tool naming** (`mcp__context7__*` etc.) | Yes | pi supports MCP servers; names differ per harness. Researchers' fallback discipline (CLI via Bash) is actually portable. |
| **`CLAUDE.md` injection** | Yes (Claude) | pi reads `AGENTS.md` — trivial rename; GSD template `templates/claude-md.md` exists. |
| **Model tiers** (`opus|sonnet|haiku|inherit`) | Partially | pi is provider-agnostic; GSD's pi adapter steers only when the user sets explicit `model_profile_overrides` (fail-open otherwise, #2460). A pi-native build should use per-agent model selection from pi config instead. |
| **`gsd-tools.cjs` CLI** | **No — fully portable** (pure Node) | Already proven: the pi extension shells out to it (`dispatchGsdCommand` in `gsd-core/bin/lib/shell-command-projection.cjs`). Deterministic markdown parsing, STATE locking, wave calc — all runtime-agnostic. |
| **`.planning/` artifacts & templates** | **No — fully portable** | Pure markdown + conventions. The crown jewels for a port. |
| **Workflow prose** (steps, gates, sentinels, wave logic) | Mostly portable | The *content* is runtime-neutral; only the spawn syntax, `@`-imports, and AskUserQuestion references need re-authoring. GSD's own "sequential fallback" (map-codebase.md has an explicit `Agent tool is NOT available` sequential path) shows the pattern. |
| **`run_in_background` agent fan-out** | Yes | pi's subagent tool supports parallel + chain modes (see pi docs) — equivalent expressiveness, different shape. |

**Net**: the *state layer* (`.planning/` + gsd-tools) and the *document templates* are 100% portable; the *orchestration layer* is Claude Code prose that needs syntactic re-authoring for pi (spawn calls → pi subagent tool; `@`-imports → Read instructions; AskUserQuestion → text menus); the *integration layer* (hooks/statusline/skills) must be rebuilt with pi primitives (extensions, skills, AGENTS.md).

---

## 8. Known weaknesses

### 8.1 Debug command design (`/gsd-debug`)

- Heavy ceremony for the common case: a debug **session file** in `.planning/debug/` with frontmatter (`status/trigger/updated`), a 6-state lifecycle (`gathering → investigating → fixing → verifying → awaiting_human_verify → resolved`), a `gsd-debug-session-manager` agent that manages a checkpoint/continuation loop around a `gsd-debugger` agent (scientific method, 13+ reference docs: `debugger-philosophy`, `debugger-sbfl`, `debugger-rca-branching`, `debugger-bug-taxonomy`, …), and a `knowledge-base.md` of resolved sessions.
- The subcommand surface (`list`, `status <slug>`, `continue <slug>`, `--diagnose`) reads like a state DB, not a workflow: you must know slugs, and "continue" re-spawns a continuation agent whose main job is re-reading the session file — pure context-relay overhead.
- This is over-engineered for "the test failed, figure out why" — which GSD's own phase loop already handles via verify-work gap closure (VERIFICATION.md → targeted fix plans, respawning planner+checker). Two parallel debugging philosophies coexist.

### 8.2 Todo command design

- Capture flow is good; the *triage* flow (`check-todos.md`) is a multi-step interactive browser with AskUserQuestion menus whose end action for un-matched todos is literally "display `/gsd-add-phase <description>` and have the **user** run it in a fresh context" — the loop breaks at the most interesting point.
- Severity confirmation adds an interruption to what should be the lowest-friction command in the system.
- Overlapping capture targets confuse: todos vs notes vs backlog (999.x phases) vs seeds vs threads vs quick tasks — six parking lots, each with its own workflow. (GSD docs acknowledge the sprawl; `capture.md` exists largely to route between them.)

### 8.3 Acknowledged runtime friction (docs/issues/changesets)

- The whole changeset archive (`.changeset/archived/*`, hundreds of entries) documents constant per-runtime breakage: skill loaders that don't recurse (#2792 namespace routers), `.cjs` vs `.js` extension discovery silently dropping the pi extension (#2470), pi's reserved `hooks/` dir warning (#3023), Codex TOML agent tables (#2406, #3566), Antigravity nested→flat skill flips (#1614), Claude nested-skill revert (#924)…
- The pi capability matrix itself was authored "without live doc-fetch access" and records pi dispatch axes as `undocumented` with a flag to "verify against a live pi host before shipping" — i.e., **GSD's pi support was written blind and never fully validated**.
- The pi port's model steering had a real bug class (#2460): built-in tier defaults assumed Anthropic model ids on a provider-agnostic host, rewriting every request to a model the active provider didn't know — now fail-open.
- Installer is ~10,700 lines; the repo's own ADRs (ADR-2346) describe dissolving the 73-case `runCommand` switch — a signal of accreted complexity.
- Workflows have grown enormous despite byte budgets (plan-phase 1,621 lines / execute-phase 1,545); the size-budget ratchet (`tests/workflow-size-budget.test.cjs`) and "progressive disclosure" splits are remediation of a real quality problem the docs admit (context rot from their own prompts).

### 8.4 What the user already felt

"GSD's research subagents don't work well in pi" — structural: the researcher agents assume Claude Code's WebSearch/WebFetch/MCP tool surface and project-scope MCP inheritance; pi has none of those tool names, and GSD never installed its agents in pi anyway. "Both frameworks are heavy on Claude Code" — GSD is Claude-first by design (all other runtimes get install-time transforms of Claude dialect); pi support is tier-2, CLI-only.

---

## 9. Secondary: gsd-pi

`00-supporting-files/harnesses/gsd-pi/` = `@opengsd/gsd-pi` v1.16.1 — **a standalone local-first coding agent CLI (`gsd`), not a pi extension.** It is the community continuation of the original glittercowboy GSD project after the maintainer vanished and the associated token rug-pulled (see its `VISION.md` for the candid history); gsd-core (analyzed above) is the prompt-framework continuation of the same lineage.

What it actually is:

- **A fork/vendoring of the pi coding agent itself**: pnpm workspace with `packages/pi-coding-agent`, `pi-tui`, `pi-ai`, `pi-agent-core`, `packages/contracts`, `packages/daemon`, `packages/db`, `packages/mcp-server` — i.e., they took pi's engine (the same `@earendil-works/pi-coding-agent` this cookbook's pi runs on, or a close fork) and built GSD *into* it as a first-party TypeScript codebase, not prompts.
- **GSD implemented in code**: `src/resources/extensions/gsd/` is enormous (~500 TS files): a real `workflow-engine.ts`, `auto-dispatch/auto-orchestrator` (auto-mode plans→implements→verifies→advances), a **SQLite-backed state layer** (`db-*-schema.ts`) with markdown *projections*, git worktree automation (`auto-worktree-*.ts`), verification gates with evidence, guided flows, doctor, extension SDK, web UI (`gsd --web`), VS Code extension.
- **Concept drift from GSD core**: milestones → **slices** → tasks (not phases → plans); state lives in `.gsd/` with a database + FTS memory, not `.planning/` markdown. Prompts survive as `src/resources/extensions/gsd/prompts/*.md` (discuss-phase, execute-phase, plan-milestone, plan-slice… — recognizable GSD workflows) plus a `gsd-orchestrator/` skill with workflows like `build-from-spec.md`.
- **Relevance to "GSD natively in a pi-like harness"**: it answers the question by *being* the harness. It proves the pi engine can host the full GSD loop in-process (including subagent orchestration — `planning-subagent-registry.ts`, `parallel-orchestrator.ts`). But it is a whole separate product: heavy (SQLite, daemon, worktrees, web UI), different planning vocabulary, different state layout — not something to install *inside* the user's pi, and not aligned with the user's `.planning`-style, markdown-first preference. Worth mining for ideas (auto-mode supervision, worktree isolation, evidence-based verification), not for direct reuse.

---

## 10. What to steal for a pi-native build

Mapping each thing the user likes → the GSD mechanism that implements it → a pi-native reimplementation using pi primitives (skills in `.agents/skills/`/`.pi/skills/` auto-discovered; custom subagents in `.pi/agents/` and `~/.pi/agent/agents/`; AGENTS.md; extensions API).

| User likes | GSD mechanism (steal this) | pi-native reimplementation |
|---|---|---|
| **Core loop: plan, discuss, research, execute, review** | `workflows/{discuss-phase,plan-phase,execute-phase,verify-work,ship}.md` — thin orchestrator + fresh-context subagents + artifact handoffs (CONTEXT→RESEARCH→PLAN→SUMMARY→VERIFICATION) | Author 5 skills in `.agents/skills/gsd/` (or top-level `gsd-*`): each SKILL.md is the orchestrator prompt. Spawn workers with pi's `subagent` tool. Keep GSD's key move: the orchestrator skill only routes; heavy work always runs in a subagent with a fresh window. |
| **The artifact chain as state machine** | Filesystem-as-state: phase dir file presence marks loop position; ROADMAP checkboxes + STATE.md frontmatter (`next_action`, `progress`) | Copy `.planning/` layout verbatim (it's what LAND.E uses). Optionally replace gsd-tools.cjs with a small pi extension tool (`planning_state` registerTool) or even keep shelling to gsd-tools.cjs — it's pure Node and already pi-proven. |
| **Codebase mapping/onboarding** | `/gsd-onboard` + `workflows/map-codebase.md`: 4 parallel `gsd-codebase-mapper` probes writing `templates/codebase/*.md` (stack/architecture/structure/conventions/testing/integrations/concerns) with "Where to add new code" sections + `last_mapped_commit` drift gate | One skill `map-codebase` + one subagent `.pi/agents/codebase-mapper.md`. Port the **templates** (they're the value); use pi `subagent` parallel mode (4 tasks). A pi extension can implement the drift check (`git diff --name-only last_mapped_commit..HEAD` heuristic). |
| **`.planning` phase-folder documentation style** | `phases/NN-slug/NN-CONTEXT.md / NN-RESEARCH.md / NN-YY-PLAN.md / NN-YY-SUMMARY.md` + `templates/phase-prompt.md` (task blocks with `<files>`, `<action>`, `<verify>`, `<acceptance_criteria>`, `must_haves`) and `templates/summary-*.md` | Steal the templates nearly unchanged — they're pure markdown. Put them in the skill folder (per AGENTS.md rule: scripts/templates stay inside the skill's folder) and have the planner subagent fill them. |
| **Summary written when done** | Executor writes `NN-YY-SUMMARY.md` (frontmatter: provides/key-files/key-decisions/actuals + body: accomplishments, task commits, files, deviations); ship updates ROADMAP/STATE | Make "write SUMMARY.md" a hard requirement in the executor agent prompt + checklist item; the verify step reads summaries to build VERIFICATION.md. |
| **Todos → phase creation** | `/gsd-capture` → `.planning/todos/pending/` → `check-todos.md` offers "Create a phase" → `/gsd-add-phase` updates ROADMAP + mkdir; 999.x backlog parking lot for unscheduled ideas | Skills: `capture` (append todo md; infer area/severity but **don't confirm interactively** — just write and mention), `todos` (list + one-shot promote action that directly edits ROADMAP and scaffolds the phase dir instead of telling the user to run another command). Skip GSD's six-parking-lot sprawl: todos + backlog only. |
| **Research toggle** | `workflow.research` config bool + `--skip-research/--research/--research-phase N` flags; "absent = enabled" convention | Read a `.planning/config.json` (keep the same key names!) in the skill's init step; skills branch on it. Same for per-run flags in `$ARGUMENTS`. |
| **UI phase toggle** | `workflow.ui_phase` (generation) vs `workflow.ui_safety_gate` (blocking) — a well-judged split | Two config keys with the same semantics; the plan skill skips the UI-SPEC step and the safety gate accordingly. |
| **Fresh-context execution (waves)** | `wave:`/`depends_on:` precomputed in PLAN.md frontmatter; executor-per-plan; STATE.md lock for parallel writers; per-wave test runs | pi's subagent tool has parallel mode — pass N executor tasks in one call. Keep GSD's insight: **dependency grouping is computed at plan time**, not execution time. |
| **Verification with teeth** | `gsd-verifier` reads goal + CONTEXT decisions + plans + summaries → VERIFICATION.md; requirement coverage (REQ-IDs) + decision coverage gates; gaps → targeted fix plans (planner respawn) | A `verifier` subagent + a `review`/`verify` skill. Keep the two coverage checks (requirements traceability + decisions-implemented) — cheap and high-value. |
| **Completion sentinels** | `agent-contracts.md`: `## RESEARCH COMPLETE` etc. + `artifact+query`/`structured-return` kinds | Keep exactly — subagent final messages end with a sentinel H2 the orchestrator skill matches. Runtime-free convention. |
| **Smart next-step router** | `/gsd-next` → `gsd-tools smart-entry --json` → situation menu → dispatch one command | Skill `next`: bash-read STATE.md frontmatter (`next_action`) + phase dir contents → suggest the next skill invocation. Trivial without any CLI. |
| **CLAUDE.md bootstrap** | `templates/claude-md.md` written at project setup | Write/extend the project's `AGENTS.md` (pi reads it natively). |
| **Model tiers per role** | `model_profile` + per-agent `model_overrides` + `resolve-model` | pi subagents take a model arg per dispatch; encode a tiny tier map (planner/verifier = strong model, executor = default, mapper = cheap) in the skill folder. |
| **What NOT to steal** | Hooks/statusline apparatus; 71-command surface; AskUserQuestion menus; MCP-entangled researcher tool lists; debug session system; six capture variants; the 10k-line installer | pi equivalents already exist (extensions for events, TUI); text-mode interaction is pi-native anyway. Keep the port to ~6 skills + ~4 subagents. |

### Suggested minimal pi-native kit

**Skills** (`.agents/skills/`, auto-discovered): `plan` (discuss+research+plan, with toggles), `execute` (waves via subagent parallel), `review` (verify + gaps), `ship` (archive + summary), `capture` (todo/backlog), `onboard` (codebase map). Optionally `next`.

**Subagents** (`.pi/agents/`): `researcher` (WebSearch via the harness's own tools, provenance tags), `planner` (fills PLAN.md template), `executor` (one plan → commits + SUMMARY.md), `verifier` (coverage checks → VERIFICATION.md), `mapper` (codebase probes).

**State**: `.planning/` markdown exactly per GSD templates (LAND.E-compatible); STATE.md frontmatter as the only machine-read surface; no DB, no CLI dependency if you skip gsd-tools (the orchestrator can read/write markdown directly — GSD's CLI exists to *deterministically* parse ROADMAP/STATE, which a small extension tool can also do if determinism matters).

**Extension (optional)**: one `.pi`/extension or scripts inside the skill folder for (a) STATE.md safe updates under parallel executors (lockfile), (b) codebase drift check, (c) `planning_state` tool exposing "init JSON" like `gsd-tools query init.*`.

**Toggles**: same `config.json` keys (`workflow.research`, `workflow.ui_phase`, `workflow.ui_safety_gate`, `workflow.plan_check`, `workflow.verifier`), absent = enabled.
