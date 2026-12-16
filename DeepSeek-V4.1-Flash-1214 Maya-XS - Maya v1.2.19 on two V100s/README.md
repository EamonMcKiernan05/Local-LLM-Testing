# DeepSeek-V4.1-Flash-1214 Maya-XS on Maya v1.2.19 — two V100s, 128K and 1M context, tuned

**Verdict: DeepSeek-V4.1-Flash-1214 (Maya-XS IQ1_S, 278.1 GB) runs on this box at 1,318.7 tok/s prefill and 25.0 tok/s decode for a 127,199-token prompt, 131,072 context, q8 KV, both V100s. A one-lever-at-a-time sweep (19 configurations) found a same-bits fusion set worth +8.9 % decode, a 300 MiB VRAM reserve worth +4 %, and prompt-chunk auto worth +15 % prefill; the combined config is what the ladder below measures. Re-run at 1,048,576 context it loads and holds 767.7 tok/s prefill / 21.1 decode at a 1,038,591-token prompt (99.0 % of context).**

Maya v1.2.19 (tag `v1.2.19`), DeepSeek-V4.1-Flash-1214 `Maya-XS` quant, **131,072 context**, q8 KV cache, both Tesla V100-PCIE-32GB cards, vision on, refusal ablation loaded but off by default (`--ablate-default off`), DSpark off. One cold request per depth with a fresh Maya start, Code corpus, temperature 1.0, top_k 20, top_p 0.95, min_p 0.05, seed 12345, 256-token cap. Every row generated the full 256 tokens (`finish = length`), so every decode figure is a real sample.

## The ladder

| depth | prompt tokens | prefill tok/s | decode tok/s | wall s |
|---:|---:|---:|---:|---:|
| 1K | 1,039 | 204.6 | 26.8 | 14.6 |
| 2K | 2,095 | 285.7 | 27.6 | 16.6 |
| 8K | 8,606 | 671.3 | 30.4 | 21.3 |
| 20K | 22,327 | 1,018.0 | 29.2 | 30.8 |
| 60K | 55,571 | 1,242.2 | 25.7 | 54.8 |
| 100K | 92,998 | 1,305.8 | 27.4 | 80.8 |
| 113K | 127,199 | 1,318.7 | 25.0 | 107.0 |

- **Prefill climbs with depth** because a fresh start pays for paging the expert copies in on the first request: 204.6 tok/s at 1K → 671.3 at 8K → 1,318.7 at 113K.
- **Decode is flat-ish at 25.0–30.4 tok/s**, peak at 8K, 25.0 at the 127K-token prompt.
- **The 120K rung failed** (kept as a result, not a retry): the harness's ratio-estimate sizer built a 134,200-token prompt, and Maya returned HTTP 400 `maximum context length is 131072 tokens; prompt (134200 tokens) + max tokens (256) exceed`. The top rung was run at **113K → 127,199 tokens (97.0 % of the 131,072 context)** instead.

Raw: [`ladder-ds4-131072.csv`](ladder-ds4-131072.csv) (one row per depth, engine-log timings).

## The 1M ladder — 1,048,576 context

Same tuned config with `--max-context 1048576` only (q8 KV, both cards, DSpark off). At 1M the caches take 0.58 GB (CUDA0) + 0.54 GB (CUDA1), against 0.07 GB each at 131,072, and **7,580 of 15,360 experts fit in VRAM** (3,701 + 3,879) against 7,755 at 128K. The first load came 192 MiB short of the 300 MiB reserve, so Maya restarted once keeping 128 MiB more free; the loaded state shows 450 / 448 MiB free per card. Fresh Maya start per depth, Code corpus (`code-large` books — the small code books top out near 300K tokens), exact tokenizer slicing, temperature 1.0, top_k 20, top_p 0.95, min_p 0.05, seed 12345, 256-token cap.

| depth | prompt tokens | % of context | prefill tok/s | decode tok/s | wall s |
|---:|---:|---:|---:|---:|---:|
| 128K | 127,385 | 12.1 | 1,321.3 | 24.2 | 107.3 |
| 256K | 254,054 | 24.2 | 1,234.7 | 30.6 | 214.9 |
| 512K | 507,781 | 48.4 | 1,046.0 | 23.2 | 497.7 |
| 768K | 760,860 | 72.6 | 883.8 | 22.5 | 874.0 |
| 960K | 951,555 | 90.7 | 791.8 | 20.0 | 1,216.8 |
| 1,047,800 | 1,038,591 | 99.0 | 767.7 | 21.1 | 1,367.3 |

