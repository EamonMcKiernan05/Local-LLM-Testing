# Qwen4-35B-A3B on Maya v1.2.16 — two V100s, layer split working

**Verdict: v1.2.16 fixes the two-card decode collapse. On the same prompt, flags and cards that gave 12.9 tok/s on v1.2.15, Q4 now answers at 127.4 tok/s, and the full ladders run without a single NaN or dropped conversation. The engine's peer-copy probe is the difference; the hardware never was.**

Maya v1.2.16 (tag `v1.2.16`), Unsloth `UD-Q4_K_XL` (36.24 GB) and `UD-Q8_K_XL` (62.29 GB), q8 KV, both Tesla V100-PCIE-32GB cards, MTP drafting on, one cold request per depth with a fresh engine start, Code corpus, temperature 1.0, seed 12345, 256-token cap. Flags on every run: `--gpus 0,1 --vram-reserve-mib 512 --drafting mtp --fast-prefill on`. Every row below generated the full 256 tokens, so every decode figure is a real sample.

The fix: on PCIe systems with ACS/IOMMU enabled, CUDA peer access can enable while peer copies silently return zeros. v1.2.16 probes each GPU pair at load and, when the probe fails, disables peer access and stages the copies through the host. This box has IOMMU enabled with 49 groups, so it takes the host-staged path — slower than real peer copies, but ten times faster than the v1.2.15 behaviour it replaces.

## What changed from v1.2.15

Same prompt (19,437 tokens), 262,144 configured, Q4, both cards, MTP:

| | v1.2.15 | v1.2.16 |
|---|---:|---:|
| prefill tok/s | 3,442.5 | 3,805.4 |
| decode tok/s | 12.9 | 127.4 |
| MTP drafts kept | 81/208 | 131/212 |

Q8 on two cards went from `non-finite logits` at most depths and 0 drafts kept at 524,288 to clean ladders at both contexts with 124-158 of ~200 drafts kept.

## Q4 UD-Q4_K_XL, 262,144 configured

| depth | prompt tokens | prefill tok/s | decode tok/s | drafts kept |
|---:|---:|---:|---:|---:|
| 1K | 994 | 1,430.2 | 154.9 | 156/208 |
| 2K | 1,997 | 1,971.6 | 151.8 | 157/210 |
| 8K | 8,001 | 3,277.4 | 148.6 | 155/211 |
| 20K | 19,437 | 3,805.4 | 127.4 | 131/212 |
| 60K | 63,422 | 4,317.4 | 128.4 | 139/210 |
| 100K | 101,713 | 4,358.4 | 129.7 | 145/205 |
| 150K | 147,656 | 4,313.2 | 116.3 | 131/204 |
| 200K | 199,461 | 4,213.4 | 125.5 | 153/208 |
| 250K | 250,740 | 4,108.9 | 112.4 | 138/202 |

## Q4 UD-Q4_K_XL, 524,288 configured

| depth | prompt tokens | prefill tok/s | decode tok/s | drafts kept |
|---:|---:|---:|---:|---:|
| 1K | 993 | 1,429.2 | 147.5 | 147/205 |
| 2K | 1,998 | 1,969.1 | 143.0 | 149/215 |
| 8K | 8,001 | 3,271.1 | 123.3 | 124/215 |
| 20K | 19,437 | 3,795.5 | 130.1 | 130/200 |
| 60K | 63,422 | 4,316.1 | 128.8 | 142/218 |
| 100K | 101,713 | 4,363.1 | 123.5 | 138/213 |
| 200K | 199,463 | 4,226.3 | 116.6 | 141/213 |
| 300K | 300,919 | 4,043.2 | 101.7 | 128/205 |
| 400K | 396,588 | 3,886.0 | 100.4 | 139/208 |
| 500K | 483,701 | 3,756.7 | 99.2 | 143/195 |

## Q8 UD-Q8_K_XL, 262,144 configured

