# NemoChonk Nano 95B-A7B Maya-L on Maya v1.2.28 — two V100s, 512K context, q8 KV

**Verdict: NemoChonk Nano 95B-A7B (Maya-L, 59.96 GB) runs on this box's two V100s at 1,276.2 tok/s prefill and 80.1 tok/s decode for a 20,047-token prompt, and holds 314.5 tok/s prefill / 36.6 tok/s decode at the 480,047-token prompt — 524,288 context, q8 KV, tensor-parallel with host all-reduce, drafting off. The box's PCIe peer-to-peer is faulty, so `MAYA_NC_AR_P2P=0` (host all-reduce) is required: Maya's default two-card paths hang or answer gibberish without it.**

**Latest — Maya v1.2.35, 1,048,576 context, `--kv auto`, drafting off (21 Dec):** 1,898.7 prefill / 61.2 decode at 20,047 tokens → 1,177.9 / 48.5 at 1,047,047; decode +6 % to +138 % and prefill −0.4 % to +44 % v v1.2.30, fresh load per depth, 60 s ready. Section "Maya v1.2.35 — 1M dynamic-KV re-benchmark" below.

Maya v1.2.28 (tag `v1.2.28`, commit `63f431a8`), engine `maya-nemochonk` (0.1.0-dev+v1.2.28), NemoChonk-Nano-95B-A7B-Preview **Maya-GGUF Maya-L** (two shards, 59.96 GB; MXFP4 routed experts, BF16 dense weights, 72-block megatron repack), **524,288 context**, q8 KV cache (5.31 GiB), both Tesla V100-PCIE-32GB cards tensor-parallel (`--gpus 0,1`, split 50/50, host-AR-f16), drafting off, vision mmproj loaded on demand (0 MiB resident), refusal ablation loaded (`--ablate-default off`). 32,226 / 30,690 MiB VRAM at load. One cold request per depth with a fresh Maya start, code-large corpus (exact tokenizer slicing via the Maya-L GGUF), temperature 1.0, top_k 20, top_p 0.95, min_p 0.05, seed 12345, 256-token cap. Every row generated the full 256 tokens (`finish = length`).

## The ladder

| depth | prompt tokens | prefill tok/s | decode tok/s | wall s |
|---:|---:|---:|---:|---:|
| 20K | 20,047 | 1,276.2 | 80.1 | 19.1 |
| 60K | 60,047 | 1,012.9 | 72.5 | 63.1 |
| 100K | 100,048 | 843.4 | 66.3 | 123.3 |
| 150K | 150,047 | 689.7 | 60.2 | 222.4 |
| 250K | 250,047 | 505.5 | 49.3 | 500.8 |
| 320K | 320,047 | 426.6 | 45.3 | 757.9 |
| 400K | 400,047 | 362.0 | 40.4 | 1,113.9 |
| 480K | 480,047 | 314.5 | 36.6 | 1,536.3 |

