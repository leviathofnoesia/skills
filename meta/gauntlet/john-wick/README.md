# 🐕 John Wick

**The main model is the professional. The cheap models are the Continental
staff. They fetch, they clean, and they never touch the contract.**

John Wick runs the full [Gauntlet Loop](../README.md) when your subagents run
on cheap models: OpenCode with DeepSeek, free tiers, a second cheap plan. The
cheap workers do the volume. The main model keeps every creative call and
every creative verdict.

## Is this you?

- ✅ You have cheap subagents and a strong main model.
- ✅ You want the volume work done for pennies, without cheap taste leaking
  into the result.
- ❌ One agent only? Use [`gaunt-lite-loop`](../gaunt-lite-loop/).
- ❌ Top models everywhere and no limits? Use [`juice-mode`](../juice-mode/).

## Rules of the Continental

| The main model keeps | Cheap workers get |
| --- | --- |
| Art, 3D models, animation, UI and UX, effects | Harvest scripts and transcript searches |
| Complex physics and anything where a subtle error is hard to see | Link, image and quote checks |
| Architecture and the final merge | Footage and frames, pulled under a capture recipe |
| The vision, the walkthrough, the prompt, `sharpen` and `reframe` | Matched bar and build captures, on/off pairs with settings locked |
| Capture recipes and on/off proofs | Tests, headless checks, balance sweeps |
| **Every blind verdict on a creative piece** | Bug repros from the saved view, bisects, regression reruns |
| | Plumbing, boilerplate, mechanical refactors listed file by file |
| | Measurable critique: counts, timings, frame budgets |

Every job a worker gets comes with a **contract**: the files it owns, a proof
command, an output format, and a capture card. No contract, no job.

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
  the complete review loop for every handoff. Each round compares the whole
  experience to external references. Games need at least two full plays per
  round. Self-review cannot earn a win.
- [references/](./references/): harvest, vision, bar, references, captures,
  prompt and critics. Shared with the other two Gauntlet skills.
- [How the ideas fit together, and who we credit →](../README.md)
