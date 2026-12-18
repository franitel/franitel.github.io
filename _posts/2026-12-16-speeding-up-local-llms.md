---
layout:     post
title:      "Speeding up local LLMs: MTP, DFlash2, mmproj and the rest of the toolkit"
author:     Francisco José Rodríguez Rubio
summary:    The techniques that actually make local models fast and usable — speculative decoding (MTP, DFlash2), vision (mmproj), MoE offload, and the memory knobs — with measured numbers.
categories: ai
tags:
- llama.cpp
- speculative-decoding
- mtp
- dflash2
- mmproj
- local-llm
---

## TL;DR

- **MTP is the drafter that wins** on my card: ~104–110 tok/s vs ~62 baseline (+68–77%) for ~0.6 GiB of extra VRAM.
- DFlash2 accepts more tokens per step but lands *below* MTP here — pick by measuring on your own hardware.
- Decode is RAM-bandwidth-bound, so the memory knobs (KV type, resident KV, expert cache) matter as much as the drafter.

## The bottleneck

A local model is slow for one reason: every generated token re-reads the weights from memory. Speed is bounded by **memory bandwidth**, not raw compute. So the useful techniques either produce more tokens per weight-read, or move less data per token.

## Speculative decoding: the big lever

A cheap **drafter** guesses several tokens ahead; the big **target** verifies them in one pass. Every guess the target agrees with becomes real. The output is what the target would have written anyway — **lossless** — just faster, because checking eight tokens costs barely more than writing one.

![Speculative decoding family](/images/speculative-family.svg)

### MTP (Multi-Token Prediction)

Some models ship **MTP heads** trained alongside the main model. In llama.cpp:

```bash
llama-server -m model.gguf -ngl 99 -c 131072 -fa on \
  --spec-type draft-mtp --spec-draft-n-max 3
```

`--spec-type` accepts `draft-mtp`, `draft-dflash2`, `ngram-*`, `none`. The window is `--spec-draft-n-max` (older builds used `--draft-max`, now removed).

### My machine, my numbers (measured by me)

RTX 4060 Laptop 8 GiB + Ryzen 7 7435HS + 32 GB RAM, Qwen4-35B-A3B Swift IQ2_S (GSQ-RCO), 128k context, KV int8, expert cache on, PLE table in RAM. **These are my measurements, not community numbers** — community tables are for 24 GiB+ GPUs and do not transfer.

| Drafter | decode tok/s | prefill tok/s | extra VRAM |
|---|---|---|---|
| none (baseline) | ~62 | ~1000 | — |
| **MTP** (built-in heads, spec 3) | **~104–110** | ~1000–1400 | +0.6 GiB |
| DFlash2 (RadixArk selq4 draft) | ~82–93 | ~1000 | +405 MiB |

MTP wins on my card: **+68–77% over baseline** for almost no VRAM. DFlash2 proposes more tokens that get accepted (78–87% acceptance, measured by me), but its decode lands **below** MTP here.

Context scaling on my card (MTP, measured):

| Context | decode | prefill |
|---|---|---|
| 128k | ~104–110 | ~1000–1400 |
| 192k | ~82–90 | ~860 |
| 256k | ~81–88 | ~710 |

Two caveats I measured myself: MTP speeds **generation**, not prompt processing; and dropping the resident KV costs ~20 tok/s at 128k. Deep draft windows (n-max 5+) can *slow things down* as more guesses get rejected.

### DFlash2

DFlash2 is a different drafter: a small **block-diffusion** model (~395M params for the Qwen4 variant) that reads the target's hidden states and proposes a block of 8 tokens (anchor + 7) in one parallel pass.

```bash
llama-server -m target.gguf -ngl 99 -c 131072 -fa on \
  --spec-type draft-dflash2 --spec-draft-model dflash2.q4_0-selq4.gguf --spec-draft-n-max 2
```

Or pull a draft straight from Hugging Face with `--spec-draft-hf <user>/<model>[:quant]`.

