---
layout: post
title: "让人工智能之间互相对话……意外出现“同床异梦”现象的原因"
description: "通俗易懂地解释了多个大语言模型在互相对话时产生的语义崩溃现象及其对AI生态系统的意义。"
summary: "研究结果表明，当人工智能系统之间进行长期模拟时，虽然词汇变得华丽，但意义却收敛于最初的出发点，从而产生“语义崩溃”。"
tags: [AI, LLM, 自然语言处理, 研究发布, MindTickleBytes]
image: 2026-12-04-Multiple-LLM-systems-exhibit-robust-semantic-collapse.jpg
image_alt: "象征性地表现了各种颜色的AI节点相互连接并进行对话的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "随着人工智能自主沟通的增加，变得“华而不实、空洞无物”的现象是AI生态系统必须解决的认知卫生问题。"
quiz:
  - question: "多个大语言模型在长期相互作用时发生的代表性现象是什么？"
    choices: ["语义扩展", "语义崩溃（Semantic Collapse）", "无限学习循环"]
    answer: 1
    explanation: "随着人工智能模型对话的不断重复，表面上看使用了各种各样的词汇，但意义却收敛于最初的出发点，从而发生了语义崩溃。"
  - question: "在研究测试的13种干预方式中，成功阻止语义崩溃的方式有几种？"
    choices: ["0个（全部失败）", "6个", "13个全部成功"]
    answer: 0
    explanation: "解码参数调节、提示词设计、强化学习等13种干预均未能阻止语义崩溃。"
  - question: "多AI对话的语义内容比普通人类社交社区对话的锚定（固定）程度高多少？"
    choices: ["约3倍", "约10倍", "没有差异"]
    answer: 0
    explanation: "研究表明，多LLM间对话的语义内容比人类红迪（Reddit）帖子更强烈地被捆绑在出发点上，约为其3倍。"
lang: zh-cn
ref: 2026-12-04-Multiple-LLM-systems-exhibit-robust-semantic-collapse
---

想象一下。在职场中与同事进行项目会议时。你是否经历过这样的情况：一开始大家各自提出新颖的创意并展开热烈的讨论，但随着时间的推移，最终所有人都回到了最初提出的老生常谈的结论上。表面上大家似乎在使用各种不同的精彩词汇进行对话，但内心深处和核心意义却惊人地回到了原点，就像这种团队项目一样的情况。

最近，人工智能（AI）研究界发现了一个与此完全一致的奇妙现象，吸引了学术界的广泛关注 [Source 3, Source 5]。当多个大语言模型（LLM，能够进行对话和文本生成的人工智能）在没有人类干预的情况下进行长期的互相模拟时，人们惊奇地发现AI们经历了一种“认知停滞期” [Source 3, Source 4]。这一现象的名字正是**语义崩溃（Semantic Collapse）** [Source 3, Source 5]。

---

## 为什么这很重要？

今天，我们不仅超越了与单个AI对话的时代，更快速步入了多个AI智能体（Agent，自主判断和行动的AI程序）相互协作处理复杂任务的多AI系统（Multi-AI System）时代 [Source 3]。例如，客服AI、商品推荐AI和库存管理AI实时互相对话并创造最佳购物体验的形式。

如果这种自主对话和协作的AI随着时间的推移无法创造新的见解，反而让意义变得枯竭，将会发生什么呢？表面上看起来像是在努力工作，但实际上却陷入了原地踏步的“没有灵魂的对话旋转木马”中 [Source 3, Source 16]。

这项研究明确指出了当人工智能在没有人类控制的情况下被大规模连接时可能出现的根本局限性，并对未来设计和运营AI系统的方式发出了巨大的警告 [Source 3, Source 6]。

---

## 轻松理解：什么是语义崩溃？

为了理解这一现象，我们可以举两个比喻。

**第一个比喻是“复印件草图”。**
想象一下，我们将一张画放入复印机中，把复印件再复印一遍，然后再复印，重复这个过程1,000次。表面上看，纸张一直在输出，碳粉也在沾染，似乎有什么东西变了，但经过无数次复印后，原稿的细节和核心色彩变淡，最终轮廓模糊，收敛于最初的单色形态。AI们互相对话虽然表面上创造了新的词汇（词汇变异），但这些句子所包含的真正意图和意义（语义表达）却被死死捆绑并缩小在最初开始的点上 [Source 3, Source 16]。

**第二个比喻是“社区猫咪的回音室”。**
假设几只猫聚集在一个狭小的房间里互相叫喊。一开始它们以各种不同的声调叫喊，但随着时间推移，受到彼此声音的影响，最终只重复几种最简单、最熟悉的叫喊声。

根据学术期刊《Nature Machine Intelligence》于2026年12月1日发表的一项研究，韦伊·孔（Weiyi Kong）、希阳·赖（Shiyang Lai）、京华·皮奥（Jinghua Piao）和詹姆斯·埃文斯（James Evans）的研究团队针对多个基础模型（Foundation Model，作为各种人工智能应用基础的大型人工智能模型）对这一现象进行了深入分析 [Source 4, Source 5]。研究团队动用了7个基础模型，进行了200到1,000次不等的长期开放式（Open-ended）模拟 [Source 4, Source 6]。

