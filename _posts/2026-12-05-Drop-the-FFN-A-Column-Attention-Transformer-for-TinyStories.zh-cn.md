---
layout: post
title: "AI的脑海中抽出巨大部件？‘Drop the FFN’与超小型语言模型的秘密"
description: "探讨去除或精简大型语言模型核心部件FFN的实验，以及仅用不到1千万参数就能写出童话般流畅文章的 TinyStories 研究的全貌。"
summary: "了解试图在Transformer架构中移除或替代独立转换单词的FFN部件的最新研究，以及受儿童语言习得过程启发、用不到5千万参数创作出完美语法故事的超小型AI实验。"
tags: [AI, Transformer, TinyStories, FFN, MachineLearning]
image: 2026-12-05-Drop-the-FFN-A-Column-Attention-Transformer-for-TinyStories.jpg
image_alt: "象征超小型AI模型与Transformer架构的极简直观插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "在一个认为唯有规模庞大才是正解的AI世界里，果断删减核心部件并探索基本原理的尝试，对于技术的持续发展至关重要。"
quiz:
  - question: "在 Transformer 架构中，负责掌握单词之间相互依存关系的核心非嵌入（Non-embedding）部件是什么？"
    choices: ["前馈神经网络 (FFN)", "注意力机制 (Attention)", "字节对分词器 (BPE Tokenizer)"]
    answer: 1
    explanation: "注意力机制（Attention）的作用是不论位置如何，捕捉句子中单词之间的关系和相互依存关系。"
  - question: "TinyStories 框架展示的研究结果中，正确的说明是什么？"
    choices: ["参数少于 5000 万的小型语言模型也能生成流畅且语法正确的简短故事。", "AI 模型必须拥有 1 万亿以上的参数才能造句。", "如果没有 FFN 部件，Transformer 模型将完全无法运行。"]
    answer: 0
    explanation: "TinyStories 研究证明，仅凭不到 5000 万甚至不到 1000 万的参数以及简单的结构，就能生成语法几乎完美、包含多个段落的故事。"
  - question: "'Drop the FFN' 项目旨在测试的核心创意是什么？"
    choices: ["利用通道自注意力 (Self-attention) 评分理念决定要读取的通道并替代 FFN 的作用", "将模型规模扩大 10 倍以上以实现性能最大化", "将文本数据完美转换为语音数据"]
    answer: 0
    explanation: "'Drop the FFN' 项目测试了将注意力的评分方式应用到通道级别以替代 FFN 工作的可行性。"
lang: zh-cn
ref: 2026-12-05-Drop-the-FFN-A-Column-Attention-Transformer-for-TinyStories
---

想象一下：早晨打开智能手机，让 AI 写一个讲给孩子听的短篇童话：“请写一个住在森林里的善良小兔子的故事。”AI 仅用几秒钟就能迅速完成一个充满温情、由细致段落组成且没有任何语法错误的故事。我们常常认为，这种自然的句子生成必须依赖数千亿个参数（Parameter）和庞大的超级计算机。 

然而，科学家们提出了质疑：“真的非得长得这么大吗？还是说，即使果断删减 AI 脑海结构中多余的部件，它也能同样聪明？”最近在人工智能研究界，一项极具创意的实验正在进行：将 Transformer 架构的核心部件之一——前馈神经网络（Feed Forward Network，简称 FFN）彻底移除，或者用其他方式替代 [出处 1, 出处 8]。让我们一起走进所谓的 **“Drop the FFN”** 项目与 **TinyStories** 探索世界 [出处 1, 出处 11]。

---

## 为什么这很重要？

我们今天使用的大型语言模型（LLM）正在日益庞大。搭载数千亿甚至数万亿个可调节数值（参数）的 AI 消耗着巨大的电力和高昂的成本。在手机或小型可穿戴设备等电力不足、性能受限的环境中运行巨型 AI，依然是一个巨大的难题。

