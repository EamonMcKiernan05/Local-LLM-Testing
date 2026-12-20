# Muse Glimmer 1.5 30B Q4_K on llama.cpp — two V100s, 1,048,576 context, DFlash drafter

**Verdict: Muse Glimmer 1.5 (INT4-Q4_K GGUF, 15.69 GB) with its DFlash drafter runs on the box's two V100s in llama.cpp build 13489 over its full trained 1,048,576-token context — 1,440.1 tok/s prefill and 60.9 tok/s decode at 20K, 382.6 tok/s prefill / 47.4 tok/s decode at the 1,047,033-token prompt (99.85 % of context). The fastest config at temperature 1 is the vendor recipe with `--spec-draft-p-min 0.5 --spec-draft-n-max 12 -b 4096 -ub 1024`: 71.1 tok/s mean decode over 5 fixed prompt tags against 54.9 for the vendor default.**

llama.cpp 1.2.0-dev build 13489 (commit `b4db4ebf8`), CUDA 12.9.86, driver 580.178.04, sm_70. Model `Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf` plus `mmproj-Muse-Glimmer-1.5-30B-INT4.gguf` and the `dflash-…` drafter from the same repo; `-c 1048576 -np 1 -ngl 999 -ngld 999 -fa on`, both GPUs in the default layer split (`-sm tensor` aborts at load with the drafter), `--temp 1 --top-p 0.95 --top-k 64`, 27,388 / 26,794 MiB VRAM at load. One server load held for the whole ladder; one cold request per depth (prompt cache off), model-bench 0.1.0, code-large corpus, 256-token cap, seed 12345, prompt sliced with the server's `/tokenize`.

## The ladder — 1,048,576 ctx, winner config, temp 1

| depth | prompt tokens | prefill tok/s | decode tok/s | drafts kept | wall s |
|---:|---:|---:|---:|---:|---:|
| 20K | 20,033 | 1,440.1 | 60.9 | 191 / 292 (65 %) | 18.3 |
| 60K | 60,034 | 1,331.8 | 64.6 | 197 / 352 (56 %) | 49.6 |
| 100K | 100,033 | 1,216.5 | 71.2 | 211 / 367 (58 %) | 87.0 |
| 150K | 150,033 | 1,103.6 | 78.6 | 218 / 350 (62 %) | 140.8 |
| 200K | 200,040 | 1,002.9 | 73.7 | 210 / 283 (74 %) | 206.9 |
| 300K | 300,034 | 847.9 | 75.2 | 222 / 336 (66 %) | 360.3 |
| 500K | 500,033 | 642.4 | 91.3 | 233 / 243 (96 %) | 785.8 |
| 750K | 750,033 | 491.2 | 56.2 | 223 / 315 (71 %) | 1,540.3 |
| 1000K | 1,000,033 | 396.7 | 45.1 | 222 / 325 (68 %) | 2,529.8 |
| 1047K | 1,047,033 | 382.6 | 47.4 | 221 / 311 (71 %) | 2,745.9 |

- **Prefill falls 73 % across the range** — 1,440.1 tok/s at 20K → 382.6 at 1,047K. **Decode 60.9 → 47.4 tok/s** but is not monotonic: 91.3 at 500K, 56.2 at 750K. At temp 1 draft acceptance is content-dependent (see below), so small decode moves are prompt-tag noise, not a depth trend; only the broad prefill decay is a real curve.
- The top rung is 1,047,033 prompt tokens (1,047,000 sliced + 33 instruction tokens) = **99.85 % of the 1,048,576 context**. The 1,048,576 context is the GGUF's own `context_length`, so this is the model's trained length — no YaRN.
- The 1000K rung is the first deep probe (run separately, same server build and args): it proved a 1M-token prefill returns; the rest of the ladder then ran on the same loaded server.
- Two single-tag checks of the same winner config read 1,441.0 prefill / 43.1 decode at 20K and 1,229.2 / 80.0 at 100K — the tag-to-tag decode spread again, see the screen.
- VRAM 27,388 / 26,794 MiB at load (52.6 of 64 GB), GPU temps 49–60 °C.

