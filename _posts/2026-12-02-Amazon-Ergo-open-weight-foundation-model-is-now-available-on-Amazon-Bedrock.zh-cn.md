---
layout: post
title: "亚马逊推出的 1.1 万亿参数 AI“Ergo”，会改变开发者的游戏规则吗？"
description: "亚马逊在 Amazon Bedrock 上发布了其首个开源权重基础模型 Ergo。本文将带您轻松了解专为编程和智能体任务打造的 Ergo 的特点、企业安全性及使用方法。"
summary: "亚马逊在 Amazon Bedrock 和 Hugging Face 上正式推出了首个开源权重模型“Ergo”，参数规模达 1.1 万亿，专为软件工程和复杂的智能体（Agent）任务而设计。"
tags: [Amazon, Ergo, AI, Bedrock, OpenWeight, CodingAgent]
image: 2026-12-02-Amazon-Ergo-open-weight-foundation-model-is-now-available-on-Amazon-Bedrock.jpg
image_alt: "运行在 Amazon Bedrock 平台上的开源权重 AI 模型 Ergo 的概念插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Ergo 的发布不仅仅是公开了一个大型模型，它以能够消除企业数据泄露担忧的零数据保留（Zero Data Retention）和压倒性的超高性价比为双重武器，必将在开发者生态系统中引发巨大的地壳变动。"
quiz:
  - question: "亚马逊发布的第一个开源权重基础模型的名称是什么？"
    choices: ["Bedrock", "Ergo", "Trainium"]
    answer: 1
    explanation: "亚马逊发布了专为软件工程和智能体任务打造的首个开源权重模型“Ergo”。"
  - question: "在 Amazon Bedrock 中使用 Ergo 时，关于企业数据安全可保证的代表性特征是什么？"
    choices: ["数据无限期存储", "零数据保留（Zero Data Retention）", "利用自动广告定向"]
    answer: 1
    explanation: "Amazon Bedrock 上的 Ergo 提供零数据保留，不存储提示词或输出，也不用于模型训练。"
  - question: "Ergo 的整体参数规模是多少？"
    choices: ["550亿个", "1,100亿个", "1.1万亿个"]
    answer: 2
    explanation: "Ergo 采用混合专家（MoE）结构，拥有总计 1.1 万亿个参数（每个 token 激活 550 亿个）。"
lang: zh-cn
ref: 2026-12-02-Amazon-Ergo-open-weight-foundation-model-is-now-available-on-Amazon-Bedrock
---

想象一下。上班路上你打开笔记本电脑，向人工智能（AI）编程助手下达指令：“分析我们公司庞大的遗留支付系统代码，找出所有安全漏洞并进行修复。同时，把相关的测试代码也全部写好。”过去，AI 经常会在中途停顿或忘记上下文而频频报错，而现在，它只需几分钟就能完美理解数万行代码，并自主完成复杂的多步骤任务。 

云计算巨头亚马逊（Amazon）于 2026 年 12 月 1 日发布了一项重大公告，将这一未来变为现实 [Source 3, Source 6]。亚马逊人工智能研究机构——亚马逊前沿模型研究（Amazon Frontier Model Research）正式公布了其独立开发的第一个开源权重（Open-Weight，即公开 AI 内部大脑设计图和权重文件，任何人都可以下载并直接运行或修改的模型）基础模型——**Ergo（埃尔戈）** [Source 3, Source 6, Source 10]。 

此次发布不仅意味着又增加了一个 AI 模型，更重要的是，它彻底阻断了企业一直以来担心的的数据泄露问题，并戏剧性地提升了软件开发与自主智能体（Agent，指接受用户指令后自主判断并通过多步骤执行任务的 AI 系统）工作的效率，因此吸引了全球开发者和科技界的高度关注 [Source 1, Source 5]。

---

## 为什么这很重要？

在我们每天使用的智能手机应用、网上商城和银行服务背后，交织着数百万行复杂的代码。添加一个新功能或修复一个 Bug，都需要无数开发者熬夜加班和精细审查，这是一个艰辛的过程。此前，许多企业都希望将 AI 应用于编程，但却遇到了两道巨大的高墙。 

第一道墙是**安全与隐私之墙**。企业的核心资产源代码和内部数据可能会被传输到外部 AI 服务器并被重新用于训练，这种担忧使得金融机构和大企业很难全面引入基于云的 AI。第二道墙是**成本与性能的局限**。处理复杂且历时较长的编程任务需要极大规模的 AI，但其速度往往太慢，或者 Token（AI 读取和书写句子的最小单位片段）成本高昂得让人难以承受。

