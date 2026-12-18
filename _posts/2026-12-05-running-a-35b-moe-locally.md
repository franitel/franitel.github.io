---
layout:     post
title:      "Running a 35B MoE locally on 8GB VRAM and 32GB RAM"
author:     Francisco José Rodríguez Rubio
summary:    How to run a 35B-parameter Mixture-of-Experts model on a consumer GPU by offloading experts to system RAM — with real quant sizes and measured speeds.
categories: ai
tags:
- llama.cpp
- local-llm
- moe
- quantization
---

## TL;DR

- A 35B MoE with ~3B active per token fits 8 GiB VRAM + 32 GB RAM: dense layers on GPU, experts in RAM (`-ncmoe`).
- Measured on my rig: **~62 tok/s** baseline, **~104–110** with MTP, **~1000–1400** prefill at 128k.
- The bottleneck is RAM bandwidth — fine for chat and agentic work, not for batch throughput.

## The constraint

Most "run a big model locally" guides assume you have a 24GB+ GPU. That is not most people's reality: 8GB of VRAM and 32GB of system RAM is a very common combo (laptops, older desktops). The good news: **Mixture-of-Experts (MoE) models make that combo viable**, because only a fraction of the weights are active per token.

## The model I use

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) — 35B total parameters, only **~3B active per token**. My own quant of record is [ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF) (Swift fine-tune, GSQ-RCO IQ2_S). Tool-calling works well enough for agentic use; my curated benchmark reference puts it around **62.8 on BFCL v3 / MCP Atlas** (that figure is from a curated reference, not a run I performed).

## What is actually on my disk

Quantization decides the footprint. These are the real file sizes of the setup I run (measured, not estimated):

| File | On disk | Role |
|---|---|---|
| Swift-Qwen4-35B-A3B IQ2_S (GSQ-RCO) | 12.8 GB | main quant |
| Swift-trunk40.gguf | 12.3 GB | 40-layer trunk view (no MTP, no PLE) |
| PLE / engram IQ4_NL | 11.0 GB | persistent-Lookup table |
| Expert pack (native IQ) | 1.8 GB | expert pool for CPU without AVX-512 |
| MTP drafter dir | 497 MB | MTP heads |
| DFlash2 draft pack (selq4) | 213 MB | DFlash2 drafter |
| mmproj BF16 | 861 MB | vision encoder |

Smaller quants trade quality for footprint; the IQ2_S + PLE combination is the speed-first choice I actually run.

## The offload trick

![MoE offload: GPU holds dense layers, RAM holds experts](/images/moe-offload.svg)

Keep the dense/shared parts on the GPU, push the MoE experts to system RAM, and let llama.cpp route each token's experts on demand. The model "fits" in 8GB VRAM + 32GB RAM because RAM acts as the expert cache.

```bash
llama-server -m qwen4-35b-a3b-iq2_s.gguf \
  -ngl 99 -ncmoe 40 -c 131072 -fa on -ctk q8_0 --port 8080
```

- `-ncmoe N` keeps the MoE experts of the first N layers in RAM; `-cmoe` moves **all** MoE weights to CPU.
- `-ngl 99` puts everything else on GPU; tune down if you OOM.
- `-ctk q8_0 -ctv q8_0` shrinks the KV cache so long contexts fit.
- llama.cpp exposes an OpenAI-compatible API on `:8080/v1`, so any OpenAI-shaped client works: opencode, your own scripts, IDE plugins.

## What you actually get (measured by me)

My machine: RTX 4060 Laptop 8 GiB + Ryzen 7 7435HS + 32 GB RAM, IQ2_S quant, 128k context, KV int8, expert cache on.

| Measurement | Value (mine) |
|---|---|
| Decode, baseline (no drafter) | ~62 tok/s |
| Decode, MTP speculative decoding | ~104–110 tok/s |
| Prefill at 128k | ~1000–1400 tok/s |
| VRAM used | ~7.3 GiB |
| RAM used (weights + PLE) | ~20 GiB + 11.5 GB PLE table |
| Pinned KV at 256k | ~2.6 GiB |

Speed is bounded by RAM bandwidth for the expert pool, not by the GPU — that is the honest trade-off. (A Q4 offload of the same model would be slower per token but higher quality; IQ2_S is the speed-first choice I actually run.)

## Measure it yourself

```bash
llama-bench -m model.gguf -ngl 99 -ncmoe 40 -fa on -p 512 -n 128
llama-bench -m model.gguf -ngl 99 -ncmoe 40 -fa on --spec-type draft-mtp -p 512 -n 128
```

Numbers above are machine-specific (RAM speed matters a lot). Very small quants (<Q3) degrade tool-calling noticeably; Q4 is the sweet spot for agentic use. MoE is not "free quality": the active-parameter budget still caps reasoning depth versus a dense model of the same VRAM footprint.

The next question after offloading is which drafter to add on top of it; I write those runs up on this blog, and my server configs are on [GitHub](https://github.com/franitel).
