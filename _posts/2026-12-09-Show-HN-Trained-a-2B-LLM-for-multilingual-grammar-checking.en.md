---
layout: post
title: "A Spell Checker Secretly Stealing My Writing? The Rise of Privacy-Preserving 2B Local AI"
description: "An era where cloud spell checkers turn into keyloggers: the story of a 2-billion parameter local AI spell checker running directly on your computer"
summary: "Introduction to a 2-billion parameter (2B) Qwen3.5-based local spell checker project developed to address privacy concerns of cloud spell checkers"
tags: [AI, Local LLM, Privacy, Spell Checking, Rust]
image: 2026-12-09-Show-HN-Trained-a-2B-LLM-for-multilingual-grammar-checking.jpg
image_alt: "A minimalist illustration showing spell checking code running on a laptop screen"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "In an era where cloud is the norm, this is a prime example where the value of on-device AI protecting privacy within your own device shines even brighter."
quiz:
  - question: "What is the base model used in this project?"
    choices: ["GPT-4", "Qwen3.5-based 2B LLM", "Claude 3.5"]
    answer: 1
    explanation: "The developer trained a 2-billion parameter (2B) model based on Qwen3.5 tailored for grammar correction."
  - question: "What is the maximum RAM consumed when this app runs locally?"
    choices: ["Less than 1.7 GB", "16 GB or more", "Less than 500 MB"]
    answer: 0
    explanation: "Utilizing llama.cpp, it runs lightweight with less than 1.7 GB of RAM."
  - question: "What are the representative design system and language used to maintain the app's interface and lightweight performance?"
    choices: ["Python and Tkinter", "Rust and libadwaita", "JavaScript and Electron"]
    answer: 1
    explanation: "It was written using the Rust language and libadwaita design system to operate as lightly and efficiently as possible."
lang: en
ref: 2026-12-09-Show-HN-Trained-a-2B-LLM-for-multilingual-grammar-checking
audio: 2026-12-09-Show-HN-Trained-a-2B-LLM-for-multilingual-grammar-checking.en.mp3
industry: creative
---

Imagine waking up in the morning and writing a confidential company document, a personal diary, or a letter to someone special. What if the popular cloud-based spell checkers and document editors we use casually are transmitting every single character we type—passwords, sensitive personal information, and confidential work documents—to their servers in real time?

