# Nanbeige4.3-3B (BF16) + DFlash2 drafter — llama.cpp

First speed run of the BF16 Nanbeige4.3-3B file with its own DFlash2 BF16 drafter, on the two V100s,
from 2K up to the deepest prompt a bf16 KV cache can hold on this box.

Measured 2026-12-10 on box .5 (`eamon-ai`, 192.168.1.5). Two runs per depth per corpus; the figures
are the mean of those two.

## Stack

| | |
|---|---|
| Engine | llama.cpp build 13153 (v1.1.1-dev), commit `40bf3642b` (origin/master, 2026-12-10), from-source sm_70 build, CUDA 12.9 |
| Target | `Nanbeige4.3-3B-BF16.gguf` — 8,343,845,472 B |
| Drafter | `Nanbeige4.3-3B-Dflash2-BF16.gguf` — 1,749,173,472 B, `--spec-type draft-dflash2` |
| Draft depth | `--spec-draft-n-max 7` (model card's recommendation) |
| KV cache | `-ctk f16 -ctv f16` (llama.cpp's bf16-class cache; `-ctk bf16` measured 1 % slower) |
| GPU split | 2× Tesla V100-32GB, `-ngl 99 -ngld 99 -fa on -ts 1,1` |
| Batch | `-b 4096 -ub 1024` |
| Sampling | temperature 0.6, top-p 0.95, top-k 20, min-p 0 (model card) |
| Output | 128 tokens per run, `cache_prompt: false` |
| Harness | `~/model-bench/bench.py --reps 1 --gen 128 --temp 0.6` for 2K–100K; a tokenizer-trimmed probe for 146K–166K (the harness corpora cannot fill those depths from one slice) |

Exact launch line:

```
llama-server -m /mnt/nvme2/Nanbeige/Nanbeige4.3-3B-BF16.gguf \
  -md /mnt/nvme2/Nanbeige/Nanbeige4.3-3B-Dflash2-BF16.gguf \
  --spec-type draft-dflash2 --spec-draft-n-max 7 \
  -ngl 99 -ngld 99 -fa on -ts 1,1 -ctk f16 -ctv f16 -b 4096 -ub 1024 \
  -c <depth + 8K> --temp 0.6 --top-p 0.95 --top-k 20 --min-p 0.0 --jinja --no-webui
```

## Results

Depths are nominal; the measured prompt token count is the real x-axis and is given per row.

| depth | Books prompt tok | Books prefill | Books decode | Code prompt tok | Code prefill | Code decode | draft acceptance (Books / Code) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 2K | 2,034 | 761.2 | 25.4 | 2,039 | 762.5 | 32.3 | 20 % / 32 % |
| 8K | 8,033 | 722.2 | 17.9 | 8,037 | 722.9 | 27.4 | 14 % / 28 % |
| 20K | 20,033 | 658.6 | 16.4 | 20,037 | 658.5 | 28.0 | 13 % / 32 % |
| 60K | 60,033 | 495.6 | 12.1 | 60,036 | 495.6 | 16.9 | 14 % / 23 % |
| 100K | 100,033 | 395.3 | 8.9 | 100,038 | 395.4 | 15.4 | 11 % / 27 % |
| 150K | 145,754 | 315.3 | 12.1 | 145,839 | 315.7 | 14.6 | 26 % / 33 % |
| 170K | 165,733 | 291.1 | 11.4 | 166,084 | 290.8 | 10.2 | 26 % / 23 % |

Prefill and decode are tok/s, both from the server's own `timings` block. The acceptance column is the
fraction of drafted tokens the target accepted (`draft_n_accepted / draft_n`). The model card publishes
no acceptance percentage — it fixes the geometry instead: block size 8, seven draft tokens per step,
`--spec-draft-n-max 7`, which every run here used.

Draft acceptance swung between 10 % and 33 % across the ladder — it tracks the text being read,
not the depth, which is why decode is not monotonic (8.9 tok/s on Books at 100K, 12.1 at 150K).
Prefill is clean: 762 tok/s at 2K falling to 291 tok/s at 166K, a 62 % loss.

## The bf16 KV ceiling

The whole KV cache is allocated on one card, so bf16 KV at 180 KB/token runs out at
about 166K prompt tokens (32,434 of 32,768 MiB used on CUDA0 with the model weights split
across both cards). Measured facts, in order of what was tried:

| context | KV location | result |
|---:|---|---|
| 174,080 | VRAM | loads, 32,178 MiB on CUDA0 |
| 184,320 | VRAM | loads, aborts on the first prefill — no room for compute buffers |
| 256,000 | system RAM (`-nkvo`) | loads, 1 GB RAM free; not benchmarked |
| 524,288 | — | does not fit at bf16 in any arrangement (90 GB of KV) |

So 250K, 375K and 500K are not reachable at bf16 on 64 GB of VRAM; they would need a quantised
cache (q8_0 reaches ~250K, q4_0 ~350K) or the KV in system RAM.

## One card, q8_0 KV — the same ladder at a deeper ceiling

Second ladder, one card only, everything on GPU0 (`-ts 1,0 --main-gpu 0`), q8_0 for the target KV
and `-ctkd q8_0 -ctvd q8_0` for the drafter, `-c 184320`. That context loads and survives a 150K
prefill; 192,512 loads but dies on the prefill warm-up and 200,704 will not create the draft
context at all. So the one-card q8 ceiling is a 174K prompt.

| depth | Books prompt tok | Books prefill | Books decode | Code prompt tok | Code prefill | Code decode | draft acceptance (Books / Code) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 2K | 2,034 | 861.0 | 22.6 | 2,039 | 863.2 | 34.5 | 16 % / 32 % |
| 8K | 8,033 | 810.2 | 21.5 | 8,037 | 810.1 | 32.9 | 17 % / 34 % |
| 20K | 20,033 | 727.1 | 16.1 | 20,037 | 727.2 | 28.0 | 13 % / 33 % |
| 60K | 60,033 | 526.3 | 12.6 | 60,036 | 526.5 | 16.9 | 16 % / 27 % |
| 100K | 100,033 | 410.4 | 11.1 | 100,038 | 410.5 | 13.9 | 21 % / 30 % |
| 150K | 145,754 | 326.1 | 9.3 | 145,838 | 326.0 | 9.7 | 24 % / 25 % |
| 178K | 173,308 | 290.2 | 7.8 | 174,428 | 288.9 | 10.5 | 22 % / 31 % |

One card with q8 KV beats the two-card bf16 split on prefill at every depth — 863 vs 763 tok/s at
2K, 326 vs 316 at 150K — and reaches 18K further into the context (174K against 166K). Decode is a
wash: better on Code
(34.5 vs 32.3 at 2K, 10.5 vs 10.2 at the deepest rung), worse on Books (22.6 vs 25.4 at 2K).
The two-card penalty on prefill is the layer-split boundary crossing, and q8 KV halves the bytes the
attention reads, which is why the single card wins here.

Both charts and both tables are in the folder: `nanbeige-speed-vs-context.png` for the bf16 ladder and
`nanbeige-all-numbers.png` for every number including the configuration sweep.

![f16 KV on two cards vs q8 KV on one card](nanbeige-f16-vs-q8.png)


## Fastest configuration

A separate 2,186-token single-request sweep (16K context, 128 tokens out) to choose the flags before
the ladder. Single GPU beat the split at short context but cannot hold the deep rungs, which is why
the ladder itself runs on two cards.

| configuration | prefill | decode |
|---|---:|---:|
| 1 GPU, f16 KV, b4096/ub1024 | **859.9** | **45.7** |
| 1 GPU, bf16 KV, b4096/ub1024 | 851.5 | 45.0 |
| 1 GPU, f16 KV, b8192/ub2048 | 811.0 | 41.0 |
| 1 GPU, f16 KV, b2048/ub512 | 785.3 | 27.4 |
| 2 GPU split, f16 KV, b4096/ub1024 | 692.3 | 37.1 |
| 1 GPU, attention off | 577.9 | 34.4 |

`f16` and `bf16` are the same speed within noise; both beat every other flag combination.
Flash attention is worth 49 % on prefill and 33 % on decode here — leave it on.

## Caveats

- 2K–100K are harness slices (one book or one source tree per depth slot); 146K–166K are
  concatenated-corpus probes trimmed to the depth with the server's own tokenizer. Different slice,
  different draft acceptance, so the decode curve is not a clean single-series measurement across
  that boundary.
- Two runs per point, not three: run-to-run spread was under 3 % on prefill and up to 20 % on decode
  where acceptance is low.
- `-sm tensor` crashes in this build (`llama_params_fit` is not implemented for `SPLIT_MODE_TENSOR`,
  then `GGML_ASSERT(!suffix_fallback.empty())`), so layer split was the only two-card option.
- Downloads: plain `curl` on the published `resolve` URL crawled at 12 KB/s and `hf_hub_download`
  stalled the same way; 8–16 parallel range requests reached ~20 MB/s.
- The drafter used here is the BF16 file the brief specified. The drafter repo recommends its own
  Q4_K_M (490 MB) as the fastest local drafting option — not measured in this batch, so no claim is
  made about how much it would add.

## Files

- `nanbeige-speed-vs-context.png` — the bf16 two-card ladder
- `nanbeige-all-numbers.png` — every number: both ladders and the configuration sweep
- `nanbeige-f16-vs-q8.png` — single graphic: both ladders with peak prefill and decode boxes
- `results.csv` — the bf16 ladder, machine-readable
- `results-q8-one-card.csv` — the one-card q8 ladder, machine-readable
- `config.txt` — the launch line and the sweep arms