- **Prefill falls 75 % across the range** — 1,276.2 tok/s at 20K → 314.5 at 480K — and **decode falls 54 %**, 80.1 → 36.6 tok/s.
- The top rung is 480,047 prompt tokens (91.6 % of the 524,288 context, leaving 43,985 for the 256-token generation). Every row is a fresh Maya start, reused 13 prompt tokens only (the harness's cache-defeating tag).
- **20K needed a re-run.** The first ladder pass at 20K reported a prefill of 20.0 tok/s: Maya closed its thinking at 127 tokens (the `max_tokens 256` request caps its thinking budget) and continued in a second, cached engine call — the harness read that continuation's clock. The engine's own line for the first call is 20,047 tokens (13 reused) in 15,721 ms = 1,274.3 tok/s. The 20K rung was re-run three times: **1,276.2 / 1,276.6 / 1,276.7 tok/s** prefill, 80.1 decode, 256 gen each. The bad attempt is kept on the box as `2026-12-18T1855Z-nc-mayal-512k-20k-ABORTED-CACHED-CONTINUATION` and excluded.
- 320K and 400K finished in a single engine call (no thinking split); the others ran the split and the figures above are the first call's read plus the summed decode.

Raw: [`ladder-nc-mayal-512k.csv`](ladder-nc-mayal-512k.csv) (one row per depth, engine-log timings).

## Maya v1.2.30 — 1,048,576 context with dynamic KV (`--kv auto`)

Maya v1.2.30 (tag `v1.2.30`, commit `7faecada`) adds a dynamic KV cache: `--kv auto` keeps f16 up to 512K tokens and converts the K/V cache in place to q8 past 524,288 (indexer keys stay f16) — 6.25 GiB at the full context. Same Maya-L weights, `--max-context 1048576 --kv auto`, drafting off, `MAYA_NC_TP=1 MAYA_NC_AR_P2P=0`: at 1M the engine falls back to a **layer split** (tensor parallel doesn't fit) — GPU 0 19 layers / 23.7 GiB, GPU 1 21 layers / 27.2 GiB — ready in 140.8 s, 31,778 / 32,350 MiB VRAM. Layer split is correct on this version ("17 × 23 = 391"; gibberish on v1.2.28).

| depth | prompt tokens | prefill tok/s | decode tok/s | wall s |
|---:|---:|---:|---:|---:|
| 20K | 20,047 | 1,905.6 | 57.7 | 15.1 |
| 60K | 60,047 | 1,811.5 | 53.7 | 38.2 |
| 100K | 100,048 | 1,730.8 | 50.4 | 63.0 |
| 150K | 150,047 | 1,630.1 | 46.8 | 98.1 |
| 250K | 250,047 | 1,468.4 | 40.1 | 177.8 |
| 320K | 320,047 | 1,375.3 | 37.5 | 241.8 |
| 400K | 400,047 | 1,280.8 | 34.1 | 322.4 |
| 480K | 480,047 | 1,197.3 | 31.4 | 412.3 |
| 640K | 640,047 | 1,059.1 | 27.3 | 617.6 |
| 800K | 800,047 | 949.7 | 23.9 | 858.2 |
| 1000K | 1,000,047 | 841.4 | 20.9 | 1,207.3 |
| 1047K | 1,047,047 | 819.4 | 20.4 | 1,297.2 |

- Prefill falls 57 % across the range (1,905.6 → 819.4), decode 65 % (57.7 → 20.4).
- Against the v1.2.28 512K ladder (tensor parallel, q8 KV, drafting off) at the same depth: **prefill +49 % at 20K (1,905.6 vs 1,276.2) to +281 % at 480K (1,197.3 vs 314.5); decode −14 to −28 % (57.7 vs 80.1 at 20K; 31.4 vs 36.6 at 480K)** — the 1M path runs a layer split instead of tensor parallel, so the decode comparison is not like-for-like.
- The 100K harness cell read 26.0 prefill because Maya closed its thinking at 127 tokens and continued in a second, cached engine call; the engine's first-call line is 100,048 tokens in 57,796 ms = 1,730.8 tok/s; decode 129 @ 50.3 + 92 @ 50.5 → 50.4 (gen 221, not 256).
- **Caveat:** all 12 depths ran against one loaded server — the per-depth restart loop failed to stop Maya between rungs (the stop script's process match missed the relative-path launch; one `ready in` line in the engine log), so this is not the fresh-load-per-depth protocol of the v1.2.28 ladder above. Reused prompt tokens 13, same cache-defeating tag.

Raw: [`ladder-nc-mayal-1m-dynkv.csv`](ladder-nc-mayal-1m-dynkv.csv).

## Maya v1.2.35 — 1M dynamic-KV re-benchmark (21 Dec)

Same weights, same config as the v1.2.30 ladder above (`maya-nemochonk-maya-l-1m-dynkv.json`: `--max-context 1048576 --kv auto --drafting off`, `MAYA_NC_TP=1 MAYA_NC_AR_P2P=0`), Maya v1.2.35 (tag `v1.2.35`), engine `maya-nemochonk` recompiled for sm_70 (stamp `00fc8c906e8e94bb`, 2026-12-21 12:35). Layer split GPU0 19L / 23.7 GiB · GPU1 21L / 27.2 GiB `[kv: auto]`, 31,770 / 32,342 MiB at the 20K load. Code-large, gen 256, temp 1.0, top_k 20, top_p 0.95, min_p 0.05, seed 12345. This time a fresh load per depth (13 `ready in` lines over 12 rungs), **60.2–67.9 s ready each** — v1.2.30 took 140.8 s once.

| depth | prompt tokens | prefill tok/s | decode tok/s | prefill vs v1.2.30 | decode vs v1.2.30 | wall s |
|---:|---:|---:|---:|---:|---:|---:|
| 20K | 20,047 | 1,898.7 | 61.2 | −0.4 % | +6.1 % | 13.0 |
| 60K | 60,047 | 1,839.6 | 60.6 | +1.6 % | +12.8 % | 37.2 |
| 100K | 100,048 | 1,806.6 | 59.8 | +4.4 % | +18.7 % | 60.5 |
| 150K | 150,047 | 1,751.8 | 59.1 | +7.5 % | +26.3 % | 88.6 |
| 250K | 250,047 | 1,662.0 | 57.7 | +13.2 % | +43.9 % | 155.8 |
| 320K | 320,047 | 1,606.7 | 56.6 | +16.8 % | +50.9 % | 205.7 |
| 400K | 400,047 | 1,546.2 | 55.8 | +20.7 % | +63.6 % | 265.9 |
| 480K | 480,047 | 1,489.7 | 54.8 | +24.4 % | +74.5 % | 330.2 |
| 640K | 640,047 | 1,385.4 | 52.7 | +30.8 % | +93.0 % | 470.9 |
| 800K | 800,047 | 1,295.5 | 51.0 | +36.4 % | +113.4 % | 627.6 |
| 1000K | 1,000,047 | 1,198.5 | 48.9 | +42.4 % | +134.0 % | 846.4 |
| 1047K | 1,047,047 | 1,177.9 | 48.5 | +43.8 % | +137.7 % | 901.2 |

- **The v1.2.31 speedups land exactly where the notes said — long context — and grow with depth:** decode +6 % at 20K → +138 % at 1,047K; prefill flat at 20K (−0.4 %) → +44 % at 1,047K.
- v1.2.31's own V100 row (480K, TP=2, q8 KV) quoted decode 36.5 → 69.1 (+89.1 %) and prompt 1,495 → 1,786 (+19.5 %); this run is a layer split at 1M, and at 480K here it went 31.4 → 54.8 decode (+74.5 %) and 1,197.3 → 1,489.7 prefill (+24.4 %).
- 20K and 150K generated 139 and 144 tokens (the 127-token thinking split — the harness cell reads 18.4 / 19.5 prefill on the cached continuation); every number in the table is the engine's first-call line.

Raw: [`ladder-nc-mayal-1m-dynkv-v1235.csv`](ladder-nc-mayal-1m-dynkv-v1235.csv).

## Drafting at v1.2.35 — MTP at 1M vs 262K tensor-parallel (21 Dec)

Two probes after the ladder, both `--drafting auto` (built-in MTP), same bench (code-large, gen 256, temp 1.0, top_k 20, top_p 0.95, min_p 0.05, seed 12345):

| config | depth | prefill tok/s | decode tok/s | drafts kept | wall s |
|---|---:|---:|---:|---|---:|
| 1,048,576 ctx, `--kv auto`, layer split +MTP | 20K | 840.6 | 71.8 | 64/96 (67 %) | 27.9 |
| 262,144 ctx, `--kv q8`, TP +MTP | 20K | 2,903.5 | 107.6 | 82/116 (71 %) | 9.5 |
| 262,144 ctx, `--kv q8`, TP +MTP | 250K | 2,098.2 | 96.5 | 78/134 (58 %) | 123.1 |

- **At 1M, MTP costs more than it earns:** the new layout (layer split GPU0 18L / GPU1 22L +MTP, load 62.5 s) pushes **594 experts off the GPUs onto CPU RAM** (`experts: 13742 VRAM, 594 RAM`), so prefill halves (840.6 vs 1,898.7 drafting-off) for +17.3 % decode (71.8 vs 61.2).
- **The 262K tensor-parallel + MTP config is the fastest Mistral 5 Nano result on this box:** 2,903.5 prefill / 107.6 decode at 20K, 2,098.2 / 96.5 at 250K (`tensor-parallel (TP=2, split 50%/50%, host-AR-f16) +MTP`, load 141.9 s). Against v1.2.28 on the same config: prefill 3.4× (20K) / 5.4× (250K), decode +12.3 % / +61.6 % (95.8 → 107.6 at 20K; 59.7 → 96.5 at 250K).
- Against the 1M dynamic-KV drafting-off ladder this is **+52.9 % prefill / +75.8 % decode at 20K** and +26.2 % / +67.2 % at 250K — but capped at 262,144 context instead of 1,048,576.

Raw: [`probe-nc-mayal-135-drafting.csv`](probe-nc-mayal-135-drafting.csv).

## Context ceiling with q8 KV + TP + MTP at v1.2.35 (21 Dec)

Bisect on the `--kv q8 --drafting auto` (MTP) TP config, v1.2.35: each point a fresh load, then a "17 × 23?" probe — every rung answered 391.

| ctx | engine plan | experts off GPU |
|---:|---|---|
| 589,824 | tensor-parallel +MTP, KV all VRAM | none |
| 598,016 | tensor-parallel +MTP, KV all VRAM | none |
| 602,112 | tensor-parallel +MTP, KV all VRAM | none |
| 604,160 | layer split 18L/22L +MTP | none |
| 622,592 | layer split 18L/22L +MTP | none |
| 655,360 | tensor-parallel +MTP `[kv: q8/stream 32768]` | none |
| 786,432 | tensor-parallel +MTP `[kv: q8/stream 32768]` | none |
| 851,968 | tensor-parallel +MTP `[kv: q8/stream 32768]` | none |
| 884,736 | tensor-parallel +MTP `[kv: q8/stream 32768]` | none |
| 901,120 | tensor-parallel +MTP `[kv: q8/stream 32768]` | none |
| 909,312 | layer split +MTP | **232 experts RAM** |
| 917,504 | layer split +MTP | 239 experts RAM |

- **Max context with everything in VRAM (TP + MTP, q8 KV, no streaming): 602,112 tokens.** At 604,160 the planner goes to a layer split instead (63.7 tok/s short probe vs 87.0 TP).
- From 655,360 it goes back to TP but turns on **KV streaming** (`kv: q8/stream 32768` — a 32,768-token KV window in VRAM, the rest host-backed in system RAM); that holds TP + MTP with all experts on the GPUs up to **901,120**.
- **Expert spill starts just above 901,120:** 909,312 → 232 experts on CPU RAM (layer split), 917,504 → 239. (At 1,048,576 on the dynkv config: 594.)
- The 604,160–622,592 rungs picking layer split while 655,360 picks TP + streaming is the planner's own plan choice, not monotone in context.

## Maya v1.2.35 — 512K q8 KV, TP + MTP ladder (21 Dec)

Config `maya-nemochonk-maya-l-512k-q8-mtp.json`: `--max-context 524288 --kv q8 --gpus 0,1 --drafting auto` with `MAYA_NC_TP=1 MAYA_NC_AR_P2P=0` → tensor-parallel (TP=2, split 50/50, host-AR-f16) +MTP, all in VRAM (no KV streaming, no experts off GPU), 32,100 MiB per card at the 350K load, 18–44 s ready per load. Code-large, **gen 512**, temp 1.0, top_k 20, top_p 0.95, min_p 0.05, seed 12345, **two runs per depth (mean)**; fresh load per depth.

| depth | prompt tok | prefill tok/s | decode tok/s | drafts kept | wall s |
|---:|---:|---:|---:|---:|---:|
| 20K | 20,047 | 2,204.0 | 106.8 | 61.9 % | 14.2 |
| 60K | 60,047 | 2,121.0 | 105.0 | 63.6 % | 33.5 |
| 100K | 100,048 | 2,056.6 | 95.0 | 58.8 % | 55.2 |
| 150K | 150,047 | 1,977.3 | 93.1 | 60.8 % | 82.2 |
| 200K | 200,047 | 1,900.5 | 91.2 | 59.3 % | 111.8 |
| 250K | 250,047 | 1,841.8 | 104.9 | 69.8 % | 141.8 |
| 350K | 350,047 | 1,725.1 | 84.6 | 64.2 % | 211.3 |
| 500K | 500,047 | 1,573.3 | 80.6 | 62.1 % | 327.7 |

- **350K is a single full-length run (512 tokens).** Four other attempts at that depth stopped on EOS after 2–38 tokens (`stop`), so the two-rep harness mean (70.2 decode, 257 gen) is not comparable — 1,725.1 / 84.6 is the 512-token run.
- vs the 262K TP+MTP probe (2,903.5 / 107.6 at 20K; 2,098.2 / 96.5 at 250K): doubling context to 512K costs 24.1 % prefill at 20K (−0.7 % decode) and 12.2 % prefill at 250K (+8.7 % decode).
- vs the 1M dynamic-KV drafting-off ladder (same weights, v1.2.35): **+16.1 % prefill / +74.5 % decode at 20K** (2,204.0 / 106.8 vs 1,898.7 / 61.2) and +10.8 % / +81.8 % at 250K (1,841.8 / 104.9 vs 1,662.0 / 57.7) — at half the context.
- 250K decode spread across the two reps: 89.5 and 120.3 tok/s (drafts kept 61.9 % vs 77.1 %).

Raw: [`ladder-nc-mayal-512k-q8-mtp-v1235.csv`](ladder-nc-mayal-512k-q8-mtp-v1235.csv).

## Maya v1.2.36 — concurrency `--parallel 2–8` at 262,144 ctx per stream (23 Dec)

Maya updated to v1.2.36 (`maya-nemochonk` rebuilt, stamp 2026-12-23 13:50, src `9aad1750`), which adds concurrent speculative drafting for `--parallel 2..8`. Same weights (Maya-L MXFP4), `--kv q8`, 262,144 context per stream, `MAYA_NC_TP=1 MAYA_NC_AR_P2P=0`. One run per concurrency level per depth, code-large, **gen 512**, temp 1.0, top_k 20, top_p 0.95, min_p 0.05, seed 12345; N requests sent at the same instant, each with a different code slice of 20,000 / 249,036 tokens (95 % of 262,144) — different book per stream, offsets shifted between depths, so no shared prefix (`cache_n` 0 on the clean runs).

| concurrent sessions | depth | single-stream prefill tok/s | single-stream decode tok/s | total prefill tok/s | total decode tok/s | engine plan |
|---:|---|---:|---:|---:|---:|---|
| 1 | 20K | 2,969.8 | 83.1 | 2,969.8 | 78.4 | TP=2, drafting off (baseline, added 23 Dec) |
| 2 | 20K | 1,271.7 | 42.2 | 2,403.0 | 73.3 | TP=2 + MTP, all VRAM (28,980 MiB/card) |
| 2 | 249K | 934.3 | 39.0 | 1,857.8 | 56.9 | same |
| 4 | 20K | 605.9 | 13.2 | 2,156.2 | 52.1 | layer split 19L/21L, drafting off, all VRAM |
| 4 | 249K | 453.6 | 12.4 | 1,805.4 | 38.6 | same |
| 6 | 20K | 237.3 | 7.9 | 1,256.8 | 50.5 | layer split 18L/22L, drafting off, 799 experts CPU RAM |
| 6 | 249K | 191.6 | 8.2 | 1,142.1 | 35.3 | same |
| 8 | 20K | 176.7 | 5.8 | 1,249.0 | 51.6 | layer split 18L/22L, drafting off, 1,236 experts CPU RAM |
| 8 | 249K | 145.3 | 5.6 | 1,152.1 | 35.7 | same |

- **Single stream, TP=2, drafting off (20K):** 2,969.8 prefill / 83.1 decode tok/s from the server's clock (226 tokens, stopped on EOS; wall-based total 78.4 over 2.88 s of decode). Vs the TP+MTP single stream (2,903.5 / 107.6): the drafter buys +29 % decode and costs ~2 % prefill. TP at 4+ slots does not fit at 262,144 per stream (the planner only takes TP when it fits), so `--parallel 4/6/8` can only be a layer split.
- **How the columns are derived.** Single-stream = mean of the N streams' server-reported rates (`prompt_per_second`, `predicted_per_second`). Total prefill = all prompt tokens ÷ (first request sent → last prompt finished reading). Total decode = all generated tokens ÷ (last prompt finished reading → last stream finished). Per-stream detail and token counts are in the CSV.
- **What fit.** At N=2 the single-stream recipe loads: TP=2, +MTP, 28,980 MiB per card. At N=4 MTP no longer fits in TP — the planner falls back to a layer split with 362 experts in CPU RAM; with `--drafting off` N=4 stays all-VRAM in layer split. N=6 spills 799 experts to CPU RAM and N=8 1,236 (31.8 / 32.4 GiB VRAM). So drafting is ON only at N=2; N=4, 6, 8 are drafting OFF.
- **Drafting at N=2:** drafts kept 141/226 and 161/271 at 20K (60.8 %); 249/422 and 208/345 at 249K (59.6 %).
- **Against the single-stream reference** (262K q8, TP+MTP: 2,903.5 / 107.6 at 20K; 2,098.2 / 96.5 at 250K): 2 concurrent streams give 82.8 % of single-stream prefill and 68.1 % of single-stream decode in total; 4 streams give 74.2 % prefill / 48.4 % decode; 8 streams 43.0 % / 48.0 %. Concurrency on this box does not add throughput.
- **Early stops:** EOS ended many streams early (gen 271–402 at 20K; 67–512 at 249K; one stream at N=8 249K generated 7 tokens in the first attempt), so per-stream decode rates rest on unequal token counts.
- **N=8 / 249K was re-run clean:** the first attempt had 2 of 8 streams share a 20,000-token prefix with the earlier 20K run (cache 20,014 tokens, `total_prefill` 1,171.3 inflated); the clean run (fresh load, offsets 300,000+) is the row above (`cache_n` 0, total prefill 1,152.1).

Raw: [`ladder-nc-mayal-256k-concurrency-v1236.csv`](ladder-nc-mayal-256k-concurrency-v1236.csv).

### Tensor-parallel only, drafting off — 20K (23 Dec, re-run)

`--drafting off`, TP=2 at every level (`MAYA_NC_TP=1 MAYA_NC_AR_P2P=0`). At N=2 TP fits plainly; at N=4, 6, 8 the KV no longer fits in VRAM beside the weights, so `--kv-streaming on` keeps TP: `[kv: q8/stream 32768, idx=vram]`, no layer split, no experts in RAM (18–46 s ready). One run per level, 20K depth only, same prompts/method as above; fresh load per level.

| concurrent sessions | depth | single-stream prefill tok/s | single-stream decode tok/s | total prefill tok/s | total decode tok/s |
|---:|---|---:|---:|---:|---:|
| 2 | 20K | 1,771.2 | 35.3 | 3,351.1 | 62.6 |
| 4 | 20K | 735.9 | 18.3 | 2,721.2 | 62.5 |
| 6 | 20K | 470.0 | 12.0 | 2,564.2 | 68.5 |
| 8 | 20K | 355.7 | 8.9 | 2,577.9 | 70.1 |

- Total prefill falls with concurrency (3,351 → 2,578 tok/s); total decode is flat 62.5–70.1 tok/s across all four levels. Against the single-stream TP no-drafter point (2,969.8 / 83.1): 2 streams are +12.8 % prefill, −24.7 % decode.
- Against TP+MTP at 2 streams (2,403.0 / 73.3): no-drafter TP gives +39.5 % total prefill and −14.6 % total decode.
- Every stream stopped on EOS (`stop`), 226–369 generated tokens; `cache_n` 0, no drafts.

### TP + MTP + q8 KV with elastic KV streaming — 128K per stream, 20K depth (23 Dec)

`--max-context 131072 --kv q8 --kv-streaming on --drafting auto --parallel 2/4/6/8` (`MAYA_NC_TP=1 MAYA_NC_AR_P2P=0`): KV pinned to q8 and streamed from a 32,768-token resident window (`[kv: q8/stream 32768, idx=vram]`) so TP=2 + MTP stays loaded at every level — no layer split, no experts in RAM (19–49 s ready). 20K depth, one run per level.

| concurrent sessions | depth | single-stream prefill tok/s | single-stream decode tok/s | total prefill tok/s | total decode tok/s |
|---:|---|---:|---:|---:|---:|
| 2 | 20K | 1,429.2 | 44.0 | 2,757.0 | 65.9 |
| 4 | 20K | 757.5 | 22.3 | 2,746.0 | 84.5 |
| 6 | 20K | 488.4 | 15.0 | 2,638.7 | 87.7 |
| 8 | 20K | 344.8 | 10.9 | 2,479.1 | 86.7 |

- Best total decode of any config tested: 87.7 tok/s at 6 streams (84.5 at 4, 86.7 at 8) vs 73.3 for the 262K q8 TP + MTP 2-stream run and 62.5–70.1 for the TP-only no-drafter ladder. Total prefill holds 2,479–2,757 tok/s.
- Drafts kept per stream ~58–68 %; all streams stopped on EOS (`stop`, 238–356 tokens); `cache_n` 0.
- For comparison, `--kv auto` at this 128K (it is F16 until 512K, so 2× the KV) only keeps TP at 2 streams; at 4/6/8 the planner fell back to layer split + MTP with 312 / 1,054 / 1,976 experts on CPU RAM: total prefill 1,236.4 / 1,218.3 / 1,214.2 and total decode 56.1 / 53.9 / 53.8 tok/s (per stream 348.0/13.7, 230.0/9.0, 171.7/6.0; 2 streams 1,587.7/41.8 → 3,007.7/74.9).

### Fastest concurrency recipe — hill-climb result (23 Dec)

Hill-climbed with the inference-optimisation method: context per stream (128K vs 256K), KV streaming, drafting on/off, `--prefill-chunk`, `--spec-min-p`, `--kv-resident`, drafting mode (`auto` vs `mtp`), one change at a time, 20K depth, temp 1.0, top_k 20, seed 12345, TP forced (`MAYA_NC_TP=1 MAYA_NC_AR_P2P=0`); repeats used for noise (repeat spread: prefill ±1–4 %, decode ±5–8 %). **Winner: 128K per stream, q8 KV, TP=2 + MTP on, with `--kv-streaming on` at 4+ streams (off at 2).**

| concurrent sessions | engine plan | single-stream prefill tok/s | single-stream decode tok/s | total prefill tok/s | total decode tok/s | wall s | runs |
|---:|---|---:|---:|---:|---:|---:|---:|
| 2 | 128K q8, TP=2 + MTP, streaming off | 1,719.5 | 44.6 | **3,260.6** | **76.5** | 20.2 | 2 |
| 4 | 128K q8, TP=2 + MTP, streaming on (32768) | 760.6 | 22.3 | **2,769.9** | **82.4** | 44.9 | 3 |
| 6 | 128K q8, TP=2 + MTP, streaming on (32768) | 489.9 | 15.1 | **2,647.3** | **87.3** | 67.1 | 2 |
| 8 | 128K q8, TP=2 + MTP, streaming on (32768) | 344.6 | 10.9 | **2,474.6** | **87.8** | 94.1 | 2 |

- **256K per stream rejected:** same recipe at 262,144 ctx gives 2,716.5/65.3 (2), 2,398.8/76.4 (4), 2,235.2/83.9 (6) — slower at 4 and 6, and at N=8 it refuses to load (`the model's mandatory weights do not fit on GPU 1 (layer 39)`).
- **KV streaming is what keeps TP:** with streaming off, 128K loads TP+MTP at 2 streams (best point) and 4 streams (2,313.8/83.3, slower than with streaming), auto-enables at 6 (2,634.1/84.7), and at 8 falls to layer split (383 experts RAM) where it then OOMs on the KV allocation (`cudaMalloc(&kv.idx_k)` → HTTP 400 on 2 of 8 streams) — not viable.
- **Drafting on is faster overall.** With drafting off at 128K streaming: total prefill / decode 3,271.2/60.5 (2), 2,915.3/67.9 (4), 2,899.0/70.0 (6), 2,872.8/71.1 (8), wall 22.2 / 46.0 / 68.8 / 91.7 s. Drafting buys +20–30 % decode for −5–15 % prefill; on wins the batch wall time at 2, 4 and 6, a wash at 8.
- **Knobs at N=4, no winner** (baseline 2,750/84.5): `--prefill-chunk 8192` 2,971.3/77.3 then 2,839.4/77.3 (decode −8 %, no wall gain); `--prefill-chunk 2048` 2,513.0/85.0; `--spec-min-p 0.3` 2,734.4/81.5; `--spec-min-p 0.7` 2,727.1/82.3; `--kv-resident 65536` 2,723.9/84.8; `--kv-resident 16384` 2,214.5/78.2; `--drafting mtp` 2,820.3/83.3.
- **Drafting off at 2 with streaming off** (3,439.8 prefill / 64.5 decode, wall 20.9 s) is beaten by drafting on (3,260.6 / 76.5, 20.2 s).

Raw: [`hillclimb-nc-mayal-concurrency-v1236.csv`](hillclimb-nc-mayal-concurrency-v1236.csv).

### Temp 0.85 re-run — 256K per stream, drafting on vs off (23 Dec)

Same 20K code prompts, top_k 20, seed 12345, TP=2, q8 KV, `--kv-streaming on`; temp 0.85. Repeats at 4 and 6.

| conc | drafting | single-stream prefill tok/s | single-stream decode tok/s | total prefill tok/s | total decode tok/s | wall s | runs |
|---:|---|---:|---:|---:|---:|---:|---:|
| 2 | off | 1,771.8 | 35.8 | 3,353.0 | 64.6 | 21.3 | 1 |
| 2 | on | 1,432.3 | 41.0 | 2,854.5 | 66.9 | 23.9 | 1 |
| 4 | off | 738.0 | 17.5 | 2,729.7 | 62.8 | 49.7 | 2 |
| 4 | on | 703.0 | 21.2 | 2,580.8 | 78.1 | 48.4 | 2 |
| 6 | off | 483.6 | 11.6 | 2,631.2 | 68.9 | 74.0 | 2 |
| 6 | on | 415.9 | 14.1 | 2,268.9 | 82.3 | 78.0 | 2 |
| 8 | off | 353.1 | 8.6 | 2,560.8 | 70.5 | 99.9 | 1 |
| 8 | on | — | — | — | — | — | refuses to load (TP: "mandatory weights do not fit on GPU 1") |

- **Fastest per concurrency (by batch wall):** drafting **off** at 2 (on is 12 % slower), **on** at 4 (48.4 vs 49.7 s, +24 % decode), **off** at 6 (74.0 vs 78.0 s), **off** at 8 (drafting on cannot load).
- Drafting on lifts total decode at every level (+4 % at 2, +24 % at 4, +19 % at 6) and costs prefill (−15 %, −6 %, −14 %); at 2 and 6 the prefill loss makes the batch wall slower.
- Reference — 128K drafting-on at 0.85 (not the target of this run): 2: 3,257.1/75.0 (20.4 s); 4: 2,782.7/75.4 (46.6 s); 6: 2,707.4/85.5 (68.1 s); 8: 2,443.5/87.8 (95.0 s). Same as temp 1.0 within ±4 %.
- Greedy check (temp 0, same 1,533-token code prompt, 256 tokens): drafting auto and drafting off produced byte-identical output (`428e6cb1e29f5bd9`, 524 chars); drafting was +39 % decode single-stream (115.2 vs 82.7 tok/s).

Raw: [`temp085-nc-mayal-concurrency-v1236.csv`](temp085-nc-mayal-concurrency-v1236.csv).

### Temp 0.85, ignore_eos — equal 512-token outputs (23 Dec)

`conc_bench.py` gained a `BENCH_IGNORE_EOS=1` switch that adds `"ignore_eos": true` (accepted by nemochonk: the engine advertises `logit_bias=1`, so the server bans the end-token ids with a −100 bias). Every stream then runs to the 512 cap unless the server's parser ends the turn early. Second pass re-ran the affected MTP points on fresh prompt offsets (`--offset0 500000`, label suffix `-o500k`). `combined` = (prompt tokens + generated tokens) ÷ batch wall.

| label | conc | drafting | per-stream gen | mean prefill | mean decode | total prefill | total decode | wall s | combined tok/s |
|---|---:|---|---|---:|---:|---:|---:|---:|---:|
| e085-128k-mtp-1s | 1 | auto | 512 | 2,858.8 | 104.6 | 2,858.8 | 101.0 | 12.1 | **1,700.7** |
| e085-128k-mtp-nostream-par2 | 2 | auto | 290 / 512 | 1,717.7 | 46.8 | 3,257.2 | 68.1 | 24.1 | 1,697.1 |
| e085-128k-mtp-nostream-par2-o500k | 2 | auto | 512 / 512 | 1,719.5 | 44.5 | 3,263.6 | 79.1 | 25.2 | 1,627.8 |
| e085-128k-mtp-par2-o500k | 2 | auto | 512 / 512 | 1,551.6 | 44.5 | 3,031.3 | 75.4 | 26.8 | 1,533.0 |
| e085-128k-mtp-par6 | 6 | auto | 512/444/512/512/512/512 | 503.4 | 14.7 | 2,716.5 | 79.8 | 81.9 | 1,503.7 |
| e085-128k-mtp-par6-o500k | 6 | auto | 512/512/512/414/393/287 | 510.8 | 15.0 | 2,747.7 | 76.4 | 78.1 | 1,571.1 |
| e085-128k-mtp-par8 | 8 | auto | 512/444/512/512/512/428/512/512 | 343.4 | 11.1 | 2,464.8 | 81.7 | 113.2 | 1,449.1 |
| e085-128k-mtp-par8-o500k | 8 | auto | 512/512/512/441/512/512/512/512 | 352.3 | 11.1 | 2,520.6 | 85.1 | 110.8 | 1,481.2 |
| e085-128k-off-par2 | 2 | off | 512 / 512 | 1,581.5 | 35.5 | 3,091.6 | 66.0 | 28.5 | 1,442.0 |
| e085-256k-off-1s | 1 | off | 512 | 2,971.0 | 78.4 | 2,971.0 | 76.7 | 13.4 | 1,530.7 |
| e085-256k-off-par2 | 2 | off | 512 / 512 | 1,771.3 | 35.9 | **3,351.4** | 69.3 | 26.7 | 1,536.5 |

- **Max decode, every stream inside 480–512:** single stream 128K q8 TP+MTP no-stream — 104.6 tok/s decode (whole-request 101.0), 512 tokens. At concurrency: 128K MTP no-stream N=2 — 79.1 total (44.5 per stream), 512+512.
- **Max prefill:** 256K q8 TP drafting off, N=2 — 3,351.4 total (1,771.3 per stream), 512+512, 26.7 s; next 128K MTP no-stream N=2 at 3,263.6.
- **Best end-to-end:** single stream 128K q8 TP+MTP no-stream — 1,700.7 tok/s (20,015 prompt + 512 gen in 12.1 s); then 128K MTP no-stream N=2 at 1,627.8 (2×512, 25.2 s).
- At 6 and 8 streams the MTP-streaming runs still saw one stream end at 287–444 tokens (`stop` / `tool_calls` — the server's parser ends the turn on a template marker once the natural EOS is banned) in both prompt offsets, so those runs are outside the 480–512 band; their totals (N=8: 81.7–85.1; N=6: 76.4–79.8) are reference only.
- The ignore_eos cap costs the 8-stream decode figure: 81.7–85.1 total vs 87.8 when streams ended on EOS at ~323 tokens average.

Raw: [`ignore-eos-nc-mayal-concurrency-v1236.csv`](ignore-eos-nc-mayal-concurrency-v1236.csv).

### Temp 0.85, 256-token cap, natural EOS — distinct vs same prompt (23 Dec)

`--gen 256` with natural EOS (no ignore_eos): every stream still ended on EOS at 184–238 tokens, so the cap never bound. Second set sends the SAME 20K prompt (`code_common`, offset 0) on every stream (`conc_bench.py --same-prompt`); the server answered all of them from a full prefill (`cache_n` = 0 on every stream, `prompt_n` = 20,015) — no cross-stream prefix sharing.

| label | prompts | conc | per-stream gen | mean prefill | mean decode | total prefill | total decode | wall s | combined tok/s |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| sp256-128k-mtp-1s | same | 1 | 190 | 2,866.3 | 95.3 | 2,866.3 | 88.4 | 9.1 | **2,213.0** |
| sp256-128k-mtp-nostream-par2 | same | 2 | 190×2 | 1,719.4 | 38.2 | 3,257.2 | 66.4 | 18.0 | **2,243.8** |
| sp256-128k-mtp-par2 | same | 2 | 190×2 | 1,457.3 | 38.0 | 2,897.8 | 54.3 | 20.8 | 1,940.9 |
| sp256-128k-off-par2 | same | 2 | 215×2 | 1,677.7 | 33.0 | 3,264.5 | 55.8 | 20.0 | 2,026.0 |
| sp256-256k-off-par2 | same | 2 | 228×2 | 1,773.3 | 33.3 | **3,351.6** | 61.2 | 19.4 | 2,086.9 |
| sp256-256k-off-1s | same | 1 | 228 | 2,977.9 | 83.0 | 2,977.9 | 78.7 | 9.6 | 2,104.3 |
| sp256-128k-mtp-par6 | same | 6 | 199×6 | 501.0 | 12.6 | 2,701.5 | 80.1 | 59.4 | 2,043.2 |
| sp256-128k-mtp-par8 | same | 8 | 197×8 | 348.4 | 9.6 | 2,495.7 | **86.6** | 82.4 | 1,963.3 |
| g256-128k-mtp-1s | distinct | 1 | 190 | 2,866.2 | 95.2 | 2,866.2 | 87.9 | 9.1 | 2,210.6 |
| g256-128k-mtp-nostream-par2 | distinct | 2 | 190 / 228 | 1,715.5 | 40.0 | 3,253.8 | 68.4 | 18.4 | 2,195.9 |
| g256-128k-mtp-par2 | distinct | 2 | 190 / 228 | 1,509.1 | 40.5 | 3,014.5 | 57.1 | 20.6 | 1,963.5 |
| g256-128k-off-par2 | distinct | 2 | 215 / 220 | 1,682.1 | 33.2 | 3,275.1 | 56.1 | 20.0 | 2,025.3 |
| g256-256k-off-par2 | distinct | 2 | 228 / 196 | 1,770.8 | 34.1 | 3,351.6 | 60.1 | 19.0 | 2,129.2 |
| g256-256k-off-1s | distinct | 1 | 228 | 2,975.7 | 83.1 | 2,975.7 | 78.4 | 9.6 | 2,099.9 |
| g256-128k-mtp-par6 | distinct | 6 | 199–238 (mean 211) | 490.4 | 13.3 | 2,651.8 | 78.7 | 61.4 | 1,977.1 |
| g256-128k-mtp-par8 | distinct | 8 | 197–238 (mean 216) | 343.2 | 9.8 | 2,463.6 | 83.0 | 85.8 | 1,887.0 |

- Same prompt vs distinct prompts: same picture, within noise. Every stream in the same-prompt runs produced the identical token count (same prompt + same seed → same text) and `cache_n` = 0, so there is no prefix-cache subsidy.
- **Max decode:** single-stream 128K q8 TP+MTP no-stream — 95.3 tok/s (whole-request 88.4); at concurrency 128K MTP streaming N=8 — 86.6 total (9.6 per stream).
- **Max prefill:** 256K q8 TP drafting off N=2 — 3,351.6 total (1,773.3 per stream).
- **Best end-to-end:** same-prompt N=2 128K MTP no-stream 2,243.8 tok/s (18.0 s, 2×190 gen); single-stream 128K MTP no-stream 2,213.0 (9.1 s); distinct-prompt best was 2,210.6 (same single-stream config).

Raw: [`cap256-nc-mayal-concurrency-v1236.csv`](cap256-nc-mayal-concurrency-v1236.csv).

## 256K context with drafting on — 262,144 ctx, q8 KV, TP host-AR, `--drafting auto` (MTP)

Same bench, same method, fresh load per depth: `--max-context 262144 --drafting auto` (the built-in MTP block, which fits at this context).

| depth | prompt tokens | prefill tok/s | decode tok/s | drafts kept | wall s |
|---:|---:|---:|---:|---:|---:|
| 20K | 20,047 | 847.4 | 95.8 | 141 / 211 (67 %) | 26.8 |
| 60K | 60,047 | 688.5 | 85.9 | 135 / 201 (67 %) | 90.9 |
| 100K | 100,048 | 592.6 | 75.5 | 126 / 196 (64 %) | 173.1 |
| 150K | 150,047 | 501.8 | 68.1 | 126 / 208 (61 %) | 303.4 |
| 250K | 250,047 | 386.9 | 59.7 | 144 / 211 (68 %) | 652.2 |

- **Decode +13 to +21 % vs the 512K drafting-off ladder at the same depth** (95.8 vs 80.1 at 20K), **prefill −24 to −34 %** (847.4 vs 1,276.2 at 20K). MTP accepted 61–68 % of drafts.
- **The prefill loss splits into context and drafting.** A drafting-off control at 262,144 (20K arm) reads **1,014.5 prefill / 80.0 decode**: the smaller context costs 20.5 % prefill (and no decode), and MTP on top of it costs a further 16.5 % prefill while adding 19.8 % decode.
- 250K is 250,047 tokens = 95.4 % of the 262,144 context. Prefill falls 54 % and decode 38 % from 20K to 250K.

Raw: [`ladder-nc-mayal-256k-mtp.csv`](ladder-nc-mayal-256k-mtp.csv); control [`control-nc-mayal-256k-off-20k.csv`](control-nc-mayal-256k-off-20k.csv).

## The two-card path — why `MAYA_NC_AR_P2P=0`

The box's two V100s sit behind ACS/IOMMU where CUDA peer access reports OK but peer copies do not work. `maya-nemochonk`'s own probe passes and it picks P2P paths; on this box they break:

| config | engine mode | result |
|---|---|---|
| default (drafting auto) | layer split GPU0 19L / GPU1 21L+MTP | gibberish, 8.6 tok/s |
| default, drafting off | tensor-parallel, P2P-push-f16 | request never returns (29-token prompt > 180 s) |
| `MAYA_NC_AR_P2P=0`, drafting off, 524,288 | tensor-parallel, host-AR-f16 | correct, 89.6 tok/s short probe → the ladder above |
| `MAYA_NC_AR_P2P=0 MAYA_NC_TP=1`, drafting auto, 262,144 | tensor-parallel +MTP | correct, 96.8 tok/s; 23 drafts offered, 16 accepted |
| same at 393,216 | tensor-parallel +MTP | correct (`17 × 23 = 391`), fits |
| same at 524,288 | TP +MTP | loads, first request `cudaMalloc(&kv.v) failed: out of memory` |

- **At 524,288 the MTP block does not fit in TP beside the 5.31 GiB q8 KV** (tried `--reserve-gb` 0.1 and 0.0, `--prefill-chunk 1024`; `kv.v` OOM at the first request), so the 512K ladder runs with drafting off. A 384K config with MTP drafting is a valid alternative (96.8 vs 89.6 tok/s on a short probe) — traded for the deeper context.
- The llama.cpp-layout `AtomicChat … MXFP4_MOE` GGUF (40 blocks, 1,048 tensors) also loads in `maya-nemochonk` but runs at 0.17 tok/s and emits garbled text; the Maya-L repack (72-block megatron layout, 888 tensors, `general.quantized_by = Maya`) is the layout this engine expects.
- q8 KV is not the cause of the gibberish — it is fine in the working TP host-AR mode (5.31 GiB at 524,288; the layer-split run at q8 was the broken one).

## The tuning screens

One lever per fresh load, 20K arm, same config; decode was 80.1 tok/s on three arms and 80.0 on the ozaki arm.

| arm | lever | prefill tok/s | decode tok/s | verdict |
|---|---|---:|---:|---|
| baseline | stock config | 1,275.1 | 80.1 | reference |
| wytc | `MAYA_NC_GDP_WY=tc` | 1,301.2 | 80.1 | within noise (+2.0 %) |
| wyozaki | `MAYA_NC_GDP_WY=ozaki` | 1,246.6 | 80.0 | within noise (−2.2 %) |
| chunk8192 | `--prefill-chunk 8192` | 1,275.9 | 80.1 | within noise (+0.1 %) |

No screen beat baseline outside ±2 % → the ladder runs the stock config (defaults: prefill chunk 4096, GDP WY fp32, reserve 0.4 GB). Raw: [`tuning-sweep.csv`](tuning-sweep.csv).

## Provenance

- **Weights:** `peasantsmith/NemoChonk-Nano-95B-A7B-Preview-Maya-GGUF` → `Maya-L/NemoChonk-Nano-95B-A7B-Preview-Maya-L-MXFP4-00001-of-00002.gguf` (44,087,605,248 B) + `-00002-of-00002.gguf` (15,873,604,288 B), sha256 verified by Maya's own setup; vision `vision/mmproj-NemoChonk-Nano-95B-A7B-Preview-BF16.gguf` (3.34 GB) from the same repo.
- **Engine:** Project Maya v1.2.28, commit `63f431a8`; CUDA build `maya-nemochonk` (sm_70), CUDA 12.9, driver 580.178.04. Launch env `MAYA_NC_TP=1 MAYA_NC_AR_P2P=0`; args `--backend cuda --gpus 0,1 --max-context 524288 --kv q8 --drafting off` plus the mmproj and refusal-direction files.
- **Harness:** model-bench 0.1.0 on box .5, run dirs `~/model-bench/runs/2026-12-18T*-nc-mayal-512k-{20k-r2,20k-r3,20k-r4,60k,100k,150k,250k,320k,400k,480k}`; screens `…-nc-screen-{wytc,wyozaki,chunk8192}` and `…-20k-s1`; 256K+MTP runs `…-nc-mayal-256k-mtp-{20k,60k,100k,150k,250k}`; 256K drafting-off control `…2026-12-18T2114Z-nc-mayal-256k-off-20k`.
- **Method:** one cold request per depth with a fresh Maya start; `--corpus code-large --gen 256 --reps 1 --temp 1`, seed 12345, top_k 20 / top_p 0.95 / min_p 0.05; prompt sliced exactly with the Maya-L GGUF tokenizer (`local tokenizer (exact, gguf Maya-L)`); prefill/decode read from the server's own `timings`. VRAM sampled every arm: 32,226 / 30,690 MiB.
