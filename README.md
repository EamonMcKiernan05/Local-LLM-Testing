# Local-LLM-Testing
All configurations and tests done on my local ai server


## Current Hardware Setup

CPU: Xeon E5 2680 V4

RAM: 64GB DDR4 2400mhz 

GPUs: 2x Tesla V100 32GB

NVME: 512GB + 1TB

Motherboard: MACHINIST X99 MR9S

---

## Speed Tests

Latest measured numbers, one row per model file. Every figure is a real run on box .5 — the dataset section below each row carries the method, the battery and the caveats.

| model (quant) | engine | measured | context | best prefill | decode | runs |
|---|---|---|---:|---|---|---:|
| DeepSeek-V4.1-Flash-1017 (Maya-XS IQ1_S) | Project Maya v1.1.22 | 2026-10-22 | 131K | **383.7 tok/s** (100K) | 14.1–17.3 tok/s | 2 |
| DeepSeek-V4.1-Flash-1017 (Maya-S IQ2_XXS) | Project Maya v1.1.19 | 2026-10-21 | 131K | **155.3 tok/s** (100K) | 5.5–7.3 tok/s | 2 |
| GLM-5.3-Flash (AJ-IQ2_XXS) | Project Maya v1.1.15 | 2026-10-17 | 256K | **870 tok/s** (200K) | 22.5–24.9 tok/s | 87 |
| GLM-5.3-Flash (Maya-S v2 IQ2_XXS) | Project Maya v1.1.11 | 2026-10-15 | 64K | **451 tok/s** (60K) | 18.7 tok/s (60K) | 66 |
| Qwen3.8-Flash-Next (GSQ-RCO IQ3_S) | Strata 0.2.0-beta | 2026-10-19 | 256K | **2,149 tok/s** (100K) | 73.7 → 64.2 tok/s | 305 |
| Qwen3.8-Flash-Next (UD-Q4_K_XL) | Strata 0.2.14.1 | 2026-11-16 | 262K | **695.4 tok/s** (86K) | 38.4 → 62.2 tok/s | 11 |
| Qwen3.8-Flash-Next (UD-Q4_K_XL + BF16 table) | Strata 0.2.14.1 | 2026-11-16 | 262K | **505.3 tok/s** (21K) | 27.7 → 54.2 tok/s | 4 |
| Qwen3.8-Flash-Next (UD-Q3_K_XL) | Strata 0.2.14.1 | 2026-11-16 | 262K | **2,081.8 tok/s** (91K) | 64.3 → 79.1 tok/s | 4 |
| Qwen3.8-Flash-Next (UD-IQ3_XXS) | Strata 0.2.14.1 | 2026-11-16 | 262K | **2,083.0 tok/s** (91K) | 68.7 → 79.7 tok/s | 4 |
| Qwen3.8-27B (IQ3_S + MTP, UD-Q4_K_XL) | llama.cpp | 2026-09-23 | 150K | **1,097 tok/s** (20K) | 43.1 tok/s (100K) | 284 |
| MiniCPM-V 4.7 35B-A3B (Q8_0) | llama.cpp b11580 | 2026-10-13 | 256K | **754 tok/s** (20K) | 87.5 → 57.3 tok/s (layer split) | 12 |
| MiniCPM5-15B-A2.5B (hosted API) | gBench 0.5.0 | 2026-11-23 | 512K claimed | **330 ms TTFT** (174-token prompt) | 179 → 165 tok/s (174 → 16,430 tok) | 7 |
| Ling-3.2-air (Maya-M IQ2_S) | Project Maya v1.1.83 | 2026-11-27 | 262K | **2,730.8 tok/s** (8K) | 103.2 → 25.7 tok/s (8K → 200K) | 1 |
| Ling-3.2-air (Maya-L IQ3_S) | Project Maya v1.1.83 | 2026-11-27 | 262K | **2,567.4 tok/s** (8K) | 103.1 → 24.7 tok/s (8K → 200K) | 1 |
| Nanbeige4.3-3B (BF16 + DFlash2 BF16 drafter) | llama.cpp b13153 | 2026-12-10 | 166K (bf16 KV) | **762.5 tok/s** (2K) | 32.3 → 10.2 tok/s (2K → 166K) | 28 |
| Qwen4-35B-A3B FITQ 4.0bpw (one V100, q8 KV) | Project Maya v1.2.10 | 2026-12-10 | 512K (measured to 498.7K) | **2,735.8 tok/s** (20K) | 112.2 → 89.9 tok/s (2K → 500K) | 16 |
| Qwen4-35B-A3B Ultra .strata (two V100s, int8 KV) | Strata v0.2.29 | 2026-12-12 | 512K (measured to 498.7K) | **745.3 tok/s** (20K) | 97.7 → 21.8 tok/s (2K → 500K) | 20 |
| Qwen4-35B-A3B UD-Q4_K_XL (two V100s, int8 KV) | Strata v0.2.29 | 2026-12-12 | 512K (measured to 498.7K) | **4,574 tok/s** (100K) | 157 → 99 tok/s (2K → 500K) | 12 |
| Qwen4-35B-A3B UD-Q8_K_XL (two V100s, int8 KV) | Strata v0.2.29 | 2026-12-12 | 512K (measured to 498.7K) | **4,911 tok/s** (100K) | 115 → 79 tok/s (2K → 500K) | 12 |
| Qwen4-35B-A3B UD-Q4_K_XL (one V100, q8 KV) | Project Maya v1.2.12 | 2026-12-12 | 512K (measured to 248.6K) | **1,570 tok/s** (8K) | 80 → 30 tok/s (2K → 248K) | 12 |
| Qwen4-35B-A3B UD-Q8_K_XL (one V100, q8 KV) | Project Maya v1.2.12 | 2026-12-12 | 262K (measured to 56K) | **122.2 tok/s** (2K) | 36 → 13 tok/s (2K → 56K) | 12 |
| Qwen4-35B-A3B UD-Q4_K_XL (one V100, q8 KV) | Project Maya v1.2.15 | 2026-12-13 | 512K (measured to 318.2K) | **2,310.5 tok/s** (8K) | 146 → 55 tok/s (2K → 318K) | 16 |
| Qwen4-35B-A3B UD-Q4_K_XL (two V100s, q8 KV) | Project Maya v1.2.15 | 2026-12-13 | 512K (measured to 410.0K) | **4,270.9 tok/s** (100K) | 12 → 9 tok/s | 18 |
| Qwen4-35B-A3B UD-Q8_K_XL (one V100, q8 KV) | Project Maya v1.2.15 | 2026-12-13 | 512K (measured to 20.6K) | **137.3 tok/s** (1K) | 33 → 18 tok/s | 8 |
| Qwen4-35B-A3B UD-Q8_K_XL (two V100s, q8 KV) | Project Maya v1.2.15 | 2026-12-13 | 262K (measured to 248.6K) | **4,263.8 tok/s** (100K) | 12 → 9 tok/s | 8 |
| Qwen4-35B-A3B UD-Q4_K_XL (two V100s, q8 KV) | Project Maya v1.2.16 | 2026-12-14 | 512K (measured to 483.7K) | **4,363.1 tok/s** (100K) | 155 → 99 tok/s (1K → 500K) | 19 |
| Qwen4-35B-A3B UD-Q8_K_XL (two V100s, q8 KV) | Project Maya v1.2.16 | 2026-12-14 | 512K (measured to 483.7K) | **4,530.3 tok/s** (100K) | 116 → 78 tok/s (1K → 500K) | 19 |
| Qwen4-35B-A3B UD-Q8_K_XL + BF16 n-gram table (two V100s, q8 KV) | Project Maya v1.2.16 | 2026-12-14 | 262K (measured to 250.7K) | **4,515.6 tok/s** (100K) | 115 → 94 tok/s (1K → 250K) | 9 |
| DeepSeek-V4.1-Flash-1214 (Maya-XS IQ1_S, two V100s, q8 KV) | Project Maya v1.2.19 | 2026-12-16 | 131K (measured to 127.2K) | **1,318.7 tok/s** (113K) | 26.8 → 25.0 tok/s (1K → 113K) | 7 |
| NemoChonk Nano 95B-A7B (Maya-L MXFP4, two V100s, q8 KV) | Project Maya v1.2.28 | 2026-12-18 | 512K (measured to 480K) | **1,276.2 tok/s** (20K) | 80.1 → 36.6 tok/s (20K → 480K) | 8 |
| NemoChonk Nano 95B-A7B (Maya-L MXFP4, two V100s, dynamic KV) | Project Maya v1.2.30 | 2026-12-19 | 1M (measured to 1,047K) | **1,905.6 tok/s** (20K) | 57.7 → 20.4 tok/s (20K → 1,047K) | 12 |
| NemoChonk Nano 95B-A7B (Maya-L MXFP4, two V100s, dynamic KV) | Project Maya v1.2.35 | 2026-12-21 | 1M (measured to 1,047K) | **1,898.7 tok/s** (20K) | 61.2 → 48.5 tok/s (20K → 1,047K) | 12 |
| NemoChonk Nano 95B-A7B (Maya-L MXFP4, two V100s, q8 KV + MTP) | Project Maya v1.2.35 | 2026-12-21 | 512K (measured to 500K) | **2,204.0 tok/s** (20K) | 106.8 → 80.6 tok/s (20K → 500K) | 8 |
| NemoChonk Nano 95B-A7B (Maya-L MXFP4, two V100s, q8 KV, `--parallel 2–8`) | Project Maya v1.2.36 | 2026-12-23 | 262K per stream (20K & 249K) | **2,403.0 tok/s** total (2 streams, 20K; per stream 1,271.7) | total decode 73.3 → 35.7 tok/s (2 → 8 streams) | 8 |
| Muse-Glimmer-1.5-30B (INT4 Q4_K + DFlash drafter, two V100s) | llama.cpp build 13489 | 2026-12-18 | 1M (measured to 1,047K) | **1,440.1 tok/s** (20K) | 60.9 → 47.4 tok/s (20K → 1,047K; peak 91.3 at 500K) | 10 |
| Muse-Glimmer-1.5-30B UD-Q4_K_XL + Q8_0 drafter + Q8_0 vision (one V100 per instance, two instances) | llama.cpp build 13489 | 2026-12-19 | 600K (measured to 100K) | **801.4 tok/s** (100K) | 75.9 tok/s (100K) | 3 |

