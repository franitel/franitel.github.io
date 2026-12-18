---
layout:     post
title:      "llama.cpp vs Ollama vs vLLM: choosing your local OpenAI-compatible server"
author:     Francisco José Rodríguez Rubio
summary:    Three open-source ways to serve local models, what each is actually best at, and how to pick — all speaking the OpenAI API.
categories: ai
tags:
- llama.cpp
- ollama
- vllm
- local-llm
---

## TL;DR

- All three speak the **OpenAI API**, so switching between them costs one base URL.
- **llama.cpp** is the only one with a quant ladder and offload flags — the one that makes big MoE models viable on small GPUs.
- **Ollama** is the "it just works" option; **vLLM** wins on concurrency at scale and is usually the wrong tool on 8 GiB.

![Server topology](/images/runtimes.svg)

## Why this matters

If you run local models, the question is not "which model" first — it is "which server exposes it". Clients (opencode, scripts, IDEs) don't care which one sits behind the endpoint. What changes is control, effort, and throughput.

Cadence matters more than any single version number: llama.cpp ships roughly one build per day, so any version you read in a post is stale within a week. Check the release notes for the build you install.

## The comparison

| | llama.cpp | Ollama | vLLM |
|---|---|---|---|
| Default port | `:8080/v1` | `:11434/v1` | `:8000/v1` |
| Format focus | GGUF quants (every size) | Curated model library | HF safetensors |
| Control | Maximum (flags, offload, MTP) | Minimal (model names) | Serving-grade (batching, PagedAttention) |
| Best for | Consumer hardware, agentic tooling | "I want it to just work" | Concurrency / throughput on real GPUs |
| Effort | Medium (flags matter) | Low | Higher (VRAM-hungry configs) |

## What you actually get, per server

| Capability | llama.cpp | Ollama | vLLM |
|---|---|---|---|
| Quant ladder (IQ2_S → Q6) | Yes | Partial (curated quants) | No (safetensors) |
| MoE experts to RAM (`-ncmoe`) | Yes | No | No |
| Speculative drafting (MTP / DFlash2) | Yes | No | Yes (own scheduler) |
| Continuous batching | Limited | Limited | Yes |
| Agentic tool-calling on 8 GiB | Yes, with offload | Yes, small models | Poor on 8 GiB |

Two more open options worth knowing: **LocalAI** (`:8080/v1`, drop-in OpenAI shim over many backends) and **Jan** (desktop app, `:1337/v1`). LM Studio is excluded on purpose — it is proprietary, and this blog only recommends open-source software.

Repos: [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp), [ollama/ollama](https://github.com/ollama/ollama), [vllm-project/vllm](https://github.com/vllm-project/vllm), [mudler/LocalAI](https://github.com/mudler/LocalAI), [jan-io/jan](https://github.com/jan-io/jan).

## Honesty about numbers

The only throughput figures I have **measured myself** are llama.cpp on my rig (8 GiB VRAM + 32 GB RAM, 35B MoE): ~62 tok/s baseline, ~104–110 with MTP, ~1000–1400 prefill at 128k. I have **not** measured Ollama or vLLM on this hardware, so I don't quote speed for them — the tables above are about capabilities, not throughput.

## How I pick

1. **Consumer hardware, 8GB VRAM + RAM offload** → llama.cpp.
2. **Simplest possible setup, model management** → Ollama. Pull, run, done.
3. **Serving many concurrent requests on a real GPU** → vLLM. Batching and PagedAttention win at scale.

## Measure it yourself

```bash
# llama.cpp
llama-server -m model.gguf -ngl 99 -ncmoe 40 -fa on -c 131072 --port 8080
llama-bench  -m model.gguf -ngl 99 -ncmoe 40 -fa on -p 512 -n 128

# Ollama (same model, its own port)
ollama run <model>          # OpenAI shim on :11434

# vLLM
vllm serve <hf-model> --port 8000
```

Point one client at each endpoint and compare tok/s and tool-calling quality on your own hardware.

## The practical takeaway

Run llama.cpp as your daily driver and keep the others as alternatives you can switch to with one endpoint change, because everything here is OpenAI-shaped. My server configs are on [GitHub](https://github.com/franitel). Related: [Running a 35B MoE locally](/ai/2026/12/05/running-a-35b-moe-locally/).
