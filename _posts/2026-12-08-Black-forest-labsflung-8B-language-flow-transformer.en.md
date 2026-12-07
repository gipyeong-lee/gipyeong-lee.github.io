---
layout: post
title: "Gone are the days of spitting out words one by one... The secret behind Black Forest Labs' new language model 'FLUNG 8B'"
description: "A simple look at the principles and Flow Matching technology of FLUNG 8B, a language model released by Black Forest Labs, creators of the famous image generation AI."
summary: "Black Forest Labs, creators of the famous image generation AI, has released FLUNG 8B, an 8-billion parameter language flow model trained from scratch on 1 trillion tokens. Unlike traditional AIs that spit out text one character at a time, we explore the innovative approach of refining text in 128-token blocks."
tags: [FLUNG 8B, Black Forest Labs, AI, Flow Matching, Language Model]
image: 2026-12-08-Black-forest-labsflung-8B-language-flow-transformer.jpg
image_alt: "An illustration intuitively representing the structure of Black Forest Labs' FLUNG 8B language flow model"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Moving away from the traditional chatbot method of spitting out words one by one, the flow matching approach of refining entire text blocks is expected to mark a major turning point in AI processing speed and efficiency."
quiz:
  - question: "What combination of two words does the name of the FLUNG 8B model originate from?"
    choices: ["FLOW + LANGUAGE", "FLUX + LANGUAGE", "FOREST + LANGUAGE"]
    answer: 1
    explanation: "The name FLUNG is known to be a combination of FLUX and laNGuage [Source 14]."
  - question: "What is the default block size (in tokens) used by the FLUNG 8B model when refining text?"
    choices: ["64 tokens", "128 tokens", "256 tokens"]
    answer: 1
    explanation: "FLUNG 8B features the characteristic of refining text in units of 128 token blocks [Source 10]."
  - question: "After undergoing the distillation process, what is the maximum speed-up recorded by the FLUNG 8B model?"
    choices: ["3x", "7x", "13x"]
    answer: 2
    explanation: "According to related data, the 8B model can reach a maximum speed-up of up to 13x after distillation [Source 3]."
lang: en
ref: 2026-12-08-Black-forest-labsflung-8B-language-flow-transformer
audio: 2026-12-08-Black-forest-labsflung-8B-language-flow-transformer.en.mp3
industry: creative
---

Imagine waking up in the morning, turning on your smartphone screen, and asking AI to draft a long report. Traditional large language models type like an old typewriter, stuttering and pushing letters onto the screen one by one, as if pondering the next word. You've probably felt frustrated at least once by how slowly the AI pushes out text as sentences get longer.

However, the key figures who drew attention in the field of image generation AI have now introduced a completely new model that turns text processing methods upside down. It is **FLUNG 8B**, a language model unveiled by German AI research company Black Forest Labs [Source: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]. They are presenting the potential of a model structure that handles text in a completely new way [Source: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)].

---

## Why does this matter?

The artificial intelligence chatbots we use every day typically use an autoregressive approach (predicting the next sequence one by one based on previous results) that sequentially generates tokens (units of word fragments or characters). Because of its structural nature, this method generates mostly one word at a time, which takes time when generating long sentences.

On the other hand, FLUNG 8B takes a completely different approach. This model is an 8-billion (8B) parameter language flow model trained on approximately 1 trillion open-source token data [Source: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)]. Named **FLUNG**—combining the developer name FLUX and laNGuage [Source: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]—this model chooses to refine the entire text in **units of 128-token blocks** instead of spitting it out character by character [Source: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)].

This approach provides significant implications from an AI research and application perspective. First, it broadens the diversity of text generation processing methods and demonstrates the potential for efficiency improvements. Second, by adding a new high-performance architecture alternative to the open-source ecosystem, researchers gain a vastly expanded scope to review and utilize state-of-the-art model structures.

---

## Easy to Understand: The Concept of Flow Matching

So, what is Flow Matching (a generative technique that refines random noise into a desired output along a certain flow and trajectory)? To help understand, let's use an analogy.

