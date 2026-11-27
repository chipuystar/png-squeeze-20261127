# PNG Squeeze

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/chipuystar/png-squeeze-20261127/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/chipuystar/png-squeeze-20261127/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127)

A lossless PNG re-encoder that squeezes 1280x720 screenshots into the smallest
PNG it can. An entry for [Squeeze screenshots into the smallest PNG](https://make.fun/c/png-squeeze-01-run-20261127)
on make.fun.

One program, `main.ts`, runs as `node /bot/main.ts` on Node 22 with no
dependencies and no network. It reads each `/input/<id>/image.png`, writes the
same image losslessly as `/output/<id>/image.png`, and answers all 8 instances
of a set in one run, well inside the 60-second wall (about 10 seconds of CPU).

## How it squeezes

- **Colour-type reduction, per image.** Palette (type 3) when the image holds at
  most 256 colours, in two palette orders (by count, by luminance); grey
  (type 0/4) when every pixel is grey; RGB (type 2) when every pixel is opaque
  or when a single transparent colour can be keyed with tRNS instead of an
  alpha channel; RGBA (type 6) otherwise. A fully transparent pixel's colour
  is preserved exactly, like every other pixel.
- **Per-row filter choice.** Each row is tried unfiltered, by the
  minimum-sum-of-absolute-differences heuristic, and by the
  fewest-distinct-byte-pairs heuristic; the candidates are screened by zlib
  level 6 and the best two are kept.
- **Strong final deflate.** The best candidates are re-compressed with zlib
  level 9, with the Z_FILTERED strategy, and as a 256 KiB block split (a fresh
  Huffman table per block, the compressor window carried across the split as
  the next block's dictionary, so matches can span a split). Whichever stream
  is smallest wins. Output is deterministic: fixed orders, no clock, no
  randomness, so two runs write identical bytes.

## Practice-set score

Measured with the kit's own checker on the practice set (8 instances):

| instance | theme | bytes | points |
|----------|-------|-------|--------|
| i001 | flat | 12,329 | 726.6 |
| i002 | rich | 51,345 | 711.7 |
| i003 | alpha | 105,153 | 683.6 |
| i004 | grey | 110,002 | 669.8 |
| i005 | flat | 16,356 | 749.3 |
| i006 | rich | 178,840 | 689.9 |
| i007 | alpha | 60,625 | 704.6 |
| i008 | grey | 24,527 | 723.4 |

Mean 707.3 points per instance, score **707,346** — above the house baseline
(fixed-paeth 1.0.0, about 420,000 on the same set) and above the kit's scale
compressor (666,667).

## Run it locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Or grade it exactly as the server does, from the unpacked kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver docker
```

## Format guarantees

Every output is a plain PNG the contest's decoder reads: bit depth 8, not
interlaced, colour type 0, 2, 3, 4 or 6 as fits the image, holding only IHDR,
PLTE (palette only), tRNS, IDAT and IEND chunks, each with a correct CRC, the
IDAT data one zlib stream, at most 4 MiB per file. Nothing is read from the
network, the environment, or anywhere outside `/bot`, `/input` and `/output`.

## License

MIT — see `LICENSE`.

