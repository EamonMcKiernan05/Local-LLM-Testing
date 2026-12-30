# Model Testing Gallery

The builds behind [eamonmckiernan.im/gallery.html](https://eamonmckiernan.im/gallery.html) —
580 self-contained browser demos written by AI models, published unedited, defects and all.

This repo mirrors the website: every published build is here. A withdrawn build keeps its file
here but no longer has a card on the page.
Organised by model. Prompts live in [`prompts/`](prompts) and are quoted verbatim, typos included.

## Builds

| Model | Builds | Prompts |
|---|---|---|
| DeepSeek V4.1 Flash 1214 — DeepSeek Harness | `DeepSeek-V4.1-Flash-1214/` — 34 builds | `prompts/` |
| DeepSeek V4.1 Flash 1017 — DeepSeek Harness | `DeepSeek-V4.1-Flash-1017/` — 49 builds | `prompts/` |
| DeepSeek V4.1 Flash 1017 — MiniMax Code | `DeepSeek V4.1 Flash 1017/` — 9 builds | `prompts/` |
| Qwen 4 Max — DeepSeek Harness | `Qwen 4 Max/` — 39 builds | `prompts/` |
| Qwen 4 35B A3B — DeepSeek Harness | `Qwen 4 35B A3B/` — 34 builds | `prompts/` |
| Qwen 4 35B A3B — MiniMax Code | `Qwen4 35B A3B/` — 5 builds | `prompts/` |
| Muse Ember 1.1 — DeepSeek Harness | `Muse Ember 1.1/` — 13 builds | `prompts/` |
| Muse Ember 1.1 — MiniMax Code | `Muse 1.1/` — 7 builds | `prompts/` |
| MiniMax M4 — DeepSeek Harness | `Minimax M4/`, `Minimax M4/colosseum/` — 9 builds | `prompts/` |
| MiniMax M4 — Qoder | `Minimax M4/` — 13 builds | `prompts/` |
| MiniMax M4 — MiniMax Code | `MiniMax M4/` — 4 builds | `prompts/` |
| GLM-5.4 — DeepSeek Harness | `GLM-5.4/` — 29 builds | `prompts/` |
| GLM-5.4 — MiniMax Code | `GLM-5.4/` — 1 build | `prompts/` |
| Step 5 — DeepSeek Harness | `Step 5/` — 14 builds | `prompts/` |
| Inkling-2-Mini — DeepSeek Harness | `Inkling-2-Mini/` — 15 builds | `prompts/` |
| Ling-3.2-Air — DeepSeek Harness | `Ling-3.2-Air Maya L/` — 9 builds | `prompts/` |
| Hy4 Flash - API — DeepSeek Harness | `Hy4 Flash/` — 15 builds | `prompts/` |
| Hy4 Flash - Maya — DeepSeek Harness | `Hy4 Flash Maya M/` — 3 builds | `prompts/` |
| Qwen3.8 Flash-Next — DeepSeek Harness | `Qwen3.8 Flash-Next/` — 9 builds | `prompts/` |
| Qwen3.8-27B — DeepSeek Harness | `Qwen3.8-27B/DFlash2/`, `Qwen3.8-27B/DSpine/`, `Qwen3.8-27B/MTP/`, `Qwen3.8-27B/Plain/` — 4 builds | `prompts/` |
| HY4 — DeepSeek Harness | `HY4/` — 1 build | `prompts/` |
| Qwen 4 Preview — DeepSeek Harness | `Qwen 4 Preview/`, `QwenCode/` — 7 builds | `prompts/` |
| HungerG — DeepSeek Harness | `HungerG/` — 12 builds | `prompts/` |
| SubQ Savant 1.4 — DeepSeek Harness | `SubQ Savant 1.4/` — 1 build | `prompts/` |
| Tinsel Alpha — DeepSeek Harness | `Tinsel Alpha/` — 11 builds | `prompts/` |
| Astra 6.3 — MiniMax Code | `Astra 6.3/` — 4 builds | `prompts/` |
| Mistral 5 Flash — DeepSeek Harness | `Mistral 5 Flash/` — 4 builds | `prompts/` |
| Mistral 5 Nano — DeepSeek Harness | `Mistral 5 Nano/` — 29 builds | `prompts/` |
| Hy4.1 flash — DeepSeek Harness | `Hy4.1 flash (sanitised)/` — 18 builds | `prompts/` |

`serving.json` holds the per-build provenance the page shows — provider, harness, model, and the
serving config where one was recorded. Builds with no recorded provider are not shipped.

## Method

- **One-shot, mostly.** One message and one file, with follow-ups only where the session log
  records them. Qwen3.8-27B restarted sessions on its context limit; those count as follow-ups.
- **Self-contained.** Each file opens by double-click with no network access, except three.js
  import maps where the prompt allowed it.
- **Judged in a real browser** at 1920×1080 from `file://`. A 2D canvas faking depth is a failure.

## Provenance

DeepSeek Harness sessions (`C:\Users\Eamon\.dsh\sessions`) hold the first prompt and every
follow-up for the Qwen and DeepSeek builds. The Qwen3.8 Flash-Next prompts were recovered from
the earlier prompt-indexed pages of the site. Nothing here was reconstructed by guesswork.
