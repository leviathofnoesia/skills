# Build the reference pack

The pack gives builders and critics real things to look at. Without it, a
critic compares the build with its own memory of a product.

## Map before you search

List the pieces of the vision first, such as onboarding, the core screen, the
payoff moment and the art direction. For each piece, name the moment of use
and the product that does it best. Search only for those moments.

## Kinds of reference

Gather these kinds, in order of value. Use the row that fits the project.

1. **Uncut recordings of real use.** Games: "no commentary", "longplay" or
   "part 1" videos that start from a new game. Apps and sites: product tours,
   real user screen recordings, or the live product captured step by step.
   Trailers, store screenshots and landing pages are marketing: use them for
   mood, not as the bar. Record the timestamp of each moment you will compare.
2. **The owner's named references.** Every product the owner named in the
   harvest gets at least one entry.
3. **Close comps.** Products with the same mechanic or job that the owner did
   not name. Say why each one is close.
4. **Papers.** arXiv or conference papers on the mechanics, the domain and the
   evaluation method. Always include critic validity (see `critics.md`). One
   line for each: what a builder or critic takes from it.
5. **Moodboards.** For each art or UI direction, 6–12 images from sources that
   can be checked, such as official sites, store APIs (Steam `appdetails` with
   `filters=screenshots`), UI databases and artist portfolios. Give each image a
   short take: what to learn from it.
6. **Technical docs and talks.** Engine or framework docs, conference talks and
   postmortems for the techniques the vision needs.
7. **Real-world material.** For anything physical or photoreal: real photos
   for scale, materials and light, as the pool prompt asks.
8. **Concept frames.** One generated or drawn frame per hero moment can show
   builders the target composition, light and layout. Label it `concept`. It
   guides building only and never replaces the bar.

## Verify everything

- Open every link in this run with one script, and confirm that the title
  matches. A page that blocks bots stays only if a second source confirms it,
  and is listed as a gap.
- Check each image URL for status 200 and an image content type.
- Never invent a paper, an author, a URL or a timestamp.

## Layout

```
REFERENCES.md     index: piece | moment | footage | moodboard | papers and docs
refs/videos.md    product | moment | title | URL | length | timestamps
refs/papers.md    by theme: title | authors, year | URL | take
refs/art.md       talks, docs, UI databases: title | URL | take
refs/moodboard.json (+ optional moodboard.html)   boards of images with takes
concept/*         generated or drawn concept frames, marked concept
CAPTURES.md       bar capture recipes, matched cards, controlled pairs,
                  bug reproductions and regression checks
captures/*        captured frames and recordings listed in CAPTURES.md
```

`REFERENCES.md` must fit on one or two screens. A critic for one piece opens
only that piece's line, then the details it needs. End it with a Gaps section.

## Turning footage into a bar

For blind A/B, capture frames from the reference at the chosen timestamps (for
example `yt-dlp`, then `ffmpeg -ss <t> -frames:v 1`). Write the capture recipe
first: starting state, view or step, viewport, resolution and settings. Capture
the build with the same recipe, with no labels that show which is which. Keep
the frames local and use them only for comparison. Never ship them.

Follow [captures.md](captures.md) for capture cards, matched pairs, controlled
on/off proofs and regression views.
