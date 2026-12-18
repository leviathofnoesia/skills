# Skills

Drop-in skills that make your agent better at one job each. They work in
Claude Code, Codex, OpenCode, Cursor and any harness that reads `SKILL.md`.

[![skills.sh](https://skills.sh/b/leviathofnoesia/skills)](https://skills.sh/b/leviathofnoesia/skills)

Maintained by [leviathofnoesia](https://github.com/leviathofnoesia).

```bash
npx skills add leviathofnoesia/skills
```

**Jump to:** [Hill Climb Loop](#hill-climb-loop) · [Kraken](#kraken) ·
[Token economy](#token-economy) · [Writing](#writing) · [Creative](#creative) ·
[Software development](#software-development) · [Operations](#operations) ·
[Security](#security) · [Install](#install)

## Pick a skill

Start from what you want. The right column is the skill to call.

| I want to. | Use |
| --- | --- |
| Climb an existing build until its score reaches a fixed reference | a Hill Climb Loop: [hillclimb-lite-loop](./meta/hillclimb/hillclimb-lite-loop/), [juice-mode](./meta/hillclimb/juice-mode/) or [john-wick](./meta/hillclimb/john-wick/) |
| Give an agent one engineering method for a whole task | [kraken-engineer](./harness/kraken-skill/kraken-engineer/) |
| Plan, search, research or design with one discipline | a [Kraken specialist](#kraken) |
| Turn a raw brief into a build-grade prompt | [kraken-prompt-gauntlet](./harness/kraken-skill/kraken-prompt-gauntlet/) |
| Tour and polish a UI project | [auto-impeccable](./creative/auto-impeccable/) |
| Write or review clean code and architecture | [clean-code-series](./software-development/clean-code-series/) |
| Spend fewer tokens on long runs | [lean-turns](./meta/lean-turns/) or [lean-turns-strict](./meta/lean-turns/lean-turns-strict/) |
| Send a long prompt for less | [prompt2image](./meta/prompt2image/) (lossy) or [prompt2qr](./meta/prompt2qr/) (exact) |
| Write docs in Simplified Technical English | [ste-writing](./meta/ste-writing/) |
| Clean a messy folder or a full disk | [file-organizer](./meta/file-organizer/) |
| Free RAM for gaming | [game-mode](./meta/game-mode/) |
| Run many workers and wake the main session once | [swarm-king](./meta/swarm-king/) |
| Scan for security issues with deepsec | [deepsec-luna](./security/deepsec-luna/), [deepsec-orchestrator](./security/deepsec-orchestrator/) or a [deepsec variant](#security) |

## Hill Climb Loop

**Your build, scored against a reference.** A fresh agent audits it every
round. Change one lever. Keep the win or revert. Climb until the score reaches
the reference.

Before the climb starts, the skill reads the existing build and every backlog
prompt you wrote about the project, fixes the target and freeze line, picks a
reference and rubric, pins fixed fixtures, and writes the loop prompt in your
voice. You get a usable build early, and your notes steer the next round.
[How it all fits together →](./meta/hillclimb/README.md)

Same loop, three budgets. Pick by wallet:

| Skill | Budget | How it runs |
| --- | --- | --- |
| 🪫 [hillclimb-lite-loop](./meta/hillclimb/hillclimb-lite-loop/) | Low limits | One agent, no subagents. A fresh pass from cleared context every round, fixed fixtures, scripted scoring, measurements first. |
| 🧃 [juice-mode](./meta/hillclimb/juice-mode/) | No limits | Parallel subagents in worktrees, independent fresh scorer panels, QA, and ultra or persistent mode. Chat, we're going in. |
| 🐕 [john-wick](./meta/hillclimb/john-wick/) | Cheap subagents | Cheap models (OpenCode with DeepSeek, free tiers) run fixtures and mechanical work. The main model keeps art, animation, UI, effects, physics, the one lever and every fresh audit score. |

## Kraken

An engineering method family. `kraken-engineer` is the process. The others
are specialists you load next to it, not instead of it.

| Skill | What it does |
| --- | --- |
| [kraken-engineer](./harness/kraken-skill/kraken-engineer/) | Plans with verifiable steps, tests first and finishes only on evidence. |
| [kraken-poseidon](./harness/kraken-skill/kraken-poseidon/) | Finds requirements, limits and hidden ambiguities before planning. |
| [kraken-cartographer](./harness/kraken-skill/kraken-cartographer/) | Writes plans that are correct, complete and verifiable. |
| [kraken-prompt-gauntlet](./harness/kraken-skill/kraken-prompt-gauntlet/) | Upgrades a raw brief into a build-grade prompt, with planning and quality checks. |
| [kraken-scylla](./harness/kraken-skill/kraken-scylla/) | Audits a plan against SOLID and measurable gates before work starts. |
| [kraken-architect](./harness/kraken-skill/kraken-architect/) | Analyzes design trade-offs from first principles, and audits code structure with file-level evidence. |
| [kraken-nautilus](./harness/kraken-skill/kraken-nautilus/) | Searches a codebase with the right tool for each question and cross-checks the results. |
| [kraken-abyssal](./harness/kraken-skill/kraken-abyssal/) | Answers questions about outside libraries, with every claim cited to a pinned version. |
| [kraken-coral](./harness/kraken-skill/kraken-coral/) | Turns requirements into accessible UI that follows the design system. Visual changes only. |
| [kraken-siren](./harness/kraken-skill/kraken-siren/) | Writes READMEs, API references and guides that a reader can act on. |
| [kraken-blitzkrieg-tdd](./harness/kraken-skill/kraken-blitzkrieg-tdd/) | Test plan first, red to green to refactor, 80% coverage, and a checklist before "done". |
| [kraken-pearl](./harness/kraken-skill/kraken-pearl/) | Pulls structured facts from PDFs, images, diagrams, slides and charts, and never guesses past them. |
| [kraken-git-verify](./harness/kraken-skill/kraken-git-verify/) | Checks the repo, branch and remote before any git write. |
| [kraken-learning](./harness/kraken-skill/kraken-learning/) | Records decisions and outcomes after real work, so later work can build on them. |

## Token economy

| Skill | What it does |
| --- | --- |
| [lean-turns](./meta/lean-turns/) | Short, telegraphic in-between turns. Full prose only in the final answer. |
| [lean-turns-strict](./meta/lean-turns/lean-turns-strict/) | One status token per in-between turn (P:, E:, V:, F:). All detail waits for the final answer. |
| [prompt2image](./meta/prompt2image/) | Renders a prompt as a compact PNG that a vision model reads for fewer tokens. Lossy. |
| [prompt2qr](./meta/prompt2qr/) | Gzips a prompt into a sequence of binary QR codes. Decodes back byte for byte. |

## Writing

| Skill | What it does |
| --- | --- |
| [ste-writing](./meta/ste-writing/) | Rewrites and checks technical text against ASD-STE100. A stdlib linter flags long sentences, passive verbs and long noun stacks. |

## Creative

| Skill | What it does |
| --- | --- |
| [auto-impeccable](./creative/auto-impeccable/) | Runs a guided tour of a UI project and refines it against a quality bar. |

## Software development

| Skill | What it does |
| --- | --- |
| [clean-code-series](./software-development/clean-code-series/) | A load-on-demand knowledge base from the four Clean books: the method, with per-book references and decision rules. |

## Operations

| Skill | What it does |
| --- | --- |
| [file-organizer](./meta/file-organizer/) | Cleans a cluttered folder or a full disk without losing a file. |
| [game-mode](./meta/game-mode/) | Stops processes left over from old agent and coding work to free RAM. |
| [swarm-king](./meta/swarm-king/) | Say "Swarm King": one orchestrator runs parallel workers and wakes the main session once. |

## Security

Deepsec and Codex Security scans. The Luna skills pin the model to
`gpt-5.6-luna`. The DeepSeek V4 variants ask you which harness or API to use
before they run.

| Skill | What it does |
| --- | --- |
| [deepsec-luna](./security/deepsec-luna/) | Pins deepsec's AI stages (`process`, `revalidate`, `triage`) to `gpt-5.6-luna`. |
| [deepsec-codex-luna](./security/deepsec-codex-luna/) | Scans with deepsec and the Codex Security CLI, both on Luna, then cross-reads the findings. |
| [deepsec-v4-flash](./security/deepsec-v4-flash/) | Scans with deepsec on DeepSeek V4 Flash. |
| [deepsec-v4-pro](./security/deepsec-v4-pro/) | Scans with deepsec on DeepSeek V4 Pro. |
| [deepsec-codex-v4-flash](./security/deepsec-codex-v4-flash/) | Dual-scans with deepsec and Codex on DeepSeek V4 Flash. |
| [deepsec-codex-v4-pro](./security/deepsec-codex-v4-pro/) | Dual-scans with deepsec and Codex on DeepSeek V4 Pro. |
| [deepsec-orchestrator](./security/deepsec-orchestrator/) | Loops deepsec and Codex through a judge, then consolidates and auto-applies fixes. |

## Install

The [`skills`](https://www.npmjs.com/package/skills) CLI installs from this
repo.

```bash
# Every skill
npx skills add leviathofnoesia/skills

# One skill, by the name: in its SKILL.md
npx skills add https://github.com/leviathofnoesia/skills --skill juice-mode
```

- Add `-g` to install for your user instead of the project.
- Add `--agent claude-code cursor` to pick the harnesses.

Without the CLI, link or copy a skill folder into your harness's skills
folder:

```bash
ln -s "$PWD/meta/hillclimb/juice-mode" ~/.claude/skills/juice-mode
```

## Layout

Each skill is a folder with a `SKILL.md` for the agent, a `README.md` for you
and, if it needs them, `references/`,
`scripts/` and `assets/`. Folders group skills by family: `harness/` for
Kraken, `meta/` for loops, tokens, writing and operations, `security/` for
scanners, `creative/` for UI work and `software-development/` for method
references.

[`index.md`](./index.md) is a generated catalog of every `SKILL.md`, for agents
that want the whole map in one file. A GitHub Action rebuilds it with
[`skill-compiler`](https://github.com/leviathofnoesia/skill-compiler) when a
push changes a `SKILL.md`. To check it locally:

```bash
npx --yes github:leviathofnoesia/skill-compiler marketplace --dir . --check
```

`tests/check_skill_frontmatter.py` checks that the `skills` CLI discovers the
skills, including `prompt2image` and `prompt2qr`.

## License

Unless a skill folder says otherwise, you may use this content with AI coding
agents. Attribution is appreciated.
