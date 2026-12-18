# Pin fixtures, traces and regression locks

A hill climb is only honest if every round measures the same thing. A moving
fixture is noise. A score without its trace or evidence cannot tell the next
round what to change. Every capture, command and run used by a builder,
auditor or QA carries a card and a trace.

## Fixture card

Record with each fixture:

- **Build:** commit or build ID, URL or route.
- **Input:** prompt, seed, dataset row, task or case. Pin the exact version.
- **State:** save, progress, seed or fixture.
- **View:** camera pose or position and direction, area, viewport and
  resolution.
- **Settings:** exposure, motion blur, grain, quality or pixel budget, flags
  and feature toggles.
- **Action:** inputs, movement and timing, or the script that repeats them.
- **File:** path, plus a label-stripped copy for blind pairs.
- **Freeze:** what must stay unchanged between the reference and the build.

For a nonvisual artifact, record the command, inputs, environment and actual
output. For an agent or harness, also save the trace: messages, tool calls,
tool results, retries, wall time, token or cost counts and grader feedback.

For every round, save per-fixture:
- the command or script that ran it
- the trace or recording
- the raw score and grader feedback
- the overall score and the reference score

## Matched captures

Capture the reference and our build at the same moment with the same recipe:
state, view, viewport, resolution and settings. Hold the camera pose, step,
exposure and motion or grain settings fixed where the reference allows it. If
the exact match is impossible, record the mismatch as a gap. Never hide it.

- Keep one recipe per reference moment in `FIXTURES.md`.
- Strip names, logos and file names from blind copies.
- Repeat the recipe from the same starting state every round.

## Controlled pair

To show what one lever adds, change one thing. Capture or run it on and off
while the camera, state, exposure, inputs and other settings stay locked. Use
the same method for before and after a claimed fix. State the one variable and
the fields held fixed. A moved camera, a changed exposure or a new input cannot
prove a lever works.

## Reproduce reported bugs

The owner reports a symptom, not the cause. Before you fix it:

1. Reproduce it from the owner's view, action and state as reported: where
   they were, which way they looked and what they did. If a fact is missing,
   list it as a gap and ask the owner.
2. Save the bad capture, the run trace and its card.
3. Find the cause. Do not assume the system the owner named is the one at
   fault.
4. Fix it. Repeat the same view and movement, then check nearby views, states
   or routes that share the system. A fix that works in one screenshot is not
   done.
5. Turn it into a saved regression lock when possible: a scripted camera pose,
   a frame diff at adjacent positions with motion and grain off, or a
   deterministic command, test or measurement. Record the fixture and the
   check in `FIXTURES.md`. Rerun it every later round and before a keep. A
   failure blocks the keep.

## Regression locks

Every kept lever gets a regression lock that would have failed before the
lever and passes after it. A lock is a fixture, not a sentence: a command, an
eval case, a capture check or a test. Rerun all locks every round. Never delete
or loosen a lock to make a round pass. If a lock is wrong, fix it only with
owner approval and record why.

## Generated concept frames

A generated image may align builders on composition, layout, light and mood
before they model or code. Mark it `concept`, never `reference`. It cannot
replace a real reference, and auditors do not score against it. Keep it next
to matched captures for builder direction only.
