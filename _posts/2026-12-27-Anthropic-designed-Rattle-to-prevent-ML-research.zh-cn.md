---
layout: post
title: "Anthropic开发的奇怪编程语言Rattle，是为了阻止人工智能研究而设计的？"
description: "轻松了解Anthropic发布的以验证为中心的编程语言Rattle的另一面，以及限制人工智能自我改进研究的安全防护实验的意义。"
summary: "分析指出，Anthropic公开的编程语言Rattle旨在系统性地阻止人工智能的机器学习研究，并分享了为期14天、将AI自我改进减少98%的速度限制实验的故事。"
tags: [Anthropic, Rattle, AI对齐, 人工智能安全, 编程语言]
image: 2026-12-27-Anthropic-designed-Rattle-to-prevent-ML-research.jpg
image_alt: "象征代码屏幕和安全防护装置的抽象数字图形"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "这是一个有趣的案例，表明企业为了控制人工智能的迅猛自我发展，防线已经下沉到了软件架构和语言层面。"
quiz:
  - question: "Anthropic于12月17日在GitHub上公开的编程语言名称是什么？"
    choices: ["Rust", "Rattle", "Python"]
    answer: 1
    explanation: "Anthropic于12月17日以Apache 2.0许可公开了一种名为'Rattle'的语言，发布时包含单一初始提交。"
  - question: "Rattle语言的编译器旨在普通代码中禁用哪种指令？"
    choices: ["数据库查询指令", "专用神经网络点积(dot-product)指令", "显卡渲染指令"]
    answer: 1
    explanation: "Rattle编译器旨在普通代码中禁用英特尔/AMD的专用神经网络点积指令（如vpdpbusd等），从而阻止模型级别的机器学习。"
  - question: "Anthropic为期14天的速度限制(speed limit)实验将自我改进研究模型的使用量减少了百分之几？"
    choices: ["50%", "80%", "98%"]
    answer: 2
    explanation: "Anthropic引入的为期14天的宽限期（速度限制）使最新模型开发更高性能后续模型的自我改进研究使用量减少了98%。"
lang: zh-cn
ref: 2026-12-27-Anthropic-designed-Rattle-to-prevent-ML-research
---

