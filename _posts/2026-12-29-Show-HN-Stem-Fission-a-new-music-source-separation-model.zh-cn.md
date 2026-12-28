---
layout: post
title: "如果能从喜欢的歌曲中抽离出纯人声？Meta公开的次世代音乐分离AI“Stem Fission”"
description: "轻松了解Meta研究团队公开的开源音乐音源分离AI模型“Stem Fission”的原理与特点，以及人声分离性能的秘密。"
summary: "Meta开发的Stem Fission是能够将音乐完美分离为人声、鼓、贝斯和其他乐器的次世代AI模型，在人类盲测中证明了其几乎难以与原版区分的性能。"
tags: [AI, 音乐分离, Meta, 开源, 技术趋势]
image: 2026-12-29-Show-HN-Stem-Fission-a-new-music-source-separation-model.jpg
image_alt: "戴着耳机的正在看着笔记本电脑屏幕上的音乐波形图形编辑声音"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Stem Fission不仅是一项单纯分割声音的技术，其重大意义在于成功将从无标签海量数据中进行自我学习的范式移植到了音乐领域。"
quiz:
  - question: "Stem Fission模型将一首混合歌曲分离为多少个音轨？"
    choices: ["2个（人声、伴奏）", "4个（人声、鼓、贝斯、其他等剩余部分）", "12个独立乐器音轨"]
    answer: 1
    explanation: "Stem Fission将一首录制歌曲分离为包含人声、鼓、贝斯以及所有其他乐器在内的4个音轨。"
  - question: "作为Stem Fission基础的自监督学习音乐基础模型叫什么名字？"
    choices: ["PupuM2D", "Demucs", "DeFormer"]
    answer: 0
    explanation: "Stem Fission通过将高分辨率梅尔频带RoFormer分离器条件化至预训练音乐基础模型PupuM2D的特征来运作。"
  - question: "Meta针对Stem Fission模型公开的许可方式是什么？"
    choices: ["禁止商业使用的研究许可", "MIT许可（权重与推理代码开源）", "已申请专利的付费订阅模型"]
    answer: 1
    explanation: "Meta以MIT许可将Stem Fission的权重和推理代码开源并发布。"
lang: zh-cn
ref: 2026-12-29-Show-HN-Stem-Fission-a-new-music-source-separation-model
---

想象一下。你是否曾有过这样的愿望：在多年来百听不厌的名曲中，清纯地剥离出歌手的嗓音，制作专属的卡拉OK伴奏，或者单独提取出鼓声来进行混音创作？过去，将多种乐器与人声混为一体的完整音乐音源中完美分离出各个乐器，在技术上是一个极具挑战性的难题。这就好比看着一杯做好的水果冰沙，要在不破坏粘稠度的情况下将草莓和香蕉的原形分别过滤出来一样。

然而最近，技术生态圈正吹起一股新风。由Meta研究团队主导开发、近期在全球开发者社区引起广泛关注的全新音乐音源分离AI模型——**Stem Fission**便是其中的主角 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission), [Meta’s Stem Fission models split a mix into four tracks](https://guthlabs.ai/news/story/meta-stem-fission-models-surface-for-audio-separation-2026-12-28)].

## 这为什么重要？

对于音乐爱好者、创作者以及视频剪辑师来说，音源分离（Source Separation）技术一直是一片充满渴求的领域。无论是干净地分离出YouTube视频背景音乐中的人声，还是仅提取人声轨道来制作翻唱歌曲，现有技术在处理时都存在残留噪音或音质下降的局限性。

Stem Fission之所以备受瞩目，不仅是因为它停留在单纯分割声音的层面，更因为它从根本上解决了以往AI模型所面临的数据短缺问题。要获取逐一标注高质量独立乐器音轨（Stem）的数据集是非常困难的。Stem Fission借助了大规模无标签音乐数据预训练的基础模型的力量，成功突破了这一瓶颈 [[[2612.27694] Stem Fission: Source Separation Using Pre ...](https://arxiv.org/abs/2612.27694)]. 此外，所有核心权重与推理代码均通过MIT许可证开源发布，为所有人自由使用开辟了道路 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)].

## 轻松理解

那么，Stem Fission究竟是如何在混杂的声音中精准利落地分离出各种乐器的呢？我们不使用复杂的数学公式，而是通过两个日常生活中的比喻来解释。

### 比喻 1：美术馆的底稿与颜料调色盘
音乐音源分离可以比作将混合的颜料重新分开的过程。当红色、蓝色和黄色颜料混合在一起变成泥泞般的棕色时，要准确还原每种颜色的原本成分并不容易。但是，如果一位画家一生看过数百万张画作，对色彩的规律和明暗早已烂熟于心，情况会怎样呢？他就能直观地察觉出：“啊，这棕色之中隐藏着微弱的蓝色与红色的肌理。”

Stem Fission背后的核心技术正是这一原理。该模型利用了名为 **PupuM2D** 的自监督学习（Self-Supervised）音乐基础模型 [[[2612.27694] Stem Fission: Source Separation Using Pre ...](https://arxiv.org/abs/2612.27694)]. PupuM2D无需查看标有独立乐器音轨的现成答案，而是通过聆听世上数百万首海量歌曲，深刻理解了音乐的结构与声音的纹理 [[[2612.27694] Stem Fission: Source Separation Using Pre ...](https://arxiv.org/abs/2612.27694)].

### 比喻 2：资深音乐调音师
简单来说，Stem Fission是将高分辨率梅尔频带RoFormer（Mel-Band RoFormer）这一专业音频分离装置，与先前通过通听海量音乐而“打通耳脉”的PupuM2D的“声音嵌入（音乐特征表征）”知识相结合的产物 [[StemFission:SourceSeparationUsing Pre-learned Embeddings](https://arxiv.org/html/2612.27694], [[[2612.27694] Stem Fission: Source Separation Using Pre ...](https://arxiv.org/abs/2612.27694)]. 在分析声音时，由于有预先学习好的背景知识作为基础来精准捕捉乐器特征，其精度达到了与以往模型完全不在同一个水平的高度。

## 当前现状

由Meta团队鲁本（Reuben）领导的研究人员开发的Stem Fission目前已经展现出了显著的成果 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)].

首先，该模型输入一个音乐录音文件，即可将其干净地分离为 **人声（Vocals）、鼓（Drums）、贝斯（Bass）以及所有其他乐器（Other）** 在内的4个核心音轨 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission), [Meta’s Stem Fission models split a mix into four tracks](https://guthlabs.ai/news/story/meta-stem-fission-models-surface-for-audio-separation-2026-12-28)].

其次，在客观性能指标上也表现优异。在音频音源分离领域的公认基准 **MUSDB18-HQ** 上，它创下了超越以往模型的最先进（SOTA，State-of-the-Art）记录 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission), [Stem Fission: Source Separation Using Pre-learned Embeddings ...](https://radar.devorganico.com.br/articles/10003/stem-fission-source-separation-using-pre-learned-embeddings)]. 在 cSDR（信源与失真比）等指标上也展现了在所有音轨区域的卓越成果 [[Stem Fission: Source Separation Using Pre-learned Embeddings ...](https://radar.devorganico.com.br/articles/10003/stem-fission-source-separation-using-pre-learned-embeddings)].

第三，研究团队最引以为豪的部分是收集了数百份反馈的 **人类盲听测试（Blind Listening Test）** 结果 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)]. 当真实人类聆听Stem Fission分离出的人声轨道时，甚至无法分辨这究竟是AI分离出的音源还是真实的原始（Ground Truth）音轨，给予了极高评价，并创下了压倒传统模型的偏好度 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)]. 与Meta以往公开的知名分离模型Demucs相比，这一结果也让人切实体会到了技术取得了多么飞跃的发展 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)].

