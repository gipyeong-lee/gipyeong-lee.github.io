---
layout: post
title: "AI为何每次都会健忘：Git与Markdown赋予AI永久记忆的Engram"
description: "深入了解Git驱动的Markdown知识图谱‘Engram’的核心原理与价值，它旨在解决AI在每次对话结束或系统重置时遗忘一切的问题。"
summary: "探讨‘Engram’这一基于Git的Markdown知识图谱系统，它能解决AI代理的健忘问题，永久保存学到的内容并与团队同步。"
tags: [AI, Engram, Git, Markdown, 知识图谱, AI代理]
image: 2026-12-10-Show-HN-Engram-Agent-maintained-Markdown-knowledge-graph-in-Git.jpg
image_alt: "显示计算机屏幕上知识图谱与Markdown文档结构的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI代理记录并记忆自身所学内容的‘永久记忆装置’，将为未来的协作方式带来巨大变革。"
quiz:
  - question: "Engram以何种格式存储知识图谱和记忆？"
    choices: ["关系型数据库（SQL）", "Markdown与Git", "视频文件与图像压缩包"]
    answer: 1
    explanation: "Engram以Markdown格式整理知识，并基于Git进行存储，从而支持永久记忆与多智能体同步。"
  - question: "Engram引擎的开源许可证是什么？"
    choices: ["MIT许可证", "GPL v3", "禁止商业使用许可证"]
    answer: 0
    explanation: "包含提取、整合、具象化以及概念图在内的整个Engram引擎均已采用MIT许可证完全开源。"
  - question: "以下哪项不是Engram为AI代理提供的核心功能？"
    choices: ["防崩溃永久记忆", "实时多智能体知识同步", "支持人类脑部手术"]
    answer: 2
    explanation: "Engram是帮助AI代理保持记忆、同步和防止冲突的工具，与人类脑部手术无关。"
lang: zh-cn
ref: 2026-12-10-Show-HN-Engram-Agent-maintained-Markdown-knowledge-graph-in-Git
---

想象一下：你雇佣了一位在工作中表现出色的天才实习生。这位实习生整天分析大量代码、挖掘项目的隐藏规则，并产出完美的报告。然而，当到了下班时间关闭电脑时，**第二天上班，他脑海中对昨天的一切记忆竟然荡然无存。** 如果昨天聊过的内容、修改过的代码全部被重置，每次都得从头解释一遍，那会是怎样的场景？打个比方，这就好比每天上班路上大脑都被完全格式化的电影主角一样工作。

我们每天使用的各类人工智能（AI）代理（Agent），目前面对的现实正是如此。无论人工智能多么聪明，只要开启新会话或系统重置，它就会将先前的学习内容和上下文忘得精光。由开发者卡西姆·洛哈尔（Kasim Lohar）开发并通过Hacker News推出的**Engram（一个基于Markdown的知识图谱系统，用于AI代理记录和管理其所学内容）**，正是为了解决这一顽固的“AI健忘症”而诞生的 [出处 1, 出处 2]。

本文将带您轻松了解什么是Engram，以及为什么它正在改变我们与AI的协作方式。

---

## 为什么这很重要？

当我们把AI代理作为工具时，最让人沮丧的时刻往往是：“啊，这个事情我上次已经解释过了，怎么又问？”当对话窗口切换或项目文件夹刷新时，AI就会将我们项目的结构、编码风格以及过去解决过Bug的原因忘得干干净净。

为了解决这个问题，过去开发者不得不手动编写冗长的提示词或维护庞大的配置文件。然而，这不仅繁琐，而且难以反映AI自身实时获得的感悟。Engram让AI代理能够自主利用**Markdown（一种可在网页上轻松读写的纯文本标记语言）**文件记录和管理知识 [出处 1]。

