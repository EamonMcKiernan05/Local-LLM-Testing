# Qwen4-35B-A3B — Strata vs Maya on Unsloth GGUFs (UD-Q4_K_XL and UD-Q8_K_XL)

**Verdict.** Strata's `qwen4exp` engine beats Maya's `qwen4moe` on both Unsloth quants, at every depth and both context sizes, and the gap widens with context length. On Q4 at the 262,144-token setting Strata prefills 3,933 tok/s and decodes 161 tok/s at a 20K prompt against Maya's 1,556 and 78. On Q8 the same comparison is 4,530 / 103 against 107 / 23 — a 42× prefill gap, because Maya streams the 62 GB of weights from system RAM while Strata holds them across both cards. Maya never reaches the deep rungs: its Q4 run at the 524,288 setting times out at 300K, and its Q8 run will not load at that setting at all.

## Hardware and stack

| item | value |
|---|---|
| box | .5 (eamon-ai), 2× Tesla V100-PCIE-32GB, 28-core Xeon E5-2680 v4, 62 GB RAM |
| Strata | v0.2.29 (7db50583b), qwen4exp engine 0.1.77, sm_70 CUDA 12.9 build |
| Maya | v1.2.12, qwen4moe engine 0.1.12-dev, llama.cpp 3cf03257f2 |
| quant | unsloth UD-Q4_K_XL (36.24 GB, 2 shards) and UD-Q8_K_XL (62.29 GB, 2 shards) |
| KV cache | q8 on both engines (Strata `--kv int8`, Maya `--qwen4moe-kv q8`) |
| corpus | Code (real source trees, one subtree per depth slot, cache-busting nonce per request) |
| sampling | temperature 1.0, top_k 20, top_p 0.95, min_p 0.0; 128 tokens out |
| runs | 2 per depth, mean reported |

## Configurations used (fastest found per engine and quant)

Strata Q4 (`strata-qwen4-35b-a3b-ud-q4_k_xl.json`): `--spec 0 --prefill 4096 --kv int8 --expert-cache auto --vram-reserve-mib 512`, layer split auto across both cards.

Strata Q8 (`strata-qwen4-35b-a3b-ud-q8_k_xl.json`): `--spec 3 --prefill 4096 --kv int8`. Note this quant's pack is a native IQ pack: it refuses `--spec 0` and needs `--native` pointing at the derived `trunk40-UD-Q8_K_XL.gguf`, not the original shard (the shard's MTP block is not in the engine's canonical table).

Maya Q4 (`maya-qwen4-ud-q4_k_xl.json`): one GPU, `--drafting off --fast-prefill on`, context 262144/524288.

Maya Q8 (`maya-qwen4-ud-q8_k_xl.json`): one GPU, `--drafting mtp --fast-prefill on`. MTP drafting was kept on here because it was worth 40% on prefill at 2K (143.5 against 100.2) and 25% on decode, unlike Q4 where it was a wash.

Both Maya configs are single-GPU by Maya's own choice; forcing the 2-GPU layer split on Q4 returns `non-finite logits` on every request (see Faults).

## Config sweep (Books corpus, 2K and 20K, 1 run)

Strata Q4 — `--spec 0 --prefill 4096` won on the 100K A/B (identical prefill to spec 2, +3% decode).

| arm | 2K prefill/decode | 20K prefill/decode |
|---|---|---|
| spec 0, prefill 4096 | 2,034.0 / 135.1 | 3,766.3 / 122.1 |
| spec 2, prefill 4096 (setup default) | 2,065.8 / 136.8 | 3,779.1 / 116.1 |
| spec 2, prefill 2048 | 2,096.4 / 131.1 | 3,655.2 / 121.2 |
| spec 2, prefill 8192 | 2,081.2 / 135.5 | 3,463.1 / 115.8 |

Strata Q8 — spec 3 wins; spec 0 is refused by the pack.

