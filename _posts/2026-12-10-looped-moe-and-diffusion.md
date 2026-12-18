---
layout:     post
title:      "Looped MoE and text diffusion: what's next for local models"
author:     Francisco José Rodríguez Rubio
summary:    Two experimental directions — reusing MoE experts across passes, and non-autoregressive text generation — and what they mean for running models locally.
categories: ai
tags:
- moe
- diffusion
- local-llm
- research
---

## TL;DR

- **Looped MoE** reuses the same experts across passes: big total size, small active cost per pass (Inkling 2 Mini, Nov 2026).
- **Text diffusion** generates non-autoregressively: latency and parallelism change if quality holds (ZAYA1.5, Dec 2026).
- Both are open and runnable today, but **research-grade**: test before trusting, and keep a curated MoE + offload as the daily driver.

![Two experimental directions](/images/looped-diffusion.svg)

## The three releases at a glance

| Model | Released | Size | Active | License | Status for me |
|---|---|---|---|---|---|
| [Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | Nov 20 2026 | ~26B | ~5.4B / pass | Apache 2.0 | Try in offload setup; base checkpoint, no agentic benchmarks yet |
| [ZAYA1.5-8B-Diffusion](https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion) | Dec 10 2026 | 8.8B | 1.3B | Open weights | Experiment only; vendor-reported numbers |
| [Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2) | Dec 3 2026 | 0.4B draft | — | Apache 2.0 | Drafter, not a standalone model |

## Looped MoE: big model, small active cost

Inkling 2 Mini is a ~26B MoE where experts are **reused across 3 passes**, with only ~5.4B active parameters per pass and a 512K context window. llama.cpp already carries support for this architecture; check the release notes for the build that added it before expecting it to load.

What it means for you: a 26B-class model with a small active budget is a real candidate for the 8GB VRAM + 32GB RAM offload setup. Two caveats: this checkpoint is the **base** model (not chat-tuned), and no agentic benchmarks are published yet — test before trusting.

## Text diffusion: generation without autoregression

- **ZAYA1.5-8B-Diffusion** is a self-speculative diffusion model: one set of weights drafts a block with masked diffusion and verifies it autoregressively in the same forward pass. **External numbers (vendor-reported, not measured by me):** ~2.1× faster decode than autoregressive, 61.1% SWE-bench Verified, ~49.5% average over 16 agentic/coding evals.
- **Qwen4-35B-A3B-Dflash2** is a diffusion-head **draft** for the Qwen4 MoE family — speculative decoding, not a standalone model.

Diffusion generation is not token-by-token; it iterates. If the quality holds, latency and parallelism change — but today it is research-grade, not production-grade.

## How I treat these

1. **Looped MoE** → try it in the offload setup (`-ncmoe`), measure tok/s and tool-calling quality before adopting.
2. **Diffusion** → experiment only; do not put it in an agentic pipeline yet.
3. Keep the curated reference (Qwen4-35B-A3B Q4 + offload) as the daily driver until a challenger shows real benchmark numbers.

These are the kind of releases worth tracking: new quants, runtime support and benchmarks, all from open-source sources. My configs and notes are on [GitHub](https://github.com/franitel). Related: [Running a 35B MoE locally](/ai/2026/12/05/running-a-35b-moe-locally/).
