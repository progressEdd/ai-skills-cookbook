# Research Report: Where Should Custom Skills & Workflow Assets Live?

**Question:** Should a custom GSD-style skills/workflow framework live in (a) a `.planning/` folder at repo root, (b) a subtree of `.agents/`, or (c) a subtree of `.pi/`?

**Short answer:** Split it. **Reusable skill definitions** belong in **`.agents/skills/`** (pi auto-discovers them there, skills.sh installs there for pi, and most other agents read the same path). **Pi-specific wiring** (subagents, slash-command prompts, extensions, vendored tool installs like GSD) belongs in **`.pi/`**. **Runtime workflow state** (plans, phase folders, summaries, todos, debug sessions) belongs in a dedicated repo-root state folder — **`.planning/`** if following GSD-core conventions, which the vendored `.pi/gsd/` templates in this repo already reference. Mixing all three into one location loses either discovery, portability, or cleanliness.

---

## (a) Pi's Actual Discovery Rules (from the docs)

Sources: `docs/skills.md`, `docs/configuration.md`, `docs/security.md`, `docs/settings.md`, `docs/packages.md`, and `examples/extensions/subagent/README.md` in the pi installation at `~/.local/share/bun/install/global/node_modules/@earendil-works/pi-coding-agent/`.

### Skills — exact scanned paths

Pi scans **two** project-level skill locations and **two** user-level locations (from `skills.md`):

