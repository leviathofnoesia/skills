# prompt2image — Human Guide

This skill renders a text prompt as a compact monospace PNG image. A
vision-capable agent reads the image for fewer tokens than the raw text.

## What this skill does

The skill runs one script, `scripts/prompt2image.py`. You give it text from a
file or from stdin. The script renders the text as a monospace PNG with Pillow.
You can set the width and the font size with flags. The skill then tells you to
print the absolute output path and to show the image to the user. Do not stop
after you print the path.

## Why use this skill

Use this skill when the user says "prompt to image" or "turn this prompt into
an image". Use it when the user wants to send a long prompt to a vision model
without paying full text-token cost. The receiving side needs no QR decoder.
It only needs vision and OCR.

## When not to use

Do not use this skill when the text must arrive byte for byte. OCR is not
lossless. Use `prompt2qr` for exact transfer. Do not use it when the receiving
model has no vision. Do not use it for very long prompts when your provider
caps image dimensions.

## How the skill works

```mermaid
flowchart LR
    A[Write prompt to file or stdin] --> B[Run script, render monospace PNG]
    B --> C[Print absolute path and show image]
    C --> D[Send PNG to vision agent]
```