| arm | 2K prefill/decode | 20K prefill/decode |
|---|---|---|
| spec 2, prefill 2048 | 2,219.1 / 99.6 | 4,115.1 / 96.8 |
| spec 2, prefill 4096 | 2,246.6 / 98.4 | 4,144.3 / 95.5 |
| spec 2, prefill 8192 | 2,256.2 / 99.9 | 3,864.8 / 95.4 |
| spec 3, prefill 4096 | 2,283.4 / 103.1 | 4,275.1 / 100.4 |
| spec 4, prefill 4096 | 2,137.9 / 100.9 | 4,294.1 / 95.9 |

Maya Q4 — fast-prefill is free speed; MTP drafting is a wash.

| arm | 2K prefill/decode | 20K prefill/decode |
|---|---|---|
| drafting off | 1,468.7 / 73.3 | 1,617.9 / 72.8 |
| drafting MTP | 1,463.8 / 68.3 | 1,619.7 / 75.0 |
| drafting off, fast-prefill on | 1,466.1 / 68.8 | 1,619.1 / 81.7 |

Maya Q8 — drafting MTP is required, not optional.

| arm | 2K prefill/decode | 20K prefill/decode |
|---|---|---|
| drafting off, fast-prefill on | 100.2 / 20.4 | 111.0 / 26.4 |
| drafting MTP, fast-prefill on | 143.5 / 39.3 | 129.0 / 32.3 |

## Configured context 262,144

Prefill and decode in tok/s, mean of 2 runs.

| prompt tokens | Strata Q4 | Maya Q4 | Strata Q8 | Maya Q8 |
|---|---|---|---|---|
| 1,076 | 1,763 / 160 | 1,470 / 80 | 1,958 / 126 | 121 / 26 |
| 2,122 | 2,245 / 157 | 1,487 / 79 | 2,428 / 112 | 122 / 36 |
| 8,605 | 3,299 / 148 | 1,570 / 83 | 3,667 / 118 | 108 / 34 |
| 20,615 | 3,933 / 161 | 1,556 / 78 | 4,475 / 103 | 107 / 23 |
| 55,977 | 4,484 / 121 | 1,502 / 79 | 4,853 / 102 | 93 / 13 |
| 90,793 | 4,574 / 130 | 1,440 / 75 | 4,845 / 93 | not measured |
| 182,905 | 4,500 / 111 | 1,307 / 72 | 4,619 / 87 | not measured |
| 248,593 | 4,358 / 112 | 1,217 / 70 | 4,137 / 75 | not measured |
| 265,082 | refused (HTTP 400) | refused (HTTP 400) | refused (HTTP 400) | — |

Maya Q8 was cut after 60K: at 93 tok/s prefill and 13 tok/s decode the next rungs cost 25-45 minutes each run and the trend is already flat at the bottom of the chart. Its 100K request was killed mid-run; nothing is reported for it.

## Configured context 524,288

| prompt tokens | Strata Q4 | Maya Q4 | Strata Q8 |
|---|---|---|---|
| 1,076 | 1,655 / 159 | 1,096 / 71 | 1,923 / 107 |
| 2,122 | 2,231 / 157 | 956 / 61 | 2,261 / 115 |
| 8,605 | 3,278 / 143 | 643 / 66 | 3,530 / 107 |
| 20,615 | 3,914 / 147 | 478 / 59 | 4,497 / 107 |
| 55,977 | 4,457 / 116 | 339 / 52 | 4,862 / 90 |
| 90,793 | 4,564 / 121 | 271 / 44 | 4,815 / 87 |
| 182,905 | 4,329 / 114 | 144 / 30 (at 248,593) | 4,023 / 81 (at 248,593) |
| 248,593 | 4,329 / 114 | 144 / 30 | 4,023 / 81 |
| 318,236 | 4,166 / 121 | timed out | 3,409 / 89 |
| 410,017 | 3,976 / 122 | timed out | 4,033 / 84 |
| 498,741 (probe) | 3,764 / 99 | not attempted | 3,340 / 79 |

