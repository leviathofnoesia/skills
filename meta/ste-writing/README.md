# ✈️ ste-writing

**Write like an aircraft maintenance manual: one instruction per sentence,
zero room to misread.**

ASD-STE100 Simplified Technical English is the controlled language the
aerospace industry uses so a mechanic anywhere in the world reads a procedure
the same way. This skill applies its writing rules and ships a small linter
that flags long sentences, passive verbs and noun pile-ups.

## Before and after

```text
Before:  The hydraulic pump bearing assembly cover should be carefully
         removed by the technician before the pressure is being checked.
After:   REMOVE THE BEARING COVER OF THE HYDRAULIC PUMP ASSEMBLY.
         CHECK THE PRESSURE.
```

## Use it when

- "Write this in STE." "Make this ASD-STE100 compliant."
- Docs for readers whose first language is not English.
- Procedures, warnings and instructions that must not be misread.

## The rules it enforces

- **Short sentences.** 20 words max in procedures, 25 in descriptions.
- **One instruction per sentence.** One topic per paragraph, six sentences max.
- **Active voice.** Passive only when the doer is unknown.
- **Simple verb forms.** No "is being", "has been", "will be able to".
- **No noun trains.** Three words max in a noun cluster.
- **"-ing" only as a technical noun.** "Checking the pressure" becomes "CHECK
  THE PRESSURE".
- **Safety first.** Warnings start with a command or a condition.
- **One word, one meaning.** Approved words keep the one meaning the
  dictionary gives them.

## The linter

Stdlib Python. No installs.

```bash
python3 <skill_dir>/scripts/ste_check.py path/to/doc.md
cat doc.md | python3 <skill_dir>/scripts/ste_check.py
# expected when clean: "OK: no mechanical STE violations detected ..."
```

It checks structure only. It cannot check the ~900-word approved dictionary,
which is copyrighted and not shipped here. Get the free official spec (Issue 9,
January 2025) from [asd-ste100.org](https://www.asd-ste100.org) for that.

## Measured

With/without A/B on a clean base agent: **0.57 → 0.86 (+0.29)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill ste-writing
```

## What's inside

- [SKILL.md](./SKILL.md): the rules and the 10-step procedure.
- [scripts/ste_check.py](./scripts/ste_check.py): the structural linter.
- [references/ste-spec.md](./references/ste-spec.md): sourced notes on the
  spec.
- [human.md](./human.md): the human guide and the benchmark.
