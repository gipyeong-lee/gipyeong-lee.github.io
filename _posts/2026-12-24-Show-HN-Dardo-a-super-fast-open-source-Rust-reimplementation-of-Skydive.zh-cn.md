---
layout: post
title: "AI能直接操作我的电脑？开源屏幕控制代理“达尔多（Dardo）”登场"
description: "轻松了解作为OpenAI Skydive强大替代品的超高速基于Rust的开源Mac代理“达尔多（Dardo）”的功能与特点。"
summary: "面对只需一句话即可操作电脑屏幕的OpenAI Skydive，能够自由选择模型的超轻量开源Rust代理“达尔多（Dardo）”应运而生。"
tags: [AI Agent, Rust, Skydive, Dardo, OpenSource, MacOS]
image: 2026-12-24-Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive.jpg
image_alt: "表现开发者看着MacBook屏幕通过语音操作AI代理的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "面对大型科技公司的封闭订阅经济与使用限制（Cap），开发者和用户开始向开源生态系统发起反击。像达尔多这样轻量级代理的出现，是加速AI工具普及的强有力信号。"
quiz:
  - question: "达尔多（Dardo）主要是用哪种编程语言重新实现的？"
    choices: ["Python", "Rust", "JavaScript"]
    answer: 1
    explanation: "为了最大化性能和轻量化，达尔多是用Rust语言编写的开源Mac代理。"
  - question: "为了运行达尔多（Dardo），语音识别处理是如何进行的？"
    choices: ["始终将音频文件传输到云服务器", "通过搭载在本地（本机）上的模型进行语音识别", "在没有互联网连接的情况下只能输入文本"]
    answer: 1
    explanation: "达尔多通过约481MB大小的本地语音模型在设备内处理语音识别。"
  - question: "以达尔多为代表的开源Skydive克隆版受到关注的主要原因是什么？"
    choices: ["摆脱特定企业的昂贵订阅费限制（Cap）或生态系统依赖，能够自由使用所需的模型和API", "无需互联网即可更换电脑本身", "除了MacBook之外只支持智能手机"]
    answer: 0
    explanation: "开源克隆版让用户摆脱特定企业的专有技术栈或昂贵的月订阅费限制，能够自由连接并使用用户想要的Claude、ChatGPT或自托管模型等。"
lang: zh-cn
ref: 2026-12-24-Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive
---

想象一下。早晨上班拿着一杯热咖啡，对着MacBook屏幕轻松地说道：

“把昨天收到的邮件附件下载并分享到Slack频道，把相关日程登记到日历上。”

还没等碰到键盘或鼠标，屏幕里的鼠标光标便顺畅地移动起来，打开邮件、下载并传输文件，最后瞬间完成日程登记。就像身旁有手脚麻利的秘书在守护并代劳工作一样，这项神奇的技术正是近期人工智能行业最热门的话题——屏幕控制人工智能（AI）代理的真实写照 [来源 17]。 

在此之前，此类功能一直是OpenAI的“Skydive”等大型科技公司独占的高级服务领域 [来源 1]。然而最近，开发者社区和开源阵营正呈爆发式地涌现出与此抗衡的超轻量级替代方案 [来源 20]。其中最引人注目的项目，莫过于采用Rust（以内存安全和极致性能著称的编程语言）完全重生的开源Mac代理**“达尔多（Dardo）”** [来源 1, 来源 19]。

---

## 为什么这很重要？

人工智能用文本回答并编写代码的时代已经司空见惯。然而，真正的生产力革新来自于“AI直接观察我的电脑屏幕并像人一样行动的阶段” [来源 17]。 

然而，迄今为止要想使用这种屏幕控制AI，还存在几个巨大的障壁。首先是费用。像OpenAI Skydive这样具有代表性的商业工具，通常伴随着昂贵的月订阅费和严格的使用量限制（例如每月100~500美元水平的Pro Cap） [来源 15]。其次是隐私和依赖性。我宝贵的屏幕信息和工作记录必须绑定在特定企业的服务器上，并且很难根据自己的喜好自由选择最新的AI模型（例如Anthropic的Claude或开源本地模型） [来源 1]。

包括达尔多在内的开源阵营的反击彻底颠覆了这一格局。用户无需支付昂贵的订阅费并被困在特定企业的生态系统中，而是可以通过连接自己的应用程序编程接口（API）密钥，甚至是自主托管的本地模型，毫无费用负担地使用屏幕控制AI [来源 1, 来源 15, 来源 19]。在家里或办公室的个人电脑环境中，在自己掌控下使唤AI秘书的时代正大步向我们走来。

---

## 轻松理解：达尔多是如何工作的？

简单来说，达尔多是将**“截取并展示我电脑屏幕的眼睛”**、**“将语音转换为文本的耳朵”**以及**“负责思考的大脑”**组装成一个极其轻量化软件包的程序 [来源 1]。

打个比方，大型餐厅（像OpenAI这样的大型科技公司）从烹饪到上菜、结账，只在他们既定的系统内提供服务，并强推昂贵的套餐。相比之下，达尔多则是一辆厨房骨架坚固的超小型餐车（基于Rust的32MB超轻量级应用） [来源 1]。餐车本身非常轻便且快速，但至于在其中放入什么食材（Claude、ChatGPT或自托管AI模型）来烹饪，完全可以由车主随心所欲地选择 [来源 1, 来源 19]。

