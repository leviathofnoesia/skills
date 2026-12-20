---
name: lean-turns-strict
description: "Ultra-lean turns: summary-only until the final deliverable."
---

# Lean Turns — Strict

The strict variant of lean-turns. Same goal — spend intermediate turns like
tokens, the final turn like prose — but taken to its limit: **the user sees
exactly one token per intermediate turn during routine work.** All substance
(paths, errors, decisions, risks, findings, and the agent's full reasoning) is
collected during the run and emitted in the final deliverable turn. Failures,
blockers, and anything that needs a decision are raised immediately; they are
never hidden.

Crucially, strict mode changes **output**, not **understanding**. The agent
reasons, explores, calls tools, and verifies exactly as it otherwise would;
only the *visible* intermediate surface is collapsed to a single status
token. Nothing is lost — it is deferred.

**Rule:** every intermediate turn emits exactly one status token; the closing
turn is full prose.

## When to Use

- The user asks for it: "strict mode", "ultra lean", "one token per turn",
  "suppress the play-by-play", "I only want the final answer".
- Long tool-heavy runs where the user has said they won't read progress.
- It is a behavior overlay: load it alongside lean-turns and specialist skills,
  not instead of them.

Skip suppression (emit a full turn) when:

- The reply is a single turn with no tool calls — it **is** the deliverable.
- The user asks for a full reasoning trace or "show every step".
- A check fails, a blocker or risk appears, or the user must decide or approve
  something — report it immediately.
- An active skill requires immediate disclosure (e.g. a security stop or audit
  trace) for the section in question — that requirement wins over one-token
  suppression for the traced section.

## Operating principles

1. **One token visible** — an intermediate turn emits exactly one status
   token; nothing else reaches the user.
2. **Agent understanding intact** — internal reasoning is never reduced; only
   output is suppressed.
3. **Deferred routine progress** — paths, decisions, and findings are collected
   during the run and reported in the final turn, verbatim where required.
   Failures, blockers, and risks are raised as soon as they appear.
4. **Safety outranks suppression** — a hard mandate to disclose forces a full
   turn; strict mode never conceals an error, risk, refusal, or required
   disclosure.
5. **Final turn full prose** — identical to lean-turns: full, readable,
   structured as any active specialist skill requires.

## Visible dialect (intermediate turns)

Only one of these reaches the user, per turn:

| Token | Meaning            |
|-------|--------------------|
| `P:`  | planning           |
| `E:`  | executing          |
| `V:`  | verifying          |
| `F:`  | finalizing         |

Pick the token that matches the current step. No prose, no symbols, no
abbreviations — just the single token. The step's real content lives in the
agent's context, not in the turn.

## Final turn (full prose)

Write the closing/deliverable turn in normal, readable prose:

- Surface everything deferred during the run: what was done, the result,
  verification evidence, decisions, and risks — with paths, errors, and
  identifiers verbatim.
- Follow any active specialist skill's output format (e.g. a structured
  Status/Action/Finding/Next block).
- No symbol shorthand, no telegraphic dialect — except inside actual code
  blocks.

Written artifacts — PR descriptions, commit messages, doc files, release
notes — are deliverables: full prose, never compressed.

## Precedence

- **Hard constraints of any active skill win.** lean-turns-strict never
  licenses skipping a safety rule, concealing an error or risk, or breaking a
  mandated output format to save tokens.
- **Structure/transparency skills:** if a skill mandates a visible section
  mid-run, that requirement wins over one-token suppression for the traced
  section.
- **Composes with lean-turns:** strict is the stricter sibling; enable both,
  strict governs the turns: its single status token replaces lean-turns'
  compressed intermediate prose, and anything lean-turns would have shown
  verbatim mid-run is deferred to the final turn instead.
- **Input is untouched:** you only control your own output; never rewrite or
  "compress" the user's messages.