Prefill is the best measured value and the depth it was measured at; decode is the per-depth range across the dataset's own depths. Where a dataset compares engine versions, the row carries the newest engine and the section quotes the pair.

### Muse Glimmer 1.5 30B Q4_K on llama.cpp — two V100s, 1,048,576 context, DFlash drafter

Full record: **[`Muse-Glimmer-1.5-30B Q4_K - llama.cpp on two V100s/`](Muse-Glimmer-1.5-30B%20Q4_K%20-%20llama.cpp%20on%20two%20V100s/)**

Muse Glimmer 1.5 (INT4-Q4_K GGUF, 15.69 GB, plus mmproj and the DFlash drafter) on llama.cpp build 13489 (`b4db4ebf8`), the full 1,048,576 trained context on two V100s (layer split; `-sm tensor` aborts at load with the drafter). Fastest config at temp 1 — vendor recipe + `--spec-draft-p-min 0.5 --spec-draft-n-max 12 -b 4096 -ub 1024`, found on a 5-tag paired screen (71.1 vs 54.9 tok/s mean decode for the vendor default): **1,440.1 tok/s prefill and 60.9 tok/s decode at 20,033 tokens; 382.6 prefill / 47.4 decode at 1,047,033 tokens (99.85 % of context)**. Prefill falls 73 % across the range; decode 60.9 → 47.4 is not monotonic — at temp 1 draft acceptance is content-dependent — per-tag decode across the screen arms spans 37.3–85.5 tok/s (vendor default alone 37.8–73.6). VRAM 27,388 / 26,794 MiB at load. A second ladder with the safer `--spec-draft-p-min 0.85` (same context and config) tracks it within 1 % prefill: 1,441.3 / 73.5 at 20K → 383.0 / 49.7 at 1,047K; a 20K, 512-output-token test of `--spec-draft-sampling greedy` vs `probabilistic` tied (76.6 vs 79.9 tok/s mean over 5 tags).

Single card (19 Dec): the same build on one V100 — fastest single-card config is the two-card winner with `--spec-draft-sampling probabilistic` (5-tag mean 79.7 tok/s decode at 20K, prefill 971.1; the two-card control read 78.9 / 1,437.7). The context probe loads to 954,368 (32,444 MiB) but that load dies past ~516K prompt tokens (`cudaMalloc` 1,432 MiB fails at `n_tokens` 520,192); the single-card ladder at that load runs 20K–500K (812.1 / 52.0 → 372.5 / 87.5) and the 750K and 953K rungs return HTTP 500. At ctx 600,000 a 599,034-token prompt ran (364.2 / 58.1) and at 700,000 a 699,033-token prompt (328.2 / 66.2); 800,000 crashes on its first request. From 19 Dec the box serves two single-card llama-server instances of the unsloth UD-Q4_K_XL set (one per V100, :8080 / :8081) — UD-Q4_K_XL + Q8_0 drafter + Q8_0 vision tower, f16 KV, ctx 600,064: 30,604 MiB per card, 100K prompt 801.4 prefill / 75.9 decode. Unsloth Q8_0 and UD-Q6_K_XL quants were downloaded (sizes in the folder README), not benchmarked.

### Nanbeige4.3-3B with its DFlash2 drafter — first run, and where bf16 KV stops

Full record: **[`Nanbeige4.3-3B - llama.cpp/`](Nanbeige4.3-3B%20-%20llama.cpp/)**

llama.cpp build 13153 (commit `40bf3642b`, the master that added `LLM_ARCH_NANBEIGE` and `--spec-type draft-dflash2`), BF16 target with the BF16 DFlash2 drafter at draft depth 7, model-card sampling (temp 0.6, top-p 0.95, top-k 20). Two runs per depth per corpus:

![Nanbeige4.3-3B speed against prompt length](Nanbeige4.3-3B%20-%20llama.cpp/nanbeige-speed-vs-context.png)

- 762.5 tok/s prefill and 32.3 tok/s decode at 2K; 291 tok/s and 10.2 tok/s at a 166K prompt.
- Prefill holds a clean curve — 62 % lost from 2K to 166K — while decode swings with draft acceptance (10–33 %), which follows the text rather than the depth.
- The bf16 KV cache allocates on one card, so 166K is the ceiling on this box: 32,434 of 32,768 MiB on CUDA0. 250K only loads with the KV in system RAM; 375K and 500K do not fit at bf16 at all.
- f16 and bf16 caches are within 1 % of each other; flash attention is worth +49 % prefill and +33 % decode. Single-GPU beats the split at short context (859.9 vs 692.3 prefill) but cannot hold the deep rungs.