Raw: [`ladder-muse-1m.csv`](ladder-muse-1m.csv) (one row per depth, model-bench results).

## The p_min 0.85 ladder — same 1,048,576 ctx, same config with `--spec-draft-p-min 0.85`

Run after the objection that a 0.5 cutoff could cost output quality. `p_min` is the drafter's own confidence cutoff — it truncates the draft block and the target's sampler still decides the emitted token (a greedy temp-0 A/B of `p_min 0` vs `0.85` gave the identical 776-character output), so 0.85 was measured as the safer setting.

20K screen (5 fixed tags, 256 gen): `p_min 0.85 + n_max 12 + -b 4096 -ub 1024` → 69.6 tok/s mean decode / 1,431.8 prefill (71.1 / 1,430.1 at 0.5; 54.9 for the vendor default); `p_min 0.85` alone 63.8, `0.85 + n_max 12` 63.7, `0.75 + n_max 12` 68.5.

| depth | prompt tokens | prefill tok/s | decode tok/s | drafts kept | wall s |
|---:|---:|---:|---:|---:|---:|
| 20K | 20,033 | 1,441.3 | 73.5 | 196 / 222 (88 %) | 17.5 |
| 60K | 60,034 | 1,336.8 | 65.6 | 194 / 221 (88 %) | 49.3 |
| 100K | 100,033 | 1,224.8 | 73.7 | 204 / 251 (81 %) | 86.3 |
| 150K | 150,033 | 1,107.8 | 84.4 | 215 / 248 (87 %) | 139.9 |
| 200K | 200,040 | 1,009.2 | 65.6 | 198 / 241 (82 %) | 204.1 |
| 300K | 300,034 | 853.7 | 70.7 | 211 / 254 (83 %) | 357.9 |
| 500K | 500,033 | 645.4 | 88.0 | 232 / 243 (96 %) | 779.5 |
| 750K | 750,033 | 492.2 | 59.2 | 221 / 261 (85 %) | 1,534.6 |
| 1047K | 1,047,033 | 383.0 | 49.7 | 219 / 240 (91 %) | 2,742.5 |

- Prefill is within 1 % of the 0.5 ladder at every depth (1,441.3 vs 1,440.1 at 20K; 383.0 vs 382.6 at 1,047K). The ladder was paused after 300K for a side test and resumed on a fresh load of the same 0.85 config (VRAM 26,972 / 25,620 MiB at load).
- Decode moves are tag noise: this run's 20K tag read 73.5 vs 60.9 on the 0.5 ladder's 20K tag; the 5-tag means (69.6 vs 71.1) say the two settings are ~2 % apart.

Raw: [`ladder-muse-1m-pmin85.csv`](ladder-muse-1m-pmin85.csv).

## Greedy vs probabilistic draft sampling — 20K prompt, 512 output tokens

20,033-token prompt, 512 generated tokens, temp 1, 5 fixed tags, `n_max 12 -b 4096 -ub 1024`:

| arm | draft sampling | p_min | decode mean tok/s | range | drafts kept |
|---|---|---|---:|---|---:|
| g5-greedy85 | greedy | 0.85 | 76.6 | 65.5–90.1 | 1,983 / 2,182 (91 %) |
| g5-prob85 | probabilistic | 0.85 | 79.9 | 71.2–84.4 | 2,029 / 2,238 (91 %) |
| g5-prob0 | probabilistic | 0 | 62.3 | 55.1–77.5 | 2,044 / 6,045 (34 %) |
| g5-greedy0 | greedy | 0 | 64.7 | 54.9–72.9 | 2,068 / 5,808 (36 %) |

