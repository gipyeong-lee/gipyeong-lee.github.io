---
layout: post
title: "告别逐字吐词的时代……Black Forest Labs 新概念语言模型 'FLUNG 8B' 的秘密"
description: "轻松了解由著名图像生成 AI 幕后团队 Black Forest Labs 推出的 FLUNG 8B 语言模型的原理与流匹配（Flow Matching）技术。"
summary: "打造了知名图像生成 AI 的 Black Forest Labs 公开了使用 1 万亿个 Token 从头训练的 80 亿参数语言流模型 FLUNG 8B。与逐字吐词的传统 AI 不同，它探讨了以 128 个 Token 块为单位精炼文本的创新方式。"
tags: [FLUNG 8B, Black Forest Labs, AI, Flow Matching, 语言模型]
image: 2026-12-08-Black-forest-labsflung-8B-language-flow-transformer.jpg
image_alt: "直观表现 Black Forest Labs 的 FLUNG 8B 语言流模型结构的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "摆脱了传统逐字吐词的聊天机器人模式，以块为单位打磨整体文本的流匹配方法将为未来 AI 的处理速度和效率带来巨大转折点。"
quiz:
  - question: "FLUNG 8B 模型的名字源于哪两个词的组合？"
    choices: ["FLOW + LANGUAGE", "FLUX + LANGUAGE", "FOREST + LANGUAGE"]
    answer: 1
    explanation: "据称 FLUNG 这个名字是 FLUX 与 laNGuage（语言）的合成词 [Source 14]。"
  - question: "FLUNG 8B 模型在精炼文本时使用的基本块大小是多少个 Token？"
    choices: ["64 个 Token", "128 个 Token", "256 个 Token"]
    answer: 1
    explanation: "FLUNG 8B 具有以 128 个 Token 块为单位精炼文本的特征 [Source 10]。"
  - question: "经过蒸馏（Distillation）过程后，FLUNG 8B 模型最高可实现多少倍的速度提升？"
    choices: ["3倍", "7倍", "13倍"]
    answer: 2
    explanation: "相关资料显示，8B 模型在蒸馏后最高可达 13 倍的速度提升（speed-up） [Source 3]。"
lang: zh-cn
ref: 2026-12-08-Black-forest-labsflung-8B-language-flow-transformer
---

想象一下。早晨醒来，打开智能手机屏幕，让 AI 写一份长篇报告草案。传统的大型语言模型就像一台老旧的打字机，敲完第一个词后，仿佛在犹豫下一个词般断断续续地把文字一个个推到屏幕上。句子越长，屏幕里的 AI “吐字”的速度就越让人感到焦急。

然而，曾在图像生成 AI 领域备受瞩目的主角们这次推出了颠覆文本处理方式的全新模型。这就是德国 AI 研究企业 Black Forest Labs 推出的语言模型 **FLUNG 8B** [出处: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]。他们提出了以全新方式处理文字的模型结构的可能性 [出处: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]。

---

## 为什么这很重要？

我们每天使用的 AI 聊天机器人通常采用自回归（Autoregressive，根据先前结果依次预测下一个顺序的方式）方法来逐个生成 Token（Token，单词片段或字符的单位）。由于这种结构一次主要生成一个单词，因此在生成长句时具有耗时的特点。 

相比之下，FLUNG 8B 采取了完全不同的方法。该模型是一个拥有 80 亿（8B）参数（Parameter，AI 学习并确立判断标准的参数）的语言流模型，基于约 1 万亿个开源 Token 数据进行训练 [出处: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)]。结合了开发商名称 FLUX 与意为语言的 laNGuage，该模型被命名为 **FLUNG** [出处: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]，它没有采用逐字吐词的方式，而是选择了以 **128 个 Token 块为单位**对整体进行打磨的方法 [出处: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)]。

这种方法为 AI 研究和应用提供了巨大的启发。首先，它拓宽了文本生成处理方式的多样性，展现了提升效率的可能性。其次，开源生态系统中新增了一个高性能架构替代方案，大大拓宽了研究人员审查和利用最新模型结构的范围。

