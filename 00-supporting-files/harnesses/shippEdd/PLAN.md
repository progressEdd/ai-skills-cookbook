# shippEdd — Design Plan

A personal, pi-native workflow harness combining gsd-core's phase-loop philosophy with mattpocock-skills' interviewing, paper-trail, and router patterns. This folder holds the design; the implementation lands in `.agents/skills/`, `.pi/agents/`, and `.planning/` of whatever repo adopts it.

**Research backing:** see [framework-analysis/](./framework-analysis/) — deep-dives on gsd-core, mattpocock-skills, and folder-placement research.

---

## What it does

Drives project work through a disciplined phase loop — discuss, research, plan, execute, verify, ship — where every heavy task (research, implementation, verification) runs in an isolated-context subagent, either streaming in the foreground or detached in the background. All state lives in readable markdown on the filesystem; the orchestrator session stays lean and never advances a phase without the user's explicit command.

## When to reach for it

- Any unit of work bigger than a one-shot prompt: features, refactors, multi-step migrations
- Brownfield repos you want mapped before touching (`bootstrap` → codebase probes)
- Work you want to kick off and walk away from (background research + execute waves)
- Projects where you want a durable paper trail: plans, summaries, and decisions per phase (LAND.E-style)

## Design laws

1. **Markdown only.** No TypeScript, no SQLite, no CLI package, no installer. Skills are SKILL.md files, subagents are .md personas, state is markdown. (This is what gsd-pi gets wrong for us: it proves the loop works on the pi engine but costs a standalone product to maintain.)
2. **Filesystem is the state machine.** File presence in `.planning/` marks loop position. `STATE.md` frontmatter (`next_action`, `progress`) is the only machine-read surface. Completion is a file fact, not a message.
3. **Orchestrators route; subagents labor.** Skills only dispatch and read artifacts. All heavy work runs in fresh-context subagents so the main session never fills with research or implementation detail.
4. **Absent = default.** Missing config key means enabled/`.planning/`. No config file exists unless a non-default choice was made.
5. **Hidden by default.** Every skill ships with `disable-model-invocation: true`. The loop only advances when the user types the command. New skills start hidden; only contextual behaviors (narrow trigger, à la `tdd`/`diagnosing-bugs`) ever become model-visible.
6. **Recommend and stop.** Nothing auto-fires the next skill. `wayfind` tells you what to type; you type it.

## Architecture & placement

Hybrid split (per the placement research — pi scans `.pi/skills/` and `.agents/skills/` for skills, `~/.pi/agent/agents/` + `.pi/agents/` for subagents; nothing else is discovered):

```
repo/
├── .agents/skills/            # REUSABLE skills (committed) — cross-tool portable
│   └── shippEdd/              #   the collection folder — one brand, six skills
│       ├── bootstrap/         #     SKILL.md + templates/ + personas/ + scripts/
│       ├── define/
│       ├── implement/         #     scripts/dispatch.sh lives here
│       ├── review/
│       ├── todo/
│       └── wayfind/           #     MAP.md flow map lives here
├── .pi/                       # PI-ONLY wiring (committed)
│   ├── agents/                #   researcher / planner / executor / verifier
│   └── planning.json          #   state_dir override + model tiers (only if non-default)
└── .planning/                 # RUNTIME state (default name; see resolution chain)
    ├── ROADMAP.md  STATE.md  REQUIREMENTS.md  config.json
    ├── phases/NN-slug/{CONTEXT,RESEARCH,PLAN,SUMMARY,VERIFICATION}.md
    ├── todos/  runs/  research/  codebase/
```

Decision rule for any new asset: *would another agent benefit from loading it?* → `.agents/skills/`. *Is it pi dialect?* → `.pi/`. *Does it change per unit of work?* → `.planning/`.

## The kit

**6 skills** (all hidden, `/skill:<name>`):

