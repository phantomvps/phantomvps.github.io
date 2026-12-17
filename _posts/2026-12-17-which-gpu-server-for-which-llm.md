---
layout: post
title: "Which GPU do you need for a 7B, 32B or 70B model? A simple table"
description: "A rule of thumb for GPU memory per model size, which card fits Llama, Qwen, Mistral or DeepSeek models, and when you need no GPU at all."
date: 2026-12-17 16:45:03 +0000
tags: ["ai", "llm", "gpu", "selfhosted"]
canonical_url: "https://dev.to/phantomvps/which-gpu-do-you-need-for-a-7b-32b-or-70b-model-a-simple-table-33e8"
---
The first question when you want to run your own model is not "which GPU is fastest" but "which GPU has enough memory". If the model does not fit in the card's memory, it does not run well at all.

## The rule of thumb

Take about **0.6 GB per billion parameters** for a model compressed to 4 bits, and add a few GB for the conversation (the context).

| Model size | Memory in 4 bits | Card that fits |
|---|---|---|
| 7 to 8 billion | about 5 GB | NVIDIA T4 (16 GB) |
| 14 billion | about 9 GB | T4 or L4 (24 GB) |
| 32 billion | about 20 GB | L4 or A30 (24 GB, tight), L40S (48 GB) |
| 70 billion | about 40 to 45 GB | H100 (80 GB); L40S only just |
| more than 100 billion | more than 60 GB | H200 (141 GB) or several cards |

Long conversations and many users at the same time need more room than the table shows.

## Do you need a GPU at all?

- An **AI agent that calls an outside model** needs no GPU. A small VPS is enough.
- **Small models with little traffic** also run on a processor, only slower. Try `llama.cpp` on a VPS with 16 GB RAM first.
- A **GPU server** makes sense when you run your own model every day, for several users, or with data that must stay on your own machine.

## From empty server to working chat

1. Install the NVIDIA driver and Docker.
2. One person or a small team: Ollama with Open WebUI as the chat page.
3. Many users at once: vLLM.

We rent GPU servers by the month (we are PhantomVPS, so this is our own service), from the T4 to the H200, paid with crypto or by card. Current prices per card: [which GPU server for which LLM](https://phantomvps.com/gpu-server-for-llm?ref=github-pages).
