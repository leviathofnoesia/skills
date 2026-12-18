# Write, sharpen and reframe the prompt

## 1. Draft

Learn from three exemplars.

**Claude of Duty** (Matt Shumer,
https://github.com/mshumer/Claude-of-Duty/blob/main/prompt.md) supplies the
comparison rule: a real reference, a separate harsh critic, a blind
side-by-side comparison with the real product and a reason to prefer one over
the other.

**The abandoned pool prompt** supplies the brief. It asks for "the most
photorealistic first-person experience you can get running in a browser". The
setting is an abandoned, filthy municipal pool, with low late-afternoon sun
coming through holes in the roof. These are its patterns:

| Pattern | In the pool prompt | What to write |
| --- | --- | --- |
| Frame an experiment | "see how far we can push a custom global illumination system" | Name the hard thing you are testing, not only the product. |
| One concrete scene | an empty pool, broken tiles, a little water in the deep end, traces of squatters | One specific place and moment of use, in sensory detail. |
| Details that stress the hard part | sun on wet tiles; light on "a wall the sun never touches" | Each detail is a test of the hardest system. Name 2–3 of these hero moments. |
| Contrast | filthy inside, beautiful sunny day outside | Put two extremes in one frame so the hard part cannot hide. |
| The judge's body | "walking through this place with a body camera" | Say how the owner will use it, in first person. |
| No cherry-picked angle | "walk right up to things, look down at my feet and turn around"; "the view back … just as convincing as the opening shot" | Name the ways the owner will try to break it, and require the worst view to match the best one. |
| The rawest material | "Study real photos for scale, materials and light" | Real photos, uncut footage, real data or real traces, and what to take from them. |
| Method without architecture | "Build the scene in code" | Constrain only what makes the test honest. |
| Name the key tradeoff, leave the call | "Work out what you can bake ahead of time and what needs to react as I move" | Name the one tradeoff that decides quality and let the agent work it out. |
| A narrow start | "Start with one room" | Name the first slice. |
| Walkthrough before a new area | "Walk me through the transition and what I'd see and hear room by room. Don't implement it yet." | Ask for the beat-by-beat walkthrough before building a new area, so the owner can steer it. |
| An early, usable result | "Give me a local link as soon as I can walk around" | Ask for the first usable build early, then keep improving it. |
| Play it while you build | "I opened the local URL it gave me and walked around" | Keep the early build open so the owner can send notes while the loop runs, without a restart. |
| A report you can reproduce | "The light blinks in this corridor as I walk in and out." | Reproduce from the owner's view and action, save the fixture trace, repeat the movement and keep a regression lock. |
| Proof of the feature, not the angle | bounced light on and off with the camera and exposure held fixed | Judge matched fixtures and controlled on/off pairs. |

**The hill climbing loop** (xQc's workflow, shared by aGim on X) supplies the
round: hire a fresh agent every round, audit the build on a score against the
reference, collect traces, change one lever, remeasure, keep or revert, and
loop again. LangChain's "The Art of Loop Engineering" gives related background
on hill climbing as an outer loop, in the context of model and harness work
rather than general projects.

Write a short first-person brief. Fill the brackets with project facts.
Keep research notes and the full walkthrough in the kit. Adapt the physical
examples to the task. Preserve explicit limits and choices through both rewrites.

```
Hill-climb [target from TARGET.md] toward [reference from SCORE.md].
Current baseline: [score]. Target: [score].

Keep [freeze line from TARGET.md] unchanged. When I [action in a specific
situation], I should [experience the payoff]. Even if I [stress the weak
path], [second observable moment]. Study [specific source and moment in
REFERENCES.md] for [what to borrow]. The reference is [one sentence naming
the comparison, rubric and reach score]. Work out [decisive tradeoff].
Prototype alternatives where evidence can settle it. [For UI, specify what I
see first, what stays hidden and what reveals it.] Start with [smallest
usable slice]. Walk me through new areas before building them. Give me
[usable result] early and fold in my notes as you go.

Split the work into one lever per round. [Insert this skill's role
paragraph.] Every round, run the same fixed fixtures in FIXTURES.md and save
the traces. Hire a fresh agent that did not build the current state: give it
the real build, fixtures, reference and rubric only. Have it use the build
cold, score every axis and the whole result against the reference, name the
single dominant failure mode and name how a builder could raise the score
without improving the build. Keep builder notes and prior verdicts out of
review. Calibrate on prior failures where available.

Change one lever: the smallest change in the build or harness that targets
that failure mode. State the hypothesis: if we X, score Y should move because
Z. Change nothing else. Rerun the same fixtures and all saved regression
locks. Hire a fresh auditor to score again, blind where possible, with the
order swapped. A flip is inconclusive. Compare before → after on the target
metric and overall score against the reference. Keep the lever only if the
score improves, the freeze line holds and regressions pass; otherwise revert
or narrow it. Never weaken a gate or move the rubric. Reproduce my bug
reports, recheck the same and nearby cases and isolate feature claims with
matched on/off runs. After each change replay the whole journey from a fresh
start, then vary the timing, route or subject. Show the worst attempt
alongside the best. Record the round on the live page: fixture, traces,
before → after score, reference score, hypothesis, one lever, verdict and
next failure mode. For an overhaul name every required subject and its
substantive change. Track attempts separately from keeps. Keep going until
the build reaches [target score] or I stop you.
```

Replace the last sentence with any requested stop condition. At a limit,
report remaining gaps honestly. For a single artifact, inline the relevant
facts in place of file pointers. For nonvisual work, use matched inputs and
actual outputs or measurements.

## 2. Sharpen: make it deeper, not bigger

Based on pstack `sharpen`
(https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md).
Before you rewrite the draft, answer these four questions:

1. What would a top professional do here that the owner did not ask for? For
   example: a vertical slice first, cold playtests, a walkthrough before a new
   area, matched fixtures and on/off proofs,
   saved traces, or a regression lock from every reported bug.
2. What is the rawest material? For example: uncut footage instead of store
   shots, exported builds instead of editor captures, real run traces instead
   of summaries, and the owner's exact quotes.
3. Which methods and tools would they use? Include the traces and score
   grader the outer loop reads.
4. What, other than the agent or the owner, would show that the result is
   right? For example: a fixed rubric, fresh-agent agreement with the
   calibration set, real playtesters and measured numbers.

Then rewrite. When an experiment can settle a choice, the prompt asks the agent
to prototype both options and decide from what it saw. Choices that no
experiment can settle, such as taste, names or cutting a system, stay with the
owner.

## 3. Reframe: use the expert words

Based on pstack `reframe`
(https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md).

1. If the goal could describe two or three different problems, name them, give
   the sign that tells each one apart, and pick the most likely.
2. List 8–12 expert terms, ranked by how much each would change the build. For
   each term, give its meaning, the part of the target it names, a real
   source you opened, and what to ask an agent for.
3. Pick 2–3 neighboring fields that solved the same problem. Say what carries
   over and where the analogy breaks.
4. Name what the owner did not mention but should care about. Scorer validity
   is almost always on this list: Goodhart's law, reward hacking, moving
   fixtures, and judges that miss what the owner sees.
5. Rewrite the prompt with the terms that earned a place.

For any product with a UI, always include **progressive disclosure**. The
builders apply it to every screen, intro, tutorial step and tooltip. The
auditors check it with a first-view count: what a cold user sees, and what
appeared before the user needed it. Sources: NN/g, "Progressive Disclosure"
(https://www.nngroup.com/articles/progressive-disclosure/), and Andersen et
al., "The impact of tutorials on games of varying complexity" (CHI 2012).

## 4. Check the rewrite

Read it without this guide. Keep the strongest change from each pass in
the actual request. A technical term earns space only if it changes an action
or a judgment. Verify each cited source uses the term that way.

For example, "make onboarding intuitive" could become "I want to finish my
first order without a tour. Show me the order and the next action. Reveal
the queue when a second order arrives. Watch a cold user try both orders
without hints and compare where they hesitate with the reference run."

Check the references resolve, the role split survived and the final result
is usable by real people. Give them questions about the remaining uncertainty.