| depth | prompt tokens | prefill tok/s | decode tok/s | drafts kept |
|---:|---:|---:|---:|---:|
| 1K | 993 | 472.4 | 71.5 | 157/201 |
| 2K | 1,996 | 1,111.4 | 78.7 | 158/214 |
| 8K | 8,001 | 2,315.0 | 71.5 | 131/220 |
| 20K | 19,435 | 3,590.3 | 99.6 | 157/206 |
| 60K | 63,424 | 4,432.3 | 92.3 | 146/207 |
| 100K | 101,714 | 4,512.2 | 94.7 | 139/215 |
| 150K | 147,655 | 4,480.7 | 90.2 | 124/207 |
| 200K | 199,463 | 4,376.9 | 97.8 | 146/213 |
| 250K | 250,739 | 4,268.5 | 96.6 | 146/209 |

## Q8 UD-Q8_K_XL, 524,288 configured

| depth | prompt tokens | prefill tok/s | decode tok/s | drafts kept |
|---:|---:|---:|---:|---:|
| 1K | 993 | 1,267.9 | 116.1 | 147/203 |
| 2K | 1,998 | 1,844.6 | 106.6 | 139/215 |
| 8K | 7,999 | 3,196.8 | 112.9 | 148/205 |
| 20K | 19,438 | 3,799.2 | 113.6 | 149/203 |
| 60K | 63,423 | 4,470.6 | 105.1 | 141/202 |
| 100K | 101,713 | 4,530.3 | 104.0 | 141/199 |
| 200K | 199,461 | 4,390.8 | 99.0 | 147/209 |
| 300K | 300,921 | 4,199.7 | 92.0 | 144/210 |
| 400K | 396,591 | 4,036.3 | 81.0 | 132/216 |
| 500K | 483,701 | 3,896.7 | 77.9 | 132/211 |

## Q8 with the 41 GB BF16 n-gram (engram) table, 262,144 configured

The `engram/Qwen4-35B-A3B-engram-BF16.gguf_file` table (40,960,917,696 B, one tensor `per_layer_token_embd.weight`, BF16) swapped in with `--ple` in place of the Q8_0 table inside the shards. Same flags, same prompt set.

| depth | prompt tokens | prefill tok/s | decode tok/s | drafts kept |
|---:|---:|---:|---:|---:|
| 1K | 993 | 1,187.9 | 113.8 | 154/203 |
| 2K | 1,996 | 1,833.7 | 115.1 | 154/199 |
| 8K | 8,001 | 3,196.2 | 109.6 | 148/203 |
| 20K | 19,435 | 3,812.6 | 102.8 | 137/207 |
| 60K | 63,424 | 4,452.3 | 99.0 | 141/211 |
| 100K | 101,714 | 4,515.6 | 96.8 | 136/208 |
| 150K | 147,655 | 4,478.9 | 97.1 | 135/197 |
| 200K | 199,463 | 4,376.0 | 97.7 | 146/210 |
| 250K | 250,739 | 4,266.8 | 94.4 | 142/204 |

Against the Q8_0 table in the same shards, the deep end is identical within about 1% (4,452 vs 4,432 at 60K, 4,516 vs 4,512 at 100K, 4,267 vs 4,269 at 250K), and decode is level or slightly better at every depth. The 41 GB table costs nothing measurable at 262K.

## Caveats

- **The 500K rung is 483,701 tokens.** The engine clamps any deeper prompt to that count at 524,288 configured; the nominal depth is not the measured one.
- **Rung counts differ by a token or two** between runs because each depth has its own random header line.
- **MTP is on by default** in the stock config; the `drafts` column records acceptance for every row rather than assuming a flag.
- **The host-staged peer path is slower than real peer copies**: the vendor's published 182 tok/s two-card figure (MTP, 20K prompt) is above this box's 126-155, which is the IOMMU/ACS difference, not a flag.
- **Do not run Maya with `--ple` and no `--gpus 0,1`**: the load log then has no `layer split across GPUs [0, 1]` line, the model runs without the split, and the same prompt collapses to prefill 113 / decode 6.3 tok/s.

## Files

- `ladder-q4-262k-1216.csv` — Q4, 262,144 configured
- `ladder-q4-512k-1216.csv` — Q4, 524,288 configured
- `ladder-q8-262k-1216.csv` — Q8, 262,144 configured
- `ladder-q8-512k-1216.csv` — Q8, 524,288 configured
- `ladder-q8-262k-engram-bf16.csv` — Q8 + BF16 n-gram table, 262,144 configured
