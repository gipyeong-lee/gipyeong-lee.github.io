---
layout: post
title: "如何在本地电脑和云端自由使用开源 AI 模型？"
description: "了解什么是开源 AI 模型，以及如何通过 Ollama 和 Featherless.ai 等工具，让普通人也能在保护个人隐私的同时轻松上手使用。"
summary: "探讨开源 AI 模型的迅猛发展与 2025 年主要趋势，并介绍如何借助 Ollama 和 Featherless.ai 让任何人都能轻松开启开源 AI 之旅。"
tags: [开源AI, 开源模型, AI模型, Ollama, Featherless]
image: 2026-12-25-Getting-Started-with-Open-Models.jpg
image_alt: "展现个人电脑与云端环境中轻松利用开源 AI 模型的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "开源 AI 模型不再是大企业的专属。一个在保护隐私的同时由我们亲手驱动 AI 的时代已经全面开启。"
quiz:
  - question: "2025 年以开放许可证发布的突破性（Frontier）开源 AI 模型有多少个？"
    choices: ["3个", "5个", "10个"]
    answer: 1
    explanation: "2025 年在允许的许可证下发布了 5 个突破性开源 AI 模型 [Key Open-Source AI Models and Updates Shaping 2025](https://www.index.dev/blog/open-source-ai-updates)。"
  - question: "哪项是帮助用户在本地或云端保护个人隐私的同时运行最新模型的代表性工具？"
    choices: ["Ollama", "Photoshop", "Excel"]
    answer: 0
    explanation: "Ollama 允许用户在本地或云端保持完全隐私的前提下运行最新发布的模型 [GitHub - ollama/ollama:Getup and running with Inkling, Kimi, GLM...](https://github.com/ollama/ollama)。"
  - question: "目前本地部署（On-premises）解决方案占据了 LLM（大语言模型）市场的多大比例？"
    choices: ["不到 10%", "过半数", "全部"]
    answer: 1
    explanation: "本地部署解决方案目前掌控了 LLM 市场过半数的份额 [Key Open-Source AI Models and Updates Shaping 2025](https://www.index.dev/blog/open-source-ai-updates)。"
lang: zh-cn
ref: 2026-12-25-Getting-Started-with-Open-Models
---

想象一下，如果你能在断网的飞机上编写文档，或者用人工智能（AI）整理绝不能外泄的敏感个人日记，将是多么方便的一件事。一直以来，我们常用的对话式 AI 服务每次输入问题时，内容都必须传输到大企业的服务器进行处理。正如知名餐厅厨房的绝密配方一样，AI 的“大脑”被严密包裹，我们既无法窥探其内部，也无法根据自己的喜好进行修改。

然而，最近几年 AI 生态系统发生了巨大的地壳变动。现在，任何人都可以直接在自己的个人电脑或云端环境中运行强大的 AI 模型 [Getting Started with Open Models](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0)。在这篇文章中，我们将循序渐进地探讨究竟什么是开源模型、为什么它如此备受瞩目，以及普通用户该如何轻松上手。

## 为什么这很重要？ (Why It Matters)

过去的 AI 技术是由拥有巨额资本和计算能力的少数大型科技企业垄断的领域。普通用户或小型团队只能依赖企业提供的 API（应用程序编程接口，帮助不同软件之间进行通信的规则）服务，这带来了数据隐私问题和沉重的成本负担。将企业内部机密文档或个人日记上传到云端，在安全上存在巨大风险。