- Probabilistic edges greedy by 3.3 tok/s at `p_min 0.85`, but the paired spread is sd 9.0 (sem 4.0) over five tags — a tie. At `p_min 0` the two also tie (62.3 vs 64.7). The lever is `p_min`: 0.85 keeps the draft block short and acceptance ~91 % versus ~34 % at 0.
- Both modes emit the target's own sample: greedy samples the target token and accepts the draft only when it equals it; probabilistic samples the draft at the target temperature and verifies by rejection sampling. No quality difference is expected (none measured — no evals run).
- 512-token means run higher than the 256-token screen (69.6 greedy85) — different generation length, so not a like-for-like row.

## The fastest config — the temp-1 screen

At temp 1 a single run cannot rank configs. The same vendor config read **28.1 and 59.4 tok/s decode** on two prompt tags (mean accepted length 2.28 vs 4.90), and **37.8–73.6** over five fixed tags. Every comparison below is the mean of **5 fixed prompt tags per arm** (the same five tags for every arm), 20,033-token Code prompt, 256 generated tokens, at the vendor's 262,144 ctx.

| arm (on the vendor recipe) | mean decode tok/s | decode range | mean prefill tok/s |
|---|---:|---|---:|
| vendor default (`--spec-draft-n-max 15`) | 54.9 | 37.8–73.6 | 1,199.9 |
| `--spec-draft-n-max 8` | 54.6 | 37.3–65.0 | 1,196.8 |
| `--spec-draft-n-max 12` | 54.8 | 37.5–69.4 | 1,196.3 |
| `--spec-draft-p-min 0.3` | 62.9 | 52.8–82.9 | 1,195.6 |
| `--spec-draft-p-min 0.5` | 68.0 | 53.1–78.6 | 1,196.1 |
| `--spec-draft-p-min 0.5 --spec-draft-n-max 8` | 64.3 | 58.3–71.4 | 1,194.5 |
| `--spec-draft-p-min 0.5 --spec-draft-n-max 12` | 70.1 | 59.1–83.1 | 1,194.9 |
| `-b 8192 -ub 2048` | 52.6 | 48.0–57.4 | 1,479.9 |
| `p_min 0.5 + n_max 12` (repeat) | 70.2 | 59.2–83.3 | 1,197.1 |
| `p_min 0.5 + n_max 12`, `p_min 0.4` | 64.2 | 55.4–73.0 | 1,195.4 |
| `p_min 0.5 + n_max 12`, `p_min 0.6` | 67.3 | 45.4–85.5 | 1,194.6 |
| `p_min 0.5` at `n_max 15` (repeat) | 67.9 | 53.1–78.5 | 1,194.7 |
| `p_min 0.5 + n_max 12 + -b 8192 -ub 2048` | 67.0 | 59.2–85.4 | 1,481.6 |
| **`p_min 0.5 + n_max 12 + -b 4096 -ub 1024`** | **71.1** | 63.5–79.3 | **1,430.1** |

- **Winner: vendor recipe + `--spec-draft-p-min 0.5 --spec-draft-n-max 12 -b 4096 -ub 1024`** — decode +29.5 % and prefill +19.2 % over the vendor default on the same tags. It is the config the ladder above ran.
- The gain is `p_min` (0.5 cuts low-confidence drafts before verification: 68.0 vs 54.9) plus `n_max 12`, with `-b 4096 -ub 1024` adding 19 % prefill at no decode cost. The `-b 8192 -ub 2048` variant is a tie on decode (67.0 vs 71.1 within tag spread) with a slightly higher prefill (1,481.6).
- Single-draw screen arms, kept as measured but **not comparable** (each is one random prompt tag): `n_max` 4/8/12/20/30 → 52.5 / 55.1 / 60.0 / 54.9 / 32.3; `n_min 4` 29.7; `p_min 0.9` 61.6; `-b 4096 -ub 1024` alone 34.3; `-ctk q8_0 -ctv q8_0` 29.9 (prefill 1,145.2); `-fa off` 56.8 (prefill 898.8); `-ts 0.6,0.4` 53.2 (prefill 1,090.4); `-sm tensor` load aborted. Full rows in [`screen-single-draw.csv`](screen-single-draw.csv).