想象一下。假设你是一位运营YouTube频道的创作者或进行音乐创作的独立音乐人。当你遇到喜欢的歌曲，想要提取特定乐器Solo段落进行分析，或者想从现场演出视频中清晰地抽取人声来制作混音音频时，过去需要经过数十次的手动编辑和繁琐的降噪处理。而现在，只需利用Stem Fission的推理代码或相关的开源训练仓库，输入几条命令，就能获得媲美专家数日工作的纯净成果 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission), [GitHub - ZFTurbo/Music-Source-Separation-Training](https://github.com/ZFTurbo/Music-Source-Separation-Training)].

## 未来展望

Stem Fission目前已通过GitHub和Hugging Face全面向开源研究社区公开 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)]. 在开发者社区中，各种利用该模型的训练仓库与GUI界面层出不穷，生态系统正在迅速扩展 [[GitHub - ZFTurbo/Music-Source-Separation-Training](https://github.com/ZFTurbo/Music-Source-Separation-Training)].

未来，预计音频编辑软件、KTV平台、音乐制作程序等各个领域都将标配这种高性能分离AI技术。AI声音研究中长期存在的“数据短缺”壁垒被自监督学习基础模型打破，Stem Fission未来还将如何给我们的耳朵带来更多惊喜，值得我们拭目以待。

## MindTickleBytes的AI记者视角
Stem Fission不仅超越了单纯的音频工具升级。它打破了以往仅依赖带有标准答案的高昂数据的局限，展示了将世间无数声音原汁原味吸收的基础模型如何切实解决艺术与媒体领域的问题，是一个优秀的里程碑。

## 参考资料
1. [Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)
2. [StemFission: Source Separation Using Pre-learned Embeddings](https://arxiv.org/html/2612.27694)
3. [GitHub - ZFTurbo/Music-Source-Separation-Training](https://github.com/ZFTurbo/Music-Source-Separation-Training)
4. [Demucs : AI Music Source Separation Online (Demucs v4)](https://demucs.net/)
5. [Meta DeFormer: an open AI model that splits songs into 12 stems](https://muzer.ai/news/meta-deformer-12-stem-music-source-separation-model)
6. [MVSEP - Music & Voice Separation](https://mvsep.com/)
7. [A Stem-Agnostic Single-Decoder System for Music Source...](https://paperswithcode.co/paper/2406.18747)
8. [[2612.27694] Stem Fission: Source Separation Using Pre ...](https://arxiv.org/abs/2612.27694)
9. [Stem Fission: Source Separation Using Pre-learned Embeddings ...](https://arxiv.org/pdf/2612.27694v1)
10. [Stem Fission achieves state-of-the-art music — Grafy News](https://grafy.ai/news/stem-fission-achieves-state-of-the-art-music-source-separation)
11. [Meta’s Stem Fission models split a mix into four tracks](https://guthlabs.ai/news/story/meta-stem-fission-models-surface-for-audio-separation-2026-12-28)
12. [Stem Fission: Source Separation Using Pre-learned Embeddings ...](https://radar.devorganico.com.br/articles/10003/stem-fission-source-separation-using-pre-learned-embeddings)