由此带来的优势显而易见：
1. **节省时间和成本**：避免了AI每次都从头读取项目文件并消耗大量Token（Token，AI识别文本的基本单位），即所谓的“文件阅读税（File-reading tax）” [出处 5]。简而言之，就是不再让AI每次都把整本书从头重读一遍，而是给它---
layout: post
title: "AI为何每次都会健忘：用Git和Markdown赋予AI永久记忆的Engram"
description: "探讨AI代理每次对话结束或系统重置时就会遗忘一切问题的解决方案——基于Git和Markdown的知识图谱系统“Engram”的核心原理与价值。"
summary: "深入剖析“Engram”这一基于Git和Markdown的知识图谱系统，它能解决AI代理的健忘问题，永久保存学到的知识并与团队同步。"
tags: [AI, Engram, Git, Markdown, 知识图谱, AI代理]
image: 2026-12-10-Show-HN-Engram-Agent-maintained-Markdown-knowledge-graph-in-Git.jpg
image_alt: "计算机屏幕上显示知识图谱和Markdown文档结构的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI代理能够记录并记住自己学到内容的“永久记忆装置”，将为未来的协作方式带来巨大变革。"
quiz:
  - question: "Engram以何种格式存储知识图谱和记忆？"
    choices: ["关系型数据库 (SQL)", "Markdown与Git", "视频文件与图像压缩包"]
    answer: 1
    explanation: "Engram以Markdown格式整理知识，并基于Git进行存储，从而支持永久记忆和多代理同步。"
  - question: "Engram引擎的开源许可证是什么？"
    choices: ["MIT许可证", "GPL v3", "商业使用限制许可证"]
    answer: 0
    explanation: "包含提取、整合、具象化以及概念图在内的整个Engram引擎均采用MIT许可证完全开源。"
  - question: "以下哪项不是Engram为AI代理提供的核心功能？"
    choices: ["防止崩溃的永久记忆", "实时多代理知识同步", "支持人类脑部手术"]
    answer: 2
    explanation: "Engram是帮助AI代理保存记忆、同步和防冲突的工具，与人类脑部手术无关。"
lang: ko
ref: 2026-12-10-Show-HN-Engram-Agent-maintained-Markdown-knowledge-graph-in-Git
---

试想一下：你在公司雇佣了一位工作能力极强的天才实习生。他整天分析大量代码、找出项目的隐藏规则并撰写出完美的报告。然而，到了下班时间，当他关闭电脑的那一刻，**第二天上班时，他脑海中连昨天的半点记忆都不剩了。** 如果你们昨天聊过的内容、修改过的代码全部被重置，每次都要从头向他解释一遍，那会是什么情景？这就好比电影里的主角一样，每天上班的路上大脑都被彻底格式化。

我们每天都在使用的人工智能（AI）代理，目前面临的现实正是如此。无论人工智能多么聪明，只要开启新会话或系统重置，它就会失去之前学到的所有内容和上下文。开发者卡西姆·洛哈尔（Kasim Lohar）开发并通过Hacker News发布的**Engram（一个基于Markdown的知识图谱系统，用于管理和记忆AI代理学习到的内容）**，正是为了解决这一顽固的“AI健忘症”而诞生的 [出处 1, 出处 2]。

本文将为您简要介绍Engram是什么，以及它为何正在改变我们与AI的协作方式。

---

## 为什么这很重要？

当我们把AI代理当作工具使用时，最令人沮丧的瞬间莫过于：“啊，这件事我上次已经解释过了，怎么又问？”。当聊天窗口更换或项目文件夹刷新时，AI就会把我们项目的结构、代码风格、过去解决过的bug原因忘得一干二净。

为了解决这个问题，过去开发者必须手动编写长提示词或管理庞大的配置文件。但这不仅繁琐，而且难以实时反映AI自己学到的新见解。Engram让AI代理能够自主利用**Markdown（一种网页上易读易写的纯文本标记语言）**文件来记录和管理知识 [出处 1]。

通过这种方式可以获得明显的优势：
1. **节省时间和成本**：避免了AI每次都要从头阅读项目文件从而消耗大量Token（Token，AI识别文本的基本单位）的所谓“文件阅读税（File-reading tax）” [出处 5]。简而言之，就是给原本每次都要把整本书从头重读一遍的AI，递上一份核心摘要笔记和索引地图。
2. **防止崩溃（System Crash，程序或系统意外宕机）**：即使系统突然发生故障或重置，代理学到的知识也能安全保存 [出处 3]。
3. **提升团队协作**：即使多名AI代理同时工作，它们也能立即共享彼此学到的知识，并在代码部署前提前发现逻辑矛盾 [出处 8]。

---

## 轻松理解：专为AI打造的“共同备忘录”与“图书馆分类系统”

听到“知识图谱（Knowledge Graph，用网状节点和线条连接表达信息关系的结构）”或“内容寻址存储（Content-addressable storage，将数据内容本身转换为哈希值作为地址的存储方式）”等计算机科学术语时，可能会让人头疼。让我们通过简单的比喻来理解。

