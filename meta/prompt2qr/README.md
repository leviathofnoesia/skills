# 🔳 prompt2qr

**Zip your prompt, print it as QR codes, and get it back byte for byte.**

prompt2qr gzips a prompt and splits it across a sequence of binary QR codes.
The receiver scans them, joins them, unzips, and has the exact original text.
Nothing is paraphrased, and nothing is misread.

> Need it lossy but simpler for a vision model? Use
> [prompt2image](../prompt2image/).

## Use it when

- Every byte must survive the trip: code, configs, legal text.
- The receiving side can run a QR decoder.

## Quick start

```bash
# From stdin
echo "Your long prompt here" | python3 <skill_dir>/scripts/prompt2qr.py --out-dir ./qr_out

# From a file
python3 <skill_dir>/scripts/prompt2qr.py input.txt --out-dir ./qr_out
```

`<skill_dir>` is this skill's folder, for example `~/.agents/skills/prompt2qr`.
Output: `qr_000.png`, `qr_001.png`, … and a `manifest.json` with `version`,
`total`, `compressed_bytes` and `chunk_size`.

## Check before you trust it

```bash
manifest=$(python3 -c "import json;print(json.load(open('<out_dir>/manifest.json'))['total'])")
count=$(ls <out_dir>/qr_*.png | wc -l)
[ "$manifest" = "$count" ] && echo "OK: $count QR codes written" || echo "MISMATCH"
```

## Needs

segno. Install it only if it is missing:

```bash
python3 -c "import segno" 2>/dev/null || pip install segno --break-system-packages
```

To decode, you need pyzbar with libzbar, or the `zbarimg` CLI. See
[references/decoding.md](./references/decoding.md).

<details>
<summary><b>Wire format</b> (for the curious)</summary>

Each QR payload is binary:

| Field | Size | Value |
| --- | --- | --- |
| MAGIC | 3 B | `b'P2Q'` |
| VERSION | 1 B | `0x01` |
| POS | 1 B | sequence number, from 0 |
| TOTAL | 1 B | total QR count |
| CHUNK | N B | gzip slice |

`CHUNK_SIZE = 2325`: segno's byte-mode capacity at error level M (2331) minus
the 6-byte header. The 1-byte fields cap a message at 255 codes.

</details>

<details>
<summary><b>Decode quirk</b>: the bytes look wrong but aren't</summary>

Some zbar and pyzbar builds decode byte-mode QR through a Latin-1 to UTF-8
path. The gzip magic `\x1f\x8b` comes back as `\x1f\xc2\x8b`. The QR holds the
right bytes. Recover them with `raw.decode('utf-8').encode('latin-1')`. The
decoder at the end of `references/decoding.md` handles this for you.

</details>

## When it fails

- Empty input: prints `No input`, exits 1.
- segno missing: prints the install command, exits 1.
- More than 255 chunks: "too large", exits 1.

## Measured

With/without A/B on a clean base agent: **0.67 → 0.93 (+0.27)**.
[Method and chart →](./human.md)

## Install

```bash
npx skills add https://github.com/leviathofnoesia/skills --skill prompt2qr
```

## What's inside

- [SKILL.md](./SKILL.md) · [scripts/prompt2qr.py](./scripts/prompt2qr.py) ·
  [references/decoding.md](./references/decoding.md) · [human.md](./human.md)
