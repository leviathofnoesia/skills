# Choose the bar

The bar is the real thing a critic puts next to the build and compares.
Matt Shumer's Claude of Duty prompt used real Call of Duty screenshots: a
shipped product that any fresh critic could open and judge blind. Find the
thing that plays that role for this project.

## Tests for a bar

A good bar passes all five:

1. **Openable.** A critic can load it now: a file, a frame, a page, a number.
   "As good as Stripe" is not a bar. Stripe's checkout page, captured at the
   same step, is.
2. **Same moment.** It shows the same moment of use as the piece being
   judged: the first screen, the first payday, the first error.
3. **Best in class for that moment.** Different pieces can have different
   bars. One product rarely owns every moment.
4. **Fair.** Hide identities when possible. When the source is recognizable,
   disclose that and use matched tasks with observable outcomes.
5. **Reproducible.** The bar and our build can be captured with the same
   recipe: same starting state, view or step, viewport, resolution and
   settings. A frame without its moment cannot be matched. See
   [captures.md](captures.md).

## Bars by kind of project

| Project | Rawest bar | Measurable fallback |
| --- | --- | --- |
| Game | frames from uncut no-commentary footage of the best game at the same moment | time to first goal, cold-play stuck rate |
| App or site | screen recordings or live pages of the best product at the same step | task success and time on a cold run, first-view element count |
| Visual or 3D | real photos or film stills for scale, material and light | frame time, measured luminance, scale checks |
| Library or tool | the best library's docs and API for the same task, its benchmark | benchmark numbers, spec test vectors |
| Writing or docs | the best published piece in the genre | a reader's comprehension questions answered cold |

If no real comparable exists, the bar is a measurable property any critic can
check without taste: a frame budget, an error bound, a pass rate. Say which.

A generated or concept image is not a bar. It can show builders the intended
composition, light or layout. Only a real artifact owns the bar.

## The sentence

State the bar in one sentence: what it is, for which moments, and how the
critic compares. Example:

> The bar is frames from uncut no-commentary footage of the genre's best games
> at the same moment of play, captured and compared blind and in pairs with
> our exported build at that same moment, view and settings.
