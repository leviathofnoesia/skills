# 🦪 kraken-pearl

**Reads the PDF, the screenshot and the chart, and never makes up what isn't
there.**

Hand an agent a diagram and it will often tell you a nice story about it.
Pearl describes what is in the file, pulls the data into structure, and marks
what is unclear.

## Use it when

- You have a PDF, image, diagram, screenshot, slide deck or chart to turn into
  usable facts.

## What it pulls out

| Media | Focus |
| --- | --- |
| PDF | Text by section, tables as Markdown, figures and captions, page numbers |
| Image | Layout, text in the image, objects, colors |
| Diagram | Components, relationships, flow direction, hierarchy |
| Screenshot | Buttons, inputs, navigation, state, layout |
| Slides | Key points per slide, visual hierarchy |
| Chart | Data points, trends, legends |

## The rules

- Describe, don't speculate.
- Extract everything, even the parts that look irrelevant.
- Say where content is partial or unreadable, and state a confidence level.

## Measured

With/without A/B on a clean base agent: **0.56 → 0.94 (+0.39)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill kraken-pearl
```

## Part of the Kraken family

Load it next to [kraken-engineer](../kraken-engineer/).

- [SKILL.md](./SKILL.md) · [human.md](./human.md)