| Level | Path | Notes |
|---|---|---|
| Project | **`.pi/skills/`** | From the working directory. Protected by [project trust](#trust). |
| Project | **`.agents/skills/`** | The Agent Skills spec location. "Discovered from the working directory through its ancestors, **stopping at the repository root** when one exists." Also protected by project trust (`security.md` lists "project `.agents/skills` in the current directory or an ancestor directory"). |
| User | **`~/.pi/agent/skills/`** | The agent directory (`PI_CODING_AGENT_DIR`, default `~/.pi/agent`). |
| User | **`~/.agents/skills/`** | Agent Skills spec global location. |

Additional facts:

- **Recursive discovery:** "Directories containing `SKILL.md` are discovered recursively." A skill directory can bundle `scripts/`, `references/`, and `assets/` subfolders, and SKILL.md should refer to them with relative paths — "Pi tells the model where the skill lives so it can resolve those paths." (Live proof in this repo: `.agents/skills/log-sessions/scripts/log_sessions.py` works, and `codebase-onboarding` from `.agents/skills/` is being auto-discovered in the current session.)
- **Precedence:** "Name collisions keep the **first discovered** skill and produce a warning." (The docs do not spell out the full scan order; treat duplicate names across locations as undefined and avoid them.)
- **Loading model:** At startup only name + description + path go into the system prompt; full SKILL.md is read on demand when a task matches. `/skill:name` forces loading; `disable-model-invocation: true` hides from auto-routing.
- **Extra locations:** The `skills` array in `settings.json` (user or `.pi/settings.json`) can add arbitrary skill files/directories with glob include/exclude, and Pi packages can ship skills. These are the escape hatch, not the default.
- **Frontmatter:** Pi implements the Agent Skills spec (agentskills.io): `name`, `description` (required, drives routing), `license`, `compatibility`, `metadata`, `allowed-tools` (experimental), `disable-model-invocation`. Matching directory/skill names is the portable choice even though pi doesn't enforce it.

### Subagents — exact scanned paths (subagent extension)

The `subagent` tool (from the subagent example extension) loads agent definition markdown from:

| Level | Path | Notes |
|---|---|---|
| User | **`~/.pi/agent/agents/*.md`** | Always loaded (default scope: "user"). |
| Project | **`.pi/agents/*.md`** | Only loaded when the tool's `agentScope` is `"project"` or `"both"`; pi prompts for confirmation in untrusted projects. **Project agents override user agents with the same name** when scope is `"both"`. |

Frontmatter: `name`, `description`, `tools` (comma list), `model` (optional — inherits otherwise).

### Other project `.pi/` resources (from `configuration.md`)

`.pi/settings.json`, `.pi/mcp.json`, `.pi/SYSTEM.md`, `.pi/APPEND_SYSTEM.md`, `.pi/extensions/`, `.pi/skills/`, `.pi/prompts/` (slash commands), `.pi/themes/`. A bare `.pi` directory does not require project trust; the resources above do.

<a id="trust"></a>**Trust:** Finding any of `.pi/settings.json`, `.pi/mcp.json`, `.pi/{extensions,skills,prompts,themes}`, `.pi/SYSTEM.md`/`.pi/APPEND_SYSTEM.md`, or project `.agents/skills` triggers the project-trust decision. Declining skips them.

**Key takeaway:** Pi deliberately reads the cross-tool `.agents/skills/` convention *in addition to* its native `.pi/skills/`. There is no discovery penalty for choosing `.agents/skills/` — it is a first-class path, and it is exactly where the ecosystem's package manager installs pi skills (see below).

---

## Ecosystem Conventions (external evidence)

### skills.sh / `npx skills add` (vercel-labs/skills)

The de-facto skill package manager ("Supports OpenCode, Claude Code, Codex, Cursor, and 75 more") maintains an official agent table (`docs/agents.md`). Relevant rows:

| Agent(s) | Project path | Global path |
|---|---|---|
| **Pi** (grouped with Cline, Codex, Cursor, Droid, Gemini CLI, GitHub Copilot, Kilo, OpenCode, Warp, Zed, Amp…) | **`.agents/skills/`** | **`~/.agents/skills/`** |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |

So `npx skills add --agent pi` writes into **`.agents/skills/`**, not `.pi/skills/`. The compatibility matrix lists Pi as supporting basic skills **and** `allowed-tools`. The ecosystem has converged: `.agents/skills/` is the portable project location; `.claude/skills/` is Claude Code's private one.

### Who defines `.agents/skills/`?

The [Agent Skills specification](https://agentskills.io) (agentskills.io, the spec pi implements) defines *what's inside* a skill (SKILL.md format) but deliberately **does not mandate where skill directories live**. Its client-implementation guide notes: "The `.agents/skills/` paths have emerged as a widely-adopted convention for cross-client skill sharing… scanning `.agents/skills/` means skills installed by other compliant clients are automatically visible to yours, and vice versa." It is a bottom-up convention adopted by many tools (visible in the vercel-labs table above and GitHub's own Copilot docs, which accept `.github/skills`, `.claude/skills`, **or `.agents/skills`** per repo). It was *not* invented by any single vendor, though skills.sh/vercel-labs and the agentskills.io community are its main promoters today.

### GSD's state convention

Two related projects, two state folders:

- **`@opengsd/gsd-core`** (GSD for Claude Code/Opencode/Gemini and as a pi integration): runtime state in **`.planning/`** at repo root — `ROADMAP.md`, `REQUIREMENTS.md`, `STATE.md`, `phases/XX-name/{PLAN.md,SUMMARY.md,tasks.md}`, `research/`, `codebase/`, `intel/`, `debug/`, `config.json`, `estimation-calibration.json`. Gitignored by default ("a gitignored `.planning/`", gsd-core CONTEXT.md). Its **pi port** installs prompts/agents/templates/workflows under **`.pi/gsd/`** (this repo has it, v1.30.0) while keeping state in `.planning/` — a clean asset/state split.
- **`@opengsd/gsd-pi`** (standalone pi-native agent, `npx @opengsd/gsd-pi`): runtime state in **`.gsd/`** at repo root — "Store project requirements, decisions, runtime notes, generated plans, summaries, and validation evidence under `.gsd/`", including a SQLite DB (`.gsd/gsd.db`) shared across worktrees, plus gitignored `.gsd-backups/`.

So "GSD-style runtime state" = **a single dedicated, gitignored-by-default, hidden folder at repo root**, separate from wherever the harness's commands/agents/skills are installed.

### `.claude/skills` vs `.agents/skills` debate

Current community framing (claw0x.com guide, bettertoken.ai, beerandcode): `.claude/skills/` is Claude-Code-specific ( richest tooling: plugin/marketplace support); `.agents/skills/` is the agent-agnostic shared location recognized by Codex, Copilot, Cursor, Amp, OpenCode, Gemini CLI, Zed, Warp, pi, etc. Common pattern for mixed-tool teams: canonical skills in `.agents/skills/`, with a symlink `.claude/skills -> ../agents/skills` (or per-skill symlinks) so Claude Code sees them too.

### Harness examples in this repo (`00-supporting-files/harnesses/`)

| Harness | Reusable assets | Runtime state |
|---|---|---|
| **gsd-core** | `agents/`, `commands/`, `skills/` inside the package; per-harness install dirs (`.claude/*`; for pi: `.pi/gsd/`) | **`.planning/`** at consuming repo's root (gitignored) |
| **gsd-pi** (standalone) | bundled `extensions/`, `integrations/` | **`.gsd/`** at repo root (SQLite + MD), gitignored |
| **mattpocock-skills** | canonical `skills/<category>/<name>/SKILL.md`; ships as Claude Code **plugin** (`.claude-plugin/`) **and** via skills.sh; dev installer symlinks into `~/.claude/skills` + `~/.agents/skills` ("Codex and other Agent Skills-compatible harnesses"); `.agents/` holds only ADRs/docs | n/a (pure skill library) |
| **openspec** | `skills/` in package; installs commands per harness | visible **`openspec/`** dir at repo root (`specs/`, `changes/`, `changes/archive/`) — committed, team-shared specs |
| **microsoft-agentic-harness** | visible top-level `agents/`, `skills/`, `prompts/`, `plugins/` | visible top-level `planning/` (BACKLOG.md, …) |

Two philosophies visible: GSD-style *hidden + gitignored* state (`.planning/`, `.gsd/`) vs OpenSpec/MS-style *visible + committed* state (`openspec/`, `planning/`). Either way, **nobody co-locates runtime state with skill definitions**, and nobody puts reusable skills in a state folder.

### Current project evidence

- `.agents/skills/codebase-onboarding/SKILL.md` and `.agents/skills/log-sessions/` (with `scripts/`) — **pi auto-discovers both** (codebase-onboarding is advertised in this session's system prompt). Confirms recursive `.agents/skills/` discovery incl. bundled scripts.
- `.pi/agents/glm-worker.md` — project subagent (loads with `agentScope: project/both`).
- `.pi/extensions/web-search/` — project extension.
- `.pi/gsd/` — vendored GSD install (prompts/agents/templates/workflows), whose templates write to `.planning/`.
- `AGENTS.md` rule 4 already codifies: "Reusable agent assets live in `.agents/` — skills in `.agents/skills/`, and any scripts a skill needs should stay inside that skill's own folder."

---

## (b) Comparison of Options

Scores: ✅ strong / 🟡 partial / ❌ weak.

| Criterion | **1. Everything in repo-root `.planning/`** (or `.gsd/`) | **2. Everything under `.agents/`** (`.agents/skills` + `.agents/planning`) | **3. Everything under `.pi/`** | **4. Hybrid (recommended)** |
|---|---|---|---|---|
| **Pi auto-discovery of skills** | ❌ Not scanned — skills there are invisible unless you add `skills` paths in `.pi/settings.json` | ✅ `.agents/skills/` scanned recursively, trust-protected, walk-up-to-repo-root | ✅ `.pi/skills/` scanned (native), but `.agents/skills/` bonus lost | ✅ Best of both: skills in `.agents/skills/` (and `.pi/skills/` only if a skill must never leave pi) |
| **Cross-tool portability** (Claude Code, Codex, Copilot, Cursor, Amp, OpenCode…) | ❌ No other tool looks there | ✅ `.agents/skills/` is *the* shared location (skills.sh's pi target; Copilot/OpenCode/Codex read it); Claude Code via cheap `.claude/skills` symlink | ❌ `.pi/` is pi-private; other tools ignore it (duplicate copies needed) | ✅ Portable skills + intentional pi-only extras where pi-specificity is the point |
| **Human discoverability** | 🟡 Hidden, but one obvious "GSD stuff" folder; unfamiliar readers may not know it exists | 🟡 `.agents/` increasingly recognized; mixing state under it makes "what's reusable?" fuzzy | 🟡 Recognizable as "pi config," but opaque to non-pi users | ✅ Each concern has an unsurprising home; `AGENTS.md` documents the map |
| **Git hygiene / repo-root cleanliness** | 🟡 Adds one hidden root dir (gitignored state → tiny footprint in git, but clutters working tree) | ✅ Nothing new at root | ✅ Nothing new at root | 🟡 One extra hidden root dir for state — unavoidable for GSD-style state anyway |
| **Separation: reusable assets vs runtime state** | ❌ Worst — versioned skill definitions and churny generated artifacts pile into one folder; gitignoring it would delete your skills | 🟡 Separable in theory (`.agents/skills` vs `.agents/planning`) but blurs a convention other tools treat as an install target; state churns inside an assets dir | 🟡 Same blur inside `.pi/`; also couples state lifetime to a pi-specific dir | ✅ Clean: assets are committed, state is gitignored, pi wiring is explicit |
| **Tool-support risk** (does anything fight you?) | 🟡 GSD tools expect `.planning/` exactly — fine *only* for state | ✅ Nothing scans `.agents/planning/`; harmless | 🟡 Subagent prompts-for-confirmation for project agents; `.pi` coupling | ✅ Each piece uses its best-supported path |

Notes:

- Option 1 fails because **pi never scans `.planning/` for skills** — you'd hand-wire `skills` paths in `.pi/settings.json` per repo, and other agents still couldn't see them.
- Option 3 fails portability: nothing except pi reads `.pi/`. It's also where *vendored tooling* (`.pi/gsd/`) already lives — adding your own framework there tangles "my framework" with "installed packages."
- Option 2 is defensible (`.agents/planning/` is un-scanned and thus harmless), but it pollutes a directory the ecosystem treats as a shared *install target* for reusable assets with per-repo generated state, and it breaks GSD tool compatibility if you ever run gsd-core/gsd-pi commands.

---

## (c) Recommendation: Hybrid — assets in `.agents/`, pi wiring in `.pi/`, state in `.planning/`

### Principles

1. **Reusable skill definitions → `.agents/skills/`.** Pi auto-discovers them (recursive, scripts bundled per-skill); `npx skills add` and most other agents use the same path; matches AGENTS.md rule 4 and the existing `codebase-onboarding`/`log-sessions` precedent. Keep each skill self-contained (`<skill>/SKILL.md` + `<skill>/scripts/`), since skills.sh and the spec both expect that shape.
2. **Pi-only mechanics → `.pi/`.** Subagents (`.pi/agents/*.md`), slash-command prompts (`.pi/prompts/*.md`), extensions (`.pi/extensions/`), project settings/mcp. These are pi dialect by definition — portability is not a real goal for them. Leave `.pi/gsd/` as the vendored GSD install; don't build your framework inside a package-managed folder.
3. **Runtime workflow state → `.planning/` at repo root.** Matches gsd-core's convention, which this repo's `.pi/gsd/` templates already write to (ROADMAP.md, phases/XX/PLAN.md|SUMMARY.md|tasks.md, debug/, research/, STATE.md…). Gitignore it (GSD default) or commit selected files if you want team-visible history — but keep it out of `.agents/` and `.pi/` so assets stay clean and tools don't fight over it. If you later adopt the standalone gsd-pi agent, its state is `.gsd/` — the principle (dedicated root state dir) is identical.
4. **Optional portability shim:** `.claude/skills` → symlink to `../agents/skills` for Claude Code users; Codex/Copilot/Cursor read `.agents/skills/` natively.

### Proposed tree (for this repo / the user's custom framework)

```
ai-skills-cookbook/
├── AGENTS.md                      # documents this map (rule 4 already does)
├── .agents/
│   └── skills/                    # ✅ REUSABLE skill definitions (committed)
│       ├── codebase-onboarding/   #   existing — pi auto-discovers today
│       │   └── SKILL.md
│       ├── log-sessions/          #   existing (progressEdd branch)
│       │   ├── SKILL.md
│       │   └── scripts/log_sessions.py
│       └── <your-next-skill>/
│           ├── SKILL.md
│           ├── scripts/           #   scripts stay inside the skill folder
│           └── references/
├── .pi/                           # ✅ PI-ONLY wiring (committed)
│   ├── agents/glm-worker.md       #   project subagents
│   ├── prompts/                   #   pi slash commands (/plan, /wrap-phase…)
│   ├── extensions/web-search/     #   project extensions
│   ├── skills/                    #   (rare) pi-only skills you *don't* want other agents to load
│   └── gsd/                       #   vendored GSD install — leave as-is
├── .planning/                     # ✅ RUNTIME workflow state (gitignored by default)
│   ├── ROADMAP.md  STATE.md  REQUIREMENTS.md
│   ├── phases/01-setup/{PLAN.md, SUMMARY.md, tasks.md}
│   ├── research/  codebase/  debug/  intel/
│   └── config.json
├── .claude/                       # (optional shim) skills -> ../agents/skills
└── 00-supporting-files/harnesses/analysis/   # ← this report
```

**Decision rule of thumb for any new asset:** *Would another agent benefit from loading it?* Yes → `.agents/skills/`. Is it pi dialect (subagent persona, extension, pi slash command)? → `.pi/`. Is it generated/changing per unit of work? → `.planning/`. A skill's helper scripts travel with the skill; a workflow's plans/summaries/todos never live in a skills folder.

---

## (d) Sources

**Pi documentation** (`~/.local/share/bun/install/global/node_modules/@earendil-works/pi-coding-agent/`):
- `docs/skills.md` — skill locations (`.pi/skills/`, `.agents/skills/`, `~/.pi/agent/skills/`, `~/.agents/skills/`), recursive discovery, bundled scripts/references/assets, first-discovered collision rule, Agent Skills spec fields, `/reload`, packages.
- `docs/configuration.md` — full agent-directory and project-`.pi`-directory tables.
- `docs/security.md` — project-trust triggers incl. `.pi/skills` and ancestor `.agents/skills`.
- `docs/settings.md` (Resources) — `skills`/`extensions`/`prompts` arrays, glob rules.
- `docs/packages.md` — distributing skills via pi packages.
- `examples/extensions/subagent/README.md` — agent locations `~/.pi/agent/agents/*.md` (always) and `.pi/agents/*.md` (scope `project`/`both`), project-overrides-user on name clash, frontmatter (`name`, `description`, `tools`, `model`).

**Ecosystem:**
- vercel-labs/skills `docs/agents.md` (official supported-agents table: Pi → project `.agents/skills/`, global `~/.agents/skills/`; Claude Code → `.claude/skills/`; compatibility matrix incl. Pi `allowed-tools`): https://github.com/vercel-labs/skills/blob/main/docs/agents.md
- Agent Skills spec — client implementation guide (".agents/skills/ paths have emerged as a widely-adopted convention… spec does not mandate where skill directories live"): https://agentskills.io/client-implementation/adding-skills-support and https://agentskills.io/specification
- GitHub Copilot CLI docs (project skills in `.github/skills`, `.claude/skills`, or `.agents/skills`): https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills
- `.agents` vs `.claude` comparison: https://claw0x.com/blog/agents-vs-claude-folder-skills-guide ; cross-tool path setup: https://bettertoken.ai/en/blog/agent-skills-claude-agents-paths/ ; Agent Skills open-standard overview (".claude/skills is a Claude Code convention, .agents/skills shows up on the Gemini CLI side… the spec defines the folder format, not where it lives"): https://blog.beerandcode.com.br/en/news/agent-skills-open-standard-agentic-ai-foundation
- GSD: gsd-core repo (`00-supporting-files/harnesses/gsd-core/CONTEXT.md`, `docs/AGENTS.md`, `templates/` — `.planning/` layout, gitignored); gsd-pi README + `docs/db-map.md` (`.gsd/` incl. `gsd.db`, `.gsd-backups/`) in `00-supporting-files/harnesses/gsd-pi/`; original project https://github.com/gsd-build/get-shit-done ; npm `get-shit-done-cc`.
- mattpocock-skills repo (`00-supporting-files/harnesses/mattpocock-skills/`): `README.md` (plugin vs skills.sh philosophies), `scripts/link-skills.sh` (symlinks to `~/.claude/skills` and `~/.agents/skills`), `.claude-plugin/{plugin,marketplace}.json`, `skills/<category>/` layout, `.agents/` holding only ADRs/docs.
- openspec repo (`00-supporting-files/harnesses/openspec/README.md`): visible committed `openspec/{specs,changes}` state convention.
- microsoft-agentic-harness repo: visible top-level `planning/`, `agents/`, `skills/`, `prompts/`.

**Project evidence:** `.agents/skills/{codebase-onboarding,log-sessions}` (auto-discovered this session), `.pi/agents/glm-worker.md`, `.pi/extensions/web-search/`, `.pi/gsd/` (v1.30.0, templates target `.planning/`), `AGENTS.md` rule 4.