打个比方，在智能手机上运行大型语言模型，就像把一辆大型货车开进狭窄的小巷里一样。发动机虽然巨大且动力强劲，但对于我们日常面对的轻量日常工作或闲聊来说，却造成了过度的资源浪费。 

如果能够从 AI 模型的骨架中删减或简化不必要的复杂部件，结果会怎样呢？我们便可以在智能手机、家用物联网（IoT）设备甚至极其廉价的芯片上，随心所欲地运行像人类小孩一样能够写出流畅、富有创意文章的超小型 AI（SLM，Small Language Model）[出处 11]。这将成为彻底保障个人隐私的端侧 AI（On-device AI）普及的关键钥匙。也就是说，它将开启一项可持续的未来，使 AI 技术超越少数巨型数据中心，渗透到我们手中的每一个设备中。

---

## 轻松理解：AI 脑部件更换项目

作为现代人工智能标准骨架的 Transformer 架构主要由两个核心非嵌入（Non-embedding）部件组成 [출처 8]。它们正是**注意力机制（Attention）**和**前馈神经网络（FFN）** [출처 8]。

打个简单的比方，Transformer 结构就像一个庞大的图书馆运营系统：
- **注意力机制（Attention）**就像坐在自习室桌前读书的学生，在阅读时把握句子中单词之间关系的“视线与连接网”。它能自主寻找并连接自己需要关注的单词 [出处 1, 出处 8]。
- 相对地，**FFN（Feed Forward Network）**则扮演着“个人工作台”的角色，让每个单词分别经历独立的非线性变换，从而加工和消化知识 [출처 8]。

> **简而言之：** 如果说 Attention 是观察“这个词和那个词有关联！”的眼睛，那么 FFN 就像是一个精米厂，深入雕琢和消化每个单词的个别含义 [출처 8]。

然而，**“Drop the FFN”** 研究团队提出了一个更大胆的疑问：“正如 Attention 让 Token（AI 识别的词块单位）利用自身的激活值来决定读取对象一样，通道（Channel）是否也能采用相同的评分方式来决定要读取的通道，并替代 FFN 的作用呢？”换句话说，这是试图果断移除复杂且沉重的 FFN 部件，或用其他轻量结构取而代之的尝试 [出处 1, 出处 9]。

除此之外，**TinyStories** 项目将 AI 学习语言的过程与人类儿童的语言习得进行了对比。研究表明，人类儿童在 13 岁之前接触到的语言暴露量还不到 1 亿个单词 [出处 11, 出处 14]。该项目证明了：无需学习庞大而复杂的整个互联网，只要利用非常简单且精炼的童话数据集，AI 就可以变得如此小巧 [출처 11, 출처 14]。孩子们阅读的童话书语法结构虽然简单且重复，但完整地包含了故事的因果关系和叙事结构。当 AI 遵循这一原理时，它同样能够在没有庞大知识百科全书的情况下运用出色的语句。

---

## 当前现状：用不到 1 千万参数编写童话

目前，开源社区和研究人员正通过各种超小型语言模型实验来验证这一创意。 

- **超小型模型惊人的流利度：** 由微软的 Ronen Eldan 等人主导的 TinyStories 框架表明，即使是参数少于 5000 万、甚至总参数不到 1000 万且仅拥有单个 Transformer 块的模型，也能够以几乎完美的语法生成由多个段落组成的多彩故事 [出处 11, 出处 12, 出处 14]。
- **各种规模的实验：** 开发者和研究人员正在测试各种超小型架构，从 656K（65.6 万）参数的极小实验模型，到 20M（2000 万）、22.7M、110M 规模的 Llama 衍生模型 [出处 3, 出处 5, 出处 16, 出处 17]。
- **替换部件的尝试：** 例如，像 `GriffithLLM-TinyStories` 这样的模型在保留 Transformer 的 Attention、Embedding、LayerNorm 等不变的同时，仅将 FFN 部分替换为逻辑门（LUTs）来测试性能 [출처 2]。此外，“Drop the FFN”项目正在通过 PyTorch 模块进行实验，用基于激活的通道混合（Channel mixing）来替代静态 FFN [출처 9]。

