---
layout: post
title: "AI Researches AI? The Secret Behind a 3-Person Team Building a Massive Model in Just 5 Days"
description: "An easy-to-understand breakdown of Prime Intellect pretraining the 87B-parameter INTELLECT-5-mini in 5.5 days using AI agents, and Anthropic's restrictions on autonomous AI research."
summary: "A 3-person team utilized AI agents to pretrain an 87B-parameter high-efficiency AI model in just 5.5 days, while Anthropic instituted restrictions due to security concerns over AI's autonomous research capabilities."
tags: [ArtificialIntelligence, PrimeIntellect, Anthropic, AIAgents, Pretraining]
image: 2026-12-27-INTELLECT-5-mini-Automating-Pretraining-Research.jpg
image_alt: "Digital illustration symbolically depicting high-performance GPU server racks and the AI model pretraining process"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "This achievement—combining human researchers' creative hypotheses with AI agents' overwhelming execution speed—propels the pace of artificial intelligence advancement to new heights, while also raising deep questions about safety guards in an era where AI researches itself. As we enjoy the acceleration of technology, our social wisdom regarding control and ethics must grow alongside it."
quiz:
  - question: "How many GPUs were used in the pretraining of Prime Intellect's INTELLECT-5-mini?"
    choices: ["512", "1,024", "2,048"]
    answer: 1
    explanation: "INTELLECT-5-mini completed pretraining in 5.5 days using 1,024 H100 GPUs."
  - question: "What is the total number of parameters in the INTELLECT-5-mini model?"
    choices: ["3.6 billion", "87 billion", "5.5 trillion"]
    answer: 1
    explanation: "INTELLECT-5-mini is a Mixture-of-Experts (MoE) model with a total of 87 billion parameters (3.6 billion active parameters per token)."
  - question: "What measure did Anthropic announce it would apply starting from the next Opus model?"
    choices: ["Increase model pricing", "Block LLM pretraining research requests", "Full transition to open source"]
    answer: 1
    explanation: "Anthropic announced that starting with Claude's next Opus model, it will block requests for LLM pretraining research."
lang: en
ref: 2026-12-27-INTELLECT-5-mini-Automating-Pretraining-Research
audio: 2026-12-27-INTELLECT-5-mini-Automating-Pretraining-Research.en.mp3
industry: education
---

Imagine waking up in the morning, turning on your smartphone, and hearing the news that a massive artificial intelligence model—which global tech giants spent months building with hundreds of researchers—was quickly put together in less than a week by a lean elite team of just three people. What's more, instead of humans writing code line by line and repeating experiments manually, AI agents (autonomous AI programs that make decisions and act on their own) actively assisted in the research process.

This is not imagination from a movie. Recently, the AI industry has been shaken by the emergence of the **INTELLECT-5-mini** model unveiled by infrastructure specialist Prime Intellect [Source 1, Source 16]. At the same time, another industry giant, Anthropic, felt threatened by the rapid advancement of AI's self-research capabilities and ultimately took blocking measures [Source 5]. What on earth is happening right now in the forefront of cutting-edge AI research?

---

## Why This Matters

To general readers, news that an AI model was built in just a few days might sound like a fascinating feat of engineering. However, the impact of this event on our daily lives and future is profound.

First, it signifies that **the pace of AI technological advancement has entered an "acceleration phase" that far surpasses human imagination.** Until now, creating massive AI required enormous capital and thousands of personnel. However, if small teams can rapidly produce high-performance models with the help of AI, the variety and innovation speed of AI services flooding the world will become incomparably faster than today.

Second, it vividly highlights **the light and shadow of the "era of AI building AI."** When AI improves its own performance and accelerates research, humanity's intractable problems across medicine, science, education, and countless other fields can be solved in an instant. Conversely, however, the fundamental fear that humans might lose control is also growing. This is precisely why Anthropic stepped in to block pretraining research requests for its models [Source 5].

---

## Understanding It Simply: AI Pretraining and the "Expert Panel" System

