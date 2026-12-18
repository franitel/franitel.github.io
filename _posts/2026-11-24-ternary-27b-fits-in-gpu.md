---
layout:     post
title:      "Ternary models: a 27B that fits entirely in your GPU"
author:     Francisco José Rodríguez Rubio
summary:    Ternary quantization (~1.6 bits per weight) shrinks a 27B model to ~6GB — it fits whole in 8GB of VRAM, with clean tool-calling.
categories: ai
tags:
- quantization
- ternary
- local-llm
- huggingface
---

## TL;DR

- Ternary weights (~1.6 bits per weight) shrink a 27B model to roughly **6 GB**, so it fits **whole** in an 8 GiB card — no offload, no RAM cache, no PCIe bottleneck.
- Tool-calling survives quantization better than people expect at ~1.6 bpw.
- Trade-off: **speed and footprint win**; the reasoning ceiling stays below a well-quantized larger MoE.

![Two ways to fit a big model in 8 GiB](/images/ternary-fit.svg)

## The idea

Ternary quantization restricts weights to three values (roughly −1, 0, +1), which costs about **1.6 bits per weight** instead of 16. A 27B model drops to roughly **6GB** — small enough to sit **entirely in an 8GB VRAM card**.

## The model that proves it

[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) (released Nov 24 2026) is the standout example: ~1.33k likes and ~1.5M downloads on Hugging Face (HF counts are ~30-day aggregates, not weekly). The series reports **~76.7 on BFCL v3** — strong agentic/tool-calling quality for a model this size. **Both figures come from the model card / series reports, not from a run I performed.**

## Ternary vs MoE offload: which to pick

| | Ternary 27B | Q4 35B MoE + offload |
|---|---|---|
| Footprint | ~6 GB | ~14.7 GB (Q4) split VRAM/RAM |
| Fits where | Whole in 8 GiB VRAM | Dense on GPU, experts in RAM |
| Bottleneck | GPU-bound | RAM-bandwidth-bound |
| Agentic quality | ~76.7 BFCL v3 (external) | ~62.8 BFCL v3 / MCP Atlas (my curated reference) |
| Reasoning ceiling | Lower | Higher |
| Extra VRAM needed | None | Drafter optional (+0.6 GiB MTP) |

## Run it

```bash
llama-server -m Ternary-Bonsai-2.5-27B.gguf -ngl 99 -c 131072 -fa on --port 8080
```

No `-ncmoe`, no RAM cache: the whole model lives in VRAM, so latency is GPU-bound, not RAM-bound. GGUF means llama.cpp serves it directly, OpenAI-compatible endpoint included.

## Why ternary works here

- Tool-calling survives quantization better than people expect — structured-output behavior stays usable at ~1.6 bpw.
- Whole-in-VRAM means the fastest local inference you can get on a consumer card.
- GGUF distribution means one server line, one endpoint, no vendor lock-in.

## Caveats

- Ternary is a family, not one model: check whether the checkpoint you grabbed is base or post-trained (chat) before benchmarking.
- Quality per token is below a well-quantized larger MoE for deep reasoning — ternary wins on speed and footprint, not on ceiling.
- Verify the model card and the benchmark source before trusting any number; my references are curated snapshots and drift.

Measure it yourself: `llama-bench -m model.gguf -ngl 99 -fa on -p 512 -n 128`. A model that fits whole in VRAM should decode well above anything you have to pull from RAM, so the number you get tells you whether the quantization held up. My model picks and configs are on [GitHub](https://github.com/franitel).
