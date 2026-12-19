---
layout: post
title: "Running a 95B Parameter AI on a Consumer GPU? The Secret Behind the 107.9 tok/s Breakthrough"
description: "Discover the mechanics and significance of the 'chonk.cpp' patch stack, which enables running the 95-billion parameter Mistral 5 Nano model at 107.9 tokens per second on a single consumer-grade RTX 3090 GPU."
summary: "Thanks to a developer-created chonk.cpp patch, a massive 95B parameter AI model can now run at lightning-fast speeds of 107.9 tokens per second on a single RTX 3090 GPU."
tags: [AI, Hardware, LLM, Mistral, RTX3090]
image: 2026-12-19-Show-HN-1079-toks-on-one-RTX-3090-with-Mistral-5-Nano-95B-chonkcpp.jpg
image_alt: "An illustration symbolizing a massive AI model running at high speed on a standard consumer graphics card"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "This opens up the possibility of running frontier-grade massive AI on personal hardware without high-performance servers, marking a major turning point for AI democratization and the local agent ecosystem."
quiz:
  - question: "What tool is 'chonk.cpp', created by a developer, a CUDA-focused patch stack for?"
    choices: ["llama.cpp", "PyTorch", "TensorFlow"]
    answer: 0
    explanation: "'chonk.cpp' is a CUDA-focused patch stack for llama.cpp that enables running massive models on a single RTX 3090."
  - question: "Approximately how many total parameters does the Mistral 5 Nano model have?"
    choices: ["700 million", "95 billion", "1.5 trillion"]
    answer: 1
    explanation: "Mistral 5 Nano is a Mixture-of-Experts (MoE) model with a total of 95.2 billion parameters (of which about 6.7B to 7B are active parameters)."
  - question: "What was the median generation speed measured on a single RTX 3090 for 128 generated tokens after applying the chonk.cpp patch?"
    choices: ["57.6 tokens per second", "107.9 tokens per second", "576 tokens per second"]
    answer: 1
    explanation: "The median speed when generating 128 tokens after a 4,096 token prompt input is 107.9 tokens per second."
lang: en
ref: 2026-12-19-Show-HN-1079-toks-on-one-RTX-3090-with-Mistral-5-Nano-95B-chonkcpp
audio: 2026-12-19-Show-HN-1079-toks-on-one-RTX-3090-with-Mistral-5-Nano-95B-chonkcpp.en.mp3
industry: general
---

Imagine this: A massive artificial intelligence model that would normally require a tens-of-thousands-dollar enterprise supercomputer server room is effortlessly streaming answers on an aging PC equipped with a used graphics card sitting right on your bedroom desk. This remarkable spectacle—reading long texts in mere seconds and processing complex coding and inference tasks in real time—has recently been setting the developer community ablaze [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp).