Ergo 正面击破了这两大难题。通过 Amazon Bedrock（企业可以安全使用各种高性能 AI 模型的云服务）提供的 Ergo 保证了**零数据保留（Zero Data Retention，即服务器绝不存储用户输入的提示词和 AI 输出的结果，也不会将其用于模型训练的安全政策）** [Source 1, Source 14]。这使得企业无需担心敏感代码外泄，便能安全地利用顶级 AI [Source 2, Source 14]。 

此外，它还制定了极具颠覆性的低价标准——全球配置文件标准下，每百万输入 token 收费 1 美元，每百万输出 token 收费 3 美元 [Source 5]，为从初创企业到大型企业的各类机构铺平了无成本压力启动大规模智能体工作流的道路 [Source 5]。

---

## 轻松理解：Ergo 是如何运作的？

要直观地理解 Ergo 的真面目，不妨想象一家庞大的综合医院。医院里有无数的医生，但每当有患者到来时，并非所有医生都会涌入诊室。相反，只有几位最符合症状的专科医生会被呼叫进行联合会诊。打个比方，Ergo 就是这样一种由众多专业领域的头脑高效协作的结构。

Ergo 是一个拥有**总计高达 1.1 万亿参数（Parameter，AI 通过学习积累和调节知识的突触式连接值）**的庞大模型，但其内部结构采用了“混合专家（MoE，Mixture-of-Experts）”方式设计 [Source 3]。在总共 1.1 万亿个庞大大脑中，处理特定单词或指令时实际激活的参数**每个 token 仅有 55 billion（550 亿个）** [Source 3]。

简单来说，平时它行动轻巧敏捷，而一旦遇到极其复杂的编程逻辑或架构设计问题，它就会聪明地唤醒该领域专属的内部“专家神经网络”进行协作。正因如此，尽管体型庞大，它依然能够在 Amazon Bedrock 环境中以每秒高达 400 个 token 的惊人速度输出回答 [Source 8]。

此外，Ergo 还支持**高达 100 万 token 的庞大上下文窗口（Context Window，AI 一次性能记住和处理的信息量）**以及最高 128K 的输出容量 [Source 3]。这意味着它能够将整整一本书篇幅的大规模源代码全部记住，在一目了然地把握文件之间复杂的依赖关系和调用关系后执行修改任务。

---

## 现状：在哪里以及如何使用？

亚马逊前沿模型研究团队仅用了 11 个月时间从零构建基础设施并最终完成了 Ergo，目前它正通过各种渠道触及开发者的手中 [Source 16]。

1. **Amazon Bedrock**：可以在企业级云环境中以 API（应用程序编程接口）的形式安全调用，并与 Codex、Kiro、OpenCode、Claude Code 等主流编程工具及智能体环境实现无缝对接 [Source 4, Source 5]。
2. **Hugging Face 及自托管**：不希望依赖云服务或希望将模型直接部署到公司内部本地服务器的开发者团队，可以通过 Hugging Face 直接下载 Ergo 的权重文件 [Source 3, Source 10]。还可以利用 SGLang 或 vLLM 等高性能推理框架将其部署到自己的服务器上 [Source 15]。
3. **开源权重许可证**：Ergo 依据“亚马逊 Ergo 开源权重许可证（Amazon Ergo Open-Weights License）”提供，只要遵守允许的使用政策，全面允许商业使用、重新分发、修改及微调 [Source 15]。

实际上，在亚马逊自行报告的 7 个主要编程基准中，Ergo 堂堂正正地荣登美国产开源权重模型榜首，并在所有开源权重模型中证明了顶级水平的性能 [Source 13, Source 16]。特别是据评估，在与最新商用模型 GPT-5.5 的对比中，它在特定的软件工程任务中表现出了高出 18% 的卓越性能，令科技社群感到震惊 [Source 15]。

---

## 未来会怎样？

Ergo 的出现预示着软件工程范式的巨大变革。如果说过去的 AI 只是“帮我写个函数”级别的单次性助手，那么像 Ergo 这样拥有 1 万亿参数级别的智能体模型，将成为在后台运行数天、自主运行测试、修复 Bug 并重构架构的“自主型开发伙伴”。