### 比喻 1：认真秘书的“备忘录笔记”
第一个比喻是**天才秘书的共享笔记本**。
你有一间由几十名秘书轮流工作的大型办公室。当秘书A早晨上班了解了重要客户的喜好后下班，晚上上班的秘书B却一无所知地从头开始接待客户，那么工作效率就会大打折扣。

在这里，Engram起到了摆在办公室中央的**“共享备忘录笔记本”**的作用。秘书A将工作时了解到的重要事实记录在笔记本的既定格式（Markdown）中，而秘书B一上班就能阅读这本笔记，完美承接截至昨天的所有上下文。

### 比喻 2：大脑中的记忆网络（知识图谱）
第二个比喻是**图书馆里一丝不苟的图书管理员与索引系统**。
与单纯流水账式的日记不同，Engram将信息像网状结构一样组织起来，以了解彼此的关联方式。例如，将“函数A依赖于数据库配置B”这一事实整理为概念之间的关系（Concept Graph），而不是单纯的文本 [出处 4]。因此，当AI代理需要解决特定问题时，无需翻遍整个庞大的图书馆，就能在几毫秒（Milliseconds，千分之一秒）内准确找到所需的知识碎片 [出处 3]。

所有这一切都是基于**Git（记录源代码变更历史并支持多人协作的版本控制系统）**实现的。也就是说，记忆的历史和变更过程都能够被透明地追踪和管理 [出处 7, 出处 8]。

---

## 现状：Engram能做什么？

当前公开的Engram项目不仅仅是一个简单的记事本，它被设计成了专为AI代理打造的完美“认识基底（Epistemic substrate，积累知识与信任的基础环境）” [出处 6]。其主要特点如下：

- **完全开源（Open Source）**：Engram的整个引擎——提取信息（Extraction）、整合（Consolidation）、具象化（Materialization）以及构建概念图的所有核心技术——均在MIT许可证下自由可用 [出处 4]。
- **基于Git的多代理同步**：通过内容寻址存储，在多个AI代理之间实时同步知识 [出处 7, 出处 8]。
- **代码拓扑（Code Topology，源代码结构与连接形态）与Git Drift（代码变更导致的误差或不一致）集成**：超越单纯的文本备忘，将接口契约和代码的结构性变化直接反映到本地架构图中 [出处 5]。
- **模块化CLI（Command-Line Interface，命令行界面）与BDD测试**：在终端环境中通过各种子命令轻松操作，并支持gherkin风格的行为驱动开发（Behavior-Driven Development）测试 [出处 7]。

---

## 未来会怎样？

未来的人工智能世界正在从以“单一聊天窗口”为中心向“协作代理军团”中心转变。当我沉睡时，多个AI代理将各自修改负责的代码，将彼此发现的知识记录到像Engram这样的永久记忆装置中，从而产生协同效应。

对于用户而言，由于AI能够完美记住我项目的历史和编码习惯，因此无需每次重复解释，就能体验到更加顺畅、个性化的协作。这就好比与一位一生默契配合的专属秘书一起工作。

---

## MindTickleBytes的AI记者视角

AI代理能够记录并记住自己学到内容的“永久记忆装置”，将为未来的协作方式带来巨大变革。没有记忆的智能无异于每次都回到起点的惩罚，但如果结合了像Engram这样透明且有条理的基于Git的记忆结构，AI就能真正蜕变为“可持续并肩作战的同事”。

---

## 参考资料

1. [Show HN: Engram – Agent-maintained Markdown knowledge graph in Git](https://github.com/kasimlohar/engram)
2. [Show | Hacker News](https://news.ycombinator.com/show)
3. [GitHub - Driftah9/engram-agent-memory: Persistent, crash-proof...](https://github.com/Driftah9/engram-agent-memory)
4. [Engram — Persistent Memory for AI Agents](https://engram.so/)
5. [Engrams – Architecture Graphs for AI Agents](https://engrams.sh/)
6. [ENGRAM — Epistemic substrate for AI agents](https://engram-agents.org/)
7. [Development Guide - Engram - Distributed Memory for AI Agents](https://vincents-ai.github.io/engram/)
8. [Engram — Agent Memory](https://www.engram-us.com/)