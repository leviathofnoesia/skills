# Gauntlet Loop

**Your build versus the best thing in its genre. A blind critic picks the
winner. Fix the biggest gap. Run it back until you win.**

Three skills, one loop, three budgets. Each skill first writes the kit the
loop runs on: the owner's real intent, one bar a critic can open, verified
references, capture recipes, and a loop prompt in the owner's voice. Then it
runs the loop.

## Pick your fighter

| Skill | Pick it when | How it gets fresh eyes |
| --- | --- | --- |
| 🪫 [**Gaunt-Lite Loop**](./gaunt-lite-loop/) | Low limits. One agent. No subagents. | Separate passes from cleared context, script-shuffled blind pairs, measurements before taste. |
| 🧃 [**Juice-Mode**](./juice-mode/) | Huge limits. Swarms. Ultra or persistent mode. | Departments of builders, an independent critic bureau with mixed-model panels, and QA. |
| 🐕 [**John Wick**](./john-wick/) | Cheap subagents (OpenCode with DeepSeek, free tiers, a second cheap plan). | Cheap workers do the mechanical work. The main model keeps every creative call and every creative verdict. |

Call the one you want by name. Each is complete on its own, and none of them
calls another.

## One round, in 20 seconds

```mermaid
flowchart LR
  A[Every backlog prompt] --> B[Real intent]
  B --> C[Brief]
  C --> D[sharpen]
  D --> E[reframe]
  E --> F[GAUNTLET.md]
  F --> G[Build]
  G --> H{Blind critic<br/>vs. the bar}
  H -- lose --> I[Biggest gap] --> G
  H -- win or tie --> J[Ship]
```

1. **Harvest** every prompt, note and correction, raw. Newest wins.
2. **Vision** the real intent, hero moments, a walkthrough and the unlock order.
3. **Bar**: the strongest real thing a fresh critic can open and match.
4. **References and captures**: uncut footage, papers, docs, and a recipe for
   each capture so bar and build are shot the same way.
5. **Prompt**: draft it in the owner's voice, then run `sharpen` and `reframe`
   as two separate passes.
6. **Run**: hand the owner a usable build early. Their notes steer the next
   round without a restart.

## What lands in your project

One folder, such as `gauntlet/`:

| File | What it holds |
| --- | --- |
| `GAUNTLET.md` | The loop prompt, in the owner's voice. The thing that actually runs. |
| `VISION.md` | Real intent, hero moments, walkthrough, unlock order, owner quotes, done-means. |
| `REFERENCES.md` | One line per piece of raw material, pointing into `refs/`. |
| `refs/` | Footage with timestamps, papers, moodboards, docs, concept frames. |
| `CAPTURES.md` | Capture recipes, matched cards, on/off proofs, bug views and regression checks. |

While the loop runs, a live progress page records every round: the verdict per
axis, the named gap, and what changed.

## Why it works: the chain

The ideas are not separate modules. They form one chain from a pile of backlog
prompts to a build that beats a real bar. Each link fixes a different way a
loop fails. Open any link for the full story.

<details>
<summary><b>1. Backlog prompts become the master intent.</b> Read it all, raw, newest first. Keep the 10% that matters.</summary>

