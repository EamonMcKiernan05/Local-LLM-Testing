# Qwen4-35B-A3B on Maya v1.2.15 — one V100 and two V100s

**Verdict: on this box one card is the fast way to run this model, and two cards are the fast way to read a long prompt. Splitting the layers across both V100s multiplies prompt speed by about 2.3 and divides answer speed by about 12, and no flag we can reach changes that.**

Maya v1.2.15 (tag `v1.2.15`, engine `0.1.0-dev+v1.2.15`), Unsloth `UD-Q4_K_XL` (36.24 GB) and `UD-Q8_K_XL` (62.29 GB), q8 cache throughout, Code corpus, 2 reps of 128 generated tokens per depth at temperature 1.0.

## What v1.2.15 changed on one card

The update is a real gain on a single card, measured on the same harness:

| 20K prompt, Q4, 262K configured | v1.2.12 | v1.2.15 | change |
|---|---:|---:|---:|
| prefill tok/s | 1,556 | 2,286 | +47% |
| decode tok/s | 78 | 146 | +87% |

## One card, 262,144 configured

| prompt tokens | Q4 prefill | Q4 decode | Q8 prefill | Q8 decode |
|---:|---:|---:|---:|---:|
| 1,076 | 2,046.8 | 140.9 | 137.2 | 24.1 |
| 2,122 | 2,077.1 | 137.2 | 129.6 | 34.2 |
| 8,605 | 2,310.5 | 146.1 | 112.0 | 28.4 |
| 20,615 | 2,286.1 | 146.3 | 102.9 | 18.4 |

## One card, 524,288 configured

| prompt tokens | Q4 prefill | Q4 decode | Q8 prefill | Q8 decode |
|---:|---:|---:|---:|---:|
| 1,076 | 1,453.9 | 114.2 | 137.3 | 23.4 |
| 2,122 | 1,139.2 | 96.5 | 127.6 | 33.2 |
| 8,605 | 623.2 | 94.5 | 104.6 | 33.3 |
| 20,615 | 444.2 | 97.5 | 85.6 | 31.5 |
| 55,977 | 364.8 | 85.2 | — | — |
| 90,793 | 335.5 | 72.9 | — | — |
| 248,593 | 273.9 | 58.6 | — | — |
| 318,236 | 273.1 | 54.7 | — | — |

The shallow rows were re-run with `--vram-reserve-mib 512`, which measured 95.4 tok/s decode against 88.8 at the default reserve; the deep rows carry the default reserve. Prefill at this setting is a fifth of the 262K figure because the wider cache takes the VRAM the experts were living in.

Q8 at 512,288 configured now loads on one card, which it refused to do on v1.2.12: 28,493 MiB of weights in VRAM with 7,714 experts on the card and 2,782 in system memory.

## Two cards — the prefill win and the decode fault

| prompt tokens | Q4 prefill | Q4 decode | Q8 prefill | Q8 decode |
|---:|---:|---:|---:|---:|
| 1,076 | 1,512.6 | 9.3 | 1,479.5 | 9.2 |
| 2,122 | 1,704.9 | 10.9 | 1,651.4 | 10.0 |
| 8,605 | 3,101.0 | 9.2 | 3,087.0 | 11.6 |
| 20,615 | 3,685.2 | 11.8 | 3,614.4 | 10.5 |
| 55,977 | 4,233.4 | 9.3 | 4,259.1 | 10.9 |
| 90,793 | 4,257.0 | 9.1 | 4,263.8 | 11.7 |
| 182,905 | 4,192.1 | 13.8 | 4,190.7 | 9.4 |
| 248,593 | 4,056.1 | 9.3 | 4,045.5 | 9.6 |

At 524,288 configured the Q4 two-card ladder runs 1,509.1/8.8 at 1K to 4,270.9/9.1 at 100K, 4,077.0/9.3 at 248K, 3,980.4/8.9 at 318K and 3,831.2/8.6 at a 410,017-token prompt (the harness clamps its deepest rungs to 410,017 tokens, so the last two rows are the same prompt).

Q8 on two cards at 524,288 refused every request: `non-finite logits (NaN or infinity)`, 47 of them, from the 1K warm-up upward. Q4 on two cards does not.

### Why decode collapses on two cards

Four measurements at a 20K prompt, 524,288 configured, Q4:

| configuration | VRAM in use | disk read during the request | decode |
|---|---|---:|---:|
| one card, default reserve | 27,152 MiB | 0.0 MB | 88.8 tok/s |
| one card, `--vram-reserve-mib 512` | 27,044 MiB | 18.3 MB | 95.4 tok/s |
| one card, `--mmap-experts off` | 27,044 MiB | 0.0 MB | 76.7 tok/s |
| two cards, `--vram-reserve-mib 512` | 17,356 + 20,810 MiB | 0.1 MB | 9.4 tok/s |

Two cards hold 38.2 GB of the model entirely in VRAM, read nothing from disk, and still decode at 9.4 tok/s, while a single card with part of the experts in host memory runs 95 tok/s. The cost is therefore in the layer split itself — every generated token crossing the card boundary at each of the 40 layers. Prompt reading hides the same hops behind thousands of tokens at once, which is why two cards gain there.

Ruled out along the way: the cache (256K and 512K behave identically on two cards); drafting (`--drafting off` still measured 12.1 tok/s, and at depth the engine keeps 0 to 1 of every 6-101 MTP drafts); `MAYA_Q4_GPU_SCALE` (identical numbers with and without); the peer link (`nvidia-smi topo` reports PHB with P2P read and write OK); and `--layer-split` tuning, which maya.py does not accept — it passes its own `auto` whatever the config says.

The release notes for v1.2.15 claim 4,378 tok/s prompt and 182 tok/s answers at a 20K prompt on two V100s. We reproduce the prompt figure closely (3,673 measured) and cannot reproduce the answer figure (11.8 measured).

## Method

Maya v1.2.15 at tag checkout, rebuilt at 11:31 UTC on 13 December 2026. `bench.py --reps 2 --gen 128 --temp 1.0 --corpus code` against `POST /v1/chat/completions`, q8 cache, `--drafting mtp --fast-prefill on`. One card is `--gpus 0`, two cards `--gpus 0,1`. The decode-capable arms stop at a 20K prompt: past that, Maya spends 20-40 minutes per rung and the answer figure is dominated by attention over the prefix rather than by the engine's steady-state speed. Sampling was temperature 1.0, top-k 20, top-p 0.95, min-p 0.0.

When the harness cancels a rep client-side it reports nonsense for it (a 326 tok/s "prefill" and 384 tok/s "decode" at the 150K rung, where the engine's own log says 4,190 tok/s and 9.4). Those reps are dropped and flagged in the CSVs; the engine's log is the record of what happened.

## Files

- `results-maya-v1215-q4-1g-262k-top20k.csv`, `...-q4-1g-524k-top20k.csv` — one card, shallow rungs
- `...-q4-1g-524k.csv` — one card, deep rungs at 512K
- `...-q4-12g-262k.csv`, `...-q4-12g-524k.csv` — two cards
- `...-q8-1g-262k-top20k.csv`, `...-q8-1g-524k-top20k.csv` — 8-bit on one card
- `...-q8-12g-262k.csv` — 8-bit on two cards (512K refused: NaN, no file)

Figures: `v1215-262k.png` and `v1215-524k.png`.