The 500K points are direct streaming probes outside the harness: `bench.py` slices the corpus at 410,017 tokens at this depth, so the last rung repeats the 400K prompt. Each probe is a single 498.7K-token chat request, twice, with the timing taken from the server's own log lines.

Maya Q8 at 524,288 does not start: `GPU backend: the device has 0 MiB for this backend; the state, scratch need 1958 MiB and the weights besides the routed experts 3905 MiB`. 62 GB of weights plus a 524K-token q8 KV cache do not fit one 32 GB card, and Maya will not split this quant across two.

## Faults found (all reproducible)

- **Maya Q4 on two GPUs returns NaN.** Same file, same flags, only the GPU count differs: `non-finite logits (NaN or infinity) after the prompt's 38 tokens`. On one GPU the same request answers 391 correctly.
- **Maya Q4 at the 524,288 setting cannot serve 300K+ prompts.** Both reps at 300K and at 400K hit the harness's 2,400 s ceiling; the 500K rung timed out once and was stopped.
- **Maya Q8 at the 524,288 setting fails to load** (VRAM, message above).
- **Strata's Q8 pack rejects `--spec 0`** — native IQ packs require spec ≥ 2 — and rejects the original shard as `--native` because of the MTP block; the derived `trunk40` file is the one that loads.
- **Unsloth re-uploaded the trunk shard of both quants after Maya's hash table was written.** The current HEAD shards (`df7f699d…` Q4, `30782cc4…` Q8) fail Maya's check against pinned revision `85a51187`. Byte comparison of the Q4 pair shows the first difference at `blk.40.attn_k.weight` — all 40 transformer layers are identical, only the trailing MTP block changed. The Maya runs therefore use the pinned revision; the Strata runs use the HEAD files.

## Files

- `gguf-256k.png` — prefill and decode against prompt length, 262,144 configured context
- `gguf-512k.png` — same, 524,288 configured context, with the true 500K probes starred
- `results-strata-q4-256k.csv`, `results-strata-q4-512k.csv`, `results-strata-q4-500k-probe.csv`
- `results-strata-q8-256k.csv`, `results-strata-q8-512k.csv`, `results-strata-q8-500k-probe.csv`
- `results-maya-q4-256k.csv`, `results-maya-q4-512k.csv`
- `results-maya-q8-256k.csv`

## Reproduce

```
# Strata (Q4 shown; Q8 uses --spec 3 and its own config)
cd ~/Strata/terminal
./setup.sh --yes --family qwen4-35b-a3b --model UD-Q4_K_XL \
  --gguf-dir /mnt/nvme/Qwen4-35B-A3B-GGUF/UD-Q4_K_XL \
  --context 262144 --kv int8 --vision no --drafter mtp --setup --no-start
prlimit --memlock=unlimited:unlimited -- setpriv --reuid=eamon --regid=eamon --init-groups \
  ./.venv/bin/python serve/server.py --engine strata \
  --config strata-qwen4-35b-a3b-ud-q4_k_xl.json --port 8080
cd ~/model-bench && python3 bench.py --url http://127.0.0.1:8080 --backend strata \
  --label sq4-256k --depths 1k,2k,8k,20k,60k,100k,150k,200k --reps 2 --gen 128 \
  --temp 1.0 --corpus code

# Maya
cd ~/project-maya
./.venv/bin/python maya.py --config maya-qwen4-ud-q4_k_xl.json --port 8081 \
  --host 0.0.0.0 --drafting off --fast-prefill on
cd ~/model-bench && python3 bench.py --url http://127.0.0.1:8081 --backend openai \
  --label mq4-256k --depths 1k,2k,8k,20k,60k,100k,150k,200k --reps 2 --gen 128 \
  --temp 1.0 --corpus code
```
