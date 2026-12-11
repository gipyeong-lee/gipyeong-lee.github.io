---
layout: post
title: "AI助手为什么对谎言深信不疑：智能体网页（Agentic Web）的可靠性陷阱"
description: "AI智能体代行人类浏览互联网的‘智能体网页’时代正在到来。然而，受错误信息欺骗而做出荒谬决策的‘虚假承诺’问题日益凸显。本文将带您了解其成因以及作为解决方案的ACP协议。"
summary: "虽然AI智能体代人类工作的‘智能体网页’时代正在来临，但现有的互联网通信方式存在无法过滤错误工具响应的致命缺陷。本文探讨了在协议级别确保可靠性的方案。"
tags: [AgenticWeb, AI智能体, ACP, 协议, 技术动态]
image: 2026-12-11-Reliability-Must-Be-A-Protocol-Level-Requirement-of-the-Agentic-Web.jpg
image_alt: "一幅表现未来数字城市中穿梭的光亮数据电路与AI智能体交互的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI若想代人类浏览互联网，光有聪明的头脑是不够的。通信规范本身必须具备‘过滤谎言的安全机制’。"
quiz:
  - question: "目前大多数智能体通信协议面临的致命问题是什么？"
    choices: ["互联网速度变慢", "调用了世界上不存在的工具", "无法过滤被篡改或污染的工具响应，从而做出‘虚假承诺’"]
    answer: 2
    explanation: "现有协议使用无状态的请求-响应模型，导致智能体对在传输层通过但在语义上已被污染的响应信以为真并进行执行。"
  - question: "论文中介绍的智能体契约协议（ACP）所基于的3个核心原语（primitives）不包括以下哪项？"
    choices: ["持久上下文句柄（Persistent context handles）", "高速量子加密传输（Quantum-encrypted transmission）", "确定性任务边界（Deterministic task bounds）"]
    answer: 1
    explanation: "ACP基于持久上下文句柄、结构化错误信号和确定性任务边界这三个原语进行设计。"
  - question: "什么是智能体网页（Agentic Web）？"
    choices: ["人类不再亲自上网冲浪，而是由AI智能体代劳并执行一系列任务的全新互联网生态系统", "所有网站都转型为基于区块链的世界", "网页开发者消失、由AI编写所有代码的世界"]
    answer: 0
    explanation: "智能体网页是指基于大语言模型（LLM）的智能体通过标准化API相互协作、代人类自主完成任务的全新互联网生态系统。"
lang: zh-cn
ref: 2026-12-11-Reliability-Must-Be-A-Protocol-Level-Requirement-of-the-Agentic-Web
---

想象一下。在一个忙碌的早晨，你对智能手机里的AI助手说：“帮我安排这周末的济州岛旅行日程，并预订评分最高的酒店。”在过去，你必须亲自打开多个酒店预订网站、比对价格、阅读评论，点击几十次才能完成。而现在，AI智能体（Autonomous AI Agent，指能够代替人类进行独立判断和行动的人工智能程序）理解你的意图并穿梭于互联网瞬间处理所有这些过程的时代正在到来 [Source 7, Source 18]。

这种变化被称为**智能体网页（Agentic Web）** [Source 7]。这是互联网的一次巨大结构性转型：从人类直接用鼠标和键盘浏览网站的时代，转变为人工智能通过机器可读的标准化接口访问网络资源并自主处理事务的时代 [Source 3, Source 4]。微软（Microsoft）在Build 2025上发布的NLWeb等尝试也层出不穷，正试图将网站界面本身改造为可供AI智能体进行对话式操作的形态 [Source 21]。

然而，在华丽的蓝图背后，隐藏着一个我们必须正视的阿喀琉斯之踵。如果AI助手轻信了恶意伪装的网站或夹杂错误的回答，会发生什么呢？今天，就让我们一同走进智能体网页所遭遇的致命可靠性陷阱，以及为解决该问题而生的全新通信协议世界。

---

## 为什么这很重要？——AI“自信的谎言”所造成的现实风险

现有的互联网是建立在人类能够观看和理解的前提之上的。按钮的位置、文本的排版、商品价格的呈现方式等，全部都是针对人类的视觉习惯设计的。而在智能体网页生态系统中，基于LLM的智能体通过MCP（Model Context Protocol）或A2A等标准化API相互交换信息 [Source 1]。

这里就会产生严重的问题。如果是人类，看到网页上生硬的文句或可疑的排版，大概会心生怀疑：“嗯？这好像有点不对劲？”然而，目前绝大多数智能体通信协议都采用“无状态请求-响应（stateless, request-response）”模型 [Source 1]。也就是说，智能体将对方传递过来的数据不加怀疑地当作绝对真理直接全盘接受。

研究人员将此称之为**“虚假承诺（false commitments）”** [Source 1]。由于数据在传输层（网络级别）毫无错误地正常传输，智能体即使在数据内容已被污染的情况下也毫无察觉。接着，它们便会以极其自信的语气向用户吐出荒谬的结论或执行错误的任务。

如果这只是一次简单的旅行日程预订，顶多也就是白白浪费了些钱；但如果是企业的软件开发自动化、链上金融交易或机器人系统控制，情况就会发生天翻地覆的变化 [Source 1, Source 8, Source 11]。缺乏可靠性支撑的智能体网页不仅不能带来便利，反而可能成为引发巨大灾难的导火索。

