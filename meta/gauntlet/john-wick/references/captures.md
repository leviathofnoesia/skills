# Capture evidence and regression views

A verdict needs evidence someone else can re-check. A screenshot alone loses
the state, view, settings and action that made it. Every capture used by a
builder, critic or QA carries a card.

## Capture card

Record with each capture:

- **Build:** commit or build ID, URL or route.
- **State:** save, progress, seed or fixture.
- **View:** camera pose or position and direction, area, viewport and
  resolution.
- **Settings:** exposure, motion blur, grain, quality or pixel budget, flags
  and feature toggles.
- **Action:** inputs, movement and timing, or the script that repeats them.
- **File:** path, plus a label-stripped copy for blind pairs.

For a nonvisual artifact, record the command, inputs, environment and actual
output.

## Matched captures

Capture the bar and our build at the same moment with the same recipe: state,
view, viewport, resolution and settings. Hold the camera pose, step, exposure
and motion or grain settings fixed where the bar allows it. If the exact match
is impossible, record the mismatch as a gap. Never hide it.

- Keep one recipe per bar moment in `CAPTURES.md`.
- Strip names, logos and file names from blind copies.
- Repeat the recipe from the same starting state every round.

## Controlled pair

To show what one feature adds, change one thing. Capture it on and off while
the camera, state, exposure and other settings stay locked. Use the same
method for before and after a claimed fix. State the one variable and the
fields held fixed. A moved camera or a changed exposure cannot prove a feature
works.

## Reproduce reported bugs

The owner reports a symptom, not the cause. Before you fix it:

1. Reproduce it from the owner's view, action and state as reported: where
   they were, which way they looked and what they did. If a fact is missing,
   list it as a gap and ask the owner.
2. Save the bad capture and its card.
3. Find the cause. Do not assume the system the owner named is the one at
   fault.
4. Fix it. Repeat the same view and movement, then check nearby views, states
   or routes that share the system. A fix that works in one screenshot is not
   done.
5. Turn it into a saved regression check when possible: a scripted camera
   pose, a frame diff at adjacent positions with motion and grain off, or a
   deterministic command or measurement. Record the view and the check in
   `CAPTURES.md`. Rerun it every later round and before a merge. A failure
   blocks the merge.

## Generated concept frames

A generated image may align builders on composition, layout, light and mood
before they model or code. Mark it `concept`, never `bar`. It cannot replace a
real bar, and critics do not score against it. Keep it next to matched
captures for builder direction only.