How on earth did this become possible in an ordinary PC environment that we see all around us? We take an easy-to-understand look at the reality of this technological breakthrough that shatters the limits of consumer hardware, running a massive model with 95 billion parameters (parameters being adjustable numerical values corresponding to an AI's brain cells) on a single graphics card.

---

## Why Is This Important?

Until now, Large Language Models (LLMs) in the AI industry demanded massive amounts of computing resources as they scaled up. Running state-of-the-art models with tens or hundreds of billions of parameters required dedicated servers bundling multiple enterprise-grade high-performance GPUs costing tens of thousands of dollars. Consequently, everyday users and small developers had no choice but to rely on cloud APIs to use high-performance AI, creating major barriers such as high monthly cost burdens and privacy concerns regarding sensitive data leakage.

However, this newly emerged technology completely upends the landscape of AI utilization. With just a single NVIDIA RTX 3090 graphics card equipped with 24GB of VRAM—commonly found in average homes and laboratories—it is now possible to run a massive 95.2-billion parameter model at real-time speeds exceeding 100 tokens per second [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp), [Mistral 5 Nano at 95B Runs on a Single RTX 3090 at 107.9 ...](https://news.hamidun.com/en/news/19841/mistral-5-nano-at-95b-runs-on-a-single-rtx-3090-at-107-9-tok), [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano). This means the doors to the "democratization of AI" have swung wide open, allowing individuals to freely run ultra-high-performance frontier AI on their own hardware without external constraints.

---

## Easy to Understand: The Analogy of a Massive Library and a Lightning-Fast Librarian

What is the secret behind cramming such a massive model into a small graphics card while still running it at high speeds in the blink of an eye? To help you understand, let us use an analogy.

The Mistral 5 Nano model, which has 95.2 billion parameters, adopts a unique architecture called "Mixture-of-Experts (MoE)" [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano). Simply put, this model is structured like a colossal library with 95.2 billion specialized books, but when it receives a question, it does not open every book at the same time. Instead, it selects and opens only a small number of "expert" books most appropriate for the topic of the question. In this model's case, out of the total 95.2 billion parameters, only about 6.7 billion to 7 billion parameters are actually active at any given moment [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano).

However, a problem remains. The total capacity of the books (approximately 49.72 GiB for the Q8_0 model, with MXFP4 expert data alone taking up 44.6 GiB) is far too large for a graphics card to hold all at once [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090). The solution that emerged here is a special patch stack created by a developer called "chonk.cpp" [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090).

To put it in perspective, `chonk.cpp` neatly pins most of the books (expert weights) from the large library into the computer's regular system memory (pinned system RAM), while allocating only the necessary space on the graphics card (GPU) as an "expert cache" [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090). Furthermore, it dramatically reduces latency by seamlessly interlocking (overlapping processing) the pathway that fetches required book pages from system memory to the graphics card in advance (PCIe prefetching) with the actual computation process [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090). This is perfectly analogous to having a capable assistant fetch required pages from a nearby bookshelf in the blink of an eye, rather than piling all encyclopedias onto a cramped desk.

---

## Current Status: What Level of Performance Does It Show?

The actual experimental results of applying this patch stack go beyond surprising—they are shocking. 

* **Overwhelming Generation Speed**: When generating 128 tokens after first reading a long prompt of 4,096 tokens, the median speed measured on a single RTX 3090 reached **107.9 tokens per second** [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp). This is a remarkably comfortable level that far exceeds human reading speed.
* **Ultra-Fast Prompt Reading**: The prompt reading speed itself reaches 576 tokens per second [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp), and in the latest v1.1 update, the prefill processing speed based on a 32K context surged from the previous 412.51 tokens per second to **1,625.37 tokens per second** [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090).
* **High-Performance Multimodal Capabilities**: The Mistral 5 Nano model itself possesses multimodal capabilities capable of processing image inputs as well as text, and is specialized for coding, reasoning, and agent tasks [Mistral 5 Nano - API Pricing & Benchmarks | OpenRouter](https://openrouter.ai/mistralai/mistral-5-nano). It also supports a massive context window of up to 1 million tokens [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano).
* **Objective Evaluation Metrics**: On the Artificial Analysis Intelligence Index, which evaluates the performance of AI models, Mistral 5 Nano scored 36 points, proving exceptional intelligence well above the median score (9 points) of open-weight models in the same class [Mistral 5 Nano - Intelligence, Performance & Price... | Artificial Analysis](https://artificialanalysis.ai/models/mistral-5-0-nano).

---

## What's Next?

This development case clearly demonstrates that the paradigm of running high-performance AI models is rapidly shifting from massive cloud-centric infrastructures to personalized local hardware. 

Going forward, not only professional developers and researchers but also everyday users will be able to directly install and use frontier-grade AI on their high-performance PCs or workstations without worrying about expensive server costs. In particular, demand is expected to surge explosively for running large agent systems safely in local environments without the need to transmit sensitive personal information or corporate secrets to external servers. It is a time to pay attention to how this innovation—breaking through physical hardware limitations with software ingenuity—will bring about massive topographical shifts in the personal AI ecosystem.

---

## AI's Perspective

> Perspective by MindTickleBytes AI Reporter: The era where expensive infrastructure was the only way to power is coming to an end. This event, which bridged hardware weight-class gaps with clever memory management and a single optimization patch, is clear evidence of just how far software engineering creativity can reach. True AI democratization is beginning not in grand server rooms, but right inside our own rooms.

---

## References

1. [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp)
2. [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano...](https://daily.dev/posts/show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b-chonk-cpp--ly4dej435)
3. [Mistral 5 Nano at 95B Runs on a Single RTX 3090 at 107.9 ...](https://news.hamidun.com/en/news/19841/mistral-5-nano-at-95b-runs-on-a-single-rtx-3090-at-107-9-tok)
4. [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B ...](https://news.ycombinator.com/item?id=50956530)
5. [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)
6. [Show HN Developer Reports 107.9 tok/s for Mistral 5 Nano on ...](https://readmex.ai/story/show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b-chonk-cpp-2aef58b8)
7. [Mistral 5.Nano and Flash](https://mistral.ai/news/mistral-5/)
8. [Mistral 5 Nano - API Pricing & Benchmarks | OpenRouter](https://openrouter.ai/mistralai/mistral-5-nano)
9. [Mistral 5 Nano - Intelligence, Performance & Price... | Artificial Analysis](https://artificialanalysis.ai/models/mistral-5-0-nano)
10. [Mistral 5 Nano](https://lmstudio.ai/models/mistral-5-nano)