- **Prefill falls 42 % across the range** — 1,321.3 tok/s at a 127K prompt → 767.7 at 1,038,591 — and **decode holds 20.0–30.6 tok/s**.
- At the same ~127K prompt the 1M-context server is level with the 131K-context ladder (1,321.3 vs 1,318.7 prefill, 24.2 vs 25.0 decode): the bigger context costs nothing at short prompts.
- The top rung is 1,038,591 prompt tokens (99.0 % of 1,048,576, leaving 9,729 for the 256-token generation). The harness sliced 1,047,800 by the pack tokenizer; the engine's own tokenizer counts 0.5–0.9 % fewer at every rung (128,000 → 127,385, 256,000 → 254,054, …).
- All six rungs generated the full 256 tokens (`finish = length`), reused 0.
- **DSpark on, 128K rung, same config:** decode **17.6 tok/s** against 24.2 with DSpark off (drafts 136 of 197 kept, 69 % — DSpark 131 of 190; prefill 1,313.0 tok/s). The counts above are the trunk's **15,360 experts** (40 layers × 384, DSpark off); the DSpark drafter adds **384 experts** (3 blocks × 128, `maya-ds4 --pack-info`), making **15,744** with the drafter loaded. DSpark on: 7,452 experts in VRAM against 7,581 — that 7,452 is 7,068 trunk + 384 drafter, all the drafter's experts landing in VRAM — and 8,292 trunk experts on the CPU lane with the RAM copies not made (all read in place from the model's files). Maya's own setup calibration said the same at 131K: 14.0 vs 23.0 tok/s combined. Raw: [`ladder-ds4-1m-dspark-128k.csv`](ladder-ds4-1m-dspark-128k.csv).

Raw: [`ladder-ds4-1048576.csv`](ladder-ds4-1048576.csv) (one row per depth, engine-log timings).

## The tuning sweep

Same box, same quant, same context: a fixed bench per variant — 6 × 512-token decode samples (median reported), prefill at 4K and 32K characters, temperature 1.0, top_k 20, top_p 0.95, min_p 0.05, seed 12345 — one change per run, fresh Maya start each time. Raw ledger: [`tuning-sweep.csv`](tuning-sweep.csv).

| run | lever | decode tok/s | prefill 4K | prefill 32K |
|---|---|---:|---:|---:|
| e0 | baseline | 27.8 | 434.5 | 629.7 |
| e1 | `--prefill-chunk 32768` | 14.6 | 375.8 | 1036.2 |
| e2 | `--cpu-threads 28` | 23.9 | 491.3 | 1088.9 |
| e3 | `DS4_RAM_MARGIN_GB=2` | 24.8 | 257.8 | 395.7 |
| e4 | `--vram-reserve-mib 300` (wrong flag — failed to start) | — | — | — |
| e5 | `--ssd-cache auto` | 23.8 | 489.6 | 1089.6 |
| e6 | `DS4_CHUNK_AUTO=1` | 27.5 | 563.2 | 1146.8 |
| e7 | `DS4_STREAM_TIE=keep` | 26.6 | 483.7 | 1016.3 |
| e8 | `--vision off` | 27.7 | 496.5 | 1090.5 |
| e9 | `--suffix-draft 0` | 26.7 | 487.2 | 1095.2 |
| c0 | baseline control repeat | 27.0 | 479.4 | 1085.7 |
| c6 | `DS4_CHUNK_AUTO=1` repeat | 26.9 | 562.4 | 910.4 |
| c7 | same-bits fusions set | **29.4** | 499.9 | 1091.3 |
| c4 | `--reserve-mib 300` | 28.0 | 500.8 | 1086.0 |
| c8 | chunk-auto + fusions | 29.0 | 559.6 | 1156.2 |
| c9 | chunk-auto + `--vision off` | 27.7 | 592.1 | 1158.5 |
| d1 | fusions repeat | 28.8 | 487.3 | 1087.3 |
| d2 | fusions + `--reserve-mib 300` | 29.4 | 500.1 | 1028.6 |
| **d3** | **fusions + `--reserve-mib 300` + `DS4_CHUNK_AUTO=1`** | **29.5** | **558.1** | **1148.5** |
| d4 | chunk-auto + `--reserve-mib 300` | 27.5 | 571.5 | 1150.2 |

The first baseline (e0) had a cold page cache; the control repeat (c0) is the baseline to read: 27.0 tok/s decode, 479 / 1,086 tok/s prefill. Against that, the final config (d3) is **+9.4 % decode, +16.4 % prefill at 4K, +5.8 % at 32K**.

**What won and why:**

- **Same-bits fusions** — `MAYA_DS4_HC_FUSE=2`, `MAYA_DS4_ROUTE_FUSE=2`, `MAYA_DS4_KV_ONE=1`, `MAYA_DS4_FIN_FOLD=1`, `MAYA_DS4_ROUTER_BF16=1`, `MAYA_DS4_HC_MIX_SPLIT=2`, `MAYA_DS4_HC_MSN=1`, `MAYA_DS4_DECODE_TRIM=15`, `DS4_ROUTE_WARP=1`, `DS4_PUB_FOLD=1`, `MAYA_DS4_X_EARLY=1` — fold a decoded token's small launches; the engine compares each against the old kernels at load and fails the start on any bit difference (every check passed). `MAYA_DS4_GRAPHS=1` was tried and stayed off on this layer split (`the serial split's hand-offs … will not let a capture wait`).
- **`--reserve-mib 300`** — the config's default reserve was 600 MiB per card; 300 leaves ~700 MiB more VRAM for resident experts per card.
- **`DS4_CHUNK_AUTO=1`** — the prompt chunk sizes from the prompt length (about a quarter of it, minimum 1,024), so both layer groups stay busy; +15 % prefill at 4K. The chunk boundaries move, so answers can differ slightly from the fixed-chunk path (as another `--prefill-chunk` does).
- **Rejected:** `--prefill-chunk 32768` (decode 14.6 — halves it), `DS4_RAM_MARGIN_GB=2` (prefill 258/396), SMT threads (23.9), `--ssd-cache auto` (23.8), `DS4_STREAM_TIE=keep` (26.6), `--vision off` (no gain), `--suffix-draft 0` (26.7). DSpark drafting was already rejected by Maya's own speed calibration at setup: 14.0 tok/s with the drafter vs 23.0 without, 81 % of drafts accepted.

**Final config** (setup-written config plus these): `--reserve-mib 300` added to `args`; the 11 fusion variables above plus `DS4_CHUNK_AUTO=1` in `env`. Base args unchanged: `--pack …/maya-ds4 --max-context 131072 --tp 1 --ablate …/DeepSeek-V4.1-Flash-1214-refusal-direction.gguf --ablate-default off --dspark none`.

**Placement it chose** (log): layer split 0–18 on CUDA0, 19–39 on CUDA1; **7,755 of 15,360 experts in VRAM** (3,790 + 3,965); CPU lane 7,605 experts (54.3 GB), **6,369 copied into RAM (45.4 GB)**, the rest read in place from the model files; 14 CPU-lane threads. Model is 278.1 GB in 5 GGUF shards (Maya-XS IQ1_S, 40 layers × 384 experts, 6 a token, dim 5120, ff 2304).

## Files

- `ladder-ds4-131072.csv` — the cold-start depth ladder (engine-log timings; wall from the harness).
- `ladder-ds4-1048576.csv` — the same ladder re-run at 1,048,576 context (six rungs, 128K → 1,038,591 prompt tokens).
- `ladder-ds4-1m-dspark-128k.csv` — the 128K rung with `--dspark on` (single measurement, DSpark-on comparison).
- `tuning-sweep.csv` — every sweep and confirm run (decode samples included).
- Batch details: `quant,configured_context,depth,gpus,drafting,output_cap,temperature,top_k,top_p,min_p,seed,prompt_tokens,reused_tokens,fresh_tokens,prefill_ms,prefill_tok_s,gen_tokens,decode_ms,decode_tok_s,finish,wall_s`.

**Method notes:** harness = `model-bench` `bench.py --backend openai --corpus code --gen 256 --reps 1 --temp 1.0` (with top_k 20 / top_p 0.95 / min_p 0.05 added to its OpenAI request); a fresh Maya start (tmux, `maya.py --config maya-deepseek-1214-maya-xs.json --port 8081 --host 0.0.0.0`) per depth; the bench's own 1K warm-up request then one measured request. Prefill is fresh tokens only (reused 0 on every row). Decode from the engine's own timing (`N generated in ms`). Suffix prompt lookup is on (Maya default); DSpark off.

**1M ladder method:** same harness with `--corpus code-large` and exact tokenizer slicing (the pack tokenizer via `MODEL_BENCH_PACK` under the project-maya venv); fresh Maya start from the tuned config with `--max-context 1048576` (variant `hill-climb-ds4/configs/ds4-1m.json`, log `logs/ds4-1m.log`) per depth. The small `code` books were too short for 512K+ prompts, and `bench.py`'s Sizer was patched to honour `--corpus code-large` (backup `bench.py.bak-pre-1m`).