特别是随着 AWS 将 Ergo 与 Trainium 等自主 AI 芯片基础设施相结合进行持续升级，开发成本有望进一步降低，智能体的工作连贯性也将变得更加持久 [Source 3]。未来，企业将能够为开发者打造这样一个环境：大幅减少他们花在编写重复性样板代码或简单调试上的时间，从而专注于更具创造性的系统设计和业务逻辑。

---

## MindTickleBytes 的 AI 记者视角

Ergo 的发布就像是为“开源权重 AI 生态系统”注入了一台巨大的氧气呼吸机。此前，高性能智能体模型领域一直局限于少数科技巨头的封闭式 API 之中，而随着亚马逊开放了集安全、价格和性能于一身的 1.1 万亿参数巨型模型，整个格局彻底改变了。一个企业无需担心数据泄露，即可在自有基础设施和云端自由穿梭、调用真正自主编程智能体的时代已经开启。

---

## 参考资料

1. [Amazon Ergo open weight foundation model is now available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
2. [Amazon Ergo - Amazon Ergo on Amazon Bedrock](https://www.bing.com/aclick?ld=e87FZZPMkPQYU5CRnpyOUljTVUCUz7uiwKXvhRYNWWiKqYY7c295yGsIT15dtR4coPaLFvGA6Osh-mguAwndu_N0Anc1vB_Ehja6XF1ZOAoTxnAYRWOb0Dh2fQx6oKt0rs5e3ky0GtAE_4KSKjvUQuGFPsSEMZjMzGvUiECI0f6McfMDvYMahoI_rTNb3V7XkdL7ngTYPKE9xJDhigoKOgqIjcw38&u=aHR0cHMlM2FsbmV0Yy4uZC4u)
3. [Amazon Ergo: 1.1T Open-Weight MoE for Agentic Coding on Bedrock](https://explainx.ai/blog/amazon-ergo-open-weight-bedrock-trainium3-december-2026)
4. [What Is Amazon Ergo? Amazon's Open-Weights Model Explained ...](https://www.corsair.com/us/en/explorer/corsair-pro/workstations/what-is-amazon-ergo/)
5. [Amazon Ergo on Bedrock: AWS's First Open-Weight Model, Price ...](https://dev.to/damogallagher/amazon-ergo-on-bedrock-awss-first-open-weight-model-price-regions-licence-379b)
6. [Amazon Releases Open-Weight Ergo Model for Agentic Coding](https://www.unite.ai/amazon-releases-open-weight-ergo-model-for-agentic-coding/)
7. [Amazon releases its first open-weight model, Ergo, to protect ...](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
8. [Amazon Ergo - Amazon Ergo on Amazon Bedrock](https://www.bing.com/aclick?ld=e8_LmWNRGanpCpQ3x9orm3yzVUCUwYkF2AvVGQlqsRPy23m-BAT0mC7e97Gh_O8X25MwiyJK8xh8m0qgSdaHI67sk4_9clj-JgRz0dWSdPNWDT1bw9PLge5a5tEjlKx1vIkLX3K8RYI6Twj4VRjkjA-3wVyefTxcpjkFV0Nb-hc9veqK8XsbQeBdV_6R0Z1FZp-FOVt5NuxyjAPTD0zkcDGRaTUQg&u=...)
9. [Introducing Amazon Ergo: A fast, cost-effective open-weights ...](https://www.aboutamazon.com/amazon-ergo)
10. [Open-Weight LLM - Amazon Ergo - AWS](https://aws.amazon.com/products/ergo/)
11. [Amazon releases Ergo open-weight AI model — CASRAI](https://casrai.org/news/amazon-ergo-open-weight-ai-model-research-2026)
12. [AWS releases open-weight Ergo AI model after China crackdown...](https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html)
13. [Amazon releases Ergo open-weights model for coding agents](https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/)
14. [Amazon Announces Ergo, a 1.1 Trillion Parameter Open Model](https://www.techpowerup.com/355395/amazon-announces-ergo-a-1-1-trillion-parameter-open-model)
15. [Amazon's open-weight 1.1T Ergo model beats GPT-5.5 by 18% in...](https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model)
16. [Amazon is now a frontier AI lab (Ergo, explained) - YouTube](https://www.youtube.com/watch?v=ubMhz8-NsGU)
17. [TLDR - A Byte Sized Daily Tech Newsletter](https://tldr.tech/)