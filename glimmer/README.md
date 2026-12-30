# The former llama.cpp build

Figures of the llama.cpp fork this repository held until 30 December 2026, on one RTX 3090. The [OrtariaCore engine](https://github.com/OrtariaCore/OrtariaCore) replaces it.

## Speed

| Generation, tok/s | llama.cpp baseline | Glimmer-3090 | Median gain per run |
|---|---:|---:|---:|
| 512 | 96.7 | **111.3** | **+26 %** |
| 8K | 86.7 | **107.9** | **+26 %** |
| 32K | 79.5 | **112.4** | **+21 %** |
| 128K (one text, 2 draws) | 108.7 | **124.4** | **+14 %** |

| Prefill, tok/s | llama.cpp baseline | Glimmer-3090 | Gain |
|---|---:|---:|---:|
| 512 | 1,407 | **1,988** | **+41 %** |
| 8K | 1,537 | **2,408** | **+57 %** |
| 32K | 1,458 | **2,321** | **+59 %** |
| 128K | 1,176 | **1,982** | **+69 %** |

| Generation at 8K, tok/s | Baseline | Glimmer-3090 | Median gain per run |
|---|---:|---:|---:|
| Code | 86.7 | **107.9** | +28 % |
| Prose | 63.0 | **78.6** | +32 % |
| Maths | 179.2 | **208.3** | +13 % |
| JSON | 190.7 | 193.0 | +8 % |

Same GGUF files and same session on one RTX 3090. DFlash2 on both sides, Meta's recommended sampling: temperature 1, top_p 0.95, top_k 64. Up to 32K: 12 texts (code, prose, JSON, maths), 2 draws each, 384 generated tokens; Glimmer-3090 is faster in 68 of 72 runs. The first two generation columns are medians over all runs, so their ratio is not the median gain. At 128K they are means of 2 draws and the gain is their ratio.

**The two sides do not use the same settings.** The baseline is llama.cpp `79513e8` with an F16 KV cache and `-ub 512`. Glimmer-3090 uses a Q4_1 KV cache on the global layers and `-ub 2048`. The tables compare two complete setups, so part of the prefill gain comes from the larger micro-batch.

Raw results: [`glimmer/results/`](results).

## Web pages, one shot

Same prompt and same seed on both engines, one run each. Page lengths differ, so each image also shows the tokens, the total time and the time per 1,000 tokens.

![Bakery](images/bakery.png)
![Synth](images/synth.png)
![Solar system](images/solar.png)

Four prompts were run with two seeds. Glimmer-3090 had higher tok/s on all 8 pages and took 12 % less time per 1,000 tokens overall. The images show 3 of the 4 prompts, from the second seed. One run per engine says nothing about page quality. All 16 runs: [`glimmer/results/pages.jsonl`](results/pages.jsonl).

