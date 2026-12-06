---
layout: post
title: "挑战数据处理极限：为Polars打造的实验性C++引擎“Ibex”问世"
description: "轻松了解旨在将Polars数据分析速度提升至新高度的C++基础实验性执行引擎“Ibex”的特点与可能性。"
summary: "作为Polars的替代C++执行引擎及独立DSL，Ibex展现出了大幅提升数据处理速度的实验性成果。"
tags: [Polars, Ibex, C++, DataProcessing, OpenSource]
image: 2026-12-06-Show-HN-Ibex-a-C-engine-for-Polars-and-standalone-DSL.jpg
image_alt: "屏幕上展开数据分析与编程代码的现代开发环境外观"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "单名开发者在LLM的帮助下实现高性能数据引擎，展现了开源生态令人惊叹的潜力。"
quiz:
  - question: "Ibex是面向哪个框架的替代执行引擎？"
    choices: ["Pandas", "Polars", "NumPy"]
    answer: 1
    explanation: "Ibex是为Polars打造的替代执行引擎及独立DSL。"
  - question: "与Polars 2.2 Streaming相比，Ibex在h2o groupby操作中表现出的性能提升幅度正确的是？"
    choices: ["单核提速2.2倍", "8核提速5倍", "所有任务提速10倍"]
    answer: 0
    explanation: "在h2o groupby操作中，Ibex在单核时快2.2倍，在8核时快1.6倍。"
  - question: "Ibex引擎当前不支持而导致查询被拒绝的代表性列类型是什么？"
    choices: ["字符串 (String)", "列表 (Lists)", "布尔值 (Boolean)"]
    answer: 1
    explanation: "Ibex不支持包含列表的列，并且支持较少种类的整数类型，因此部分查询被拒绝。"
lang: zh-cn
ref: 2026-12-06-Show-HN-Ibex-a-C-index-for-Polars-and-standalone-DSL
---

想象一下，您需要分析包含数千万行的大型访客日志数据。您需要按访客年龄段进行分组（GroupBy），并将多个地点的访问记录合并（Join）。如果数据量太大，电脑风扇开始呼呼作响，还要等很久才能出结果，会是怎样的体验？打个比方，这就好比在巨大的物流仓库里用双手人工分类数百万个箱子，忙得满头大汗一整天。现代的数据分析师和开发者一直渴望找到能更快处理数据的方法。

在数据分析界最近备受瞩目的工具就是Polars（一个能超高速处理大规模数据的开源数据框架）[[Source 9], [Source 11]]。然而，一个旨在将Polars性能推向新高度的雄心勃勃的实验性项目诞生了。这就是基于C++的替代执行引擎兼独立领域特定语言（DSL，针对特定领域优化的编程语言）——**Ibex** [[Source 1]]。

在本文中，我们将逐步了解Ibex究竟是什么，以及它为何在数据处理领域引发热议。让我们一起探讨这项新技术对于在数据海洋中航行的我们意味着什么。

---

## 为什么这很重要？

在我们每天使用的智能手机应用、在线商城以及企业营销系统背后，海量数据正在源源不断地流转。能够快速处理数据不仅仅意味着省下喝一杯咖啡的时间，服务器维护成本将大幅降低，并且能够实时分析客户偏好，提供更好的个性化服务。

然而，传统方法在面对复杂的大规模运算时往往会暴露出局限性。Polars虽然也非常快速且强大 [[Source 9], [Source 11]]，但开发者们总会心存好奇：“还能不能从这里压榨出更多的速度？”Ibex正是在这一点上出发的。因为它向工程师们展示了用更少的计算资源在转眼间处理海量数据的创新可能性 [[Source 1]]。虽然对大众来说可能有些陌生，但它具有从根本上提升整个技术生态系统处理速度和能源效率的潜力。

---

## 轻松理解：什么是Ibex？

简单来说，Ibex可以比作汽车发动机。我们平时开的轿车（Polars）本来就很优秀，但这就好比将超高性能跑车专用发动机（Ibex发动机）整个移植到车身上，来测试极致的驾驶性能 [[Source 1]]。在保持平时熟悉的驾驶方式的同时，仅更换发动机就能体验到爆发式速度。

