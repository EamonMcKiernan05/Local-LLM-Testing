# Qwen4-35B-A3B on Maya v1.2.15 — one V100 and two V100s

> **Correction (14 December 2026): the two-card decode collapse and the Q8 NaN failures recorded below were an engine bug, fixed in Maya v1.2.16.** v1.2.16 probes each GPU pair's peer copies at load and stages them through the host when they fail (this box has IOMMU enabled). On the same prompt and flags the decode rate went 12.9 → 127.4 tok/s. The measurements here stand as v1.2.15 data; the explanation offered for the collapse is superseded — see `Qwen4-35B-A3B - Maya v1.2.16 on two V100s/`.

**Verdict: on this box one card is the fast way to run this model, and two cards are the fast way to read a long prompt. Splitting the layers across both V100s multiplies prompt speed by 1.6x at a 20K prompt under 256K and by 8-15x under 512K, where the single card has had to push part of the model into host memory, and it divides answer speed by about 12 at every size. No flag we can reach changes that.**

Maya v1.2.15 (tag `v1.2.15`, engine `0.1.0-dev+v1.2.15`), Unsloth `UD-Q4_K_XL` (36.24 GB) and `UD-Q8_K_XL` (62.29 GB), q8 cache throughout, Code corpus, 2 reps of 128 generated tokens per depth. Sampling was temperature 0.5 with seed 12345 — the harness's own values. The `--temp` flag was passed but never applied by `bench.py` until it was fixed on 13 December at 19:10, so every number in this batch is at 0.5, not the 1.0 the command lines suggested. top-k, top-p and min-p are whatever the engine defaults to: the OpenAI-backend payload sends only temperature and seed.

## What v1.2.15 changed on one card

The update is a real gain on a single card, measured on the same harness:

| 20K prompt, Q4, 262K configured | v1.2.12 | v1.2.15 | change |
|---|---:|---:|---:|
| prefill tok/s | 1,556 | 2,286 | +47% |
| decode tok/s | 78 | 146 | +87% |

Both columns are the default VRAM reserve, one card, same flags, so the two are comparable. The later tuned rerun of the v1.2.15 arm, with `--vram-reserve-mib 512`, measured 139.4 on the same prompt — the reserve does not lift prefill or decode on Q4, and that figure should not be swapped into the table above.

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

Two cards hold 38.2 GB of the model entirely in VRAM, read nothing from disk, and still decode at 9.4 tok/s, while a single card with part of the experts in host memory runs 95 tok/s. That leaves the per-token path across two cards as the only surviving explanation: a generated token has to cross the card boundary at each of the 40 layers, while prompt reading amortises the same crossings over thousands of tokens at once. Calling that crossing *the* cause would need a CUDA trace; what is measured is that it is not the cache, not host-memory streaming, not the peer link and not an environment flag.

Ruled out along the way: the cache (256K and 512K behave identically on two cards); `MAYA_Q4_GPU_SCALE` (identical numbers with and without); the peer link (`nvidia-smi topo` reports PHB with P2P read and write OK); and `--layer-split` tuning, which maya.py does not accept — it passes its own `auto` whatever the config says.

Drafting is not the cause either, and the earlier "0 of 6 drafts kept" was a two-card artefact rather than a drafter fault. On one card the engine keeps 72-85% of its MTP drafts at every depth, at temperature 1.0 and at 0.2 alike (0.2 was *worse*: 34 of 52 against 82 of 97), and decode tracks the acceptance directly. On a split the engine keeps 0 of N, which is one more symptom of the broken per-token path, not a separate problem.

The drafter file on the box was also not the pinned revision's: `mtp-...-20261207-Q8_0.gguf` (sha256 `09ee7bbe…`) rather than the pinned `85a51187` copy `MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf` (`397b01d2…`). Swapping in the pinned file made matters worse here — 27 of 49 drafts kept and 105 tok/s against the dated file's 72-84 of 100 and 140-160 — because this model directory is pinned shard 1 with a HEAD shard 2, and the dated drafter matches the second half. The dated file is what every number in this batch was measured with; the pinned copy sits beside it as `.head-mtp.bak`.