Raw: [`tuning-sweep.csv`](tuning-sweep.csv) (5-tag arms from the paired screen).

## Single card — fastest single-card config, context ceiling, and the single-card ladder (19 Dec)

One card (`CUDA_VISIBLE_DEVICES=0`), same build. Screens: 20,033-token Code prompt, 256 gen, temp 1, 5 fixed tags, at the vendor 262,144 ctx; the two-card control ran the same tags in the same sweep.

| arm | GPUs | mean decode tok/s | mean prefill tok/s | drafts kept |
|---|---:|---:|---:|---:|
| s6-win85 (`p_min 0.85, n_max 12`, b4096/ub1024) | 1 | 70.5 | 979.4 | 941 / 1,036 (91 %) |
| s6-win50 (`p_min 0.5, n_max 12`) | 1 | 72.0 | 972.6 | 994 / 1,469 (68 %) |
| s6-b8192 (`-b 8192 -ub 2048`) | 1 | 64.4 | 1,075.0 | 901 / 1,002 (90 %) |
| s6-b2048 (`-b 2048 -ub 1024`) | 1 | 64.2 | 799.0 | 883 / 995 (89 %) |
| s6-n15 (`n_max 15`) | 1 | 68.8 | 970.4 | 939 / 1,052 (89 %) |
| **s6-prob85 (probabilistic, p_min 0.85, n_max 12, b4096/ub1024)** | 1 | **79.7** | 971.1 | 1,000 / 1,080 (93 %) |
| d7-prob85 — two-card control | 2 | 78.9 | 1,437.7 | 1,000 / 1,080 (93 %) |
| d7-greedy85 — two-card control | 2 | 69.8 | 1,432.3 | 941 / 1,036 (91 %) |

- Single card is not a speed win: decode +0.7–0.8 tok/s over the two-card control, prefill −32 % (971.1 vs 1,437.7). Per-tag rows: [`screen-singlecard.csv`](screen-singlecard.csv).
- `probabilistic` again beats greedy on both cards (≈ +9 tok/s).

