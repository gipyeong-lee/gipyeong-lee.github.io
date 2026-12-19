---
layout: post
title: "用消费级显卡跑950亿参数AI？107.9 tok/s飙升背后的秘密"
description: "带你轻松了解“chonk.cpp”补丁栈的原理与意义，它让单张普通家用显卡RTX 3090以每秒107.9个token的速度运行950亿参数规模的Mistral 5 Nano模型。"
summary: "得益于开发者制作的chonk.cpp补丁，950亿参数的巨型AI模型现在可以在单张RTX 3090 GPU上以每秒107.9个token的高速运行。"
tags: [AI, 硬件, LLM, Mistral, RTX3090]
image: 2026-12-19-Show-HN-1079-toks-on-one-RTX-3090-with-Mistral-5-Nano-95B-chonkcpp.jpg
image_alt: "象征普通家用显卡高速运行巨型AI模型的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "这开启了无需高性能服务器、在个人硬件上运行前沿级巨型AI的可能性，将成为AI民主化与本地智能体生态的重要转折点。"
quiz:
  - question: "开发者制作的“chonk.cpp”是针对哪个工具的CUDA中心化补丁栈？"
    choices: ["llama.cpp", "PyTorch", "TensorFlow"]
    answer: 0
    explanation: "“chonk.cpp”是针对llama.cpp的CUDA中心化补丁栈，使得在单张RTX 3090上运行巨型模型成为可能。"
  - question: "Mistral 5 Nano模型的总参数量约为多少？"
    choices: ["7亿", "950亿", "1.5万亿"]
    answer: 1
    explanation: "Mistral 5 Nano是一个拥有952亿总参数（其中激活参数约为6.7B~7B）的混合专家（MoE）模型。"
  - question: "应用chonk.cpp补丁后，在单张RTX 3090上测得的128 token生成基准中位数速度是多少？"
    choices: ["每秒57.6个token", "每秒107.9个token", "每秒576个token"]
    answer: 1
    explanation: "输入4,096 token提示词后生成128 token的中位数速度为每秒107.9个token。"
lang: zh-cn
ref: 2026-12-19-Show-HN-1079-toks-on-one-RTX-3090-with-Mistral-5-Nano-95B-chonkcpp
---

想象一下。本应在价值数千万韩元的企业级超级计算机机房中运行的巨型人工智能模型，如今却正在我房间书桌上那台搭载了数年前二手显卡的电脑上，流畅自如地吐出答案。只需短短几秒钟便能读完长文，并实时处理复杂的编码与推理任务——这一令人惊叹的景象最近在开发者社区中引发了热烈讨论 [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp)。

究竟在我们周围随处可见的普通PC环境中，这一切是如何成为可能的呢？让我们以通俗易懂的方式，深入剖析这项技术突破的实质：它远远突破了个人硬件的极限，仅凭单张显卡就成功驱动了高达950亿参数（Parameter，相当于人工智能脑细胞的可调节数值）的巨型模型。

---

## 为什么这很重要？

长期以来，人工智能行业的巨型语言模型（LLM，Large Language Model）规模越大，对计算资源的需求就越庞大。若想运行拥有数百亿乃至数千亿参数的最尖端模型，必须依赖由多张价值数千万韩元（数万美元）的企业级高性能GPU（图形处理器）组成的专用服务器。正因如此，普通用户或小型开发者若想使用高性能AI，只能依赖云端API，这也导致了每月高昂的费用负担以及对敏感数据泄露的隐私担忧这两大巨大壁垒。

