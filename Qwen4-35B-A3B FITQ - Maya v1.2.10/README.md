# Qwen4-35B-A3B FITQ 4.0 bpw — Maya v1.2.10, one V100, 256K and 512K context

Maya updated v1.2.4 → v1.2.10 (`4e6d6bf`), engine rebuilt for sm_70, and the new FITQ 4.0 bpw quant installed through Maya's own setup (`--qwen4moe-quant qwen4-fitq-4.0bpw`). 30.2 GB `model.fitq` with the MTP draft block and the 10.6 GB n-gram table inside the file; the table stays in RAM.

**Verdict: 512K context works on one V100 with q8 KV.** A 498,709-token prompt prefilled at 2,078 tok/s and decoded at 89.9 tok/s. At 256K the ceiling is a 248,593-token prompt; the next rung (265,082 tokens) is refused with `maximum context length is 262144 tokens`.

## The config

```
MAYA_Q4_GPU_SCALE=on  maya.py --config maya-qwen4-fitq-1gpu.json --port 8080 --host 0.0.0.0 --drafting off
```

`--config` = one GPU (card 0), q8 KV, prefill chunk 512, DENSE8 and KERNELS2 at their defaults.

### Why this config

| Arm (FITQ, 1 card, q8 KV unless noted) | 2K prefill | 2K decode | 20K prefill | 20K decode |
|---|---|---|---|---|
| Drafting on (setup default) | 1,759.4 | 81.4 | 2,054.4 | 93.5 |
| **Drafting off — winner** | **2,408.6** | **97.4** | **2,848.1** | **96.2** |
| Drafting off + DENSE8 off | 2,331.6 | 90.4 | 2,842.1 | 88.9 |
| Drafting on + DENSE8 off | 2,402.9 | 88.2 | 2,843.0 | 84.6 |
| Drafting on + KERNELS2 off | 1,795.5 | 82.5 | 2,040.1 | 79.2 |
| Drafting off + DENSE8 off + KERNELS2 off | 1,833.8 | 79.3 | 2,039.4 | 72.0 |
| Drafting on, FITQ fast path off (canonical) | 91.8 | 21.9 | 94.8 | 22.2 |
| Drafting off, f16 KV (excluded: q8 only) | 2,432.4 | 104.3 | 2,906.8 | 94.2 |

MTP drafting costs 28% of prefill and 3% of decode. The canonical arithmetic path (`MAYA_Q4_GPU_FITQ_FAST=0`) is 20× slower and NaNs when combined with `MAYA_Q4_GPU_SCALE=on` and KERNELS2 off — never enable it. `--prefill-chunk` is not a `maya.py` flag; that arm failed to start.

## 256K context (262,144) — code corpus, 2 runs per depth, 128 tokens out, temp 1.0

| prompt tokens | prefill tok/s | decode tok/s |
|---|---|---|
| 2,122 | 2,433.5 | 108.2 |
| 8,605 | 2,700.5 | 100.3 |
| 20,615 | 2,728.9 | 110.1 |
| 55,977 | 2,715.9 | 96.4 |
| 90,793 | 2,652.0 | 98.2 |
| 182,905 | 2,482.8 | 92.7 |
| 248,593 | 2,352.6 | 90.8 |
| 265,082 (requested) | HTTP 400: maximum context length is 262,144 | — |

## 512K context (524,288) — same shape

| prompt tokens | prefill tok/s | decode tok/s |
|---|---|---|
| 2,122 | 2,453.6 | 112.2 |
| 8,605 | 2,705.6 | 100.2 |
| 20,615 | 2,735.8 | 97.0 |
| 55,977 | 2,722.6 | 97.0 |
| 90,793 | 2,660.4 | 93.3 |
| 248,593 | 2,370.8 | 86.8 |
| 318,236 | 2,285.3 | 80.7 |
| 410,017 | 2,166.4 | 85.7 |
| 498,709 * | 2,078.1 | 89.9 |

\* streaming probe at temp 0: `bench.py`'s slicer stops at 410,017 tokens, so the 500K rung was measured with a direct streaming request (498,742-token prompt, 240 s prefill, 128 tokens out).

## Engine faults found on this box (all measured)

1. **`MAYA_Q4_GPU_SCALE=on` is mandatory.** At the default (auto, off at 80 SMs) the engine emits all-zero ids. The same fault appears with the older UD-Q4_K_XL GGUF, so it is the launch-size scaling, not the quant.
2. **FITQ on a two-card split is broken.** `--gpus 0,1` returns all-zero ids, or `non-finite logits (NaN or infinity)` with the fast path off. One card matches the CPU reference token for token (greedy `760,6511,314,9338,369` → `11751,13,561,6511,314,...`).
3. **`MAYA_Q4_GPU_FITQ_FAST=0`** drops prefill from 2,400 to 92 tok/s and NaNs in some combinations. Leave it on.
4. **`--drafting mtp` (the setup default) is slower than no drafting** at every depth measured.

## Files

- `results-256k.csv`, `results-512k.csv` — the two ladders
- `results-sweep.csv` — the config sweep
- `config.txt` — launch line and arm definitions
- `fitq-depth-256k-512k.png` — the two ladders
