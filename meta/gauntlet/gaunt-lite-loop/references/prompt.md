# Write, sharpen and reframe the prompt

## 1. Draft

Learn from two exemplars.

**Claude of Duty** (Matt Shumer,
https://github.com/mshumer/Claude-of-Duty/blob/main/prompt.md) supplies the
loop: a goal, a real bar, builders, a separate harsh critic, a blind
side-by-side comparison with the real product, and repetition until the build
wins.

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
| The rawest material | "Study real photos for scale, materials and light" | Real photos, uncut footage or real data, and what to take from them. |
| Method without architecture | "Build the scene in code" | Constrain only what makes the test honest. |
| Name the key tradeoff, leave the call | "Work out what you can bake ahead of time and what needs to react as I move" | Name the one tradeoff that decides quality and let the agent work it out. |
| A narrow start | "Start with one room" | Name the first slice. |
| An early, usable result | "Give me a local link as soon as I can walk around" | Ask for the first usable build early, then keep improving it. |

Write it in the owner's voice, in first person and plain words. Use paragraphs,
not bullet lists. Name no frameworks or techniques unless they are the test.

```
Build me [the most X Y you can get running in Z]. I want to see how far we can push [hard thing].

I'm imagining [one concrete place and moment, in sensory detail, with a contrast].
I want to see [hero moment 1] and [hero moment 2].

I want to feel like [how I use it, first person]. Let me [ways I will try to break it].
[The worst view] should be just as convincing as [the best view].

Study [rawest material] for [what to take]. [Method constraint]. Work out [the key tradeoff].

The bar is [the real thing that owns each moment]. [LOOP PARAGRAPH: copy it from
the end of SKILL.md and fill it in.]

Start with [first slice]. Give me [a link or build] as soon as I can [use it].
```

Do not prescribe the architecture, the split or a round count. The loop paragraph
says who builds, who judges and how hard to run.

## 2. Sharpen: make it deeper, not bigger

Based on pstack `sharpen`
(https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md).
Before you rewrite the draft, answer these four questions:

1. What would a top professional do here that the owner did not ask for? For
   example: a vertical slice first, or cold playtests where the tester thinks
   aloud.
2. What is the rawest material? For example: uncut footage instead of store
   shots, exported builds instead of editor captures, and the owner's exact
   quotes.
3. Which methods and tools would they use?
4. What, other than the agent or the owner, would show that the result is
   right? For example: critic agreement with the calibration set, real
   playtesters and measured numbers.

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
   each term, give its meaning, the part of the vision it names, a real
   source you opened, and what to ask an agent for.
3. Pick 2–3 neighboring fields that solved the same problem. Say what carries
   over and where the analogy breaks.
4. Name what the owner did not mention but should care about. Critic validity
   is almost always on this list: Goodhart's law, reward hacking, and judges
   that miss what the owner sees.
5. Rewrite the prompt with the terms that earned a place.

For any product with a UI, always include **progressive disclosure**. The
builders apply it to every screen, intro, tutorial step and tooltip. The
critics check it with a first-view count: what a cold user sees, and what
appeared before the user needed it. Sources: NN/g, "Progressive Disclosure"
(https://www.nngroup.com/articles/progressive-disclosure/), and Andersen et
al., "The impact of tutorials on games of varying complexity" (CHI 2012).

## 4. Final prompt checklist

- [ ] In the owner's voice. Point to `VISION.md` and
      `REFERENCES.md`; do not paste their contents.
- [ ] One concrete scene, with 2–3 hero moments that stress the hardest
      system.
- [ ] Names how the owner will try to break it, and requires the worst view or
      path to match the best one.
- [ ] Names the one key tradeoff and leaves the decision to the agent.
- [ ] Names a narrow first slice and asks for a usable build as soon as it
      works.
- [ ] Names the bar in one sentence and the rawest material for it.
- [ ] The loop paragraph comes from SKILL.md and follows
      `critics.md`: cold use, blind pairs with the order swapped, calibration
      against the owner's notes, and one named cheat.
- [ ] Each builder and critic gets only its piece of the vision and the
      references.
- [ ] For a UI: builders apply progressive disclosure to every screen, intro
      and tutorial, following the unlock order in the vision. Critics check
      each first view for things shown too early.
- [ ] Experiments settle what they can. Taste calls go to the owner.
- [ ] A live progress page: pieces, rounds, before and after captures, and the
      current verdict.
- [ ] The run ends with a build that real people can test, plus questions for
      them.