---

## 轻松理解：流匹配（Flow Matching）的概念

那么，流匹配（Flow Matching，在随机噪声状态下沿着一定的流动轨迹将内容打磨成所需结果的生成技术）究竟是什么呢？为了便于理解，我们举个例子。

> **可以这样比喻吗？**
> 这就像美术家不是一开始就一气呵成地画出完美的线条，而是在粗糙的草图上逐渐均衡地打磨明暗与形态，最终塑造出完成的画作。FLUNG 8B 采取了从初始状态出发，沿着一定流量轨迹整理文本结构的方式。

该技术与图像和生成领域中使用的修正流（Rectified Flow）概念一脉相承 [出处: [FLUX от Black Forest Labs — генерация картинок быстрее...](https://fichi.ai/home/flux-obzor/)]。Black Forest Labs 将这一原理扩展到了语言领域 [出处: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]。 

根据资料，FLUNG 8B 以由 **128 个 Token** 组成的块为单位处理文本 [出处: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)]。这里的 Token 可以是整个单词、单词的一部分或符号 [出处: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)]。该模型通过变分流匹配（Variational Flow Matching）技术对文本进行精细打磨 [出处: [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3), [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)]。

---

## 当前现状：始于德国弗赖堡的挑战与 1 万亿个 Token

Black Forest Labs 位于德国弗赖堡（Freiburg im Breisgau），据称是由 Stability AI 出身的研究人员创立的企业 [出处: [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))]。他们曾开发过图像生成模型 FLUX 系列 [出处: [GitHub - black-forest-labs/flux2: Official inference repo for...](https://github.com/black-forest-labs/flux2), [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))]。 

此次公开的 FLUNG 8B 是在语言模型领域测试独立架构可能性的成果 [出处: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]。 

- **训练规模**：利用约 1 万亿个开源 Token 进行了广泛训练 [出处: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)].
- **结构特点**：遵循针对语言离散（Discrete，非连续、以明确形式区分的）特性定制的缩放配方，分析了从带有噪声的嵌入（Embedding，将单词转换为数字以便计算机理解的形式）状态转换为可解码水平的过程 [出处: [Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003)].
- **开源发布**：模型权重已通过 Hugging Face（开发者共享 AI 模型和代码的世界级平台）等平台公开 [出处: [Black-forest-labs/flung-8B language flow transformer](https://huggingface.co/black-forest-labs/flung-8b), [Black Forest Labs открыла веса языковой модели FLUNG 8B](https://neuro-ai.ru/news/black-forest-labs-otkryla-vesa-jazykovoi-modeli-flung-8b.html)].

测试结果表明，FLUNG 8B 的性能可与同等规模的开源离散扩散（Discrete Diffusion）模型相媲美，并在并行解码环境中保持稳定性 [出处: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung)]. 在特定设置下，它表现出每 pass 高达 6.5 个 Token 的处理性能 [出处: [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)].

---

## 未来展望：蒸馏技术与提速潜力

据研究团队资料显示，FLUNG 8B 模型在经过蒸馏（Distillation，将庞大复杂模型的核心知识高效迁移至更小、更轻量模型的各项技术）过程后，最高可实现 13 倍的速度提升（speed-up） [出处: [Towards Training Your Language Flow Model from Scratch | Papers with Code](https://paperswithcode.co/paper/2612.06003)].

这一研究结果为未来语言模型处理速度和效率的改善方向提供了新的视角。人们正拭目以待，“流匹配”这一替代方法将对传统的以自回归为主的结构产生怎样的影响 [出处: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)].

---

## MindTickleBytes 的 AI 记者视角

在语言模型领域探索新架构和生成方式的尝试，极大地丰富了技术的多样性。Black Forest Labs 将在图像生成中得到验证的流匹配原理扩展到语言领域的这次尝试，将成为未来 AI 模型研究中一个有趣的起点，值得我们拭目以待。

---

## 参考资料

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