Context probe (single-card config, llama.cpp's default f16 KV):

| ctx | loads | VRAM MiB |
|---:|---|---:|
| 393,216 | yes | 26,176 |
| 524,288 | yes | 28,096 |
| 655,360 | yes | 30,016 |
| 786,432 | yes | 31,938 |
| 917,504 | yes | 32,424 |
| 946,176 | yes | 32,324 |
| 950,272 | yes | 32,384 |
| **954,368** | **yes** | **32,444** |
| 958,464 | no — OOM at load | — |
| 966,656 | no — OOM at load | — |
| 983,040 | no — OOM at load | — |
| 1,048,576 | no — OOM at load | — |

- Loading is not working: at the 954,368 load (324 MiB free) a 750K and a 953K prompt both died at `n_tokens = 520,192` with HTTP 500 `Compute error` — `ggml_backend_cuda_buffer_type_alloc_buffer: allocating 1432.04 MiB on device 0: cudaMalloc failed: out of memory`, `process_ubatch: failed to allocate graph`. That load also failed a 1,433.81 MiB allocation at start-up.
- Single-card ladder at that 954,368 load (probabilistic p_min 0.85, n_max 12, b4096/ub1024; code-large, gen 256, temp 1):

| depth | prompt tokens | prefill tok/s | decode tok/s | drafts kept | wall s |
|---:|---:|---:|---:|---:|---:|
| 20K | 20,033 | 812.1 | 52.0 | 196 / 204 | 29.7 |
| 60K | 60,034 | 754.1 | 56.6 | 172 / 207 | 84.6 |
| 100K | 100,033 | 688.9 | 83.2 | 210 / 227 | 149.2 |
| 150K | 150,033 | 621.5 | 88.9 | 220 / 237 | 245.8 |
| 200K | 200,040 | 569.5 | 59.9 | 188 / 222 | 357.5 |
| 300K | 300,034 | 485.0 | 59.6 | 195 / 224 | 625.7 |
| 500K | 500,033 | 372.5 | 87.5 | 232 / 240 | 1,349.3 |
| 750K | — | — | — | — | 1,410.9 — HTTP 500 Compute error |
| 953K | — | — | — | — | 1,422.5 — HTTP 500 Compute error |

- Prefill reads ~16 % below the 262K-ctx screen (812.1 vs 971.1 at 20K) because the 954K load is 324 MiB from full.
- At smaller loads the deep prompts work: ctx 600,000 (29,206 MiB) → 599,034-token prompt, **364.2 prefill / 58.1 decode** (1,651 s); ctx 700,000 (30,672 MiB) → 699,033-token prompt, **328.2 / 66.2** (2,136 s). ctx 800,000 (32,138 MiB) crashed on its first request — `CUDA error: out of memory` (`cuMemCreate` in the VMM pool, `ggml_abort`). So the working single-card ceiling with f16 KV is between 700K (proven) and 800K (fails).
- Raw: [`ctx-probe-singlecard.csv`](ctx-probe-singlecard.csv), [`ladder-singlecard.csv`](ladder-singlecard.csv).

## Unsloth quants and the two-instance-per-card layout (19 Dec)

Downloads from `unsloth/Muse-Glimmer-1.5-30B-GGUF`, all in `/mnt/nvme2`:

| set | files (bytes) | status |
|---|---|---|
| Q8_0 | `Muse-Glimmer-1.5-30B-Q8_0.gguf` 29,612,982,336 · `dflash/dflash-…-Q8_0.gguf` 2,959,526,912 · `mmproj-…-Q8_0.gguf` 2,055,298,080 | downloaded 09:57 UTC, not benchmarked |
| UD-Q4_K_XL | `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf` 15,686,273,120 · `dflash-…-Q4_K_M.gguf` 1,883,987,232 · `mmproj-…-Q4_K_M.gguf` 1,664,293,824 | served (below) |
| UD-Q6_K_XL | `Muse-Glimmer-1.5-30B-UD-Q6_K_XL.gguf` 26,245,435,936 | downloaded 22:14 UTC, not served |

### Two llama-server instances, one per V100

From 15:12 UTC two single-card instances serve the unsloth UD-Q4_K_XL set — GPU 0 on :8080, GPU 1 on :8081 (alias `muse-glimmer` on both) — so two sessions run in parallel. Currently: UD-Q4_K_XL + Q8_0 drafter + Q8_0 vision tower, f16 KV, ctx 600,064.

```
CUDA_VISIBLE_DEVICES=$i GGML_CUDA_ALLREDUCE=internal /home/eamon/llama.cpp/build/bin/llama-server \
  -m /mnt/nvme2/Muse-Glimmer-1.5-30B-UD-Q4_K_XL/Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf \
  --mmproj /mnt/nvme2/Muse-Glimmer-1.5-30B-Q8/mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf \
  --image-max-tokens 4096 \
  --model-draft /mnt/nvme2/Muse-Glimmer-1.5-30B-Q8/dflash/dflash-Muse-Glimmer-1.5-30B-Q8_0.gguf \
  --spec-type draft-dflash --spec-draft-n-max 12 --spec-draft-p-min 0.85 --spec-draft-sampling probabilistic \
  -ngld 999 -ngl 999 -fa on -b 4096 -ub 1024 -c 600000 -np 1 \
  --host 0.0.0.0 --port $((8080+i)) --alias muse-glimmer \
  --temp 1 --top-p 0.95 --top-k 64
```

| per card | ctx | KV | VRAM MiB | 100K prompt (100,033 tok) |
|---|---:|---|---:|---|
| UD-Q4_K_XL + Q4_K_M drafter + Q4_K_M mmproj | 1,048,576 | q8_0 | 30,316 | 797.3 prefill / 78.3 decode (drafts 211/247) |
| UD-Q4_K_XL + Q8_0 drafter + Q8_0 mmproj | 1,048,576 | q8_0 | 31,714 | **OOM at first request** — `CUDA error: out of memory` |
| same | 850,176 | q8_0 | 29,792 | 798.2 / 71.6 (205/238) |
| same | 524,288 | f16 | 29,494 | — |
| same | 600,064 | f16 | 30,604 | 801.4 / 75.9 (208/246) |

- At 1 M the Q8_0 drafter + Q8_0 vision tower push the card over (31,714 MiB); with the Q4_K_M drafter and vision it fits at 1 M (30,316 MiB).
- Sampling defaults on both instances are Meta's recommended set — temp 1.0, top_p 0.95, top_k 64 — plus llama.cpp's default min_p 0.05; the GGUF template's `reasoning_effort` defaults to `xhigh`; `--jinja` is on by default in this build.
- `model-bench`'s OpenAI request payload now sends `top_k` 64 (was 20) for llama.cpp runs; the Strata path keeps 20.
- Raw: [`dual-instances.csv`](dual-instances.csv).

## The command

```
GGML_CUDA_ALLREDUCE=internal /home/eamon/llama.cpp/build/bin/llama-server \
  -m /mnt/nvme2/Muse-Glimmer-1.5-30B-GGUF/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf \
  --mmproj /mnt/nvme2/Muse-Glimmer-1.5-30B-GGUF/mmproj-Muse-Glimmer-1.5-30B-INT4.gguf \
  --image-max-tokens 4096 \
  --model-draft /mnt/nvme2/Muse-Glimmer-1.5-30B-GGUF/dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf \
  --spec-type draft-dflash --spec-draft-n-max 12 --spec-draft-p-min 0.5 \
  -ngld 999 -ngl 999 -fa on \
  -c 1048576 -np 1 --host 0.0.0.0 --port 8080 --alias muse-glimmer \
  --temp 1 --top-p 0.95 --top-k 64 -b 4096 -ub 1024
```

## Provenance

- **Weights:** `meta-models/Muse-Glimmer-1.5-30B-GGUF` at rev `916bf4e6737f6e99751310a7d4c569f21da516aa`:
  `Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf` 15,686,273,440 B (sha256 `ded20b3b…deb91`),
  `mmproj-Muse-Glimmer-1.5-30B-INT4.gguf` 1,664,293,760 B (`7b7ccaf0…a2827`),
  `dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf` 1,883,980,192 B (`f60ab6de…461d2`).
  GGUF metadata: 52 blocks, `context_length` 1,048,576, 32 Q / 2 KV heads, head_dim 128, SWA 2048 on 39 of 52 layers (13 global).
- **Engine:** llama.cpp 1.2.0-dev build 13489, commit `b4db4ebf8` ("model : support Glimmer 1.5 vision and video"), CUDA 12.9, sm_70. Hybrid SWA KV types (`--cache-type-k-swa`) are not in this build (#35154 open), so f16 KV throughout.
- **Harness:** model-bench 0.1.0 on box .5; ladder run dir `~/model-bench/runs/2026-12-18T2336Z-muse-1m-ladder`, deep probe `2026-12-18T2253Z-muse-1m-1000k`, winner check `2026-12-18T2248Z-muse-win-check`; p_min 0.85 ladder run dirs `2026-12-19T0635Z-muse-1m-pmin85-ladder` (20K–300K) and `2026-12-19T0700Z-muse-1m-pmin85-ladder-rest` (500K–1047K); screen data `~/muse_sweep/{sweep,phase2,phase3,phase4,phase5}.jsonl`; greedy A/B `~/muse_sweep/ab_greedy_out_pmin{0,85}.txt`.
- **Method:** ladder — one loaded server at `-c 1048576`, one cold request per depth, prompt cache off, `--corpus code-large --gen 256 --reps 1 --temp 1`, seed 12345, top_p 0.95, top_k 64; prefill/decode from the server's own timings. Screen — the same 5 prompt tags for every arm via model-bench's `dispatch` at 20,033 tokens, means quoted.