**External numbers (not mine):** reported acceptance length AL = 4.35 at T=1.0 and 4.66 greedy, pooled over 2,430 calls; on an A100 with a 4-bit Qwen-class model, baseline 47.9 → **138.5 with DFlash2** vs **109.1 with MTP**. On AMD Strix Halo (external, Dec 2026): 63.99 → 109.50 with DFlash2.

On **my** 4060 the ranking flips: DFlash2 ~82–93 vs MTP ~104–110. **Pick the drafter by measuring on your own hardware.** DFlash2 and MTP are alternatives — one drafter per server, they don't stack.

Draft repos (open source): [RadixArk/Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2), [incoai/Qwen4-35B-A3B-DFlash2](https://huggingface.co/incoai/Qwen4-35B-A3B-DFlash2).

### Draft models and n-grams

External draft models and n-gram lookup are usually *worse* than MTP for these models. MTP wins because its heads are trained with the target.

## mmproj: vision models need two files

A vision model is **two GGUF files**: the language model and the **mmproj**, which holds the vision encoder plus the projector mapping image embeddings into the LLM's token space.

```bash
llama-server -m model.gguf --mmproj mmproj.gguf -c 131072 -fa on -ctk q8_0
```

- `-hf` auto-loads the matching projector; `--no-mmproj` disables it; `--no-mmproj-offload` keeps it on CPU when VRAM is tight.
- The projector must match the **same architecture** — a mismatched one is a broken setup you only find after the download.
- Budget: ~0.6–2.5 GB, and one image can expand to **256–2000+ context tokens**. Keep `-c` large and quantize the KV (`-ctk q8_0`).

## MoE offload: fit a 35B in 8 GB VRAM

Only ~3B of 35B params are active per token. Keep dense/shared parts and active experts on GPU, push the expert pool to RAM:

```bash
llama-server -m model.gguf -ngl 99 -ncmoe 40 -c 131072 -fa on -ctk q8_0
```

![MoE offload](/images/moe-offload.svg)

My measured split (IQ2_S): ~7.3 GiB VRAM, ~20 GiB RAM + PLE table (11.5 GB) + pinned KV (2.6 GiB at 256k). Speed is RAM-bandwidth-bound — fine for chat and agentic work, not for batch throughput. Full guide: [Running a 35B MoE locally](/ai/2026/12/05/running-a-35b-moe-locally/).

## The memory knobs

| Knob | Flag | What it does |
|---|---|---|
| MoE offload | `-ncmoe N` / `-cmoe` | Experts to RAM (`-cmoe` = all) |
| KV cache | `-ctk q8_0 -ctv q8_0` | Shrinks cache so long contexts fit |
| Flash attention | `-fa on` | Cheaper attention, needed for long context |
| Auto-fit | `-fit on` / `-fit-ctx N` | Avoids OOM when VRAM is shared |
| Expert cache | `--moe-cache-mib auto` | Keeps hot experts in VRAM |
| Batch | `-b` / `-ub` | Bigger batches help prompt processing |

## Which technique for which machine

| Situation | Reach for |
|---|---|
| Big model, spare VRAM, want speed | MTP (`--spec-type draft-mtp`, n-max 2–3) |
| Big model, max tokens/step | DFlash2 (`--spec-type draft-dflash2`) |
| Vision input | mmproj (two GGUFs, large `-c`) |
| 8 GB VRAM + big RAM | MoE offload (`-ncmoe`) + Q4 |
| Long context on tight VRAM | `-ctk q8_0` + `-fa on` |

## Measure it yourself

Don't trust my table — get yours in two commands:

```bash
llama-bench -m model.gguf -ngl 99 -ncmoe 40 -fa on -p 512 -n 128
llama-bench -m model.gguf -ngl 99 -ncmoe 40 -fa on --spec-type draft-mtp -p 512 -n 128
```

Compare decode tok/s with and without the drafter on *your* hardware. Numbers are machine- and version-specific, and llama.cpp ships roughly one build per day, so verify before trusting any table — mine included. My configs are on [GitHub](https://github.com/franitel). Related: [llama.cpp vs Ollama vs vLLM](/ai/2026/12/14/llama-cpp-vs-ollama-vs-vllm/).