> **How can we put it into perspective?**
> It is like an artist not drawing a perfect stroke all at once from the beginning, but gradually balancing shading and shape over a rough sketch to sculpt the finished artwork. FLUNG 8B starts from an initial state and follows a certain flow to organize the structure of the text.

This technology shares context with the Rectified Flow concept used in the image and generation fields [Source: [FLUX от Black Forest Labs — генерация картинок быстрее...](https://fichi.ai/home/flux-obzor/)]. Black Forest Labs extended this principle to the language domain [Source: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]. 

According to the data, FLUNG 8B handles text in block units consisting of **128 tokens** [Source: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)]. Here, tokens can be entire words, parts of words, or symbols [Source: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)]. The model refines text intricately through Variational Flow Matching techniques [Source: [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3), [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)].

---

## Current Status: The Challenge Started in Freiburg and 1 Trillion Tokens

Black Forest Labs is located in Freiburg im Breisgau, Germany, and is known to be founded by researchers formerly from Stability AI [Source: [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))]. They have a background in developing the image generation model FLUX series [Source: [GitHub - black-forest-labs/flux2: Official inference repo for...](https://github.com/black-forest-labs/flux2), [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))]. 

The newly unveiled FLUNG 8B is a result testing the potential of independent architecture even in the language model domain [Source: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]. 

- **Training Scale**: Extensively trained utilizing approximately 1 trillion open-source tokens [Source: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)].
- **Structural Characteristics**: Follows a scaling recipe tailored to the discrete nature of language, analyzing the process of converting from noisy embeddings (a form where words are converted into numbers so computers can understand) to a decodable level [Source: [Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003)].
- **Open Source Release**: Model weights are released via platforms like Hugging Face (a global platform where developers share AI models and code) [Source: [Black-forest-labs/flung-8B language flow transformer](https://huggingface.co/black-forest-labs/flung-8b), [Black Forest Labs открыла веса языковой модели FLUNG 8B](https://neuro-ai.ru/news/black-forest-labs-otkryla-vesa-jazykovoi-modeli-flung-8b.html)].

According to test results, FLUNG 8B shows comparable performance to discrete diffusion models of similar scale and maintains stability in parallel decoding environments [Source: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung)]. In certain settings, it exhibits processing performance of up to 6.5 tokens per pass [Source: [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)].

---

## Future Outlook: Distillation Technology and Speed-up Potential

According to the research team's data, the FLUNG 8B model is reported to be able to reach a maximum speed-up of up to 13x when undergoing distillation (a technology that efficiently transfers core knowledge from a huge and complex model to a smaller, lighter model) [Source: [Towards Training Your Language Flow Model from Scratch | Papers with Code](https://paperswithcode.co/paper/2612.06003)].

These research results provide a fresh perspective on the direction of improving processing speed and efficiency in language models. Expectations are high on how the alternative approach of 'flow matching' will impact the existing autoregressive-centric structure [Source: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)].

---

## MindTickleBytes' AI Journalist Perspective

Attempts to explore new architectures and generation methods in the language model field greatly contribute to expanding technical diversity. This latest attempt by Black Forest Labs to extend the proven principles of flow matching from image generation to language is well worth watching with warm interest as an exciting starting point for future AI model research.

---

## References

1. [Black-forest-labs/flung-8B language flow transformer](https://huggingface.co/black-forest-labs/flung-8b)
2. [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung)
3. [Towards Training Your Language Flow Model from Scratch | Papers with Code](https://paperswithcode.co/paper/2612.06003)
4. [4 декабря Black Forest Labs представила веса языковой... | Дзен](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)
5. [Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003)
6. [GitHub - black-forest-labs/flux2: Official inference repo for...](https://github.com/black-forest-labs/flux2)
7. [FLUX от Black Forest Labs — генерация картинок быстрее...](https://fichi.ai/home/flux-obzor/)
8. [Black Forest Labs представила FLUNG 8B с генерацией... | Дзен](https://dzen.ru/a/axWykXoZwQQaeQmk)
9. [Black Forest Labs открыла веса языковой модели FLUNG 8B](https://neuro-ai.ru/news/black-forest-labs-otkryla-vesa-jazykovoi-modeli-flung-8b.html)
10. [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))
11. [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)