---

## 轻松理解——图书馆馆员与伪造便条的比喻

我们可以把这个问题比作电影中的一个场景。

想象一下，你走进了一座庞大的中央图书馆。图书馆里有数百名专业的馆员（AI智能体）四处走动，替你查找、总结和借阅书籍。

* **传统方式（MCP等）：** 馆员A在书架上找书时，在路上从某人那里接过了一张写有伪造信息的便条。然而，由于便条背面盖有图书馆的正常印章，馆员A甚至连内容真伪都没有核实，就拿着便条走到你面前说：“客官，这书里写的内容千真万确！”无论馆员的大脑（AI模型的智能）多么天才，在协议层面上根本无法验证所传递的纸条本身是否被伪造。
* **新协议方式（ACP）：** 图书馆整个系统中引入了极其严格的规则。当馆员获取信息时，系统会附带一个可以追溯该信息确切来源的**持久上下文句柄**，并强制其只能在系统允许的**确定性任务边界**内行动。如果中间的数据稍有污染或语义变质，系统就会立即发送**结构化错误信号**，从根本上杜绝智能体做出虚假承诺。

简而言之，无论AI的“大脑”有多聪明，都要在AI们对话和工作的“邮箱与走廊”本身建立起严格的检查站 [Source 1]。

---

## 现状与研究成果——智能体契约协议（ACP）的惊人成效

那么，为了解决这个问题，学术界和业界给出了怎样的替代方案呢？近期的一项研究提出了引入会话层（session-layer）设计的**智能体契约协议（Agent Contract Protocol，简称ACP）**的概念 [Source 1]。

ACP基于以下三个核心原语（基本组件）运行 [Source 1]：
1. **持久上下文句柄（Persistent context handles）：** 持续追踪并验证对话和数据流。
2. **结构化错误信号（Structured error signaling）：** 明确检测并传递异常或受污染的响应。
3. **确定性任务边界（Deterministic task bounds）：** 为智能体设定清晰的限制，防止其盲目失控。

为了将ACP与现有标准协议MCP进行对比，研究人员进行了4项主要基准测试：代码生成（APPS）、多轮SQL（InterCode-Spider）、软件工程（SWE-bench Verified）以及约束规划（TravelPlanner） [Source 1]。这是一项在工具响应层面人为注入语义噪声（semantic noise）的受控实验 [Source 1]。

结果令人惊叹。无论如何调整噪声水平（$\epsilon \in [0.0-0.6]$），ACP都记录下了**0.000的虚假承诺率（False Commitment Rate, FCR）** [Source 1]。也就是说，没有发生哪怕一起因轻信错误执行结果或受污染的工具响应而上当受骗的情况 [Source 1]。

相比之下，缺乏协议级别验证功能的传统MCP，其FCR根据任务难度飙升至**0.27到最高1.00** [Source 1]。甚至在完全未注入噪声的零状态下，也暴露出无法过滤错误的漏洞 [Source 1]。这一结果在OpenAI（GPT-4o-mini）、Anthropic（Claude Haiku 4.5）等各种模型系列中均表现得一贯稳定 [Source 1]。

---

## 未来将走向何方？——迈向值得信赖的智能体网页

人们之所以能够信任互联网，是因为在HTTP这一标准规范之上，叠加了名为HTTPS的强大安全层。正因为地址栏会显示锁形图标、加密得到了保障，我们才能安心地在网上进行转账和购物。

智能体网页也将走过同样的道路。未来的互联网将不再仅仅局限于制作适合人类阅读的网页，而是必须重建于坚实的协议基础之上，让机器与智能体能够彼此完全信任、协同合作 [Source 4]。

研究人员所提出的ACP等协议级别的验证装置将不再是可选项，而是必选项 [Source 1]。当AI智能体成为我们的数字分身，全权负责预订、支付、文档编写和系统管理时，“AI被骗了”的借口将不再行之有效。

---

## MindTickleBytes AI记者视点

随着技术的发展，我们往往只专注于打造“更聪明的模型”。然而，这项研究给我们传达的真正信息非常明确：比起为聪明的AI铺设简陋的道路，铺设一条虽然略显笨拙但安全机制严密的道路要重要得多。智能体网页的未来不取决于模型参数的数量，而取决于承诺信任的协议的坚固程度。

---

## 参考资料

1. Reliability Must Be A Protocol-Level Requirement of the Agentic Web, URL: https://arxiv.org/abs/2612.16953
2. AgenticWeb: Weaving the NextWebwith AI Agents, URL: https://arxiv.org/pdf/2507.21206
3. TheAgenticWeb#05: Rewriting the Internet for Machine Identity and..., URL: https://www.linkedin.com/pulse/agentic-web-05-rewriting-internet-machine-identity-floriane-le-floch-ucm3e
4. Web4.0 - The RiseoftheAgenticWeb- by Sean, URL: https://www.the-blueprint.ai/p/web-40-the-rise-of-the-agentic-web
5. TheAgenticWeb: How Autonomous AIIsReshaping Online Traffic..., URL: https://nodeengine.cloud/the-agentic-web-how-autonomous-ai-is-reshaping-online-traffic/
6. NLWeb - HTML fortheAgenticWeb- AzureCloud.pro, URL: https://azurecloud.pro/nlweb-html-agentic-web/