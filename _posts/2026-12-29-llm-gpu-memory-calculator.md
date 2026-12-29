---
layout: post
title: "How much GPU memory does your LLM need? A free calculator"
description: "Weights, KV cache and overhead added up for Llama, Qwen, Mistral, Gemma, Phi and DeepSeek distills, with the smallest card that fits."
date: 2026-12-29 08:45:02 +0000
tags: ["ai", "llm", "gpu", "selfhosted"]
canonical_url: "https://dev.to/phantomvps/how-much-gpu-memory-does-your-llm-need-a-free-calculator-1o9l"
---
Before you pick a GPU for your own model, you need one number: how much memory the model takes while it runs. Speed comes second. If the model does not fit in the card's memory, it spills over to the CPU and gets very slow.

## Three parts

1. **Weights:** parameters x bits per weight / 8. A 70 billion model in 4-bit (GGUF Q4_K_M is about 4.8 bits per weight) needs about 39.5 GB.
2. **KV cache (conversation memory):** 2 x layers x KV heads x head size x context length x users x 2 bytes. For Llama 3.1 70B with an 8,192-token conversation, that is about 2.5 GB. It doubles when the conversation doubles, and again for each extra user.
3. **Working space:** about 1 GB for the CUDA context and the runtime.

Add 5% room so the card is not filled to the last byte.

## Some results (8,192 tokens, one user)

| Model | 4-bit | 8-bit | 16-bit |
|---|---|---|---|
| Llama 3.1 8B | 6.5 GB | 9.9 GB | 17.0 GB |
| Qwen2.5 32B | 21.2 GB | 35.2 GB | 63.5 GB |
| Llama 3.1 70B | 43.0 GB | 73.4 GB | 135.0 GB |

So an 8B model runs on a 16 GB card, a 32B model in 4-bit on a 24 GB card, and a 70B model in 4-bit on a 48 GB card. 70B in 16-bit needs two cards.

## Try your own numbers

- In the browser: [LLM GPU memory calculator](https://phantomvps.com/llm-gpu-calculator) (pick a model, compression, context and users; it marks the smallest card that fits)
- On the command line: [llm-gpu-memory-calculator](https://github.com/phantomvps/llm-gpu-memory-calculator) (one Python file, no dependencies, MIT)

It is a rule of thumb. Your runtime (Ollama, llama.cpp, vLLM) and its settings change the real number by a few GB, so keep some room.