| Skill | Absorbs | Flow |
|---|---|---|
| `bootstrap` | onboard | Wizard: state dir → skeleton → toggles → model tiers → git policy → optional GitHub → brownfield: 4 codebase probes → hand off to `define` |
| `define` | — | 3-question grilling → research (background if wanted) → PLAN.md → user approves |
| `implement` | — | Background waves: one detached run per plan, wave/depends_on computed at plan time |
| `review` | ship | Background verifier (3 coverage checks: REQ-IDs, CONTEXT decisions, task verifies actually re-run) → readout → gaps become fix plans routed back through `implement` → **when green, ships in the same breath**: paper-trail + ship commits, archive to `phases/_archive/`, tick ROADMAP, advance STATE, optional PR/audit-issue via `gh` |
| `todo` | — | Zero-ceremony intake: infer slug/area/severity, one question max, one-line reply. Promote: multi-select todos → one-shot ROADMAP append + phase scaffold + CONTEXT seeding + todos→done (fixes GSD's tell-the-user-to-run-another-command break) |
| `wayfind` | — | State reader (markers are truth; diagnosis ladder: stale cleanup → failed runs → drift note) + `MAP.md` flow router; recommends and stops |

**4 subagents** (`.pi/agents/`, distilled from `.pi/gsd/agents/` which is already vendored locally):

| Agent | Context | Job |
|---|---|---|
| `researcher` | background or fg | Phase research → `RESEARCH.md`; also the 4 codebase-mapping probes (absorbs GSD's mapper) |
| `planner` | foreground | Fills the PLAN.md template; precomputes waves/depends_on |
| `executor` | background | One per plan: implements + verifies tasks, records per-task commit specs (`runs/<id>.commits.tsv`), writes `SUMMARY.md`, flips run marker. **Never runs git** — parallel executors share the working tree, so `implement`'s `replay-commits.sh` sequences commits after each wave lands |
| `verifier` | background then fg readout | Requirement + decision coverage → `VERIFICATION.md` |

**Scripts** (inside each skill's `scripts/` folder, per AGENTS.md rule 4):
- `state-dir.sh` (~15 lines, duplicated per skill for self-containment): env → `.pi/planning.json` → `.planning`
- `dispatch.sh`: `nohup pi --print --model <tier> < PROMPT > <state>/runs/<id>.log 2>&1 &` + `.running` marker (PID inside); `--status` lists runs w/ alive-PID check; collision guard + `--force`. The run flips its own marker per the canonical completion contract (quoted in define's SKILL.md, copied verbatim by implement)
- `replay-commits.sh` (implement only): replays each finished plan's `.commits.tsv` sequentially, stamps `committed <sha>` into the `.done` marker (idempotent re-entry, no double-commits); validates all paths before committing any

## Dispatch model

| Step | Mode | Why |
|---|---|---|
| discuss/grill | foreground (with you) | decisions are yours |
| research | **background** | long, read-heavy, zero interaction |
| plan + check | foreground | you approve the plan |
| execute waves | **background** | parallel detached runs, one per plan |
| verify | background + fg readout | coverage computed fresh; gaps shown to you |
| ship | foreground | gated action |

**Background mechanics** (the "don't wait, don't pollute" requirement):
- Prompt files are self-contained (role + task + template + sentinel contract) so detached runs need no parent session
- The run writes its own artifacts and flips its marker `.running → .done`; abort = kill PID in marker; status = `ls <state>/runs/`
- Main session only ever sees "dispatched `01-research` (PID 1234)" — zero tokens of research enter your context until you ask `wayfind` to read artifacts
- Model tiers per role via `--model` (researcher cheap, planner/verifier strong, executor default)

## State-dir resolution

```
1. $PLANNING_DIR env var            (per-run override, wins if set)
2. .pi/planning.json → "state_dir"  (repo-level override, committed)
3. .planning/                       (default — absent file = default)
```

`bootstrap` asks once; writes `.pi/planning.json` **only if non-default**. Toggles (`workflow.research`, `workflow.ui_phase`, `workflow.ui_safety_gate` — GSD key names, absent = enabled) live in `<state>/config.json` and relocate with the state dir. Trade-off accepted: a custom dir breaks GSD-tooling/LAND.E convention compatibility.

## `.planning/` anatomy (templates stolen near-verbatim from gsd-core)

- `ROADMAP.md` — milestone checkboxes, source of truth for what's next
- `STATE.md` — frontmatter `next_action` / `progress`; the router surface
- `phases/NN-slug/` — per phase:
  - `NN-CONTEXT.md` — decisions captured in discuss (grilling output)
  - `NN-RESEARCH.md` — background researcher output
  - `NN-YY-PLAN.md` — task blocks with `<files>` / `<action>` / `<verify>` / `<acceptance_criteria>` + wave/depends_on frontmatter (precomputed at plan time)
  - `NN-YY-SUMMARY.md` — executor-written: frontmatter `provides/key-files/key-decisions/actuals` + body (accomplishments, task commits, files, deviations, next-phase readiness)
  - `VERIFICATION.md` — coverage report (REQ-IDs + decisions)
- `todos/pending/` — capture notes; `runs/` — background markers + logs; `codebase/` — mapping probes; `research/` — cross-phase intel

## Skill specs

### `bootstrap` — once per repo, idempotent
Wizard, one question at a time, recommendation attached (grilling-style), no side effects before confirmation:
```
1. DETECT    greenfield/brownfield? git? gh?  (read, never ask what it can detect)
2. STATE DIR discovery order (read before asking):
   a. .pi/planning.json exists → "keep <dir>? [yes]"
   b. $PLANNING_DIR set → offer to persist it to .pi/planning.json (env-only is ephemeral)
   c. probe for state markers (STATE.md + ROADMAP.md) in .planning/, .gsd/, git-tracked
      candidates → "Adopt <dir>?" keep name (write config) or rename to .planning
      (adopting GSD state is safe — templates are near-verbatim ours)
   d. fresh → "Where should workflow state live? [.planning]" → write config ONLY if non-default
3. SKELETON  create tree + templates (repair, never overwrite)
4. TOGGLES   research [on]  UI phase [off]  UI safety gate [on]
5. TIERS     researcher [cheap]  planner/verifier [strong]  executor [default]
6. GIT       commit state dir or ignore? [commit — LAND.E-style paper trail]
7. GITHUB    mirror phases to issues on ship? [skip]
8. HANDOFF   brownfield → 4 codebase probes (researcher ×4 parallel) → "/skill:define"
             greenfield → "/skill:define"
```
Also writes a short `## Workflow` block into `AGENTS.md` (pi's native pointer: state dir location, "phases advance only via explicit skills"). Rerun = verify/repair skeleton, never overwrite.

### `define` — grilling, inlined
Matt's grilling primitive **inlined** (no wrapper delegation — that indirection is the #1 documented failure in his repo), with one sentence changed:
> Ask at most **3 questions per round**, highest-leverage first; unanswered ones carry over.

- Rounds over the *frontier* (prerequisite-settled questions); each question = `❓` + a `➡️ recommendation` answerable by number
- Facts are the agent's job (subagents, non-blocking); decisions are yours
- Terminate when frontier is empty + confirmation gate
- Then: optional background research → planner subagent fills PLAN.md → present for approval. UI-SPEC step included iff `ui_phase` enabled.

### `implement` — background waves
Read PLAN waves (plan-time `wave`/`depends_on` frontmatter, never recomputed) → per plan: compose self-contained PROMPT file (persona pointer to `executor.md` + task + canonical completion contract) → `dispatch.sh` → report PIDs. Parallel within a wave (planner guarantees file-disjoint), sequential across waves. Never blocks the session; markers + `committed` lines are the resume state (idempotent re-entry). After each wave lands: `replay-commits.sh` sequences the recorded commit specs — executors never run git.

### `review` — verify, then ship in the same breath
Background verifier (fresh context, run id `NN-verify`, re-verify `NN-verify<k>`) reads goal + CONTEXT decisions + REQUIREMENTS + plans + summaries + git log → `VERIFICATION.md` with three evidence-cited coverage checks (requirements, decisions, task verifies actually re-run — never trust SUMMARY claims). FAILED = `.done` with gaps (findings); BLOCKED = `.failed`. Gaps → grilling-format choice: fix plans (`NN-FX1-PLAN.md` via planner, wave = max+1, then `/skill:implement` → re-`/skill:review`), fix manually, or accept (recorded under `## Accepted gaps`, carried forward on re-verify, never re-counted). Review never implements. Ship (PASSED or all-accepted): commit state-dir changes if tracked → tick ROADMAP + advance next-up → `mv phases/NN-slug phases/_archive/NN-slug` (two commits so the move lands as a rename) → STATE.md → next phase → optional push/PR + audit issue (gh + remote + `github.mirror_issues` only) → ship receipt. The only skill allowed to touch git remotely or mutate ROADMAP history.

### `todo` — don't derail me
Mode A: append note to `<state>/todos/pending/NN-slug.md` (what/where/severity/one-line context; todo NN scans pending/ + done/ so numbers reserve forever) — infer everything, one clarifying question max, one-line reply. Mode B promote: list todos → multi-select (high severity first) → one breath: ROADMAP append (phase NN scans `phases/` + `_archive/`), scaffold from `_templates/`, seed CONTEXT with consumed todos as pre-settled rows, move todos → `done/`, never steal a live phase's focus. (Fixes GSD's `/gsd-capture` → "now run `/gsd-add-phase` yourself" loop break.)

### `wayfind` — state reader + flow map
```
1. IF state exists → readout: phase artifacts ✓/✗, run markers, → name the next skill
2. ALWAYS → MAP.md (ask-matt-style): main flow, on-ramps, standalones, phase-boundary tree
3. No state dir → "/skill:bootstrap first"
```
`MAP.md` lives inside the `wayfind` skill folder; adding a skill = edit one file. Law: recommends and stops.

## Lifecycle

```
bootstrap (once) → define ↔ review(→ships) loop, implement between → todo anytime → wayfind when lost
```

## Build order (each step independently testable) — ✅ ALL COMPLETE

1. ✅ `bootstrap` skill + `.planning/` templates + `state-dir.sh`
2. ✅ `define` skill + inlined 3-question grilling + `planner` subagent
3. ✅ `researcher` + `dispatch.sh` — first true background run (live e2e: marker self-flip, sentinel)
4. ✅ `implement` waves + `executor` + `replay-commits.sh` (live e2e: 2 tasks, 2 commits, idempotent replay)
5. ✅ `review`/ship + `verifier` (live e2e: pass + fail runs; fail correctly cited mutated file)
6. ✅ `todo`, `wayfind` + MAP.md (mechanical tests: NN-skipping, drift note, stale cleanup)

As-built deviations from the original spec: executors never run git (parallel wave siblings share the working tree — `replay-commits.sh` sequences commits and stamps `committed <sha>` into `.done` markers); verification is a third background run, not a foreground subagent; marker semantics: FAILED verify = `.done` with gaps, BLOCKED = `.failed`; every persona ends sentinel-last (details first) — normalized after a live run caught the ambiguity.

## Adoption (no package — plain folders)

Not published as a pi package (deliberate: law 1 — nothing to sync, nothing to version). shippEdd travels by folder copy, and `bootstrap` does the wiring:

1. Copy the collection folder into the target repo: `cp -r 00-supporting-files/harnesses/shippEdd/skills/shippEdd <repo>/.agents/skills/` — the six skills land as `.agents/skills/shippEdd/{bootstrap,define,implement,review,todo,wayfind}/`
2. In that repo, run `/skill:bootstrap`

A distribution snapshot lives at `shippEdd/skills/shippEdd/` (mirrors the live `.agents/skills/shippEdd/` copies in this repo — one collection folder, discovered recursively by pi). After editing any skill here, refresh it — plain copy, law 1:

```bash
for s in bootstrap define implement review todo wayfind; do rm -rf "00-supporting-files/harnesses/shippEdd/skills/shippEdd/$s"; cp -a ".agents/skills/shippEdd/$s" "00-supporting-files/harnesses/shippEdd/skills/shippEdd/$s"; done
```

Verify after syncing: `diff -r` each pair and `test -x` every `scripts/*.sh`.

That's the whole install. The four subagent personas travel inside `bootstrap/personas/` (pi discovers skills but not `.pi/agents/` content from a copy), and bootstrap's step 3b wires them: copy any missing persona into `.pi/agents/`, skip identical files, diff-and-offer-replace on a differing one — never a silent overwrite. In the shippEdd source repo itself, `.pi/agents/` is canonical and step 3b is a no-op ("already wired"). If a persona is ever edited in `.pi/agents/`, re-copy it into `bootstrap/personas/` so copies stay self-sufficient (one `cp`, documented here instead of automated).

Invocation stays `/skill:<name>` everywhere — skills are auto-discovered by pi (and by Codex/Copilot/Cursor, which also read `.agents/skills/`), so there is nothing else to install or alias. If the aliases ever earn their keep, `/hedd-*` prompt wrappers can be re-added per-repo as thin `.pi/prompts/` files — the design was live-tested and documented in git history.


## What we rejected, and why

| Rejected | Why |
|---|---|
| gsd-pi (standalone agent) | Proves the loop runs on the pi engine, but it's a separate product: TypeScript + SQLite + its own TUI. Violates law 1. |
| GSD hooks/statusline/71-command surface | pi already has extensions/TUI; text-mode interaction is pi-native |
| GSD 6-state debug system + 6 parking lots | Ceremony; todo-triage loop breaks anyway; `runs/` markers + `wayfind` replace resume logic |
| `gsd-tools.cjs` | Orchestrator reads/writes markdown directly; determinism via skill scripts if ever needed |
| Matt's wrapper-delegation (`grill-me` → `grilling`) | Most-reported failure in his tracker; inline instead |
| Matt's HTML report / tracker-as-UI | No UI layer to maintain; the markdown artifacts *are* the report |
| Matt's wayfinder | Keep "plan, don't do" + fog-of-war ideas; machinery too heavy. `define`'s grilling covers small-fog cases. |
| AskUserQuestion menus, `@`-imports, `Agent()` spawn syntax | Claude Code dialect; pi's subagent tool + bash replace them |

## Documentation standard

Every shipped skill gets a docs page following Matt's frame — fixed: **What it does / When to reach for it / Where it fits**; optional: **Prerequisites** (only when something must exist first), free-form middle, **Common questions** (from real usage), **It's working if** (checkable bullets). No H1, absolute links, no author. Framework docs live in this folder; skill docs travel with each skill.

## Sources

- [framework-analysis/gsd-core-analysis.md](./framework-analysis/gsd-core-analysis.md) — architecture, phase loop, `.planning` templates, port hazards, §10 steal-map
- [framework-analysis/mattpocock-skills-analysis.md](./framework-analysis/mattpocock-skills-analysis.md) — grilling primitive, tickets/paper trail, docs template, failure modes
- [framework-analysis/skills-folder-placement-research.md](./framework-analysis/skills-folder-placement-research.md) — pi discovery rules, placement comparison
- Example `.planning` in the wild: `github.com/progressEdd/LAND.E/tree/master/.planning`
- pi docs: skills, agents, extensions, CLI (`--print`) — `~/.local/share/bun/install/global/node_modules/@earendil-works/pi-coding-agent/docs/`
- Matt's setup guide: `aihero.dev/skills-setup-matt-pocock-skills`
