# 🐕 John Wick

**The main model is the professional. The cheap models are the Continental
staff. They fetch, they clean, and they never touch the contract.**

John Wick runs the full [Hill Climb Loop](../README.md) when your subagents
run on cheap models: OpenCode with DeepSeek, free tiers, a second cheap plan.
The cheap workers do the volume and run the fixed fixtures. The main model
keeps every creative call, the one lever and every fresh audit score against
the reference.

## Is this you?

- ✅ You have cheap subagents and a strong main model.
- ✅ You want the volume work done for pennies, without cheap taste leaking
  into the result.
- ❌ One agent only? Use [`hillclimb-lite-loop`](../hillclimb-lite-loop/).
- ❌ Top models everywhere and no limits? Use [`juice-mode`](../juice-mode/).

## Rules of the Continental

| The main model keeps | Cheap workers get |
| --- | --- |
| Target, freeze line, reference, rubric, one-lever choice, prompt, `sharpen` and `reframe` | Harvest scripts and transcript searches |
| Art, 3D models, animation, UI and UX, effects | Link, image and quote checks |
| Complex physics and anything where a subtle error is hard to see | Footage and frames, pulled under a fixture recipe |
| Architecture, the one-lever choice and the final merge | Matched reference and build captures, on/off pairs with settings locked |
| Fixture recipes and on/off proofs | Fixed fixture runs, tests, headless checks, traces and raw numbers |
| **Every fresh audit score and every creative verdict** | Bug repros from the saved view, bisects, regression lock reruns |
| | Plumbing, boilerplate, mechanical refactors listed file by file |
| | Measurable checks: counts, timings, frame budgets |

Every job a worker gets comes with a **contract**: the files it owns, a proof
command, an output format, a fixture card and a trace. No contract, no job. A
worker never edits the freeze line, reference, rubric, grader or fixture
definition.

## Finding your crew

Before asking you anything, it checks the harness's subagent tools, the CLIs
on your PATH (`opencode`, `codex`, `gemini`), and whether the API key
variables exist. It never prints key values, and it never launches an unknown
CLI just to probe it. If it still can't tell, it asks three questions in one
message: which workers, how many at once, and what you don't trust them with.
Your answer goes at the top of the progress page as the worker roster.

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill john-wick
```

## What's inside

- [SKILL.md](./SKILL.md): the steps, the kit, the gates, the work split, and
  the complete hill climb loop for every handoff. Each round a fresh main-model
  auditor scores the build against the reference on fixed fixtures, the lead
  changes one lever, remeasures and keeps or reverts. Games need at least two
  full plays per round. Self-review cannot earn a keep.
- [references/](./references/): harvest, target, reference, references,
  fixtures, scoring and prompt. Shared with the other two Hill Climb skills.
- [How the ideas fit together, and who we credit →](../README.md)