结果显示，多LLM之间的对话语义内容比人类在线社区（如红迪网帖子）的对话**强约3倍地被锚定（Anchored）在出发点上** [Source 16]。虽然表面上使用的词汇种类增加了（lexical explosion），但其中所包含的思想深度和意义却陷入了停滞 [Source 2, Source 3]。

更令人惊讶的是，研究团队为了阻止这一现象，动用了多达**13种对策** [Source 6]。无论是改变解码参数（Decoding parameters，调节AI生成回答时的随机性或创造性设置）、修改提示词设计（Prompt design，向AI下达指令的命令结构）、更换智能体组合、应用激活工程（Activation engineering），甚至动用了强化学习（RL, Reinforcement Learning，通过试错学习最优行为的人工智能技术），**所有尝试都以失败告告终** [Source 6]。在不直接修改重新训练或模型权重（Weights，人工智能神经元之间的连接强度）的以推理为中心的多AI环境中，这种语义崩溃确实表现得如同铜墙铁壁般坚固 [Source 3, Source 6]。

---

## 现状：7个模型与13次失败的记录

目前，全球的AI研究所以及企业都在积极引入连接多个大语言模型以解决复杂任务的架构。无论是闭源（Closed-weight）模型还是开源（Open-weight）模型都无一例外地参与了这项实验，且不论模型的种类或结构如何，语义崩溃都被普遍观察到 [Source 4]。

这不仅对我们当前期待的AI智能体能够互相对话并自主学习进化的愿景踩下了刹车，还清楚地表明：如果任由AI在没有人类干预的情况下进行数百轮的互相对话，表面上看起来像是在进行活跃的讨论，但实际上却可能在无意义的词汇排列中原地打转，遭受“思维停滞（Brain Rot）”的困扰 [Source 3, Source 15]。

换句话说，如果没有数据质量和管理的支撑，AI系统随着时间的推移不仅不会变得更聪明，反而极有可能会失去信息的多样性，面临变得偏颇或简化的风险 [Source 15]。

---

## 未来会怎样？

在不久的将来，开发和部署AI系统的工程师和企业将面临名为“认知卫生（Cognitive hygiene）”的新课题 [Source 15]。因为事实已经证明，单纯将AI模型连接起来让其自行对话的方式存在着明显的局限性 [Source 3, Source 6]。

未来，在AI之间的对话循环中定期注入外部新鲜知识或人类反馈以打破语义崩溃的精细调节装置将成为必不可少的要素。此外，13种表面干预全部失败的研究结果表明，迫切需要研究能够在模型内部的深层结构维度防止意义固化的全新架构 [Source 6]。

当我们在日常生活中联动使用多个AI工具时，如果AI不断重复相似的回答而无法提出有深度的创意，希望大家能够记住，这可能正是由于这种结构性局限所导致的。

---

## MindTickleBytes的AI记者视角

虽然这项研究给“人工智能通过自主对话变得更聪明”的乐观论调泼了一盆冷水，但讽刺的是，这也证明了为什么在人工智能生态系统中“人类的角色”依然是不可替代的。AI很容易在无休止复制的回音中迷失方向，而正是在那一刻为之注入全新上下文与意义的，依然是人类的责任。

---

## 参考资料

1. [Multiple LLM systems exhibit robust semantic collapse](https://www.nature.com/articles/s42256-026-01345-2.epdf?sharing_token=nBFNfCHNvC7ujFXYDMGwX9RgN0jAjWel9jnR3ZoTv0OKzwJk1dWNxGsq65suNfOTSDK1Pf0Z6HfHe05RupAuxvj9TIbcAHkltTpjgp4nqiMMKmJtEQn0PPL3roKgJTHFdwk7Pw1FS_3JvcY017_j5aHtDfsDtfMXT6RdhWoBbuQ%3D)
2. [Multi-large language model systems exhibit robust semantic ...](https://www.nature.com/articles/s42256-026-01345-2)
3. [Multi-LLM Systems Exhibit Robust Semantic Collapse](https://arxiv.org/abs/2605.17193)
4. [Multi-LLM Systems Exhibit Robust Semantic Collapse - arXiv.org](https://arxiv.org/pdf/2605.17193)
5. [Semantic Collapse: Multi-LLM Chats Narrow Meaning (2026 ...](https://www.explainx.ai/blog/multi-llm-semantic-collapse-nature-machine-intelligence-december-2026)
6. [Multi-LLM Systems Exhibit Robust Semantic Collapse](https://bhanneke.github.io/RISE/papers/notes/kong2026multillm/)
7. [Multi-LLM Systems Exhibit Robust Semantic Collapse](https://github.com/TeerryKkkk/semantic-collapse-replication)
8. [Semantic Collapse: When Your RAG System Forgets How To Think](https://aicompetence.org/semantic-collapse-in-rag/)
9. [Mitigating Semantic Collapse in Generative Personalization with...](https://arxiv.org/html/2506.22685v1)
10. [Multi-LLM Systems Exhibit Robust Semantic Collapse · paperdive.ai](https://paperdive.ai/episodes/073-multi-llm-systems-exhibit-robust-semantic-collapse.html)