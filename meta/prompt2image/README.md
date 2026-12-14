# 🖼️ prompt2image

**A picture is worth a thousand tokens. Sometimes literally.**

prompt2image renders a long prompt as a compact black-on-white monospace PNG.
A vision model reads the image for fewer tokens than the raw text would cost.

> ⚠️ **Lossy.** OCR can misread a character. When every byte must survive,
> use [prompt2qr](../prompt2qr/).

## Use it when

- A prompt is long, and the receiver is a vision model.
- Small read errors are acceptable.

## Quick start

```bash
# From stdin
echo "Your long prompt here" | python3 <skill_dir>/scripts/prompt2image.py --out prompt.png

# From a file
python3 <skill_dir>/scripts/prompt2image.py input.txt --out prompt.png
```

`<skill_dir>` is this skill's folder, for example
`~/.agents/skills/prompt2image`.

| Flag | Default | Meaning |
| --- | --- | --- |
| `--out` | `./prompt.png` | Output PNG path |
| `--width` | `1200` | Max image width in px |
| `--fontsize` | `14` | Font size in px |

Short lines pass through unchanged. Only lines wider than `--width` wrap, at a
space. A single word wider than the image is hard-broken.

## Needs

Pillow. Install it only if it is missing:

```bash
python3 -c "import PIL" 2>/dev/null || pip install Pillow --break-system-packages
```

## Good to know

- The agent shows the PNG in its final answer: the absolute path plus the
  image inline. For very tall renders, it gives the path only.
- Empty input prints `No input` and exits 1.
- It uses Noto Sans Mono if present, otherwise Pillow's default font with a
  warning.
- Invalid UTF-8 is read with replacement characters, not a crash.

## Measured

With/without A/B on a clean base agent: **0.22 → 0.72 (+0.50)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill prompt2image
```

## What's inside

- [SKILL.md](./SKILL.md) · [scripts/prompt2image.py](./scripts/prompt2image.py)
  · [human.md](./human.md)
