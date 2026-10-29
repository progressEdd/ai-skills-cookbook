# Leveraging and customizing skills
> Skills are reusable instructions for your recurring workflows. Don't prompt the same thing twice — make it a skill.

## Learning objectives
- [ ] Explain what a skill is and how it differs from a prompt template and a command
- [ ] Install or write a skill in pi, Cursor, and Claude Code
- [ ] Adapt an existing skill to your own development practices
- [ ] Know when something deserves to be a skill vs. AGENTS.md vs. a one-off prompt

Each concept below ends with a **Your turn** — run it before moving on, and by the time you reach the end of this lesson every box will be checked.

Do your skill work inside your `course-$your-name` worktree — you brought `.agents/skills/` into it with the merge and rebase in [the git crash course](01-git-crash-course.md). Skills are read per checkout, so an agent launched there sees your skills while the main checkout stays untouched.

## Concepts

> **Back to the kitchen:** skills are recipes — a SKILL.md is a recipe card, with what it's for on the front and the detailed steps inside. The scripts that support a skill are utensils: the mandoline that makes the recipe repeatable. Adapting someone else's skill is seasoning their recipe to your taste.

### What is a skill?
Agent Skills are markdown files that document a process for a agent to repeat. The markdown itself might contain code or commands the agent can run. If you find yourself repeating a prompt to the model, it might be worth creating a skill. 

From the [Agent Skills](https://agentskills.io/home) site — the home of the open standard behind the `SKILL.md` format:

> Agent Skills are a lightweight, open format for extending AI agent capabilities with specialized knowledge and workflows.
> 
> At its core, a skill is a folder containing a `SKILL.md` file. This file includes metadata (`name` and `description`, at minimum) and instructions that tell an agent how to perform a specific task. Skills can also bundle scripts, reference materials, templates, and other resources.

On the topic of code and commands, if your code is over 5 lines, you should consider moving it to a scripts directory and referencing it within the SKILL.md file. Treat the SKILL.md as you would with your AGENTS.md. The official layout looks like this:

```
my-skill/
├── SKILL.md          # Required: metadata + instructions
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
├── assets/           # Optional: templates, resources
└── ...               # Any additional files or directories
```

One more thing worth knowing: skills are cheap to keep around because agents load them through **progressive disclosure** — the agent only ever reads the full instructions when a task actually calls for them:

> 1. **Discovery**: At startup, agents load only the name and description of each available skill, just enough to know when it might be relevant.
> 
> 2. **Activation**: When a task matches a skill's description, the agent reads the full `SKILL.md` instructions into context.
> 
> 3. **Execution**: The agent follows the instructions, optionally executing bundled code or loading referenced files as needed.

So you can collect dozens of skills without bloating every session — only the recipe card titles sit on the counter until you actually start cooking.

**Your turn**
- [ ] Open one `SKILL.md` in `00-supporting-files/harnesses/mattpocock-skills/` and read it end-to-end — note its structure and how it tells the agent to use it
- [ ] Open `.agents/skills/codebase-onboarding/SKILL.md` — a homegrown skill in this repo — and compare it to the published one: both follow the same frontmatter-and-instructions shape, but what do they do differently with the `description` field?

### Finding and installing skills
You can find skills of the internet and install them, just make sure to have your agent look over the installation scripts. I recommend just copy pasting the markdown file rather than installing it to avoid [supply chain attacks](https://www.cloudflare.com/learning/security/what-is-a-supply-chain-attack/). For example I copy and pasted codebase-onboarding from [affaan-m's github](https://github.com/affaan-m/ECC/blob/db7f2a6fd5b013d56ec0ba0cfc547ba77baddbce/skills/codebase-onboarding/SKILL.md)

**Your turn**
- [ ] Browse `00-supporting-files/harnesses/mattpocock-skills/` and pick one skill to adapt to your own workflow
- [ ] Skim `.agents/skills/codebase-onboarding/` and note how it phases its work (reconnaissance, then synthesis) — a pattern worth stealing for any skill with a multi-step job

### Making it yours
While the skills specification is harness agnostic, some skills might be more tailored to a particular harness or model. For example, Matt Pocock uses claude code in most of his demonstrations. You can fork and customize skills to your harness and model.

**Your turn**
- [ ] Write a small skill for something you've prompted more than twice this week

## Checkpoint
Every exercise above sits right next to the concept that taught it — if all boxes are checked, you're ready for [07-prompting-frameworks.md](07-prompting-frameworks.md). Commit your progress:
```
git add -A
git commit -m "06 customizing skills complete"
```

## Further reading
All of these are from the [Agent Skills](https://agentskills.io/home) site — the open standard for the skill format, originally developed by Anthropic:
- [Agent Skills overview](https://agentskills.io/home) — what skills are, why they exist, and how progressive disclosure works (quoted throughout this lesson)
- [Quickstart](https://agentskills.io/skill-creation/quickstart) — create your first Agent Skill and see it in action
- [Specification](https://agentskills.io/specification) — the complete format specification for Agent Skills
- [Client Showcase](https://agentskills.io/clients) — the tools and agentic clients that support skills, including pi, Cursor, and Claude Code
- [GitHub](https://github.com/agentskills/agentskills) and [Discord](https://discord.gg/MKPE9g8aUy) — where the standard's development happens; open to contributions
- Tip: the site serves any page as clean markdown if you append `.md` — e.g. `curl https://agentskills.io/home.md` — and [`llms.txt`](https://agentskills.io/llms.txt) lists every page