从技术上讲，达尔多具有以下结构：
1. **语音识别（耳朵）**：语音识别功能直接在本地模型中处理 [来源 1]。它无需通过互联网，直接在我的设备内迅速将语音转换为文本。
2. **思考（大脑）**：根据用户的语音指令和实时屏幕情况判断该做什么的“思考（Thinking）”过程，由用户选择的Claude或ChatGPT套餐、API密钥，或是自行构建的自托管模型负责 [来源 1, 来源 19]。
3. **轻量与速度**：得益于旨在不消耗系统资源的Rust语言特性，应用整体容量仅为32MB，除语音识别模型文件（约481MB）外，它不会拖慢电脑运行，能够流畅驱动 [来源 1]。

---

## 当前现状：开源屏幕控制大战拉开帷幕

以12月中旬为起点，开源开发者社区变得异常火热。在OpenAI发布Skydive后短短的一两天内，GitHub等平台上涌现出了至少6个以上的开源Skydive克隆项目 [来源 20]。

其中另一个代表性项目**“DeskDive”**将应用容量做到了10~16MB的极致轻量化，并展现出了低于6毫秒（ms）的超高速屏幕截图性能 [来源 14, 来源 15]。此外，它还完美支持DeepSeek、Gemini Live、Ollama等用户想要的各种模型以及标准输入输出（stdio MCP） [来源 14]。

在性能方面也传出了令人惊叹的数据。例如，在Apple Silicon（M3 Max）环境下，利用本地模型（Qwen3-VL 2B等）准确查找并指向屏幕中UI元素的中位耗时仅为**1.14秒** [来源 20]。也就是说，无需看云端服务器的脸色，AI代理就能在我的本地设备上以接近实时的速度穿梭于屏幕并工作，这一技术基础已经具备。

达尔多也处于这一潮流的最前沿。它采用MIT许可证，任何人都可以自由取用，目前需要Apple Silicon（苹果芯片）和macOS 14及以上环境 [来源 1]。由开发者Manurueda发起、用Rust独立重新实现Walid Boulanouar的Freefall项目的达尔多，正为Mac用户开启全新的个性化AI体验 [来源 1]。

---

## 未来会怎样？

屏幕控制AI代理的开源化未来会给我们的生活带来哪些变化？

1. **平台与模型的自由组合**：“必须订阅OpenAI才能使用该功能”之类的限制将不复存在。我可以将自己订阅的廉价API或完全免费的开源本地AI模型加载到像达尔多这样轻量级的Rust代理中，让它来操作我的电脑 [来源 1, 来源 15]。
2. **加强安全与隐私**：在处理包含企业机密或敏感个人信息的屏幕时，不愿让所有数据流向大型科技公司服务器的用户，可以通过本地语音识别与自托管模型的组合来安全地运行代理 [来源 1]。
3. **超高速、超轻量客户端普及**：取代沉重的基于Electron的庞大应用，由Rust等编写的几十MB大小的轻量级原生应用将成为标准，在旧款MacBook或笔记本电脑上也能毫无卡顿地常驻并使用AI秘书的环境将变得普遍 [来源 1, 来源 15]。

---

## MindTickleBytes AI记者的视角

当大企业用华丽的付费订阅模型筑起AI功能的城墙时，开源社区总是用最轻盈、最锋利的长矛在城墙上凿出裂痕。达尔多和DeskDive等基于Rust的开源代理证明了，AI不应当是少数垄断企业的专属物，而应该是任何人都能在自己的电脑上自由组装和改造的工具。在即将到来的2027年，取而代之沉重的订阅费，掌中的开源代理像秘书一样在屏幕间穿梭的场景将成为日常 [来源 1, 来源 15]。

---

## 参考资料

1. [Show HN: Dardo, a super fast open source Rust reimplementation of Skydive](https://github.com/manurueda/dardo)
2. [Rustyard: find and install Rust alternatives to the apps you use](https://rustyard.store/)
3. [GitHub - xi-void/arcanum-rs: Open-source Rust reimplementation of...](https://github.com/xi-void/arcanum-rs)
4. [MEITOUCLIENT - Kenshi engine reimplementation](https://meitou.kenshi.wiki/)
5. [gringoestrangeiro/openrad: Open-source Rust reimplementation of...](https://github.com/gringoestrangeiro/openrad)
6. [uutils — cross-platform Rust reimplementations of essential Unix...](https://uutils.org/)
7. [GitHub - lymvista/DeskDive: Open-source ~10-14 MB Rust ...](https://github.com/lymvista/DeskDive)
8. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://news.ycombinator.com/item?id=50905062)
9. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://daiviet.dev/ai-news/show-hn-deskdive-16-mb-rust-open-source-alternative-to-openai-skydive)
10. [Meet Skydive - OpenAI](https://openai.com/index/meet-skydive/)
11. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://hoton.ai/en/news/show-hn-deskdive-16-mb-rs-opena-kzs460)
12. [hn.today - hacker news today](https://hn.today/)
13. [Skydive for free? The open-source clones compared – and where ...](https://tokenstrom.com/posts/skydive-for-free-the-open-source-clones-compared-and-where-local-hits/)