Start from
[gabriel's master prompt](https://x.com/gabriel1/status/2130749150522114306).
Read every prompt, note, correction and transcript about the project, raw,
not summaries, with strong recency bias. Recent prompts outrank old wishes
unless the older one is still a clear must. Step back and infer what the owner
is actually trying to get, not the literal list: find the 10% that carries the
real goal and drop the noise. Question the big-picture decisions. Write that
real intent in the owner's wording as the north star. That is Harvest and
Vision: the rest of the kit answers to it.

</details>

<details>
<summary><b>2. Intent becomes a brief a builder can aim at.</b> One concrete scene, hero moments, and how the owner will try to break it.</summary>

The abandoned pool prompt from the Afterlight article is the model. Name the
experiment, not only the product. Give one concrete scene in sensory detail.
Pick 2–3 hero moments that stress the hardest system, and put two extremes in
one frame so the hard part cannot hide. Say how the owner will use it, in
first person. Name how the owner will try to break it, and require the worst
view to match the best, with no cherry-picked angle. Ask for the rawest
material: uncut footage, real photos, real data. Constrain the method only
where the test needs it. Name the one key tradeoff and leave the call to the
agent. Start with a narrow first slice and ask for an early usable result.

The Afterlight build adds two more moves: write a beat-by-beat walkthrough of
each new area before building it, and keep the early build open so the owner
can try it and send notes while the work continues.

</details>

<details>
<summary><b>3. Vision becomes a bar and real references.</b> A real thing to beat, not a vibe.</summary>

Matt Shumer's Claude of Duty gives the loop: a real bar, a builder, a separate
harsh critic, a blind side-by-side comparison with the real product, one named
gap, and repetition until the build wins or ties.

The bar is a real artifact a fresh critic can open and match: uncut
no-commentary footage, a live page, a spec, a benchmark, or a measurable
property. The reference pack holds the raw material and verified links.
Generated or drawn concept frames can set composition, layout and light for
builders, but they are marked concept and never replace the bar.

</details>

<details>
<summary><b>4. The brief passes through sharpen and reframe.</b> Two separate passes turn a backlog brief into <code>GAUNTLET.md</code>.</summary>

In every skill, step 5 is the filter. Draft the prompt in the owner's voice,
then run poteto's pstack
[`sharpen`](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md)
and
[`reframe`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md)
as two separate passes.

- **`sharpen`** asks what a top professional would add, what the rawest
  material is, which methods and tools fit, and what outside the agent or
  owner would prove it right. It makes the draft deeper, not bigger.
  Experiments settle what they can; taste stays with the owner.
- **`reframe`** names the two or three problems the goal could mean, ranks
  8–12 expert terms with real sources, borrows from neighboring fields, and
  names what the owner missed, including critic validity, Goodhart's law and
  reward hacking. Then it rewrites the prompt with only the terms that earn a
  place.

For any product with a UI, both passes keep **progressive disclosure**: the
product shows only what the user needs now, in unlock order, with the smallest
first session that completes the core loop once, and critics count first-view
elements. The kit follows the same rule: every file starts with a summary, and
each builder or critic gets only its piece. The final checklist checks all of
it.

</details>

<details>
<summary><b>5. The loop and its critics stay honest.</b> Blind pairs, swapped order, and one named cheat.</summary>

Claude of Duty supplies the round protocol: build real output, critique blind
against the bar, state win, tie or lose per axis, send back the single biggest
gap, and stop only on a win or tie or an explicit stop. A live progress page
records every round.

- **Calibration.** Before a critic's verdicts count, it must find the owner's
  old complaints, from the calibration notes, on the old build.
- **Name the cheat.** Each critic names how a builder could pass the test
  without improving the product. That is the guard against Goodhart's law and
  reward hacking.
- **Swap the order.** Pairs are shuffled by script and judged twice with the
  order swapped. Zheng et al. and Wang et al. show that judges carry position
  and self-preference bias, and that swapping order flips verdicts.
- **Rank over many rounds.** Bradley-Terry over many blind pairs, from Chiang
  et al.'s Chatbot Arena work, ranks builds instead of trusting one verdict.
  Panels mix model families and track each judge's A-rate.
- **Pixels plus text.** Agents that play from pixels get a short text state
  too, because Paglieri et al.'s BALROG found long play from screenshots alone
  is weak.

</details>

<details>
<summary><b>6. Captures and bug reports are evidence, not opinions.</b> Same camera, same state, same exposure, or it does not count.</summary>

The Afterlight build gives the proof rules.

- **Capture cards.** Every capture records build, state, view, viewport,
  resolution, settings and action. Bar and build captures use the same recipe,
  with camera, state and exposure held fixed, so a changed angle or
  auto-exposure cannot fake a win.
- **On/off proofs.** To show what one feature adds, capture it on and off
  while everything else stays locked.
- **Bugs become regression checks.** An owner bug report is a symptom, not a
  diagnosis. Reproduce it from the reported view, action and state, find the
  cause, repeat the same movement after the fix, then check nearby views that
  share the system. Save the bug view and rerun it every round.
- **Live steering.** The owner's notes while a build is live become dated
  quotes and calibration items at round boundaries. The next round absorbs
  them without a restart.

</details>

<details>
<summary><b>7. The same chain runs at three budgets.</b> Same loop. Different wallet.</summary>

- **Gaunt-Lite** runs the whole chain with one agent: build, then critique in
  a separate pass from cleared context, using script-shuffled cards and
  measurements before taste, with state on the progress page.
- **John Wick** keeps the creative work and every creative verdict on the main
  model. Cheap workers get mechanical work under tight contracts: owned files,
  a proof command, an output format and a capture card.
- **Juice-Mode** swarms: department heads and parallel builders in worktrees,
  an independent critic bureau, QA with cold-use personas and saved regression
  views, and the harness's strongest persistent mode. The Afterlight build's
  split across rooms, water, toys, lighting and sound is the same move.

</details>

## Credits

This kit stands on other people's ideas. Kudos to all of them.

| Idea | From | What we took |
| --- | --- | --- |
| The master intent | gabriel (@gabriel1), [the master prompt (fix any vibecoded project)](https://x.com/gabriel1/status/2130749150522114306) | Read every backlog prompt raw with strong recency bias, infer the real intent from the 10% that matters, question big-picture decisions, simplify the core, and prove it works. |
| The quality loop | Matt Shumer, [Claude of Duty](https://github.com/mshumer/Claude-of-Duty/blob/main/prompt.md) | A real bar, a separate harsh critic, blind comparison with the real product, and repetition until the build wins. |
| The brief and the evidence rules | OpenAI, [Building a photorealistic browser game with GPT-6.3 Astra](https://developers.openai.com/blog/building-afterlight-with-astra) and its [example prompt](https://developers.openai.com/blog/building-afterlight-with-astra#what-you-can-try-today) | The brief patterns, walkthrough before building, owner steering while work continues, concept frames, matched captures, controlled on/off proofs, bug reproduction and regression checks. |
| The prompt rewrite | poteto's pstack, [`sharpen`](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md) and [`reframe`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) | Deeper not bigger, expert terms with real sources, neighboring fields, and the missing-concerns list. |
| Progressive disclosure | [NN/g, "Progressive Disclosure"](https://www.nngroup.com/articles/progressive-disclosure/); Andersen et al., "The impact of tutorials on games of varying complexity" (CHI 2012) | Show only what is needed now, in the product and in the kit. |
| Critic validity | Zheng et al., [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685); Wang et al., [Large Language Models are not Fair Evaluators](https://arxiv.org/abs/2305.17926); Chiang et al., [Chatbot Arena](https://arxiv.org/abs/2403.04132); Paglieri et al., [BALROG](https://arxiv.org/abs/2411.13543) | Position bias, order swaps, Bradley-Terry ranking, mixed model families, and pixels plus text state. |

## For maintainers

The three skills share the same steps and the same `references/` files. The
copies stay byte-identical: change a shared file in all three.
