# Make the critics count

A loop with weak critics climbs toward the critic, not toward the bar. The
owner sees the gap that the critic missed. These rules hold on any budget.
The skill's budget section decides who plays the critic.

## Before a critic's verdicts count

1. **Calibrate when possible.** With no old build or reactions, record the
   gap and use direct evidence. Otherwise give the critic only the old build.
   It must find the problems in the owner's calibration notes (see `harvest.md`) on its own.
   If it finds fewer than most of them, change the critic, not the build.
2. **Name the cheat.** The critic writes one sentence on how a builder could
   pass its test without improving the product, for example a staged angle, a
   changed exposure, a cherry-picked frame or a fix that works at only one
   saved view. That cheat is checked for every round.

## How a critic judges

- **Use the real output.** Run it, play it, click it. Do not judge a
  description, a diff or a plan.
- **Use it cold first.** Use it as a stranger would, thinking aloud, before
  reading anything the builder wrote.
- **Match the conditions.** Count only captures made under the same card:
  state, view, viewport, resolution and settings. Strip names, logos and file
  names, and use a script to assign random A/B labels. A moved camera or a
  changed exposure makes the pair invalid. See [captures.md](captures.md).
- **Swap the order.** Judge each pair twice with the order swapped. A flip is inconclusive. Check for bias and repeat with fresh evidence.
- **Prove one feature at a time.** When a claim is about what one system adds,
  judge a controlled pair with that system on and off. The camera, state,
  exposure and other settings stay fixed.
- **Ask for evidence.** Each claim points at something visible in the
  capture.
- **Name one gap.** Name the biggest remaining gap and send it back as the next
  round's goal. Do not send a list.
- **Win, tie or lose.** Never "improved". A tie leaves the piece open.
  For a threshold, meeting the stated target is a win. If identities are
  obvious or the builder remembers the work, disclose that limit. Use an
  independent measurement where possible. Never label self-review blind.

After each change, replay the path across pieces. A shorter first screen
can still make the next action impossible to find. Check the promised payoff
and preserved decisions, then record the evidence and biggest gap on the
live page. If the same gap persists, change the hypothesis or comparison.
A missing prerequisite is a blocker, never a win.

## Bug reports and regression views

Treat an owner's bug report as a symptom. The owner may name the wrong system.
Reproduce it from the reported view, action and state before judging a fix.
Repeat the same view and movement after the fix, then check nearby views or
states that share the system. Rerun every saved regression check each round.
A fix that fails its saved view, a neighbor view or a regression check is a
lose.

## Over many rounds

- Rank builds against the bar with many pairwise votes (Bradley-Terry, as in
  Chatbot Arena), not on one verdict.
- Track each judge's rate of picking A. A judge far from 50% is biased.
- Mix judges from different model families when you can. A model prefers
  output that looks like its own.
- Give agents that play from pixels a short text state as well. They are weak
  at long play from screenshots alone, and a failure can be the agent's, not
  the product's.

## Sources

- Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena",
  2023, https://arxiv.org/abs/2306.05685 (position and self-preference bias).
- Wang et al., "Large Language Models are not Fair Evaluators", 2023,
  https://arxiv.org/abs/2305.17926 (order flips verdicts).
- Chiang et al., "Chatbot Arena", 2024, https://arxiv.org/abs/2403.04132
  (Bradley-Terry from blind pairs).
- Paglieri et al., "BALROG", 2024, https://arxiv.org/abs/2411.13543 (agents
  are weak at long play from pixels).