这些研究不仅停留在理论上，还在开源阵营中演变为积极的代码实现和模型共享，积累了实际的数据和基准测试结果。这用实证表明，只要有精炼的数据和高效的结构设计作支撑，即使模型体量很小，也能够展现出非常出色的句子生成能力 [출처 11]。

---

## 未来会怎样？

未来的人工智能发展很有可能从单纯高喊“更大、更多”的粗放式扩展（Scale-up）时代，转向追求“更小、更聪明”的精密设计（Precision design）时代。

不久的将来，我们不仅在智能手机上，还将在智能家电、可穿戴眼镜、玩具机器人等日常生活中的所有小型设备上，遇到无需连接互联网就能进行流畅自然对话的 AI。随着简化或移除 FFN 技术日益成熟，AI 将在大幅降低功耗的同时，展现出如人类童年阅读体验般纯真且富有创意的语言能力。 

在技术发展从庞大转向效率与本质探索的这一时期，超小型 AI 模型蕴含着彻底重新定义我们与人工智能共存方式的潜力。

---

## AI 的视角

MindTickleBytes AI 记者视角：在大型语言模型发展过程中沉迷于“更多参数”这一魔法的业界，TinyStories 和 FFN 轻量化研究带来了一记清新的冲击。正如儿童仅凭少量的词汇就能理解世界并创作故事一样，这也证明了 AI 同样可以通过聚焦本质的结构创新变得轻量而强大。这将成为在资源受限的环境中也能享受 AI 福祉的包容性技术发展的引水之源。

---

## 参考资料

1. [Drop the FFN – A Column Attention Transformer for TinyStories](https://github.com/jiaminres/drop-the-ffn)
2. [Monruho/GriffithLLM-TinyStories· Hugging Face](https://huggingface.co/Monruho/GriffithLLM-TinyStories)
3. [GitHub - PavDrg/TinyStories-Transformer-Small-Language-Model-20M-parameters](https://github.com/PavDrg/TinyStories-Transformer-Small-Language-Model-20M-parameters)
4. [sbartlett97/sot-phase1-tinystories-dense_half_ffn-seed123 · Pirate Face](https://pirateface.co/sbartlett97/sot-phase1-tinystories-dense_half_ffn-seed123)
5. [110M Llama on TinyStories | llamac – Weights & Biases](https://wandb.ai/capecape/llamac/reports/110M-Llama-on-TinyStories--Vmlldzo1MDUxOTE1)
6. [TinyStories by Ronen Eldan - YouTube](https://www.youtube.com/watch?v=iNhrW0Nt7zs)
7. [One Wide Feedforward is All You Need](https://arxiv.org/html/2309.01826)
8. [GitHub - jiaminres/drop-the-ffn: A PyTorch Transformer that ...](https://github.com/jiaminres/drop-the-ffn/tree/main)
9. [Study Notes: Stanford CS336 Language Modeling from Scratch ...](https://bearbearyu1223.github.io/posts/cs336-the-complete-experiment-for-tinystories-transformer/)
10. [[2305.07759] TinyStories: How Small Can Language Models Be and Still Speak Coherent English?](https://arxiv.org/abs/2305.07759)
11. [TinyStories: How Small Can Language Models Be and Still Speak Coherent English? - Microsoft Research](https://www.microsoft.com/en-us/research/publication/tinystories-how-small-can-language-models-be-and-still-speak-coherent-english/)
12. [Language Modeling, Part 6: Transformers - Connor Davis](https://www.connorjdavis.com/p/language-modeling-part-6-transformers)
13. [TinyStories Small Language Model Framework (ACL Anthology PDF)](https://aclanthology.org/2025.findings-ijcnlp.142.pdf)
14. [Aashw1n/tinystories-22M · Pirate Face](https://pirateface.co/Aashw1n/tinystories-22M)
15. [duckyblender/tinystories-656k:latest/model](https://ollama.com/duckyblender/tinystories-656k:latest/blobs/e06e68395e91)