The release notes for v1.2.15 claim 4,378 tok/s prompt and 182 tok/s answers at a 20K prompt on two V100s. We reproduce the prompt figure closely (3,673 measured) and cannot reproduce the answer figure (11.8 measured).

## Fastest configuration, re-measured

A second pass with `--vram-reserve-mib 512`, `--drafting mtp`, `--fast-prefill on`, and Q8 moved to two cards where it is faster. Figures below are means of two reps.

**4-bit, one card — the fast way to run Q4**

| prompt tokens | 256K configured | 512K configured |
|---:|---:|---:|
| 1,076 | 2,046 / 157 | 1,458 / 119 |
| 2,122 | 2,078 / 151 | 1,140 / 104 |
| 8,605 | 2,310 / 141 | 624 / 98 |
| 20,615 | 2,286 / 139 | 445 / 91 |
| 55,977 | 2,221 / 134 | 365 / 84 |
| 90,793 | 2,181 / 131 | — |
| 182,905 | 2,079 / 118 | — |
| 248,593 | 1,997 / 113 | — |

Against the same arm at the default VRAM reserve (141 / 137 / 146 / 146 / 141 / 134 / 121 / 113) the reserve is a wash: better at 1K and 2K, slightly worse from 8K to 60K. The single 160 tok/s reading that prompted the sweep was run-to-run variance, not a config gain. `--fast-drafting on` costs 10% (90 tok/s against 98 at a 20K prompt) and is dropped.

**8-bit, two cards — the only way Q8 is quick to prompt**

| prompt tokens | 512K configured | 256K, no drafting |
|---:|---:|---:|
| 1,076 | 1,477 / 8.9 | 1,476 / 9.0 |
| 2,122 | 1,644 / 8.6 | — |
| 8,605 | 2,994 / 8.8 | — |
| 20,615 | 3,520 / 10.0 | 3,575 / 10.2 |
| 55,977 | 4,055 / 11.0 | — |

Q8 on one card reads a 20K prompt at 115 tok/s and decodes at 7-9: 62.29 GB against 32 GB of VRAM means the expert pool streams from host memory, with `expert cache 98.5% hit` and zero disk reads. Two cards read the same prompt 30 times faster and decode no worse, so for Q8 the split is a straight win. Its decode is 8-11 either way.

**Both cards, full ladder, one measured rep per depth**

A fresh Maya launch before every depth, so each prefill is a full read: the first attempt kept the server up between rungs and Maya served several of them from its prefix cache (56,063 of 56,126 tokens reused at 60K), which reports ~97 tok/s as though the prompt were read at that rate. Those runs are kept as `-ladder.csv`; the cold runs are `-ladder-final.csv`.

| 262,144 configured | prompt tokens | prefill tok/s | decode tok/s | generated |
|---:|---:|---:|---:|---:|
| 1K | 1,076 | 1,401.8 | 9.1 | 128 |
| 2K | 2,122 | 1,680.1 | 9.3 | 128 |
| 8K | 8,605 | 3,048.6 | 9.3 | 24 |
| 20K | 20,615 | 3,649.5 | 9.393 | 18 |
| 60K | 55,977 | 4,247.8 | 10.6 | 128 |
| 100K | 90,793 | 4,268.4 | 9.2 | 25 |
| 150K | 182,905 | 4,180.7 | 8.8 | 128 |
| 200K | 248,593 | 4,056.8 | 9.1 | 27 |

