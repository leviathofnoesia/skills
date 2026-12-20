# kraken-pearl — Human Guide

This skill extracts structured information from media files. It works on
PDFs, images, diagrams, screenshots, presentations, and charts. It reports
only what the evidence shows.

## What this skill does

The skill classifies the media type first. Each type has an extraction
focus. PDFs give text, tables, and structure. Images give visual content and
in-image text. Diagrams give relationships and flows. Screenshots give UI
elements and layout. Charts give data points and trends. The skill then
fills one structured template: key findings, extracted data, metadata,
relevance, and recommendations. It does not add content that is not in the
file. It marks partial or unclear content as such, and it states a
confidence level.

## Why use this skill

Use this skill when you need a complete, parseable account of a media file.
Use it when invented content would cause harm. Two examples: data entry from
a scanned table, and UI review from a screenshot.

## When not to use

Do not use this skill for plain text files. A direct read is simpler. Do not
use it when you need judgment beyond what is visible. This skill describes
evidence. It does not speculate.

## How the skill works

```mermaid
flowchart LR
    A[Classify media type] --> B[Extract per type]
    B --> C[Fill structured template]
    C --> D[State confidence and gaps]
```
