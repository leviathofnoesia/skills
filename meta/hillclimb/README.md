# Hill Climb Loop

**Your build, scored against a reference. A fresh agent audits it every round.
Change one lever. Keep the win or revert. Climb until the score reaches the
reference.**

Three skills, one loop, three budgets. Each skill first writes the kit the
loop runs on: the owner's target and freeze line, one reference and fixed
score rubric, verified references, fixed fixtures and regression locks, and a
loop prompt in the owner's voice. Then it runs the climb.

A hill climbing loop is the outer loop over the build and its verification
loop. Each cycle reads traces from fixed runs, has a fresh agent score the
result against the reference, and reaches inside to change the build or the
thing that produces it, so the next run is better. LangChain's "The Art of
Loop Engineering" describes this pattern in the context of model and agent
harness development. These skills apply it to any project: games, apps,
writing, art, docs or agents.

## Hill climb vs gauntlet

| | Gauntlet loop | Hill climb loop |
| --- | --- | --- |
| Goal | Build something and beat the best thing in its genre | Improve the current build until its score reaches a fixed reference |
| Measure | Win, tie or lose in a blind side-by-side pair | Per-axis and overall score on a fixed rubric, compared to the reference score |
| Lens | Fresh critic compares two artifacts | Fresh agent audits scores and run traces vs the reference |
| Round | Build a piece, compare, fix the biggest gap | Run fixed fixtures, collect traces, fresh audit, change one lever, remeasure |
| Decision | Win, tie or lose | Keep, revert or narrow the lever |
| Memory | Progress page of comparisons | Score ledger, pinned best state and regression locks |

A hill climb climbs one wall with a fixed ruler. It does not inflate the score
or bundle several changes. One dominant failure mode per round, one lever,
then remeasure on the same fixtures.

## Pick your fighter

| Skill | Pick it when | How it gets fresh eyes |
| --- | --- | --- |
| 🪫 [**Hill Climb Lite Loop**](./hillclimb-lite-loop/) | Low limits. One agent. No subagents. | A fresh pass from cleared context or a new session every round, fixed fixtures, scripted scoring and measurements before taste. |
| 🧃 [**Juice-Mode**](./juice-mode/) | Huge limits. Swarms. Ultra or persistent mode. | Parallel builders in worktrees, fresh multi-model scorer panels, and QA. |
| 🐕 [**John Wick**](./john-wick/) | Cheap subagents (OpenCode with DeepSeek, free tiers, a second cheap plan). | Cheap workers run fixtures and measurements. The main model keeps every creative call, the one lever and every fresh audit score. |

Call the one you want by name. Each is complete on its own, and none of them
calls another.

## One round, in 20 seconds

```mermaid
flowchart LR
  A[Every backlog prompt<br/>+ current build] --> B[Target & freeze line]
  B --> C[Reference & rubric]
  C --> D[Fixed fixtures]
  D --> E[CLIMB.md]
  E --> F[Baseline score]
  F --> G[Fresh agent audits<br/>score vs reference]
  G --> H[One dominant failure]
  H --> I[Change one lever]
  I --> J[Remeasure same fixtures]
  J --> K{Score up?<br/>Freeze line & locks hold?}
  K -- no --> L[Revert or narrow] --> G
  K -- yes --> M[Keep & lock regression] --> G
  M -- target reached --> N[Done]
```

1. **Harvest** every prompt, note, correction and trace, raw. Newest wins.
2. **Target** the real intent, hero moments, walkthrough, unlock order, owner
   quotes, freeze line and done-means.
3. **Reference and score**: the strongest real thing a fresh agent can open
   and score, with fixed rubric anchors, reference score and target score.
4. **References and fixtures**: uncut footage, papers, docs, and a fixed card
   for each fixture so reference and build run the same way. Save per-round
   traces and regression locks for reported bugs.
5. **Prompt**: draft it in the owner's voice, then run `sharpen` and `reframe`
   as two separate passes.
6. **Run**: baseline, then each round a fresh agent audits the build on a
   score against the reference, names one failure mode, changes one lever,
   remeasures and keeps or reverts. Hand the owner a usable build early.
   Their notes steer the next round without a restart.

## What lands in your project

One folder, such as `hillclimb/`:

| File | What it holds |
| --- | --- |
| `TARGET.md` | Real intent, hero moments, walkthrough, unlock order, owner quotes, freeze line, done-means. |
| `SCORE.md` | The reference, fixed rubric and anchors, reference score, baseline and target score, scoring rules. |
| `REFERENCES.md` | One line per piece of raw material, pointing into `refs/`. |
| `refs/` | Footage with timestamps, papers, moodboards, docs, concept frames. |
| `FIXTURES.md` | Fixture cards, matched captures, controlled on/off pairs, bug views and regression locks. |
| `captures/`, `traces/` | Captured evidence and per-round run traces with tool calls, outputs and grader feedback. |
| `CLIMB.md` | The loop prompt, in the owner's voice. The thing that actually runs. |