### Qwen4-35B-A3B FITQ 4.0bpw on Maya v1.2.10 — one card, q8 KV, out to 500K tokens

Full record: **[`Qwen4-35B-A3B FITQ - Maya v1.2.10/`](Qwen4-35B-A3B%20FITQ%20-%20Maya%20v1.2.10/)**

The new FITQ quant runs correctly only on a single card on this box: a two-card split returns all-zero ids or NaN logits, and `MAYA_Q4_GPU_SCALE=on` is mandatory at 80 SMs. Drafting, the setup default, is a net loss. Peak prefill **2,735.8 tok/s** at 20K; a 498,709-token prompt prefills at 2,078 tok/s and decodes at 89.9 tok/s; 512K context fits in 28 GB of the card's 32.8.

![Qwen4-35B-A3B FITQ depth ladder](Qwen4-35B-A3B%20FITQ%20-%20Maya%20v1.2.10/fitq-depth-256k-512k.png)

### Qwen4-35B-A3B: Strata Ultra against Maya FITQ

Full record: **[`Qwen4-35B-A3B - Strata Ultra vs Maya FITQ/`](Qwen4-35B-A3B%20-%20Strata%20Ultra%20vs%20Maya%20FITQ/)**

Strata's own 4-bit building of the same model, on two V100s with its int8 KV, against the Maya FITQ run. Strata holds 512K and a real 498,738-token prompt, but prefills at a third of Maya's rate (589 against 2,078 tok/s at 500K) and its decode collapses past 250K — 21.8 tok/s at 500K against Maya's 89.9. Two fixable faults cost it a lot before the sweep: the PLE table was being read off the drive (memlock cap) and the engine had halved the prefill chunk.

![Strata Ultra against Maya FITQ](Qwen4-35B-A3B%20-%20Strata%20Ultra%20vs%20Maya%20FITQ/strata-vs-maya.png)

### Qwen4-35B-A3B: the Unsloth GGUFs on Strata and Maya

Full record: **[`Qwen4-35B-A3B - Strata vs Maya on Unsloth GGUFs/`](Qwen4-35B-A3B%20-%20Strata%20vs%20Maya%20on%20Unsloth%20GGUFs/)**

Unsloth's UD-Q4_K_XL (36.24 GB) and UD-Q8_K_XL (62.29 GB) on both engines, q8 KV, at 262,144 and 524,288 configured context. Strata wins every comparison and the gap grows with depth: 3,933 against 1,556 tok/s prefill at a 20K prompt on Q4 at 256K context, 4,497 against 478 at the same prompt under 512K. On Q8 Maya manages 107 tok/s where Strata does 4,475, because 62 GB of weights do not fit one card and Maya streams them from RAM; its 512K configuration refuses to load at all. Maya's Q4 at 512K times out at 300K and 400K, so the deepest Maya point is 248,593 tokens at 144 tok/s prefill and 30 tok/s decode, against Strata's 4,329 and 114.

![Unsloth GGUFs on Strata and Maya at 512K](Qwen4-35B-A3B%20-%20Strata%20vs%20Maya%20on%20Unsloth%20GGUFs/gguf-512k.png)

### Qwen4-35B-A3B on Maya v1.2.15 — one card against two

Full record: **[`Qwen4-35B-A3B - Maya v1.2.15 on one and two V100s/`](Qwen4-35B-A3B%20-%20Maya%20v1.2.15%20on%20one%20and%20two%20V100s/)**

The v1.2.12 rows re-run on v1.2.15 with both GPU topologies. The update is a real single-card gain — 2,286 tok/s prefill and 146 tok/s decode at a 20K prompt on Q4, up 47% and 87% on v1.2.12's 1,556 and 78, and Q8 at 512K now loads on one card where it used to refuse. Two cards buy prompt speed and wreck answer speed: 4,271 against 444 tok/s prefill at 100K on the 512K setting, but 9 against 97 decode, and Q8 on two cards at 512K returns NaN on every request. Four probes rule out the cache, drafting, the GPU-scale env and the peer link: two cards hold 38.2 GB of the model in VRAM, read nothing from disk, and still decode at 9.4 tok/s, which leaves the per-token card crossing as the surviving explanation rather than a proven one. The release note's 182 tok/s answer figure on two cards does not reproduce here (11.8 measured). (Resolved: the gap was an engine bug fixed in v1.2.16 — see the next entry.)

![Maya v1.2.15 one and two cards at 512K](Qwen4-35B-A3B%20-%20Maya%20v1.2.15%20on%20one%20and%20two%20V100s/v1215-524k.png)

Second pass with the fastest flags (`--vram-reserve-mib 512`, MTP drafting, no fast-drafting): 4-bit stays on one card at 2,286/139 for a 20K prompt, and 8-bit moves to two cards, where it reads a 20K prompt at 3,520 tok/s against 115 on one card with decode unchanged at ~10. MTP drafts are kept 72-85% of the time on one card at every depth — the "0 of 6 kept" seen earlier was a two-card artefact, not a drafter fault. Q8 on two cards remains a coin flip: the 256K arm failed with `non-finite logits` from the first token on the same flags that ran clean four hours earlier, and the 512K arm that failed at midday ran clean in the evening.

![Maya v1.2.15 fastest configuration](Qwen4-35B-A3B%20-%20Maya%20v1.2.15%20on%20one%20and%20two%20V100s/v1215-tuned.png)

### Qwen4-35B-A3B on Maya v1.2.16 — two cards after the peer-copy hotfix

Full record: **[`Qwen4-35B-A3B - Maya v1.2.16 on two V100s/`](Qwen4-35B-A3B%20-%20Maya%20v1.2.16%20on%20two%20V100s/)**

v1.2.16 is the hotfix for the two-card fault this box hit on v1.2.15: on PCIe systems with ACS/IOMMU enabled, CUDA peer access can enable while peer copies silently return zeros, so the engine now probes each GPU pair at load and stages the copies through the host when the probe fails. On the same 20K prompt, 262,144 configured and Q4, prefill goes 3,442.5 → 3,805.4 tok/s and decode **12.9 → 127.4**, with MTP drafts kept 81/208 → 131/212. Four full ladders (Q4 and Q8, at 262,144 and 524,288) then run clean: prefill tops out at 4,363 tok/s (Q4) and 4,530 tok/s (Q8) at 100K, decode falls gently to 99 and 78 tok/s at the 483,701-token ceiling instead of collapsing, and the Q8 `non-finite logits` disappear. The 41 GB BF16 n-gram table (`--ple`) was also laddered at 262,144: identical to the Q8_0 table within about 1% at every depth, 4,267 / 94.4 at 250K. The remaining gap to the vendor's 182 tok/s is the host-staged path under IOMMU; real peer copies would need IOMMU/ACS off and a reboot.

### DeepSeek-V4.1-Flash-1214 Maya-XS on Maya v1.2.19 — tuned, two V100s, 131K and 1M context

Full record: **[`DeepSeek-V4.1-Flash-1214 Maya-XS - Maya v1.2.19 on two V100s/`](DeepSeek-V4.1-Flash-1214%20Maya-XS%20-%20Maya%20v1.2.19%20on%20two%20V100s/)**