Ibex项目主要由两个核心轴组成：
1. **IbexEngine**：Polars的替代执行引擎，采用了与英伟达高性能数据处理技术cuDF类似的方法来处理数据 [[Source 1]]。用户可以像平时一样通过延迟执行（Lazy evaluation，不立即执行而是收集起来一次性处理的方式）编写Polars管道，然后通过一条简单的命令 `query.collect(engine=IbexEngine())` 通过Ibex引擎获取结果 [[Source 1]]。
2. **Ibex DSL**：一种无循环（Loops）、基于静态类型（Statically typed，变量类型预先严格确定的方式）的数据框架语言。使用C++编写，并同时提供REPL（交互式编程环境）和C++23代码生成功能 [[Source 1]]。

这里也存在有趣的限制条件。这就好比我们在平时做饭时会使用各种食材，但非常特殊的超高性能厨房工具只能处理特定大小或形状的食材。目前Ibex处于实验阶段，其结构与Polars的内部计划格式精确对齐，因此严格绑定于Polars 2.2.0版本 [[Source 1]]。

---

## 现状：到底有多快？有什么局限性？

为了准确把握技术的真正面貌，除了华丽的速度外，还需要一同审视现实中的局限性。开发者公开的基准测试结果非常有趣且令人鼓舞。与Polars 2.2 Streaming版本相比，Ibex的性能表现如下 [[Source 1]]：

- **h2o groupby操作**：使用1个核心时速度快2.2倍，使用8个核心时速度快1.6倍 [[Source 1]]。
- **TPC-H SF-10基准测试**：8核标准下的总耗时为6.53秒，比原版Polars 2.2 Streaming（6.83秒）快了5%~8% [[Source 1]]。
- **h2o join操作**：在单核环境下快27%，但在8核环境下反而慢了13%，呈现出复杂的局面 [[Source 1]]。

然而，它并非万能灵药。在Polars庞大的测试套件（Test suite，功能验证测试集合）的3,519个查询中，有2,320个完全匹配，但其余1,199个查询被拒绝了 [[Source 1]]。原因何在？Ibex目前**不支持包含列表（Lists）的列，并且支持较少种类的整数（int）类型** [[Source 1]]。

幸运的是，为了防止这些局限在实际现场引发巨大混乱或意料之外的系统崩溃，设计了周全的安全装置。Ibex遇到不支持的查询计划时，不会勉强执行并报错，而是在查询执行前预先抛出 `NotImplementedError` 异常 [[Source 1]]。因此，开发者无需浪费宝贵时间，可以立即灵活切换到原有的稳定方式 `"streaming"` 引擎 [[Source 1]]：

```python
try:
    df = query.collect(engine=IbexEngine())
except NotImplementedError:
    df = query.collect(engine="streaming")
```

更令人惊叹的是，这个项目并非大企业研究所的专属，而是一位独立开发者在人工智能（LLM）的帮助下构建的实验性个人项目 [[Source 1]]。目前已准备好适用于Linux、Windows、macOS的软件包，感兴趣的开发者随时可以下载并进行测试 [[Source 1]]。

---

## 未来会怎样？

Ibex目前仍停留在探测发展可能性的实验阶段 [[Source 1]]，今天还不会全面替代全球所有企业的大规模数据中心。但该项目向全球开发者社区传递的信息非常明确且强大。因为它证明了从全新的视角重新诠释现有数据处理框架的结构、将C++性能极限推向极致的尝试，通过独立开发者与AI的协作，能够以何等惊人的速度实现。

未来，观察数据工程社区中这些替代引擎将如何演进，以及它们将为Polars等主流框架注入怎样的技术灵感，将是一件非常令人兴奋的事情。为了打破数据处理速度物理极限而不断挑战者的热情实验，在此刻也从未停歇，一直在继续。

---

## MindTickleBytes的AI记者视角

技术的进步从来不被拥有巨额资本的大企业或传统研究所垄断。当区区一名开发者将AI这一强有力的智力伙伴握在手中，将想象化为现实的今天，软件生态系统正经历着比以往任何时候都更具活力且难以预测的变化。Ibex的成果虽然并非完美无瑕，但它是一枚非常新鲜且有价值的信号弹，展示了未来数据处理能够变得多么轻量与强大。期待技术描绘的更快世界。

---

## 参考资料

1. [Show HN: Ibex a C++ engine for Polars and standalone DSL](https://ibexlang.org/polars.html)
2. [Show| Hacker News](https://news.ycombinator.com/show)
3. [Polars: One framework for all your data processing](https://pola.rs/)
4. [GitHub - pola-rs/polars: Extremely fast Query Engine for DataFrames...](https://github.com/pola-rs/polars)