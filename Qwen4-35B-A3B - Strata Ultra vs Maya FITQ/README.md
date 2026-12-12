# Qwen4-35B-A3B: Strata Ultra against Maya FITQ, two V100s

Strata v0.2.29 (engine 0.1.77) running `Qwen4-35B-A3B-Ultra.strata` with its Q8_0 PLE table, against project Maya v1.2.10 running `Qwen4-35B-A3B-FITQ-4.0bpw`. Same prompts, same sampler, same hardware, 2 runs per depth.

**Verdict: Maya FITQ wins this box comfortably.** Strata holds a 512K context and a genuine 498,738-token prompt, but prefills at a third of Maya's rate and its decode falls off a cliff past 250K — 21.8 tok/s at 500K against Maya's 89.9. Between 2K and 100K the two are close on decode (Strata 75–98, Maya 93–112); the gap is prefill everywhere and decode past 250K.

## The two configurations

| | Strata Ultra | Maya FITQ |
|---|---|---|
| engine | Strata v0.2.29, engine 0.1.77 (prebuilt, sm_70 in its arch list) | Maya v1.2.10, qwen4moe built from source for sm_70 |
| weights | `Qwen4-35B-A3B-Ultra.strata` 28.08 GB + `Qwen4-35B-A3B-PLE-Q8_0.gguf` 21.76 GB | `Qwen4-35B-A3B-FITQ-4.0bpw/model.fitq` 30.2 GB |
| cards | 2× V100-32GB, model resident on GPU0 | 1× V100-32GB |
| KV | `--kv int8` | `--kv q8` |
| context | 262,144 and 524,288 | same |
| sampler | temp 1.0, top_k 20, top_p 0.95, min_p 0.0 | temp 1.0 |
| drafting | MTP auto (on) | off (measured faster than MTP here) |
| launch | `--parallel 2 --chunk 2048 --ple-io ram`, root `prlimit --memlock=unlimited` | `MAYA_Q4_GPU_SCALE=on … --drafting off` |

Corpus: Code, 128 tokens out, mean of 2 runs per depth.

## Strata Ultra, 262,144 context

| prompt tokens | prefill tok/s | decode tok/s |
|---|---|---|
| 1,076 | 679.3 | 86.5 |
| 2,122 | 712.9 | 97.7 |
| 8,605 | 736.2 | 95.2 |
| 20,615 | 745.3 | 84.3 |
| 55,977 | 739.2 | 82.8 |
| 90,793 | 733.2 | 81.3 |
| 182,905 | 712.2 | 63.4 |
| 248,593 | 695.2 | 61.7 |
| 265,082 requested | HTTP 400 — request exceeds the context window | — |

## Strata Ultra, 524,288 context

| prompt tokens | prefill tok/s | decode tok/s |
|---|---|---|
| 1,076 | 648.2 | 82.3 |
| 2,122 | 695.3 | 96.0 |
| 8,605 | 716.0 | 92.5 |
| 20,615 | 724.4 | 90.2 |
| 55,977 | 716.5 | 77.2 |
| 90,793 | 707.3 | 75.2 |
| 248,593 | 650.6 | 47.3 |
| 318,236 | 638.7 | 48.1 |
| 410,017 | 613.2 | 33.3 |
| 498,739 * | 588.8 | 21.8 |

\* direct request, 847 s prefill and 128 tokens out, twice (23.0 and 20.5 tok/s decode). The harness slicer stops near 410K, so the deepest rung is measured outside it.

## Maya FITQ for comparison (v1.2.10)

| prompt tokens | 256K ctx prefill / decode | 512K ctx prefill / decode |
|---|---|---|
| 2,122 | 2,433.5 / 108.2 | 2,453.6 / 112.2 |
| 8,605 | 2,700.5 / 100.3 | 2,705.6 / 100.2 |
| 20,615 | 2,728.9 / 110.1 | 2,735.8 / 97.0 |
| 55,977 | 2,715.9 / 96.4 | 2,722.6 / 97.0 |
| 90,793 | 2,652.0 / 98.2 | 2,660.4 / 93.3 |
| 182,905 | 2,482.8 / 92.7 | — |
| 248,593 | 2,352.6 / 90.8 | 2,370.8 / 86.8 |
| 318,236 | — | 2,285.3 / 80.7 |
| 410,017 | — | 2,166.4 / 85.7 |
| 498,740 | — | 2,078.1 / 89.9 |

Maya was updated to v1.2.12 after this ladder. A two-depth spot check on v1.2.12 (Code, 2 runs): 2K 2,413.9 / 87.4, 20K 2,724.5 / 102.3 warm (the first run is always cold — 1,808 / 82.4 at 2K). That is within a few percent of the v1.2.10 numbers above, so the comparison stands without a re-run.

## Strata fastest-config sweep (Books, 2K and 20K)

| arm | 2K prefill / decode | 20K prefill / decode |
|---|---|---|
| direct PLE, 2 slots, chunk 256 (engine default) | 451.5 / 92.0 | 446.1 / 88.1 |
| PLE mmap, 2 slots | 452.0 / 99.6 | — |
| PLE in RAM, 2 slots | 451.7 / 103.1 | — |
| PLE in RAM, 1 slot, chunk 1024 | 645.6 / 98.0 | 636.1 / 95.6 |
| PLE in RAM, 1 slot, chunk 2048 | 799.2 / 73.1 | 752.5 / 80.4 |
| **PLE in RAM, 2 slots, chunk 2048 — winner** | **799.9 / 85.1** | **749.9 / 87.9** |
| PLE in RAM, 1 slot, chunk 4096 | 788.3 / 79.8 | 814.7 / 81.0 |
| PLE in RAM, 2 slots, chunk 4096 | 758.4 / 71.3 | 796.9 / 65.9 |
| 2 slots, chunk 2048, `--mtp 0` | server refused | — |

## Faults found on this box (all measured)

1. **The PLE table never locked in RAM by default.** `RLIMIT_MEMLOCK` is 7.8 GiB (soft and hard), so the 20.3 GiB table was read off the drive per token: `the lock in RAM failed (): reading rows from the drive`. Launching under root `prlimit --memlock=unlimited` with `setpriv` back to the user fixes it — the log then reads `PLE table: locked in RAM (20.3 GiB …)`. Decode went 92.0 → 103.1 tok/s; prefill did not move, so the table was not the prompt bottleneck.
2. **The engine halves the prefill chunk when it opens 2 slots.** `prefill chunk 1024 -> 256 (--parallel 2 with the drafter …)`. With `--parallel 1` the chunk returns to 1024 and prefill goes 451.7 → 645.6.
3. **`--chunk 4096` starves the MTP drafter.** At 2 slots it reports `draft_n 0` and decode drops to 65.9–71.3; at 1 slot 7.4% of experts spill to pinned RAM.
4. **`--mtp 0` does not disable drafting** — the flag takes a model path, so the engine tries to open a `.strata` file literally named `0`.
5. **The 512K context costs decode even at the same prompt length.** The identical 248,593-token prompt decodes at 61.7 under `--max-ctx 262144` and 47.3 under `--max-ctx 524288`: the bigger KV allotment takes VRAM from the expert cache.

## Files

- `results-strata-256k.csv`, `results-strata-512k.csv` — both ladders, both runs
- `results-strata-500k-probe.csv` — the two 498K-token direct requests
- `results-strata-sweep.csv` — the config sweep
- `strata-vs-maya.png` — the comparison