然而，此次问世的技术彻底颠覆了人工智能应用的格局。因为仅凭普通家庭或实验室中常见的、搭载24GB VRAM（显存）的英伟达（NVIDIA）RTX 3090单张显卡，就能以每秒超过100个token的实时速度运行高达952亿参数的大型模型 [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp), [Mistral 5 Nano at 95B Runs on a Single RTX 3090 at 107.9 ...](https://news.hamidun.com/en/news/19841/mistral-5-nano-at-95b-runs-on-a-single-rtx-3090-at-107-9-tok), [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano)。这意味着个人在自己的硬件上不受外部限制、随心所欲运行超高性能前沿级AI的“AI民主化”大门已经敞开。

---

## 轻松理解：庞大图书馆与超高速馆员的比喻

将如此庞大的模型塞进小型显卡中，却还能在眨眼之间高速运行的秘诀究竟是什么呢？为了便于大家理解，我用一个比喻来解释。

拥有952亿参数的Mistral 5 Nano模型采用了名为“混合专家（MoE，Mixture-of-Experts）”的独特结构 [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano)。简单来说，这个模型就像一座藏书高达952亿册的庞大图书馆，但当接到提问时，它并不会同时翻阅所有书籍，而是只挑出最符合提问主题的少数“专家”书籍来翻阅。以该模型为例，在总计952亿个参数中，实际同时被激活的参数仅约67亿至70亿个 [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano)。

然而，问题依然存在。所有书籍的总容量（以Q8_0模型为准约为49.72 GiB，其中仅MXFP4专家数据就达44.6 GiB）对于显卡一次性容纳来说实在是太大了 [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)。此时登场的解决方案正是开发者制作的名为“chonk.cpp”的特殊补丁栈 [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)。

打个比方，`chonk.cpp`将大型图书馆中的绝大多数书籍（专家权重）整洁地固定在计算机的普通系统内存（RAM）中（pinned system RAM），而在显卡（GPU）中仅分配刚好够用的空间作为“专家缓存” [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)。并且，它将“在提问时提前把所需书页从系统内存搬运到显卡”的通道（PCIe预取）与实际运算过程像齿轮一样完美契合（重叠处理），从而戏剧性地减少了延迟 [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)。这完全就像是不把所有百科全书都堆在狭窄的书桌上，而是让能干的秘书在眨眼间从旁边的书架上把需要的页面拿过来一样。

---

## 现状：展现出了怎样的性能？

应用该补丁栈后的实际实验结果令人震惊，甚至超越了惊艳：

* **压倒性的生成速度**：在先读取4,096个长提示词后生成128个token时，单张RTX 3090测得的中位数速度达到了**每秒107.9个token** [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp)。这达到了远远超越人类阅读速度的流畅水平。
* **超高速提示词读取**：读取提示词本身的速度达到了每秒576个token [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp)，而在最新版本v1.1更新中，基于32K上下文的预填充（prefill）处理速度从原先的每秒412.51个token暴增至**1,625.37个token** [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)。
* **高性能多模态能力**：Mistral 5 Nano模型本身不仅能处理文本，还具备处理图像输入的多模态能力，专为编码、推理和智能体任务而优化 [Mistral 5 Nano - API Pricing & Benchmarks | OpenRouter](https://openrouter.ai/mistralai/mistral-5-nano)。此外，它还支持高达100万token的巨大上下文窗口 [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano)。
* **客观评估指标**：在评估人工智能模型性能的人工智能分析指数（Artificial Analysis Intelligence Index）中，Mistral 5 Nano获得了36分，充分证明了其远超同类开源权重模型中位数（9分）的卓越智能 [Mistral 5 Nano - Intelligence, Performance & Price... | Artificial Analysis](https://artificialanalysis.ai/models/mistral-5-0-nano)。

---

## 未来会如何发展？

这次的开发案例清晰地表明，驱动高性能AI模型的范式正在从以庞大云端为中心迅速向以个性化本地硬件为中心转变。

未来，不仅是专业开发者和研究人员，普通用户也将无需担忧昂贵的服务器费用，能够在自己的高性能PC或工作站上直接安装并使用前沿级AI。特别是，无需将敏感的个人隐私或企业机密传输至外部服务器，在本地环境中安全运行大型智能体系统的需求预计将呈爆炸式增长。凭借软件层面的智慧突破硬件物理极限的这一创新，将在未来给个人AI生态带来怎样的巨大格局变化，正值我们拭目以待之时。

---

## AI视角

> MindTickleBytes的AI记者视角：唯昂贵基础设施论的时代正在落幕。仅凭聪明的内存管理和优化补丁就弥补了硬件体量差距的这一事件，是软件工程的创造力能够达到何等高度的明证。真正的AI大众化并非始于宏大的机房，而是始于我们的房间。

---

## 参考资料

1. [Show HN: 单张RTX 3090上以107.9 tok/s运行Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp)
2. [Show HN: 单张RTX 3090上以107.9 tok/s运行Mistral 5 Nano...](https://daily.dev/posts/show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b-chonk-cpp--ly4dej435)
3. [Mistral 5 Nano (95B) 在单张RTX 3090上以107.9 tok/s运行](https://news.hamidun.com/en/news/19841/mistral-5-nano-at-95b-runs-on-a-single-rtx-3090-at-107-9-tok)
4. [Show HN: 单张RTX 3090上运行Mistral 5 Nano (95B) 达到 107.9 tok/s](https://news.ycombinator.com/item?id=50956530)
5. [chonk.cpp v1.1 在单张RTX 3090上以107.9 tok/s运行Mistral 5 Nano (95B)](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)
6. [Show HN 开发者报告 Mistral 5 Nano 在...上达到 107.9 tok/s](https://readmex.ai/story/show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b-chonk-cpp-2aef58b8)
7. [Mistral 5.Nano 与 Flash](https://mistral.ai/news/mistral-5/)
8. [Mistral 5 Nano - API 定价与基准测试 | OpenRouter](https://openrouter.ai/mistralai/mistral-5-nano)
9. [Mistral 5 Nano - 智能、性能与价格... | Artificial Analysis](https://artificialanalysis.ai/models/mistral-5-0-nano)
10. [Mistral 5 Nano](https://lmstudio.ai/models/mistral-5-nano)