DeepSeek-V4.1-Flash-1214, Maya-XS IQ1_S (278.1 GB in 5 shards), 131,072 context, q8 KV, both V100s, temperature 1.0 / top_k 20 / top_p 0.95 / min_p 0.05. A 19-config sweep against the stock setup config found a same-bits fusion set (+8.9 % decode), `--reserve-mib 300` (+4 %) and `DS4_CHUNK_AUTO=1` (+15 % prefill). Cold ladder: **1,318.7 tok/s prefill and 25.0 tok/s decode at a 127,199-token prompt**, peak decode 30.4 tok/s at 8K. A 120K rung overshot the context (134,200 tokens, HTTP 400) and is recorded as failed; 113K is the top rung. Re-run at 1,048,576 context (same tuned config): six cold rungs from 128K to a 1,038,591-token prompt (99.0 % of context), prefill falling 42 % from 1,321.3 to 767.7 tok/s, decode holding 20.0–30.6 tok/s.

### NemoChonk Nano 95B-A7B Maya-L on Maya v1.2.28 — two V100s, 512K context, q8 KV

Full record: **[`NemoChonk Nano 95B-A7B Maya-L - Maya v1.2.28 on two V100s/`](NemoChonk%20Nano%2095B-A7B%20Maya-L%20-%20Maya%20v1.2.28%20on%20two%20V100s/)**

NemoChonk Nano 95B-A7B, Maya-L MXFP4 (59.96 GB, two shards; 72-block megatron repack), 524,288 context, q8 KV, both V100s in tensor-parallel with host all-reduce (`MAYA_NC_TP=1 MAYA_NC_AR_P2P=0` — the box's PCIe peer-to-peer is faulty, without it Maya's default two-card paths hang or answer gibberish), drafting off. Cold ladder, one fresh load per depth: **1,276.2 tok/s prefill and 80.1 tok/s decode at 20,047 tokens; 314.5 prefill / 36.6 decode at 480,047 tokens** (91.6 % of context). Prefill falls 75 % and decode 54 % across the range. At 524,288 the MTP block does not fit beside the q8 KV in TP (`kv.v` OOM at the first request), so drafting is off; 384K with MTP is the alternative (96.8 vs 89.6 tok/s short probe). Screens of `MAYA_NC_GDP_WY` and `--prefill-chunk 8192` were within noise. With drafting on at 262,144 (`--drafting auto`, MTP): 847.4 tok/s prefill / 95.8 decode at 20K → 386.9 / 59.7 at 250K, MTP keeping 61–68 % of drafts; a drafting-off control at the same context reads 1,014.5 / 80.0 at 20K.

