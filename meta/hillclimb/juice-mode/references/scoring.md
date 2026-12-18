# Make the score count

A loop with a weak scorer climbs toward the scorer, not toward the reference.
The owner sees the gap that the scorer missed. These rules hold on any budget.
The skill's budget section decides who plays the auditor.

## The hill climbing loop

The hill climbing loop is the outer loop over the inner build and
verification loops. Run the build on the fixed fixtures. Collect the traces,
outputs, measurements and scores. A fresh auditor reads those traces and
scores the result against the reference on the fixed rubric. Then one lever
changes the build or the thing that produces it, the fixtures are rerun and
the score is compared. Each cycle should make the next run more effective. The
return arrow does not just loop back: it changes what runs.

## Before an auditor's scores count

1. **Fresh agent every round.** The auditor must not be the agent that built
   or edited the current state. Start a new session, clear context or use a
   fresh subagent. Give it the real build, fixed fixtures, reference material,
   rubric and evidence only: no builder notes, no prior verdicts, no expected
   answers. If it cannot be fresh, say so and treat the result as self-review.
2. **Calibrate when possible.** With no old build or reactions, record the
   gap and use direct evidence. Otherwise give the auditor only the old build.
   It must find the problems in the owner's calibration notes (see
   `harvest.md`) on its own. If it finds fewer than most of them, change the
   auditor or rubric, not the build.
3. **Fix the rubric before round one.** Axes, weights, anchors, reference
   score and target score live in `SCORE.md`. The same rubric scores every
   round and the reference. Never move the rubric to pass a round. A rubric or
   grader change needs owner approval and a rescore of the reference and the
   current build.
4. **Name the cheat.** The auditor writes one sentence on how a builder could
   raise the score without improving the product, for example a staged angle,
   a changed exposure, a cherry-picked frame or a fix that works at only one
   saved fixture. That cheat is checked every round.

## How an auditor scores

- **Use the real output and its traces.** Run it, play it, click it, read the
  trace. Do not score a description, a diff or a plan.
- **Use it cold first.** Use it as a stranger would, before reading anything
  the builder wrote.
- **Measure first, then judge.** Run deterministic checks and fixed fixtures
  before any taste score: tests, counts, timings, pass rates, frame budgets,
  tool calls, cost. Record the raw numbers.
- **Match the fixtures.** Count only captures and runs made under the same
  card: input, state, view, viewport, resolution and settings. Strip names,
  logos and file names, and use a script to assign random A/B labels. A moved
  camera, changed exposure or changed input makes the pair invalid. See
  [fixtures.md](fixtures.md).
- **Swap the order.** Judge each subjective pair twice with the order swapped.
  A flip is inconclusive. Check for bias and repeat with fresh evidence.
- **Prove one lever at a time.** When a claim is about what one change adds,
  judge a controlled pair with that lever on and off. The camera, state,
  exposure, inputs and other settings stay fixed.
- **Ask for evidence.** Each score points at something visible in the capture,
  trace or measurement.
- **Score against the reference.** Give per-axis and overall scores on the
  fixed rubric, with the reference score beside them. Show the delta from the
  previous round. Never "improved" without a score delta and evidence.
- **Name one failure mode.** Name the single biggest remaining failure mode
  and send it back as the next round's one lever target. Do not send a list.
- **Keep, revert or narrow.** A keep needs a positive score delta on the
  target axis, no regression on the overall score, the freeze line held and
  all regression locks passing. A tie or a mixed result is a revert or a
  narrower lever, never a win. If identities are obvious or the auditor
  remembers the work, disclose that limit. Never label self-review blind.

After each lever, rerun the full fixture set and replay the path across
pieces. A shorter first screen can still make the next action impossible to
find. Check the promised payoff and preserved decisions, then record the
evidence, scores and next failure mode on the live page. If the same failure
mode persists, change the hypothesis or comparison rather than bundling more
edits into one lever. A missing prerequisite is a blocker, never a keep.

## Bug reports and regression views

Treat an owner's bug report as a symptom. The owner may name the wrong
system. Reproduce it from the reported view, action and state before scoring a
fix. Repeat the same view and movement after the fix, then check nearby views
or states that share the system. Rerun every saved regression lock each round.
A fix that fails its saved view, a neighbor view or a regression lock is a
revert.

## Over many rounds

- Rank builds against the reference with many pairwise votes (Bradley-Terry,
  as in Chatbot Arena), not on one verdict. Keep the per-round score ledger too.
- Track each judge's rate of picking A. A judge far from 50% is biased.
- Mix judges from different model families when you can. A model prefers
  output that looks like its own.
- Give agents that play from pixels a short text state as well. They are weak
  at long play from screenshots alone, and a failure can be the agent's, not
  the product's.
- Watch for Goodhart's law and reward hacking: a score that rises while the
  reference comparison and traces look worse is not a win.
- For sensitive changes, keep a human in the loop. Taste calls, freeze-line
  changes, rubric changes and deploys stay with the owner.

## Sources

- Runkle, S., "The Art of Loop Engineering", LangChain, 2026,
  https://www.langchain.com/blog/the-art-of-loop-engineering (background
  context: hill climbing as an outer loop over traces, harness updates and
  human oversight in model and agent development; these skills apply the
  pattern generally, not only to model work).
- Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena",
  2023, https://arxiv.org/abs/2306.05685 (position and self-preference bias).
- Wang et al., "Large Language Models are not Fair Evaluators", 2023,
  https://arxiv.org/abs/2305.17926 (order flips verdicts).
- Chiang et al., "Chatbot Arena", 2024, https://arxiv.org/abs/2403.04132
  (Bradley-Terry from blind pairs).
- Paglieri et al., "BALROG", 2024, https://arxiv.org/abs/2411.13543 (agents
  are weak at long play from pixels).
