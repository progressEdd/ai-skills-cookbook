# Looking at examples and adapting prompting frameworks
> Don't invent prompts from scratch — study what works, steal the patterns, adapt them to you.

## Learning objectives
- [ ] Read a prompting framework and identify its core pattern (role, constraints, output format, loop)
- [ ] Compare at least two frameworks and articulate what each optimizes for
- [ ] Adapt a framework's pattern into your own reusable prompt or skill

Each concept below ends with a **Your turn** — run it before moving on, and by the time you reach the end of this lesson every box will be checked.

## Concepts

> **Back to the kitchen:** study other restaurants' cookbooks — steal the technique (knife skills, sauces), not the whole menu.

### Anatomy of a prompting framework
A prompting framework curated bundle of skills, scripts, and agent prompts that make it easier for you and your agent to document, develop and research how to accomplish a goal. You create a prompting framework to package up your skills and workflow to be reused or shared.

Instead of a single `SKILL.md` file for a given skill folder, you have subfolders for all the other skills. The subfolders are helpful, as you can group skills up. The subfolders can be as nested deep as you need, as the harness will scans for skills, it will find the relevant `SKILL.md` files. Find a structure that makes sense for you

### Frameworks worth studying
<!-- TODO: walkthrough pointers into 00-supporting-files/harnesses/ — e.g., GSD's phase loop, OpenSpec's propose/verify/archive, Matt Pocock's composable skills -->

**Your turn**
- [ ] Pick two harnesses from `00-supporting-files/harnesses/` and write one sentence each on the workflow they impose

### Adapting, not adopting
<!-- TODO: take the pattern, not the whole apparatus; start minimal, add process when it pays for itself -->

**Your turn**
- [ ] Take one pattern and adapt it into a prompt you'll actually use

## Checkpoint
Every exercise above sits right next to the concept that taught it — if all boxes are checked, you're ready for [08-choose-your-workflow.md](08-choose-your-workflow.md). Commit your progress:
```
git add -A
git commit -m "07 prompting frameworks complete"
```

## Further reading
<!-- TODO: framework links -->