While the loop runs, a live progress page (or `PROGRESS.md`) records every
round: the traces, score before → after, reference score, the one failure
mode, the one lever, the keep/revert verdict and the next gap.

## Why it works: the chain

The ideas are not separate modules. They form one chain from a pile of backlog
prompts and an existing build to a score that reaches the reference. Each link
fixes a different way a loop fails. Open any link for the full story.

<details>
<summary><b>1. Backlog prompts and the current build become the target and freeze line.</b> Read it all, raw, newest first. Preserve active decisions and say what must not change.</summary>

Start from [gabriel's master
prompt](https://x.com/gabriel1/status/2130749150522114306). Read every prompt,
note, correction and transcript about the project, raw, not summaries, with
strong recency bias. Recent prompts outrank old wishes unless the older one is
still a clear must. Step back and infer what the owner is trying to get.
Compress repetition and keep every active decision. Question the big-picture
decisions. Write that real intent in the owner's wording as the target. The
freeze line names what must stay fixed in every round, so the climb cannot
cheat by moving the goal or breaking what already works.

</details>

<details>
<summary><b>2. Intent becomes a target a fresh agent can score.</b> One concrete scene, hero moments, and how the owner will try to break it.</summary>

The abandoned pool prompt from the Afterlight article is the model. Name the
experiment, not only the product. Give one concrete scene in sensory detail.
Pick 2–3 hero moments that stress the hardest system, and put two extremes in
one frame so the hard part cannot hide. Say how the owner will use it, in
first person. Name how the owner will try to break it, and require the worst
view to match the best, with no cherry-picked angle. Ask for the rawest
material: uncut footage, real photos, real data, real traces. Constrain the
method only where the test needs it. Name the one key tradeoff and leave the
call to the agent. Start with a narrow first slice and ask for an early usable
result.

The Afterlight build adds two more moves: write a beat-by-beat walkthrough of
each new area before building it, and keep the early build open so the owner
can try it and send notes while the work continues.

</details>

<details>
<summary><b>3. A real reference becomes a fixed score.</b> A ruler to climb against, not a vibe and not a moving target.</summary>

Matt Shumer's Claude of Duty supplied the comparison discipline: a real
reference, a separate harsh critic, blind side-by-side comparison with the real
product, and a reason to prefer one over the other. Here that becomes a score.
The reference is a real artifact or measurement a fresh agent can open: uncut
no-commentary footage, a live page, a spec, a benchmark or a trace set. The
rubric fixes axes, weights, anchors and the reference score before round one.
Generated concept frames can set composition, layout and light for builders,
but they are marked concept and never replace the reference or its score.

</details>

<details>
<summary><b>4. The brief passes through sharpen and reframe.</b> Two separate passes turn a backlog brief into <code>CLIMB.md</code>.</summary>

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
  names what the owner missed, including scorer validity, Goodhart's law and
  reward hacking. Then it rewrites the prompt with only the terms that earn a
  place.

For any product with a UI, both passes keep **progressive disclosure**: the
product shows only what the user needs now, in unlock order, with the smallest
first session that completes the core loop once, and auditors count first-view
elements. The kit follows the same rule: every file starts with a summary, and
each builder or auditor gets only its piece. The final checklist checks all of
it.

</details>

<details>
<summary><b>5. A fresh agent audits the score every round. One lever. Keep or revert.</b> Hiring a new agent every time keeps the audit honest.</summary>

The hill climb workflow comes from xQc, as clipped and quoted by
[@poemandres_](https://x.com/poemandres_/status/2133703772400664650) and
[@aGim_asf](https://x.com/aGim_asf/status/2133721404977910152): "hill climb
looping with hiring a new agent every time, and auditing itself on a score,
compared to the reference, looping and looping the process over again."
For more context on the pattern, LangChain's "The Art of Loop Engineering"
describes a related outer loop for model and harness development: traces from
runs feed an analysis agent that rewrites the harness config, so each cycle
makes the inner loop more effective. That is background on loop structure, not
the scope of these skills.

Each round runs the fixed fixtures, records the traces, and gives a fresh agent
who did not build the current state only the build, reference, rubric,
fixtures and evidence. It scores the build against the reference, names the
single dominant failure mode and names the cheat. Then one lever changes the
build or harness. The fixtures are rerun and a fresh agent scores again. Keep
only if the target score improves, the overall score does not regress, the
freeze line holds and regressions pass. Otherwise revert or narrow it. Lock
every kept lever with a regression check that would have failed before it.
Never weaken a gate or move the rubric to pass a round.

The validity rules still hold: calibration, the named cheat, swapped order,
Bradley-Terry ranking over many rounds, mixed model families and pixels plus
text state. A score that rises while the reference comparison and traces look
worse is reward hacking, not a win.

</details>

<details>
<summary><b>6. Fixtures and traces are evidence, not opinions.</b> Same input, same camera, same state, same exposure, or it does not count.</summary>

The Afterlight build gives the proof rules.

- **Fixture cards.** Every fixture records build, input, state, view, viewport,
  resolution, settings and action. Reference and build runs use the same recipe,
  with camera, state and exposure held fixed, so a changed angle or
  auto-exposure cannot fake a climb. A moving fixture is noise.
- **Traces.** Each round saves what the build actually did: tool calls, outputs,
  retries, timing, cost and grader feedback. The fresh auditor reads the trace
  as well as the score.
- **On/off proofs.** To show what one lever adds, capture it on and off while
  everything else stays locked.
- **Bugs become regression locks.** An owner bug report is a symptom, not a
  diagnosis. Reproduce it from the reported view, action and state, find the
  cause, repeat the same movement after the fix, then check nearby views that
  share the system. Save the bug view and rerun it every round. Every kept lever
  gets a lock that would have failed before it.
- **Live steering.** The owner's notes while a build is live become dated
  quotes and calibration items at round boundaries. The next round absorbs
  them without a restart.

</details>

<details>
<summary><b>7. The same chain runs at three budgets.</b> Same loop. Different wallet.</summary>

- **Hill Climb Lite** runs the whole chain with one agent: build, then a fresh
  audit pass from cleared context or a new session, fixed fixtures, scripted
  scoring and measurements before taste, with state on the progress page.
- **John Wick** keeps the creative work, the one lever and every fresh audit
  score on the main model. Cheap workers get mechanical work and fixed-fixture
  measurement under tight contracts: owned files, a proof command, an output
  format, a fixture card and a trace.
- **Juice-Mode** swarms: parallel builders in worktrees split by what each part
  needs, fresh multi-model scorer panels, QA with cold-use personas and saved
  regression locks, and the harness's strongest persistent mode. Only one lever
  is accepted per round, stalled tracks lose capacity, and capacity moves to
  the largest unresolved failure mode.

</details>

## Credits

This kit stands on other people's ideas. Kudos to all of them.

| Idea | From | What we took |
| --- | --- | --- |
| The hill climb loop | xQc's workflow, clipped and quoted by [p0e (@poemandres_)](https://x.com/poemandres_/status/2133703772400664650) and [aGim (@aGim_asf)](https://x.com/aGim_asf/status/2133721404977910152) | Hire a fresh agent every round, audit the build on a score against the reference, loop the process again. |
| Hill climbing as an outer loop (background context) | Sydney Runkle, [The Art of Loop Engineering](https://www.langchain.com/blog/the-art-of-loop-engineering), LangChain, 2026 | Context for hill climbing as a loop over traces that improves the thing that runs, with human oversight on sensitive changes. That article is about model and harness development; these skills are general project loops, not a model-development method. |
| The master intent | gabriel (@gabriel1), [the master prompt (fix any vibecoded project)](https://x.com/gabriel1/status/2130749150522114306) | Read every backlog prompt raw with strong recency bias, infer the real intent from the 10% that matters, question big-picture decisions, simplify the core, and prove it works. |
| The comparison loop and reference discipline | Matt Shumer, [Claude of Duty](https://github.com/mshumer/Claude-of-Duty/blob/main/prompt.md) | A real reference, a separate harsh critic, blind comparison with the real product, and a reason to prefer one over the other. |
| The brief and the evidence rules | OpenAI, [Building a photorealistic browser game with GPT-6.3 Astra](https://developers.openai.com/blog/building-afterlight-with-astra) and its [example prompt](https://developers.openai.com/blog/building-afterlight-with-astra#what-you-can-try-today) | The brief patterns, walkthrough before building, owner steering while work continues, concept frames, matched captures, controlled on/off proofs, bug reproduction and regression checks. |
| The prompt rewrite | poteto's pstack, [`sharpen`](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md) and [`reframe`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) | Deeper not bigger, expert terms with real sources, neighboring fields, and the missing-concerns list. |
| Progressive disclosure | [NN/g, "Progressive Disclosure"](https://www.nngroup.com/articles/progressive-disclosure/); Andersen et al., "The impact of tutorials on games of varying complexity" (CHI 2012) | Show only what is needed now, in the product and in the kit. |
| Scorer validity | Zheng et al., [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685); Wang et al., [Large Language Models are not Fair Evaluators](https://arxiv.org/abs/2305.17926); Chiang et al., [Chatbot Arena](https://arxiv.org/abs/2403.04132); Paglieri et al., [BALROG](https://arxiv.org/abs/2411.13543) | Position bias, order swaps, Bradley-Terry ranking, mixed model families, and pixels plus text state. |

## For maintainers

The three skills share the same steps and the same `references/` files. The
copies stay byte-identical: change a shared file in all three.