**Maya v1.2.30 — 1M context with dynamic KV (19 Dec).** `--kv auto` (f16 to 512K, converted in place to q8 past 524,288; 6.25 GiB at 1,048,576) fits the full 1M context, though at 1M the engine falls back to a layer split (tensor parallel doesn't fit). Ladder (one loaded server, not fresh load per depth): **1,905.6 tok/s prefill / 57.7 decode at 20,047 tokens → 819.4 / 20.4 at 1,047,047**. Against v1.2.28 at the same depth prefill is +49 % (20K) to +281 % (480K), decode −14 to −28 % (layer split vs tensor parallel). The 100K row is the engine's first-call line (1,730.8) — the harness cell read 26.0 from the cached continuation after Maya's 127-token thinking split.

**Maya v1.2.35 — same 1M dynamic-KV config re-benchmarked (21 Dec), fresh load per depth.** `maya-nemochonk` recompiled for sm_70 (stamp `00fc8c906e8e94bb`), layer split at 1M, 60.2–67.9 s ready per load (was 140.8 s). **1,898.7 prefill / 61.2 decode at 20K → 1,177.9 / 48.5 at 1,047K.** Vs v1.2.30: decode +6.1 % (20K) to +137.7 % (1,047K); prefill −0.4 % (20K) to +43.8 % (1,047K) — the v1.2.31 speedups grow with depth. Drafting, probed at v1.2.35: MTP on the 1M config spills 594 experts to CPU RAM (prefill 840.6, decode 71.8 at 20K — not worth it); MTP on the 262,144-context TP config is the fastest result on the box: **2,903.5 prefill / 107.6 decode at 20K, 2,098.2 / 96.5 at 250K** (vs 1M drafting-off +53 % / +76 % at 20K), at 262K context and a 141.9 s load.

**Maya v1.2.35 — 512K context, q8 KV + TP + MTP ladder (21 Dec).** `--max-context 524288 --kv q8 --drafting auto`, tensor-parallel, all in VRAM, fresh load per depth, code-large, gen 512, temp 1.0, top_k 20, seed 12345, mean of 2 runs: **2,204.0 prefill / 106.8 decode at 20K → 1,573.3 / 80.6 at 500K** (60K 2,121.0 / 105.0; 100K 2,056.6 / 95.0; 150K 1,977.3 / 93.1; 200K 1,900.5 / 91.2; 250K 1,841.8 / 104.9; 350K 1,725.1 / 84.6 — single full-length run, four other attempts stopped on EOS after 2–38 tokens). Context ceiling with q8 KV + TP + MTP: 602,112 all in VRAM; KV streaming from 655,360; expert spill from 909,312.

**Maya v1.2.36 — concurrency (`--parallel 2–8`) at 262,144 ctx per stream (23 Dec).** v1.2.36 adds concurrent speculative drafting. q8 KV; at 2 streams the fastest single-stream recipe fits (TP=2 + MTP); at 4, 6, 8 streams drafting is off (layer split: all VRAM at 4, 799 experts in CPU RAM at 6, 1,236 at 8). N concurrent requests, each a different code slice of the depth, one run per point: **single-stream prefill / decode → total prefill / decode, 20K:** 2 streams 1,271.7 / 42.2 → 2,403.0 / 73.3; 4: 605.9 / 13.2 → 2,156.2 / 52.1; 6: 237.3 / 7.9 → 1,256.8 / 50.5; 8: 176.7 / 5.8 → 1,249.0 / 51.6. **249K (95 %):** 2: 934.3 / 39.0 → 1,857.8 / 56.9; 4: 453.6 / 12.4 → 1,805.4 / 38.6; 6: 191.6 / 8.2 → 1,142.1 / 35.3; 8: 145.3 / 5.6 → 1,152.1 / 35.7. Concurrency adds no total throughput on this box: 2 streams reach 83 % of the single-stream prefill and 68 % of the decode (2,903.5 / 107.6), 8 streams 43 % / 48 %.

### Ling-3.2-air (Maya-M and Maya-L) on two V100s — first run, 262,144-token context

Maya v1.1.83 brought Ling-3.2-air on its own engine. Both of Maya's quants were pulled and measured
on code prompts at the maximum context the box will hold (254,743-token prompt = 97% of 262,144).

| quant | file | 8K prefill | 8K decode | 64K prefill | 64K decode | 200K prefill | 200K decode |
|---|---:|---:|---:|---:|---:|---:|---:|
| Maya-M (IQ2_S) | 46.0 GB | 2,730.8 | 103.2 | 2,154.3 | 61.9 | 905.6 | 25.7 |
| Maya-L (IQ3_S) | 59.2 GB | 2,567.4 | 103.1 | 2,083.8 | 58.9 | 923.3 | 24.7 |

Single rep per depth, `bench.py --corpus code --gen 128`, temperature 0.5, fp16 KV, both GPUs.
Detail: `Ling-3.2-air Maya-M and Maya-L - Project Maya/BENCH.md`.

### MiniCPM5-15B-A2.5B on a hosted API — 7 configurations, 1,289 requests, 0 failures

Everything measured on this model so far: **[`MiniCPM5-15B-A2.5B - Hosted API/`](MiniCPM5-15B-A2.5B%20-%20Hosted%20API/)**

A 15B MoE MiniCPM5 (2.5B active) served by a hosted OpenAI-compatible endpoint, measured 2026-11-23
with **gBench 0.5.0.post1** in remote-endpoint mode. The endpoint URL and API key are withheld — the
provider is not named in this repo. This is the serving pillar only: latency and throughput, no
capability tests.

**The findings:**

| | |
|---|---|
| Decode, single stream | **179 tok/s** (TPOT 5.60 ms) at a 174-token prompt, **165 tok/s** (6.07 ms) at 16,430 tokens — an 8% cost across a 94× longer prompt |
| Prompt reading | TTFT **330 ms** at 174 tokens, **1.7 s** at 16,430; ~9.6K prompt tokens/s marginal |
| Tail at depth | TTFT **p99 19.9 s** at 16K and 7.9 s at 8K against medians of 1.7 s and 1.2 s — provider-side queueing, not errors |
| Concurrency | **851 output tok/s at 8 streams** (382 at 4, 107 at 1), TPOT unchanged at 5.6 ms — capacity is concurrency |
| Failures | **0 of 1,289**; `ignore_eos` honoured, 128 tokens generated every time |
| Not tested | prompts past 16,384 tokens (512K window claimed), the stress/SLO sweep, capability evals |

### Qwen3.8-27B on llama.cpp — 284 recorded runs, 277 with measurements

Everything we have on this model, in one place: **[`qwen3.8-27b-llama-cpp/`](qwen3.8-27b-llama-cpp/)**

Two GGUF quants (`Q4_K_XL` and `IQ3_S + MTP`), two and three RTX 3060s, 2026-08-14 to 2026-09-23. Every figure came off a real run on the box in the section above — no vendor numbers, no extrapolation.

One chart per quant, so nothing is mixed up. The smaller IQ3_S file on two cards is the one serving today:

![Qwen3.8-27B IQ3_S on two RTX 3060s](qwen3.8-27b-llama-cpp/charts/qwen38-27b-iq3-s-2x3060.png)

The larger UD-Q4_K_XL file on three cards, where the DFlash2 bake-off was run:

![Qwen3.8-27B UD-Q4_K_XL on three RTX 3060s](qwen3.8-27b-llama-cpp/charts/qwen38-27b-q4-k-xl-3x3060.png)

**The findings:**

| | |
|---|---|
| Fastest decode at 100k prompt depth | **43.07 tok/s** — MTP `--spec-draft-n-max 7`, ungated, two cards, tensor split `1,1` |
| Fastest decode at 20k depth | **44.33 tok/s** — MTP `n-max 2`, ungated |
| Fastest decode at 150k depth | **9.15 tok/s** — MTP `n-max 2`, gated `p-min 0.85` |
| Best prefill, 20k | **1,096.8 tok/s** (no speculation) |
| Best prefill, 150k | **717.4 tok/s** (no speculation) |
| Best prefill, three cards | **599 tok/s** (layer split) |
| Drafter verdict | The built-in MTP head beats every DFlash2 configuration at every temperature tested |
| Runs recorded | 284 — 277 measured, 7 died at load |
| Peak seen live, two cards | **81 tok/s** decode on a short coding task (shallow context) — a burst, not a sweep figure |
| Best three-card decode, 100k | 24.96 tok/s — and 2-card tensor split did 43.06 on the same depth |

**The sampler flags (full detail: [`SAMPLERS.md`](qwen3.8-27b-llama-cpp/SAMPLERS.md)):** an unset flag is read from the model's own metadata, not from llama.cpp's defaults, so a bare command line is not the documented default. `--top-k 20` (the model's value) decodes 43 tok/s at 100k depth; `--top-k 40`, the value `--help` calls the default, costs 35%. `--min-p` does nothing once `top_k` is 20. `--spec-draft-p-min` is a 1.72x penalty at 20k depth and an 18% win at 150k, and the fast-looking acceptance number belongs to the *slower* arm.

**What the sweeps cost people time not to re-learn:**

- The draft window peaks at `n-max 7` at 100k depth and `n-max 2` at 20k. Wider is not better.
- The `--spec-draft-p-min` gate is a 1.72x win at 20k and a 15% loss at 150k. The optimum inverts with depth, because at depth the round is no longer flat-cost.
- **Do not pass a single sampler flag unless you pass them all.** An unset sampler parameter is read from the GGUF's own metadata, so `--top-k 40` does not restate a default — it costs 35%.
- On two cards you choose tensor split + MTP or layer split + DFlash2, never both: DFlash2 aborts at load under row split.
- On three cards the extra card buys prefill and costs decode. The `-ts` balance moves prefill only.
- `-ub 256` is the prefill sweet spot at every `-b`.

**What's in the folder:** seven experiment write-ups in the order they were run, plus a separate pass over the `buun-llama-cpp` fork; every table as a CSV; the raw per-arm JSONL records we still hold; the harnesses and drivers; and the chart above with the script that draws it.

**Live peaks vs measured rates:** the 81 tok/s above is a burst Eamon measured himself on a loose task, not a harness run — llama-server's own 3-second window sits 1.5x above its sustained rate on a deep request. Both are recorded with their source in `qwen3.8-27b-llama-cpp/data/csv/live-peak-observations.csv` and are never mixed into the sweep tables.

**Honest limits:** the raw per-arm files for two of the experiments (the 107-run DFlash2 bake-off and the 70-arm two-card sweep) stayed on the box and could not be copied — those tables are transcribed from the reports written from them on the day. Full detail in [`PROVENANCE.md`](qwen3.8-27b-llama-cpp/PROVENANCE.md).

### Qwen3.8-Flash-Next IQ3_S on Strata — 305 recorded runs, all with measurements

Everything we have on this model, in one place: **[`Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S - Strata/`](Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S%20-%20Strata/)**

The 125B MoE Qwen3.8-Flash-Next (base IQ3_S) served by Strata on **2x Tesla V100 32GB**, measured 2026-10-03 to 2026-10-19 — six-depth batteries, a 126-run drafting sweep, the whole release ladder from 0.1.32 to **0.2.0-beta** (engine 0.1.45.3), a 250K-token hero run, and vision. Every figure came off a real run on the box in the section above — no vendor numbers, no extrapolation.

**The findings:**

| | |
|---|---|
| Decode at 20K prompt depth | **73.7 tok/s** (0.2.0-beta; 56.6 on 0.1.32) |
| Decode at 250K prompt depth | **64.2 tok/s** (0.2.0-beta; 50.3 on 0.1.32) |
| Best prefill | **2,149 tok/s** at 100K depth, 1,974 at 250K (0.2.0-beta) |
| The 0.2.0-beta release | **+2.2% prefill / +0.8% decode** vs 0.1.44 — parity-plus, but only with the PLE shard on NVMe |
| The PLE storage finding | 0.2.0's new 4 KiB random read path exposed the 28.8 GB n-gram shard on the SATA SSD (10,447 rows/s against the NVMe's 76,986). Moving it to NVMe recovered **+54.2% prefill** |
| The v0.1.39 release | **+26.9% decode / +21.5% prefill** on the same battery, only the engine differs |
| Longest single run | a 250,632-token prompt read at 1,495 tok/s, then 6,000 tokens generated at 48.8 tok/s (the engine's own line) |
| Context | the full 256K window on both cards; ~30.7 / 31.5 GB VRAM in use at 250K depth |
| Drafter sweep verdict (126 runs) | drafter gate **0.50** confirmed on the mean; suffix-draft default 3 and coupled-draft off both confirmed; sampler trims flat |
| Storage rule | Strata's n-gram table must live on NVMe — the biggest lever this box has (never a spinning disk) |
| Vision | on, GPU: an image read back exactly in 4.0 s; text prefill pays ~4.5% |
| Runs recorded | 305 — all measured, 0 failed |

Three charts for the current numbers — the 0.1.44 depth card, the 0.2.0-beta release comparison, and the PLE-location finding:

![Qwen3.8-Flash-Next IQ3_S on 2x Tesla V100 — decode and prefill by depth (v0.1.44, three-pass means)](Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S%20-%20Strata/charts/strata-v100-decode-depth-v0144-mean3.png)

![Strata 0.1.44 vs 0.2.0-beta — depth benchmark](Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S%20-%20Strata/charts/strata-v100-0144-vs-020beta.png)

![Strata 0.2.0-beta — PLE shard on the SATA SSD vs the NVMe](Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S%20-%20Strata/charts/strata-v100-020-ple-location.png)

**What the sweeps cost people time not to re-learn:**

- The drafter gate (`--spec-min-p`) is the knob that moves decode — and it needs a full sweep to pin down. Single cells are noise: the "0.85 is best" reading from one run did not survive 126 runs (0.50 won the mean).
- On Strata the sampler trims are **flat** — no llama.cpp-style trap. The same `top_k 40` that costs 35% there is indistinguishable from the rest here.
- Suffix-draft default 3 and coupled-draft off: both alternatives measurably lose. Don't turn them on.
- The n-gram table never goes on a spinning disk. The engine waits on ~80 ms random reads per token; on NVMe that's ~0.1 ms — and since 0.2.0 that shard is read in 4 KiB pieces, so the storage rule is now load-bearing rather than merely important.
- Unique prefix per request and a discarded warm-up, or you are measuring the cache, not the model.

**What's in the folder:** thirteen experiment write-ups in the order they were run; the per-arm JSONL and the drivers; every table as a CSV; the figures with the scripts that regenerate them; and the flag rules in `TUNING.md`.

**Honest limits** (full detail in [the folder's `PROVENANCE.md`](Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S%20-%20Strata/PROVENANCE.md)): single-rep batteries where stated — single cells at depth carry ±5-8% noise, and the gate is only settled on means. The 0.2.0-beta side is one battery against 0.1.44's three-pass mean (the old side was not re-run). The hero card's plotting script was not retained.

### Qwen3.8-Flash-Next UD-Q4_K_XL on Strata — 11 recorded runs

Everything we have on this file, in one place: **[`Qwen3.8-Flash-Next-UD-Q4_K_XL - Strata/`](Qwen3.8-Flash-Next-UD-Q4_K_XL%20-%20Strata/)**

The same 125B MoE, this time Unsloth's UD-Q4_K_XL (82.5 GB) rather than the IQ3_S, served by Strata **v0.2.14.1 (engine 0.1.60.1)** on 2x Tesla V100 32GB at the full **262,144** context with an 8-bit KV cache, an 8 GiB resident expert budget and MTP drafting. One battery each on prose and code, 2026-11-16.

![Qwen3.8-Flash-Next UD-Q4_K_XL on Strata — decode and prefill by prompt depth](Qwen3.8-Flash-Next-UD-Q4_K_XL%20-%20Strata/charts/flashnext-q4kxl-strata-262k.png)

**The findings:**

| | |
|---|---|
| Best prefill | **695.4 tok/s** at 86K prompt tokens (books) |
| Decode | **38.4 → 55.9 tok/s** books, **34.0 → 62.2 tok/s** code — rises with depth, no decay |
| Draft acceptance | 63–83 %, holding to 250K |
| Load | 110 s to a ready API, layers 0–23 / 24–47 across the two cards |
| Failed arm | code 250K: 265,110 tokens against the 262,144 window, HTTP 400 — recorded, not smoothed over |
| BF16 n-gram table | **works** after a 192-byte header stamp (`general.architecture = "strata-ple"`, recipe in Strata issue #6013); no native support yet (#5248 open). Costs −23 to −35 % prefill, decode ~flat |

### GLM-5.3-Flash (Maya-S) on Project Maya — 66 recorded runs, all with measurements

Everything we have on this model, in one place: **[`GLM-5.3-Flash-Maya-S-v2-IQ2_XXS - Project Maya/`](GLM-5.3-Flash-Maya-S-v2-IQ2_XXS%20-%20Project%20Maya/)**

The 321B MoE GLM-5.3-Flash (Maya-S IQ2_XXS, 96.5 GB) served by Project Maya on **2x Tesla V100 32GB**, measured 2026-10-07 to 2026-10-15 — the bring-up benches at 128K and the tuned 64K config, same-day controlled before/afters through v1.0.9, v1.0.33, v1.0.34 and v1.1.11, the latest as a three-run-per-side pair (20K–60K) plus a short-prompt extension (0.5K–10K). Every figure came off a real run on the box in the section above — no vendor numbers, no extrapolation.

**The findings:**

| | |
|---|---|
| Best prefill @ 60K | **451 tok/s** (v1.1.1, 3-run mean; 271 on v1.0.9) |
| Decode @ 60K prompt depth | **18.7 tok/s** (v1.1.11, 3-run mean; 14.4 on v1.0.9) |
| The v1.1.11 update, same bench, same day | **+6.7% decode mean at 20K–60K, up to +16% at short prompts; prefill 0 to −5%** — three runs per side |
| Storage rule | the expert tiers stream off the boot NVMe; the DRAM-less drive caps decode (~600 experts re-read per token) |
| Runs recorded | 66 — all with measurements; 3 (the calibration battery) excluded from the pair by design |

Three charts — the depth card for the current numbers, the update gain, and the short-prompt view:

![GLM-5.3-Flash Maya-S on 2x Tesla V100 — decode and prefill by depth (v1.1.11)](GLM-5.3-Flash-Maya-S-v2-IQ2_XXS%20-%20Project%20Maya/charts/maya-v100-64k-depth-v1111.png)

![Project Maya v1.1.11 vs v1.1.1 — depth benchmark](GLM-5.3-Flash-Maya-S-v2-IQ2_XXS%20-%20Project%20Maya/charts/maya-v100-64k-v111-vs-v1111.png)

![Project Maya v1.1.11 vs v1.1.1 — short prompts, 0.5K–10K](GLM-5.3-Flash-Maya-S-v2-IQ2_XXS%20-%20Project%20Maya/charts/maya-v100-64k-shallow-v111-vs-v1111.png)

**The lessons worth keeping:**

- The v1.0.9 pair was measured day-matched: the previous build was rebuilt from its commit and re-run the same morning — the archived 7 Oct numbers agree within ~1% on prefill.
- Decode on this box is storage-bound: measured disk waits are about half of each token's cost.
- Warm-ups are discarded by design; the first big request after a load runs below the steady number.
- The v1.1.11 pair ran three batteries per side, alternated — decode **+6.7% mean, every depth positive**; prefill unchanged. The update also writes the shipped expert profile into the config at first start (experiment 05).

**What's in the folder:** twenty-two complete bench records, every table as a CSV, six figures with the scripts that regenerate them, and the experiment write-ups.

### MiniCPM-V 4.7 35B-A3B (Q8_0) on llama.cpp — 12 recorded runs, all measured

Everything we have on this model, in one place: **[`MiniCPM-V-4.7-35B-A3B-Q8_0 - llama.cpp/`](MiniCPM-V-4.7-35B-A3B-Q8_0%20-%20llama.cpp/)**

The new MiniCPM-V 4.7 MoE (35B total, 3B active — Qwen3.6 backbone + SigLIP2 vision) at Q8_0, on **2x Tesla V100 32GB**, measured 2026-10-13 with llama.cpp **b11580** — the first master build with MiniCPM-V 4.7 support. Two six-depth benches, one run per depth: layer split (the default) and tensor split (`-sm tensor -ts 1,1`):

![MiniCPM-V 4.7 35B-A3B Q8_0 on 2x Tesla V100 — decode and prefill by depth, layer split](MiniCPM-V-4.7-35B-A3B-Q8_0%20-%20llama.cpp/charts/minicpmv47-35b-a3b-q8-v100-depth.png)

Tensor split changes the profile — decode up at every depth (to +22.7%), prefill down (from −46% to −17%):

![Tensor split vs layer split — depth benchmark](MiniCPM-V-4.7-35B-A3B-Q8_0%20-%20llama.cpp/charts/minicpmv47-split-comparison.png)

**The findings:**

| | |
|---|---|
| Decode at 20K prompt depth | **87.5 tok/s** (layer split), **92.5 tok/s** (tensor split) |
| Decode at 250K prompt depth | **57.3** (layer) / **70.3** (tensor) |
| Tensor vs layer, same bench | **decode +15.2% mean · prefill −29.5% mean** — tensor pays one reduce per layer over PCIe; its decode win grows to +22.7% at 250K while the prefill cost shrinks to −17% |
| Best prefill | **754 tok/s** (layer, at 20K); tensor-mode prefill is flat ~400 tok/s across depths |
| Context | the full 256K window on both cards; 22.8 / 20.5 GB (layer) and 21.6 / 20.5 GB (tensor) VRAM in use at 250K depth |
| Quant / storage | Q8_0, 36.9 GB — all 256 experts resident in combined VRAM, zero expert streaming at run time |
| Vision | on, GPU: an image read back exactly in 5.2 s (one request) |
| `-sm row` status | removed from CUDA upstream (`74976e1ae`) — aborts at load on this build; `-sm tensor` is the working tensor mode |
| Runs recorded | 12 — all measured, 0 failed (plus two discarded warm-ups) |

**What the numbers say:**

- A 35B MoE with 3B active decodes like a small dense model — **87.5 down to 57.3 tok/s** (layer split) across a 12.5x context range on 2017 cards. That is the shape to want: big model in VRAM, small compute per token.
- **Tensor split is the decode play at depth**: +5.7% at 20K rising to +22.7% at 250K, for a prefill cost that shrinks with depth (−46% → −17%). Classic `-sm row` is dead on CUDA (removed upstream); `-sm tensor` is the working mode.
- The `qwen35moe` path in llama.cpp does **500–754 tok/s prefill** on this rig, where the 2026-10-05 Flash-Next sweep on the `qwen4exp` path did ~110 — same cards, same afternoon-class build era; the architecture branch moved that number, nothing else.
- No MTP arm exists: the official GGUF ships no MTP/nextn tensors — checked in the file and in the source checkpoint's weight index (0 of 1,152 keys). The DSpark drafter is a separate model — not tested here.

**What's in the folder:** both runs' raw per-arm records and served commands (sha256-checked copies), the engine's own per-request log extracts for each run, the vision smoke-test response, every depth table as a CSV (the data builder asserts both runs used identical prompts), and three charts with the scripts that draw them.

**Honest limits** (full detail in [the folder's `PROVENANCE.md`](MiniCPM-V-4.7-35B-A3B-Q8_0%20-%20llama.cpp/PROVENANCE.md)): one measured run per depth per split mode — single cells at depth carry the usual ±5-8% run-to-run noise class (read the means and the shapes, not the third significant figure); tensor mode is upstream-experimental; one quant (Q8_0); a vision smoke test, not a vision battery.

### GLM-5.3-Flash (AJ-IQ2_XXS) on Project Maya — 87 recorded runs, all with measurements

Everything we have on this model, in one place: **[`GLM-5.3-Flash-AJ-IQ2_XXS - Project Maya/`](GLM-5.3-Flash-AJ-IQ2_XXS%20-%20Project%20Maya/)**

aj9o9's hand-mixed AJ-IQ2_XXS quant of GLM-5.3-Flash (321B MoE, ~18B active — 87.35 GB, 2.23 bpw, **no MTP block**) served by Project Maya on **2x Tesla V100 32GB**, measured 2026-10-16 on **v1.1.13** and 2026-10-17 on **v1.1.15** — a six-depth bench at the full **262,144 context**, a three-depth comparison at **131,072**, a same-config engine pair (v1.1.13 → v1.1.15, three runs per side), and a DFlash2 drafting test. Every figure came off a real run on the box in the section above — no vendor numbers, no extrapolation.

**The findings:**

| | |
|---|---|
| Prefill @ 20K → 200K (256K ctx) | **714 → 870 tok/s** on v1.1.15 (3-run means); 851 at 250K. On v1.1.13 the same battery read 652 → 801 |
| Decode across 20K–250K (256K ctx) | **22.5–24.9 tok/s** — flat; no speculative drafting (the quant ships without its MTP block) |
| The v1.1.15 engine update | **+9.0% prefill mean** (+7.6…+10.3%, every depth positive); decode unchanged within the box's session drift. The change that pays is the V100 two-pass prompt attention |
| DFlash2 drafting | **−29% decode** (23.8 → 16.9 tok/s mean) at every depth — slower than no drafting at all |
| 131K vs 256K, shared depths | decode **+2.6% mean · prefill +0.3% mean** — parity; context length is free on this box |
| Storage | the expert tiers stream off the SN730 NVMe; ~0.8–1.3 disk reads per token at the measured depths |
| Runs recorded | 87 — all with measurements; the post-copy calibration battery (6 arms) excluded from the means by design |

Three charts — the current 256K card, the engine pair, and the drafter test:

![GLM-5.3-Flash (AJ-IQ2_XXS) on 2x Tesla V100 — decode and prefill by depth (262,144 ctx, engine v1.1.15)](GLM-5.3-Flash-AJ-IQ2_XXS%20-%20Project%20Maya/charts/aj-iq2xxs-256k-v1115.png)

![Project Maya v1.1.13 vs v1.1.15 on AJ-IQ2_XXS — depth benchmark](GLM-5.3-Flash-AJ-IQ2_XXS%20-%20Project%20Maya/charts/aj-iq2xxs-256k-v1113-vs-v1115.png)

![AJ-IQ2_XXS — no drafting vs the DFlash2 drafter](GLM-5.3-Flash-AJ-IQ2_XXS%20-%20Project%20Maya/charts/aj-iq2xxs-256k-v1115-dflash.png)

**What the numbers say:**

- **Raw decode, provably**: the quant carries no NextN block (checked in the GGUF header, the tensor lists, and at runtime — 0 `glm mtp` markers, `draft_n: 0` on every arm), so there was no drafting to hide behind; these are honest single-pass rates.
- **The engine update is the cleanest measurement in the repo**: three fresh-load runs per side, alternated, identical config — prefill up at every depth, decode flat.
- **DFlash2 is a loss on this quant.** Maya's own start-time calibration measured 19.6 vs 23.6 tok/s and strips the flag; the harness then confirmed −29% on the means, at every depth. It is worth knowing that the start-time calibration rewrites the config when it decides against a drafter.
- **Same file, same day, both contexts: parity.** Half the window changes prefill by +0.3% and decode by +2.6% (mean, three runs per side) — the full 256K window costs nothing measurable on this rig.

**What's in the folder:** sixteen complete bench records (87 measured arms), every table as a CSV, six figures with the scripts that regenerate them, and four experiment write-ups.

### DeepSeek-V4.1-Flash-1017 (Maya-S IQ2_XXS) on Project Maya — 2 recorded runs, both measured

Everything we have on this model file, in one place: **[`DeepSeek-V4.1-Flash-Maya-S-IQ2_XXS - Project Maya/`](DeepSeek-V4.1-Flash-Maya-S-IQ2_XXS%20-%20Project%20Maya/)**

The first DeepSeek run on the V100s: DeepSeek-V4.1-Flash-1017 (Maya-S IQ2_XXS, 339.5 GB in six shards) served by Project Maya **v1.1.19** on **2x Tesla V100 32GB**, measured 2026-10-21 at **131,072 context** — two fresh-load batteries across 20K/60K/100K prompt depth, no speculation. Every figure came off a real run on the box in the section above — no vendor numbers, no extrapolation.

![DeepSeek-V4.1-Flash-1017 on Maya-S — 2x Tesla V100, 128K context](DeepSeek-V4.1-Flash-Maya-S-IQ2_XXS%20-%20Project%20Maya/charts/ds4-maya-s-128k-v100.png)

**The findings:**

| | |
|---|---|
| Prefill at 20K / 60K / 100K | **143.7 / 147.2 / 152.6 tok/s** (2-run means); peak **155.3 tok/s** |
| Decode at 20K / 60K / 100K | **5.5 / 6.3 / 7.3 tok/s**; peak **8.7 tok/s** |
| Prefill across the range | flat — 143.7 → 152.6 tok/s, 6% end to end |
| Run-to-run spread | prefill 0.2–4.7%, decode **27–48%** — the engine re-plans its CPU/stream lanes on every load, so the two-run mean is the figure |
| Where the model lives | 10,709 of 15,360 routed experts (117.8 GB) on the CPU lane, read in place; ~31.9 / 32 GB VRAM per card |
| Drafter | rejected by Maya's own calibration: 4.6 tok/s with drafting vs 6.8 without |
| Runs recorded | 2 — both measured, 0 failed (plus one discarded warm-up battery) |

**What the numbers say:**

- **Memory-bound, not compute-bound.** The quant does not fit 64 GB of VRAM, so ~70% of the routed experts are read from NVMe and SATA per token. Prefill stays flat with depth and decode is slow but steady.
- **`--tp 2` is in the config and does nothing here.** The engine reduces it to 1 on every start: 2,304-wide expert blocks do not halve into whole 256-value blocks. Both cards are still used — one layer group each. Source line and arithmetic in the Maya-XS folder's write-up.
- **The peaks land at 100K, not 20K.** This engine gets faster as the expert caches warm inside a run — the reason the warm-up battery exists and is discarded.

**What's in the folder:** the three raw bench records (sha256-checked copies), the CSV built from them, the posting card with the script that redraws it byte-identically, the experiment write-up, and the cycle driver, setup log and launcher with their hashes.

**Honest limits** (full detail in [the folder's `PROVENANCE.md`](DeepSeek-V4.1-Flash-Maya-S-IQ2_XXS%20-%20Project%20Maya/PROVENANCE.md)): two batteries only, so decode carries the per-load variance above; one quant; the serving JSON was rewritten on 23 Oct (vision pack, later engine) and is not archived — the args are recorded in the write-up.

### DeepSeek-V4.1-Flash-1017 (Maya-XS IQ1_S) on Project Maya — 2 recorded runs, both measured

Everything we have on this model file, in one place: **[`DeepSeek-V4.1-Flash-Maya-XS-IQ1_S - Project Maya/`](DeepSeek-V4.1-Flash-Maya-XS-IQ1_S%20-%20Project%20Maya/)**

The same model at the smaller quant (Maya-XS IQ1_S, 276.6 GB in five shards) on **Project Maya v1.1.22**, measured **2026-10-22** at 131,072 context — one warmed load and one fresh load, three depths each, plus the head-to-head against the Maya-S run the day before. Every figure came off a real run on the box in the section above.

![DeepSeek-V4.1-Flash-1017 on Maya-XS — 2x Tesla V100, 128K context](DeepSeek-V4.1-Flash-Maya-XS-IQ1_S%20-%20Project%20Maya/charts/ds4-maya-xs-128k-v100.png)

![Maya-XS vs Maya-S — DeepSeek-V4.1-Flash-1017 at 128K](DeepSeek-V4.1-Flash-Maya-XS-IQ1_S%20-%20Project%20Maya/charts/ds4-maya-xs-vs-maya-s-128k-v100.png)

**The findings:**

| | |
|---|---|
| Prefill at 20K / 60K / 100K | **255.1 / 340.1 / 378.3 tok/s** (2-run means); peak **383.7 tok/s** |
| Decode at 20K / 60K / 100K | **14.1 / 16.3 / 17.3 tok/s**; peak **20.9 tok/s** |
| Against Maya-S (21 Oct) | **2.20x prefill, 2.49x decode** on the means (147.8 → 324.5 and 6.37 → 15.87 tok/s) |
| What the delta spans | **two changes** — the quant (IQ2_XXS → IQ1_S) and the engine (v1.1.19 → v1.1.22). Not tensor parallel: TP was refused on both sides |
| Why it is faster | **residency** — 7,432 of 15,360 experts in VRAM (48%) vs 4,651 (30%); the CPU lane carries 54.8 GB instead of 117.8 GB |
| Tensor parallel | impossible on this quant on two GPUs: 2304 / 2 is not a whole number of 256-value blocks, so the engine logs `tensor parallel 2 -> 1` and runs one layer group per card |
| Drafter | measured and rejected: 11.7 tok/s with the XS drafter (68% drafts accepted) vs 13.9 without |
| Runs recorded | 2 — both measured, 0 failed (plus one discarded warm-up battery) |

**What the numbers say:**

- **Decode spread between loads is 31–98%.** The warmed load holds 19.9–20.9 tok/s right through; the fresh load starts at 7.2 and climbs to 14.6 as its caches fill. Both are plotted as the mean, and the write-up says which run was warm.
- **The 2.2x is real but not clean.** It spans a quant change and an engine update, and Maya-S could not be re-run (its quant was deleted before the update). The mechanism is VRAM residency, not parallelism.

**What's in the folder:** the three raw bench records (sha256-checked copies), the depth and comparison CSVs with the builders that regenerate them (the comparison refuses to write on a prompt mismatch), two cards with byte-identical re-render scripts, the write-up including the tensor-parallel source finding, and the three setup/bench stage scripts with their full logs.

**Honest limits** (full detail in [the folder's `PROVENANCE.md`](DeepSeek-V4.1-Flash-Maya-XS-IQ1_S%20-%20Project%20Maya/PROVENANCE.md)): two batteries, one of them warm — read the means, not the third significant figure; the S→XS comparison is archived-vs-today, not a single-variable pair; the serving JSON was rewritten on 23 Oct and is not archived.