然而，开源和开放模型的普及彻底改变了这一范式。事实上，本地部署（On-premises，自建服务器及本地用户环境）解决方案目前已经占据了 LLM（大语言模型，理解和生成人类语言的 AI 算法）市场过半数的份额，成为一股庞大的主流力量 [Key Open-Source AI Models and Updates Shaping 2025](https://www.index.dev/blog/open-source-ai-updates)。 

这对我们意味着什么？首先是**完美的隐私性**。我的数据不会传输到外部服务器，而是在本地设备中处理，从而从源头上切断了信息泄露的风险。其次是**自主性与定制化利用**。我们不再局限于他人设定的框架，可以根据自己的喜好调整模型，或将其与各种工具结合使用。2025 年，在合法授权下发布了多达 5 个突破性（最尖端高性能）开源 AI 模型，证明了开源模型在性能上绝不逊色于闭源模型 [Key Open-Source AI Models and Updates Shaping 2025](https://www.index.dev/blog/open-source-ai-updates)。

## 通俗易懂的解释 (The Explainer)

为了更好地理解开源模型，我们可以举两个生动的比喻。

第一个比喻是**“成品餐厅”与“开源食谱”**的区别。闭源 AI 服务就像花大价钱买名厨做好的成品菜。虽然味道很好，但你不知道配料和做法，也无法按自己的喜好更换食材，如果厨师改了配方，你只能被动接受。相比之下，开源模型就像厨师向全世界分享了写有详细烹饪方法和食材处理方式的食谱。任何人都可以拿着这本书，在自己家里的厨房（个人电脑）亲自做菜，还可以根据自己的口味去掉辣味或者多加芝士进行改造。

第二个比喻是**“共享单车”与“私家单车”**。使用基于云端的 AI 就像租用路边停放的共享单车。虽然方便，但需要持续付费，而且由于是别人骑过的车，很难将车身设置固定得完全符合自己的身体。相反，在本地环境中下载并使用开源模型，就像拥有一辆完全属于自己的自行车。一旦把它搬回家，即使没有网络也可以随时骑行，并且可以把车座高度调节到最适合自己身高的位置，还能终身免费骑行。

从 Allen AI 的 OLMo 项目等案例中可以看出，各方正积极推动将从数据收集到模型训练的整个模型流程（Model flow，AI 构建的完整生命周期）进行透明化公开并使其可访问 [Our fully open language model and complete model flow.](https://allenai.org/olmo)。这为透明地验证和改进 AI 是通过什么数据、如何进行训练奠定了基础。

## 当前现状 (Where We Stand)

那么，现在普通用户要想使用开源模型，需要经历多么复杂的流程呢？过去，由于需要处理复杂的命令行和繁多的配置文件，这被认为是开发者的专属领域。但最近几年，运行和利用 AI 的门槛已经大幅降低。 

2025 年是基础设施走向成熟的一年，使得 AI 能够在生产环境（实际服务运行环境）中更加轻松地运行 [OpenAI for Developers in 2025 - developers.openai.com](https://developers.openai.com/blog/openai-for-developers-2025)。如今，无需复杂的底层设施知识，任何人只需点击几下或输入简单的命令，就能运行开源模型的生态系统已经建立起来。

这里有两个值得关注的代表性工具：

1. **Ollama**: Ollama 是一项代表性工具，可帮助用户在本地电脑或云端保护绝对隐私的同时，轻松运行最新发布的模型 [GitHub - ollama/ollama:Getup and running with Inkling, Kimi, GLM...](https://github.com/ollama/ollama)。安装程序并输入简单的一行命令，大语言模型就会在你的电脑中运行，让你在没有网络连接的情况下也能与 AI 对话。
2. **Featherless.ai**: 对于没有闲暇亲自构建服务器或进行运维（Ops）的用户，Featherless.ai 提供了基于使用量（Usage-based）的推理服务，无需复杂的托管过程即可稳定部署和利用开源模型 [Freedom to reliably deploy any open model effortlessly.](https://featherless.ai/)。只要拥有一个与 OpenAI 兼容的 API 密钥，就能以最快的响应速度使用数不清的开源模型 [Freedom to reliably deploy any open model effortlessly.](https://featherless.ai/)。

此外，主要企业也开始提供开源模型 [Open models by OpenAI | OpenAI](https://openai.com/open-models/)。这使得开发者和企业能够自由地进行商业用途的实验和定制，而无需担心著佐权（Copyleft，版权共享义务）规定或专利侵权风险 [Open models by OpenAI | OpenAI](https://openai.com/open-models/)。在开发领域，诸如 Command Code 这样支持开源模型的强大编码智能体工具也应运而生，进一步提升了词元（Token）效率和工具调用的稳定性 [Command Code](https://commandcode.ai/)。

## 未来会怎样？ (What's Next)

开源模型生态系统的成长将为我们的日常生活带来哪些变化？纵观专家意见与生态系统趋势，AI 技术正朝着越来越小巧、智能且易于接触的方向演进 [Open-source AI in 2025: Smaller, smarter and more ... - IBM](https://www.ibm.com/think/news/2025-open-ai-trends)。

在不久的将来，智能手机、平板电脑、家用 PC 等个人设备上将默认搭载并运行轻量且强大的开源模型。无需依赖庞大的云端服务器，你的智能手机就能实时学习你的声音和行为模式，扮演定制化助理的角色。在这个过程中，对隐私泄露的担忧将彻底消失。 

此外，随着开源阵营和闭源阵营之间的竞争日益激烈，成本将会降低，速度和性能也将以更快的速度提升 [Key Open-Source AI Models and Updates Shaping 2025](https://www.index.dev/blog/open-source-ai-updates)。随着垄断性技术壁垒的降低，全球无数的开发者和研究人员有望通力合作，迅速突破 AI 的极限。各位读者不妨也通过 Ollama 等工具轻松下载开源模型，开启尝试打造属于自己的私密 AI 助理的小挑战？

---

## MindTickleBytes AI 记者视角

开源 AI 模型的普及就像是过去从庞大的大型机（Mainframe）时代跨越到个人电脑（PC）时代的转折点。既然人人都能在自己的设备上拥有并控制 AI 的时代已经到来，技术主权正在从巨头企业向个体转移。请不要错过在保护隐私的同时，将聪明 AI 握在手中的那份乐趣。

---

## 参考资料

1. [Getting Started with Open Models](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0)
2. [Command Code](https://commandcode.ai/)
3. [GitHub - ollama/ollama:Getup and running with Inkling, Kimi, GLM...](https://github.com/ollama/ollama)
4. [The 11 best open-source LLMs for 2025 – n8n Blog](https://blog.n8n.io/open-source-llm/)
5. [Freedom to reliably deploy any open model effortlessly.](https://featherless.ai/)
6. [Open models by OpenAI | OpenAI](https://openai.com/open-models/)
7. [Our fully open language model and complete model flow.](https://allenai.org/olmo)
8. [Key Open-Source AI Models and Updates Shaping 2025](https://www.index.dev/blog/open-source-ai-updates)
9. [Open-source AI in 2025: Smaller, smarter and more ... - IBM](https://www.ibm.com/think/news/2025-open-ai-trends)
10. [2025 Open Models Year in Review - interconnects.ai](https://www.index.dev/p/2025-open-models-year-in-review)
11. [Open Source AI Models: Global Boom, New Contributions, and ...](https://dev.to/kanhaiya2909/open-source-ai-updates)
12. [OpenAI for Developers in 2025 - developers.openai.com](https://developers.openai.com/blog/openai-for-developers-2025)
13. [The State of Open Models - by Nathan Lambert](https://www.interconnects.ai/p/state-of-open-models-2025)