| 524,288 configured | prompt tokens | prefill tok/s | decode tok/s | generated |
|---:|---:|---:|---:|---:|
| 1K | 1,076 | 1,399.6 | 9.0 | 128 |
| 2K | 2,122 | 1,679.3 | 10.7 | 6 |
| 8K | 8,605 | 3,092.1 | 11.0 | 128 |
| 20K | 20,615 | 3,641.0 | 9.429 | 18 |
| 60K | 55,977 | 4,235.1 | 9.1 | 128 |
| 100K | 90,793 | 4,261.0 | 11.7 | 128 |
| 200K | 248,593 | 4,073.3 | 10.2 | 6 |
| 300K | 318,236 | 3,976.0 | 8.8 | 50 |
| 400K | 410,017 | 3,834.0 | 9.3 | 12 |

The two 20K rows are the single-pass measurements from earlier, kept rather than repeated. Prefill climbs with depth because the answer phase is not in it: a longer prompt means a longer contiguous read, and the engine's read rate settles around 3,800-4,270 tok/s. Decode sits at 8.8-11.7 everywhere, which is the entire story of this split — the per-token cost never improves with context, it only varies with how many tokens the answer happened to run to. Where `generated` is small, the model emitted an end token early (Maya rejects `ignore_eos`), so those decode figures carry more noise than the 128-token ones; 60K at 524,288 was cancelled client-side at 109 tokens and the rate is from the harness's view of the same request. No depth failed.

The 400K row is the harness's own ceiling: a 500K request is clamped to 410,017 tokens, so that rung would re-measure this one and is not reported. Flags verified live on every launch: `--reserve-gb 0.5, --gpus 0,1, --layer-split auto`, layers 0-19 on card 0 and 20-39 on card 1, `kv q8`.

**Q8 on two cards is unreliable.** The 256K arm with drafting failed every rung this time — `non-finite logits (NaN or infinity)`, 45 of them, from the first token — on the exact flags that ran clean at 12:27 the same day. The 512K arm, which failed with 47 NaNs at midday, ran clean in the evening. The fault is intermittent in both directions rather than tied to context size; turning drafting off let the 256K arm complete (9.0 and 10.2 above). Treat any single Q8 two-card run as a coin flip and re-run before quoting it.

Failures recorded, not smoothed over: `results-tuned-q8-2g-262k.csv` carries the eight NaN rungs with their HTTP error, and the Q8 one-card 512K CSV is marked partial at three rungs.

## Method

Maya v1.2.15 at tag checkout, rebuilt at 11:31 UTC on 13 December 2026. `bench.py --reps 2 --gen 128 --corpus code` against `POST /v1/chat/completions`, q8 cache, `--drafting mtp --fast-prefill on`. One card is `--gpus 0`, two cards `--gpus 0,1`. The decode-capable arms stop at a 20K prompt: past that, Maya spends 20-40 minutes per rung and the answer figure is dominated by attention over the prefix rather than by the engine's steady-state speed. Sampling was the harness's temperature 0.5 and seed 12345 — see the note at the top for why the `--temp 1.0` on the command lines did not take effect.

When the harness cancels a rep client-side it reports nonsense for it (a 326 tok/s "prefill" and 384 tok/s "decode" at the 150K rung, where the engine's own log says 4,190 tok/s and 9.4). Those reps are dropped and flagged in the CSVs; the engine's log is the record of what happened.

## Files

- `results-maya-v1215-q4-1g-262k-top20k.csv`, `...-q4-1g-524k-top20k.csv` — one card, shallow rungs
- `...-q4-1g-524k.csv` — one card, deep rungs at 512K
- `...-q4-12g-262k.csv`, `...-q4-12g-524k.csv` — two cards
- `...-q8-1g-262k-top20k.csv`, `...-q8-1g-524k-top20k.csv` — 8-bit on one card
- `...-q8-12g-262k.csv` — 8-bit on two cards (512K refused: NaN, no file)
- `results-tuned-*.csv` — the fastest-configuration pass: 4-bit one card at both contexts, 8-bit two cards at both (the 256K one carries its eight NaN failures), 8-bit one card partial

Figures: `v1215-262k.png`, `v1215-524k.png` and `v1215-tuned.png`.
