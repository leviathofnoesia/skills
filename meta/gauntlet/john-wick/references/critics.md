# Make the critics count

A loop with weak critics climbs toward the critic, not toward the bar. The
owner sees the gap that the critic missed. These rules hold on any budget.
The skill's budget section decides who plays the critic.

## Before a critic's verdicts count

1. **Calibrate.** Give the critic the old build and nothing else. It must find
   the problems in the owner's calibration notes (see `harvest.md`) on its own.
   If it finds fewer than most of them, change the critic, not the build.
2. **Name the cheat.** The critic writes one sentence on how a builder could
   pass its test without improving the product. That cheat is then checked for
   every round.

## How a critic judges

- **Use the real output.** Run it, play it, click it. Do not judge a
  description, a diff or a plan.
- **Use it cold first.** Use it as a stranger would, thinking aloud, before
  reading anything the builder wrote.
- **Compare blind and in pairs.** Two items per call: our capture and the bar
  at the same moment. Strip names, logos and file names. Use a script to
  assign random A/B labels.
- **Swap the order.** Judge each pair twice with the order swapped. A verdict
  that flips is a tie.
- **Ask for evidence.** Each claim points at something visible in the
  capture.
- **Name one gap.** Name the biggest remaining gap and send it back as the next
  round's goal. Do not send a list.
- **Win, tie or lose.** Never "improved". A tie counts as a win.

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