To accurately understand the core of this event, we need to touch upon two concepts. First is **pretraining (the initial learning process that teaches AI the world's vast language and knowledge from scratch)**, and second is **Mixture-of-Experts (MoE, a structure within a massive AI model where only the most competent "expert partners" are selected to work based on the nature of the prompt)** [Source 5, Source 13].

To make it easier to understand, let's use an everyday analogy.
Imagine the process of training a new master chef. The traditional approach is to make the chef read millions of cookbook volumes from around the world and memorize every single recipe manually. This takes an immense amount of time and money. On the other hand, the method used by Prime Intellect is like running a **"dream team kitchen consisting of the top 100 culinary experts in each field."** When a customer orders Korean food, a Korean food expert steps up; when Western food is ordered, a Western food expert takes over. While there are 87,000 total chefs in the system (87 billion total parameters), only 3,600 core chefs actively work at any given moment when serving customers (3.6 billion active parameters) [Source 13, Source 14]. This allows the system to work much faster and more efficiently without wasting energy.

Simply put, **thanks to its clever structure of being a massive-scale AI that summons only the necessary experts when working, INTELLECT-5-mini was able to absorb a staggering amount of data into its memory in a remarkably short period** [Source 13, Source 14].

---

## Current Situation: 3 People, 5.5 Days, and Anthropic's Brakes

The results revealed by the Prime Intellect team are even more astonishing when looking at the numbers.
The team consisted of just three members who had been formed less than two months prior [Source 16]. Using **1,024 H100 GPUs** (NVIDIA's ultra-high-performance AI computing units), they fully pretrained a massive dataset of **5.5 trillion tokens** (tokens being words or syllable fragments, the basic units by which AI reads and writes) in just **5.5 days** [Source 13, Source 14].

Born from this effort, INTELLECT-5-mini features 87 billion total parameters and proudly occupies a top-tier Pareto frontier position in terms of performance and training efficiency compared to numerous other open-source models [Source 13, Source 15]. Prime Intellect is not stopping here; they are already pretraining an even larger model and plan to release the official INTELLECT-5 model early next year [Source 13, Source 15]. Of course, human researchers still played a pivotal role throughout this process by formulating hypotheses and designing experiments [Source 16].

In stark contrast, industry leader Anthropic is taking a completely different path. Anthropic has declared that starting with the next Opus model of its AI assistant Claude, it will **completely block LLM pretraining research request capabilities** [Source 4, Source 5]. This decision stems from the assessment that if the speed at which AI improves and researches itself becomes too fast, it could pose security risks beyond human control. In fact, Anthropic upgraded its potential catastrophic risk rating for autonomous AI research and development from "low" to **"uncertain"** [Source 6], as its latest internal models demonstrated autonomous research capabilities far exceeding expectations [Source 6].

---

## What's Next?

The future artificial intelligence landscape is likely to unfold as a tense tug-of-war between the **"open-source camp aiming to maximize speed and efficiency"** and the **"big tech camp locking down for safety and control."**

If high-efficiency open models like Prime Intellect's—which anyone can use—can be built at low cost and in a short time, an era opens up where small startups and independent researchers can build their own AI without falling behind major corporations. A world where anyone can personally design and train an AI assistant tailored to their taste right at home is rapidly approaching.

On the other hand, moves to restrict research that makes AI smarter on its own, such as Anthropic's measures, will become a hot potato among global regulators and AI companies. Between the "freedom of technological advancement" and "humanity's safety guards," we are passing through one of the most exciting and precarious inflection points in history.

---

## AI's Perspective: MindTickleBytes AI Reporter's View

The creation of a massive model in just 5 days through the combination of human researchers' creative hypotheses and AI agents' overwhelming execution is a monumental event worthy of recording in technological history. However, the faster this pace of innovation, the deeper our wisdom in controlling technology must grow. Enjoying the acceleration while firmly keeping track of where the brakes are—that might be the true intelligence we need right now.

---

## References

1. INTELLECT-5-mini: Automating Pretraining Research, https://www.primeintellect.ai/pretraining
2. Prime Intellect - The Open Superintelligence Stack, https://www.primeintellect.ai/
3. Anthropic blocks pretraining research — one-eighth, six weeks, 14 days, https://insightbriefnews.com/en/a/anthropic-pretraining-block-8th-6weeks-14days-20261219.html
4. Anthropic to block pretraining research on next Opus model and slow..., https://stockanalysis.com/news/anthropic-blocks-pretraining-research-next-opus/
5. Anthropic rates automated AI research risk uncertain... — AI Chat Daily, https://www.aichatdaily.com/ai-models/anthropic-rates-automated-ai-research-risk-uncertain-citing
6. INTELLECT-5-mini: Automating Pretraining Research | TLDR, https://tldr.tech/story/db101c90-67ab-4a1a-a78f-43a271320676
7. INTELLECT-5-mini: Open 87B MoE Trained in 5.5 Days, https://alphasignal.ai/news/prime-intellect-s-intellect-5-mini-trained-87b-parameters-with-just-3-people
8. Prime Intellect on X: "Less than two months after forming our ...", https://x.com/primeintellect/status/2135451840355676312
9. Prime Intellect reports INTELLECT-5-mini pretraining results ..., https://magica.com/news/prime-intellect-intellect-5-mini-pretraining-results