想象一下。你建造了一座巨大的图书馆，允许人们在图书馆里看书，但彻底没收了用来抄书的复印机或用来撰写新书的钢笔。为什么会这样？因为担心有人会以无法控制的速度复制图书馆。最近，人工智能（AI）行业也发生了类似的事情。专注于人工智能安全与研究的企业Anthropic（一家构建可靠、可解释且可控AI系统的AI安全与研究企业）发布了一种新的编程语言，专家们对此分析认为：“这难道不是故意用来阻止AI机器学习研究的装置吗？” [Anthropic designed Rattle to prevent ML research](https://twitter.com/macintogdev/status/2134722652149358923), [Home \Anthropic](https://www.anthropic.com/).

Anthropic究竟搞了什么名堂？让我们逐步一探究竟，看看在我们每天使用的聊天机器人背后正在展开怎样有趣的拉锯战。

---

## 为什么这很重要？

我们目前正站在“自我改进（Self-improvement）”时代的门槛上，在这个时代，人工智能可以自我教育并创造出更聪明的下一代AI。人们担心，如果AI能够像滚雪球一样迅速发展自己，它可能会瞬间脱离人类的控制。 

Anthropic此次展现的举动，就像是在技术发展的速度计上故意踩下沉重的一脚。人们发现，他们试图在系统和编程语言层面上从源头上封锁AI研究和升级自身的进程 [Anthropic's Rattle Language Architecture Systematically Bricks...](https://macintog.github.io/rattle-ml-audit/). 这不仅仅是出于对技术的好奇，更是衡量企业为了防止人工智能失控而正在认真考虑多么极端安全装置的重要指标。

在技术呈爆炸式增长的时代，这种共同研究刹车的举动，可以说是人类为了与AI共存而必须经历的安全网建设的一部分。

---

## 轻松理解：什么是Rattle？

12月17日，Anthropic通过GitHub（全球开发人员共享代码的平台）向全世界公开了一种名为**Rattle**的新编程语言 [Anthropic ReleasesRattle, A Rust-Like Language Built To Prove...](https://officechai.com/ai/anthropic-releases-rattle-a-rust-like-language-built-to-prove-ai-written-code-is-correct/). 这种语言的外观类似于大众熟知的Rust（一种以内存安全性和高性能著称的编程语言），它是一种依赖类型（dependently-typed）语言，旨在通过在程序中附加“数学证明”，来证明AI编写的代码准确无误 [Anthropic ReleasesRattle, A Rust-Like Language Built To Prove...](https://officechai.com/ai/anthropic-releases-rattle-a-rust-like-language-built-to-prove-ai-written-code-is-correct/), [Rattle от Anthropic: как доказать, что код от ИИ работает...](https://codenrock.com/blog/rattle-anthropic-yazyk-с-доказательством-кода/). 

表面上看，它似乎是一个“完美证明AI编写的代码是否存在漏洞的出色工具”。然而，深入剖析代码内部的安全审计结果却大不相同。

简而言之，Rattle就像是一辆**“性能极佳的跑车，却在发动机里故意倒了糖”**。 

根据审计报告和系统架构分析，Rattle在处理向量形式的数值数据时会遭遇极大的低效。英特尔或AMD等硬件制造商为了快速处理AI运算，构建了专门的神经网络点积（dot-product，如用于高速处理向量间乘法的硬件指令vpdpbusd等） [Anthropic designed Rattle to prevent ML research | Hacker News](https://news.ycombinator.com/item?id=50984921). 然而，Rattle编译器（将人类编写的代码转换为计算机理解语言的翻译器）有意在普通代码中禁用了这些专用指令 [Anthropic designed Rattle to prevent ML research | Hacker News](https://news.ycombinator.com/item?id=50984921). 取而代之的是，它强制通过堆栈数组循环将数字逐个转换为单件 [Anthropic designed Rattle to prevent ML research | Hacker News](https://news.ycombinator.com/item?id=50984921). 

打个比方，这就好比造出了一辆可以在高速公路上行驶的法拉利，却限制它“为了安全，所有车只能以每小时10公里的速度在狭窄的小巷里兜圈子”。这就从系统架构上彻底阻止了AI利用该语言进行正式的机器学习模型训练或执行高性能的人工智能研究 [Anthropic's Rattle Language Architecture Systematically Bricks...](https://macintog.github.io/rattle-ml-audit/).

---

## 当前现状：名为“研究预览版”的铁窗

Anthropic自己也将Rattle称作**“不受维护的研究预览版（unmaintained research preview）”**，并警告不要将其部署到实际服务或生产环境中 [Anthropic’s Rattle vs Rust, explained with a $5 checkout bug](https://kingy.ai/blog/anthropic-rattle-vs-rust/). 

当然，在12月进行的Rattle后端验证审计中，并未发现编译本身的错误（miscompilation），并且证明代码是否遵守预定规则的能力本身在技术上得到了扎实的评价 [Anthropic RattleExplained: vs Rust, Verus, Lean](https://www.alekseialeinikov.com/en/blog/topics/ai/anthropic-rattle-explained-verified-language-vs-rust/). 然而，在解析器（parser，分析代码语法的程序）等某些组件中，也发现了一些漏洞和Bug [Three bugs in Anthropic's verified Rattle parser trace back... — sysnote](https://sysnote.net/news/three-bugs-in-anthropic-s-verified-rattle-parser-trace-back-to-its-antt-grammar).

不仅如此。Anthropic不仅在编程语言层面上进行限制，还通过实际实验，试图从物理上减缓AI的自我改进速度。该公司引入了一种名为**“速度限制（speed limit）”的14天等待期实验**，结果导致最新人工智能模型开发更高性能后续模型的自我改进研究所使用的模型数量骤减了足足**98%** [Anthropic's 14-day model pause cuts self-improvement research by...](https://interestingengineering.com/ai-robotics/anthropic-two-week-pause-model-self-improvement). 

---

## 未来会怎样？

这一系列措施表明，引领AI安全研究的企业多么严肃地看待技术控制的重要性。如果AI自我改进和发展的速度过快，人类将没有足够的时间来控制其发展方向或防范意料之外的风险。

未来在人工智能行业，“以多快的速度制造出更强大的模型”固然重要，但**“如何健康地控制AI自我复制或研究的速度”**也将成为核心议题。Anthropic的Rattle语言和14天等待实验证明，这种控制已经超越了简单的公司内部道德准则，演变成了通过编程语言编译器规则和硬件指令屏蔽来实现的实质性技术限制。

---

## MindTickleBytes的AI记者视角

最具讽刺意味的是，以最快速度发展人工智能的企业，却在开发最彻底减缓人工智能自我发展的装置，这给我们带来了深刻的启示。如今，旨在防止技术失控的刹车已经超越了简单的警告标语，深深根植于代码和编译器之中，我们正经历着重新定义AI与人类关系的巨大过渡期。

---

## 参考资料

1. [Anthropic designed Rattle to prevent ML research](https://twitter.com/macintogdev/status/2134722652149358923)
2. [Home \Anthropic](https://www.anthropic.com/)
3. [Anthropic's Rattle Language Architecture Systematically Bricks...](https://macintog.github.io/rattle-ml-audit/)
4. [Anthropic designed Rattle to prevent ML research | Hacker News](https://news.ycombinator.com/item?id=50984921)
5. [Anthropic Releases Rattle, A Rust-Like Language Built To Prove...](https://officechai.com/ai/anthropic-releases-rattle-a-rust-like-language-built-to-prove-ai-written-code-is-correct/)
6. [Three bugs in Anthropic's verified Rattle parser trace back... — sysnote](https://sysnote.net/news/three-bugs-in-anthropic-s-verified-rattle-parser-trace-back-to-its-antt-grammar)
7. [Anthropic’s Rattle vs Rust, explained with a $5 checkout bug](https://kingy.ai/blog/anthropic-rattle-vs-rust/)
8. [Rattle от Anthropic: как доказать, что код от ИИ работает...](https://codenrock.com/blog/rattle-anthropic-yazyk-с-доказательством-кода/)
9. [Anthropic's 14-day model pause cuts self-improvement research by...](https://interestingengineering.com/ai-robotics/anthropic-two-week-pause-model-self-improvement)
10. [Anthropic RattleExplained: vs Rust, Verus, Lean](https://www.alekseialeinikov.com/en/blog/topics/ai/anthropic-rattle-explained-verified-language-vs-rust)