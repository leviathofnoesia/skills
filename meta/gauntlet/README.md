# Gauntlet Loop skills

Three separate skills that write and run a Gauntlet Loop kit for any project:
a master vision from the owner's own words, one bar a critic can open,
verified references (uncut footage, papers, moodboards, docs) and the loop
prompt in the owner's voice, passed through sharpen and reframe.

Each skill is complete on its own. Call the one you want by name. None of
them loads or picks another.

| Skill | For | How the loop gets fresh eyes |
| --- | --- | --- |
| [Gaunt-Lite Loop](./gaunt-lite-loop/) (`gaunt-lite-loop`) | low limits, no subagents, no ultra mode | separate passes, cleared context, script-shuffled pairs, measurements first |
| [Juice-Mode](./juice-mode/) (`juice-mode`) | high limits, swarms, ultra or persistent mode | departments with heads and builders, an independent critic bureau with mixed-model panels, QA |
| [John Wick](./john-wick/) (`john-wick`) | cheap subagents (OpenCode with DeepSeek or free models, a second cheap subscription) | cheap workers do mechanical work and measurable critique; the main model keeps creative work and creative verdicts |

The three skills share the same steps and `references/` files. Copies are
kept identical: when you change a shared file, change it in all three.

## Where it comes from

- The loop: Matt Shumer's Claude of Duty prompt
  (https://github.com/mshumer/Claude-of-Duty/blob/main/prompt.md).
- The brief: the abandoned pool prompt, which gives one concrete scene, hero
  moments that stress the hardest system, the ways the owner will try to break
  it, a key tradeoff left open, and an early usable build.
- The rewrite: pstack `sharpen` and `reframe`
  (https://github.com/cursor/plugins/tree/main/pstack/skills).
