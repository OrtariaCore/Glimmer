<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.svg"><img src="assets/lockup-light.svg" alt="OrtariaCore" width="340"></picture>

# Muse Glimmer 1.5 30B

**216 tokens per second in prose and 564 in code on an RTX 5090. Images, guaranteed JSON, and up to a million tokens of context on 24 GB.**

[Files](https://huggingface.co/OrtariaCore/Glimmer-1.5-30B-GGUF) · [Engine](https://github.com/OrtariaCore/OrtariaCore) · [Uncensored](https://huggingface.co/OrtariaCore/Glimmer-1.5-30B-Uncensored-GGUF) · [Speed](#speed) · [A million tokens](#a-million-tokens) · [Install](#install) · [Limits](#limits)

</div>

The OrtariaCore model we advise first when the card has 12 GB or more. The whole model is on the card, so 16 GB of RAM are enough and the bus hardly matters.

| Card | File | Size | Context |
|---|---|---:|---:|
| 24 GB and more | `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf` | 15.7 GB | up to 1,048,576 |
| 16 GB | `Muse-Glimmer-1.5-30B-Ortaria-16GB.gguf` | 14.8 GB | 262,144 |
| 12 GB | `Muse-Glimmer-1.5-30B-Ora-2.5bpw.gguf` | 8.9 GB | 65,536 |

Every card also takes the draft model (1.9 GB) and the image encoder (1.7 GB).

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/speed-dark.svg"><img src="assets/speed-light.svg" alt="Writing speed of Muse Glimmer on six cards" width="820"></picture>

## Speed

| Card | Prose, tok/s | Code, tok/s | Reading 7K, tok/s | First token |
|---|---:|---:|---:|---:|
| RTX 5090 | **216** (185–244) | **564** (321–892) | 8,777 | 26 ms |
| RTX 4090 | **124** (109–134) | **294** (249–429) | 6,281 | 40 ms |
| RTX 3090 | **107** (96–117) | **302** (222–381) | 3,095 | 55 ms |
| RTX 5070 Ti | **110** (95–118) | **222** (178–458) | 3,138 | 55 ms |
| RTX 5070 (new kernels) | **82** (77–87) | **188** (117–240) | 1,981 | 89 ms |
| RTX 5070 (old kernels) | **85** (74–94) | **224** (113–234) | 1,713 | 90 ms |
| RTX 3060 | **42** (39–46) | **108** (87–142) | 868 | 164 ms |

**The RTX 5070 has two lines because we changed our kernels between two rentals.** The new ones read faster and wrote slower. The published engine writes with the old one and reads with a new one: in a test of the kernels alone it writes as fast as the old version (26.4 ms a pass) and reads 12 % faster. It has not been measured in full use.

### Longer documents

Reading speed, and the time before the first token of the answer.

| Card | about 15K tokens | about 30K tokens |
|---|---:|---:|
| RTX 5090 | 8,583 (1.6 s) | 8,115 (3.4 s) |
| RTX 4090 | 6,255 (2.2 s) | 6,186 (4.5 s) |
| RTX 3090 | 3,055 (4.5 s) | – |
| RTX 5070 Ti | 3,072 (4.5 s) | 2,965 (9.4 s) |
| RTX 5070 (new kernels) | 1,972 (7.0 s) | 1,918 (14.6 s) |
| RTX 5070 (old kernels) | 1,706 (8.1 s) | 1,672 (16.7 s) |
| RTX 3060 | 868 (16.0 s) | 857 (32.6 s) |

## A million tokens

One RTX 3090, one real document made longer step by step, the 24 GB file. The reading time is counted from the start.

| Tokens read | Reading speed | Time | Hidden codes found |
|---:|---:|---:|---:|
| 7,755 | 3,080 tok/s | 2.5 s | 2 of 2 |
| 32,060 | 2,981 | 11 s | 4 of 4 |
| 101,863 | 2,659 | 38 s | 6 of 6 |
| 260,789 | 2,124 | 2 min 3 s | 9 of 9 |
| 522,830 | 1,595 | 5 min 28 s | 12 of 12 |
| 1,040,602 | 1,069 | 16 min 13 s | 17 of 17 |

| Writing after | Prose | Code |
|---:|---:|---:|
| 102K tokens | 79 tok/s | 179 tok/s |
| 261K tokens | 66 | 144 |
| 1M tokens | 37 | 98 |

**A document is read once.** It is kept on your disk: the million tokens come back in 3 seconds, also after a restart.

## Memory, power and answers

| Card | GPU memory, peak | RAM of the server, peak | Power, highest seen | Right answers, of 20 |
|---|---:|---:|---:|---:|
| RTX 5090 | 22,868 MiB | 462 MiB | 503 W | not run |
| RTX 4090 | 22,764 MiB | 465 MiB | 374 W | not run |
| RTX 3090 | 22,634 MiB | 471 MiB | 349 W | not run |
| RTX 5070 Ti | 15,266 MiB | 4,580 MiB | 301 W | not run |
| RTX 5070 (new kernels) | 10,888 MiB | 4,512 MiB | 223 W | 18 (French 4/6, maths 8/8, code 6/6) |
| RTX 5070 (old kernels) | 10,884 MiB | 4,473 MiB | 253 W | not run |
| RTX 3060 | 10,837 MiB | 4,491 MiB | 171 W | 17 (French 3/6, maths 8/8, code 6/6) |

## Quality

Against an 8-bit file made from the same weights, on 24 blocks of 2,048 tokens. We wrote the limits before measuring; **bold means missed**.

| File | Perplexity ratio | Mean KL divergence | Median KL divergence | Same first choice |
|---|---:|---:|---:|---:|
| Our limit | ≤ 1.020 | ≤ 0.055 | ≤ 0.020 | ≥ 90 % |
| 24 GB | **1.036** | 0.0541 | 0.0151 | 91.7 % |
| 16 GB | **1.037** | **0.0566** | 0.0156 | 91.1 % |
| 24 GB, uncensored | **1.030** | **0.0662** | **0.0203** | 90.2 % |
| 16 GB, uncensored | **1.039** | **0.0693** | **0.0203** | 90.4 % |

The 12 GB file, against the 24 GB one this time, so not comparable with the table above:

| File | Perplexity ratio | Mean KL divergence | Same first choice |
|---|---:|---:|---:|
| 16 GB | 1.002 | 0.0976 | 88.8 % |
| 12 GB | 1.168 | 0.2403 | 82.9 % |

**The 12 GB file is clearly less precise.** With 16 GB, take the 16 GB file.

- **Images:** 16 questions of 16 answered right (text, colours, counting), on an RTX 3090.
- **Guaranteed JSON:** 322 answers checked, none invalid.

## Against llama.cpp

Same RTX 3090, our own llama.cpp build tuned for this card, 25 and 26 December. The figures of llama.cpp come from our earlier runs, not from a duel on the same day.

| | OrtariaCore | Our llama.cpp |
|---|---:|---:|
| Prose | **103.8 tok/s** | 76.3 |
| Code | **237.7 tok/s** | 166.2 |
| Reading 102,000 tokens | **2,661 tok/s** | 2,007 |

That llama.cpp build was the former content of this repository. Its measurements against the original llama.cpp, and the pages both engines wrote, are kept in [`glimmer/`](glimmer/).

## Install

[OrtariaCore](https://github.com/OrtariaCore/OrtariaCore) is the engine that runs this model. It needs a GeForce RTX 3000, 4000 or 5000 and the NVIDIA driver 580 or newer. It installs for your account, without administrator rights, and there is nothing else to install.

```bash
# Linux
curl -fsSL https://github.com/OrtariaCore/OrtariaCore/releases/latest/download/install.sh | sh
```

```powershell
# Windows, PowerShell
irm https://github.com/OrtariaCore/OrtariaCore/releases/latest/download/install.ps1 | iex
```

Then, on both:

```bash
ortariacore get glimmer
ortariacore run glimmer
```

`get` downloads the version for your card: 19.2 GB for 24 GB of card, 18.3 for 16, 12.4 for 12, with the draft model and the image encoder, checks the files, and goes on from where it was if it is cut. `run` chooses the settings from the memory that is free, then the OpenAI-compatible API is at `http://127.0.0.1:8080/v1`. Ctrl+C stops it. [First question, other programs, problems](https://github.com/OrtariaCore/OrtariaCore#3-start-it).

The uncensored files are not in `ortariacore get`: download the one for your card, put it beside the other Glimmer files (`ortariacore list` says where), and give it to `ortariacore run glimmer`, with its full path.

**Windows is a test version: its engine has never run on a graphics card there.** All the figures of this page come from Linux.

**By hand**, on Linux, with the CUDA toolkit 13 and an NVIDIA driver 580 or newer:

```bash
git clone https://github.com/OrtariaCore/OrtariaCore
cd OrtariaCore
make cuda-rtx

# 24 GB; for the others, Muse-Glimmer-1.5-30B-Ortaria-16GB.gguf or Muse-Glimmer-1.5-30B-Ora-2.5bpw.gguf
hf download OrtariaCore/Glimmer-1.5-30B-GGUF Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf \
  dflash-Muse-Glimmer-1.5-30B-Q4_K_M.gguf mmproj-Muse-Glimmer-1.5-30B-INT4.gguf --local-dir models/glimmer
# serve-glimmer-16gb.sh and serve-glimmer-12gb.sh for the others
MODELS=models/glimmer PORT=8080 ./scripts/serve-glimmer.sh
```

The OpenAI-compatible API is then at `http://127.0.0.1:8080/v1`.


## Uncensored version

[Two files](https://huggingface.co/OrtariaCore/Glimmer-1.5-30B-Uncensored-GGUF), for 24 and 16 GB. They answer requests that the original refuses, harmful ones included. **Whoever runs them answers for their use.** Read Meta's [Usage Policy](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/USAGE_POLICY.md) first. Speed is the same within 3 %.

## Limits

- It does not fit on 8 GB.
- On 16 and 12 GB, nothing else should use the card: the model fills it.
- Each file misses at least one of our quality limits, as shown above.
- The 20 questions were run on the 12 GB file only.
- No password on the server: do not open it to a network as it is.
- One request at a time, on one card. No video.
- Radeon: the code is written, and has never run on a real card.

## How it was measured

- 28 and 29 December 2026, Linux, one request at a time, through the HTTP API. Temperature 1, top_p 0.95, low reasoning effort, with the DFlash2 draft model and the image encoder loaded.
- Tables give the median, with the slowest and the fastest answer in brackets. Six answers for each kind of text, two on the RTX 3090. Nothing was discarded.
- Each document was read once. The 7K figure is the median of three documents, one on the RTX 3090.
- The cards other than the RTX 3090 were rented, each in a different computer: the differences between two cards also come from the processor, the RAM and the bus.
- The 20 questions are ours, checked by a program, at temperature 0. They are too few to rank models: they show that a card gives sound answers.
- The published engine has small fixes made after most of these runs.

All the figures, in one file: [`results.json`](results.json).

### The computers

| Card | Processor | RAM seen by the system | Bus to the card, measured | Power limit | Driver |
|---|---|---:|---:|---:|---|
| RTX 5090 | AMD Ryzen 7 7800X3D 8-Core Processor | 31 GB | 47.5 GB/s | 500 W | 580.178.04 |
| RTX 4090 | Xeon® E5-2695 v4 | 129 GB | 10.5 GB/s | 370 W | 610.57.04 |
| RTX 3090 | our own computer | – | PCIe 4.0 x16 | 350 W | – |
| RTX 5070 Ti | AMD Ryzen 5 9600X 6-Core Processor | 31 GB | 55.1 GB/s | 300 W | 595.91.07 |
| RTX 5070 (new kernels) | AMD Ryzen 5 9600X 6-Core Processor | 31 GB | 27.5 GB/s | 250 W | 615.71.09 |
| RTX 5070 (old kernels) | AMD Ryzen 5 9600X 6-Core Processor | 31 GB | 27.5 GB/s | 250 W | 615.71.09 |
| RTX 3060 | AMD Ryzen Threadripper 1950X 16-Core Processor | 16 GB | 6.3 GB/s | 170 W | 595.99.02 |

## Credits

[Meta](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) (model, draft model, image encoder), [Unsloth](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) (24 GB and draft files), [Ora Computing](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF) (12 GB file), [Kujirachan](https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-GGUF) (uncensored weights), [llama.cpp](https://github.com/ggml-org/llama.cpp) (formats, and the kernels some of ours come from), [Strata](https://github.com/Niko1221/Strata) (MIT), and [ds4](https://github.com/antirez/ds4) by Salvatore Sanfilippo and contributors, the project our engine is built on.

Model files: Apache 2.0, with Meta's Usage Policy. Engine: MIT.