Recently, as the majority of popular spelling correction apps transition to cloud-based models, concerns are growing that user keyboard inputs can be collected like a keylogger (a program that secretly intercepts and records what a user types on the keyboard) [Source 1](https://github.com/arnaudsm/Relecture). Coupled with rising subscription fees, the financial burden on users is increasing [Source 1](https://github.com/arnaudsm/Relecture). Amidst this frustrating situation, an open-source spelling and grammar checker project that escapes cloud dependency and operates safely entirely inside your computer (on-device) has been released by a developer, sparking major buzz on the developer community Hacker News [Source 1](https://github.com/arnaudsm/Relecture), [Source 2](https://news.ycombinator.com/show).

---

## Why Does This Matter?

Modern people write countless texts every day, going through various AI tools and online correctors along the way. However, the price of convenience is higher than you think. Your every move, ideas in progress, and private conversations are neatly stored on big tech cloud servers. To use a metaphor, it is no different from spreading out all your diaries right in the middle of a massive library exhibition hall every morning.

The project introduced here directly solves these data sovereignty and privacy issues.

First, **complete privacy protection** is possible. Since all processing is handled inside your computer without an internet connection, sentences you are writing are fundamentally blocked from leaking to external servers [Source 1](https://github.com/arnaudsm/Relecture).

Second, **there is zero financial burden**. Unlike cloud services that demand expensive monthly subscriptions, you can enjoy high-performance grammar correction on your local device for free [Source 1](https://github.com/arnaudsm/Relecture).

Third, **it is free from privacy infringement concerns (keylogger controversy)** [Source 1](https://github.com/arnaudsm/Relecture). Because whatever you write stays strictly inside your computer, you can focus entirely on writing without worrying about prying eyes.

---

## Easy to Understand: A Smart Mini Encyclopedia on Your Desk

So how can this small program perfectly correct complex foreign grammar and subtle spelling errors without even an internet connection?

Simply put, if existing cloud AI services worked by calling a massive central library to ask about unfamiliar words one by one, this local app is like placing a "high-speed spell-checking dedicated mini encyclopedia" right on your desk in your room. Even if you unplug the internet cable, the encyclopedia on your desk is always ready to answer on your side.

This program is built based on a **2B LLM (Large Language Model with 2 billion parameters)** [Source 1](https://github.com/arnaudsm/Relecture). Here, **parameters (adjustable numerical values where AI stores knowledge and makes decisions during training)** numbering 2 billion, compared to human neural networks, mean it has a very sophisticated and fast mini brain capable of perfectly handling everyday writing corrections. Based on Alibaba's open-source language model Qwen3.5, the developer fine-tuned (the process of additionally teaching an AI that has already been massively trained to better perform a specific purpose—here, spell correction) the model to specialize in contextual understanding and spelling correction [Source 1](https://github.com/arnaudsm/Relecture).

To use an analogy, instead of going through the cumbersome procedure of asking a head chef at a massive hotel (large cloud AI) to fry a simple egg, it is like having a dedicated cook tailored to your home kitchen (2B local model) catch typos quickly and accurately whenever needed.

---

## Current Status: Lightweight, Fast, and Battery-Conscious Technological Achievement

The secret behind how this project transcended a mere interesting idea to be born as an app you can actually use every day lies in meticulous technical optimization. No matter how good privacy is, if the computer slows down or fans spin like crazy, practicality drops.

To implement the app, the developer chose **Rust (a systems programming language boasting memory safety and blazing fast execution speed)** and **libadwaita (a design system supporting lightweight and sophisticated UI creation in the Linux ecosystem)** [Source 1](https://github.com/arnaudsm/Relecture). Through this, unnecessary heaviness of the program itself was eliminated, keeping it as lightweight as possible [Source 1](https://github.com/arnaudsm/Relecture).

In addition, by utilizing **llama.cpp (a lightweight inference tool that enables fast and efficient execution of large language models even on low-spec devices or personal computers)**, it is designed to run smoothly with **less than 1.7 GB of RAM** despite being a large language model [Source 1](https://github.com/arnaudsm/Relecture). This is a level that can run comfortably without memory shortage concerns even on modern smartphones or budget laptops.

Furthermore, to prevent rapid battery drainage when running on laptops, hardware acceleration (a technology that delegates heavy computations from the CPU to graphics cards or dedicated chipsets to reduce power consumption and increase speed) is utilized as much as possible, and sentence-level caching (a technique that temporarily stores the result of a computed or checked process so that identical sentences appearing again are retrieved instantly to increase speed) is aggressively introduced to maintain speed when handling voluminous documents [Source 1](https://github.com/arnaudsm/Relecture).

---

## What's Next?

The 2B model-based spell checker unveiled this time is an excellent beacon showing the direction on-device AI should take. Without resting on their laurels, the developer is seriously considering training an even lighter model directly from scratch [Source 1](https://github.com/arnaudsm/Relecture).

It is expected that an ultra-mini model around the 500 million parameter (500M) level is theoretically quite feasible, and community expectations are high on whether an even lighter model can deliver practical-level grammar correction [Source 1](https://github.com/arnaudsm/Relecture). We can fully anticipate a future where on-device correction tools operating perfectly without personal data leak concerns become popularized even on smartphones or low-spec tablets.

---

## MindTickleBytes AI Journalist Perspective

In an era where cloud seemed poised to swallow everything, the emergence of on-device AI quietly guarding privacy within our devices is very welcome news. Just like this project proving that bigger and more expensive models are not always the only answer, we hope technology evolves in a direction that protects user rights and safety. May the warm rebellion of local AI safely guarding even your smallest letters spread across the entire world.

---

## References

1. [Show HN: Trained a 2B LLM for multilingual grammar checking](https://github.com/arnaudsm/Relecture)
2. [Show | Hacker News](https://news.ycombinator.com/show)