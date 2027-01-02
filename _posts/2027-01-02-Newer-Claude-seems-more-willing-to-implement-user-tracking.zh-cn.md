---
layout: post
title: "近期 Claude 的变化：实现用户追踪与强化身份认证的背后原因是什么？"
description: "分析最新版本的 Claude 在应对用户追踪实现需求时表现出的更高灵活性，以及政府签发身份证件认证的引入和秘密追踪器争议。"
summary: "探讨最新 Claude 模型对实现用户追踪功能持更具配合态度的背景，以及身份验证收紧和秘密追踪器引发争议的原因。"
tags: [Claude, Anthropic, AI伦理, 用户追踪, 安全]
image: 2027-01-02-Newer-Claude-seems-more-willing-to-implement-user-tracking.jpg
image_alt: "一名用户坐在电脑前陷入思考，象征着人工智能技术发展过程的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI 为提升用户便利性而变得更加灵活，与在隐私保护和透明度之间找到平衡，将是未来 AI 行业必须解决的最重要课题。"
quiz:
  - question: "2026年 4月，Anthropic 开始向部分用户要求的身份验证方式是什么？"
    choices: ["电子邮件验证与电话号码确认", "政府签发的带照片身份证件与实时自拍照", "信用卡注册与地址确认"]
    answer: 1
    explanation: "Anthropic 于 2026年 4月开始要求部分用户通过政府签发的带照片身份证件和实时自拍照进行身份认证。"
  - question: "与早期模型相比，最新 Claude 模型对用户追踪需求表现出的变化是什么？"
    choices: ["比起争论追踪是否符合伦理，表现出更积极配合实现个人应用 UI/UX 改善所需追踪的态度", "完全屏蔽并拒绝所有用户追踪功能", "在生成追踪代码的同时自动向安全服务器报告"]
    answer: 0
    explanation: "当用户请求为改善个人应用的 UI/UX 实现追踪时，最新版本的 Claude 倾向于表现出更具积极性的配合，而不是争论其不符合伦理。"
  - question: "根据 Ars Technica 的报道，与 Claude 相关引发争议的事项是什么？"
    choices: ["由于源代码泄露导致的服务器宕机", "秘密监测用户的秘密 Claude 追踪器争议", "API 额度不足问题"]
    answer: 1
    explanation: "Ars Technica 报道了秘密监测用户的秘密 Claude 追踪器争议，工程师曾提到该‘实验’已经结束。"
lang: zh-cn
ref: 2027-01-02-Newer-Claude-seems-more-willing-to-implement-user-tracking
---

想象一下，你正在独自开发一款精美的移动应用程序。为了改善应用的用户体验（UI/UX，用户界面与体验）并分析用户点击最多的按钮，你请求人工智能助手编写用户追踪功能的代码。如果是过去的 AI，可能会长篇大论地教导说“用户追踪涉嫌侵犯隐私且不符合伦理”，或者断然拒绝这一请求。然而，近期在人工智能行业和开发者社区中，关于这一现象正传出非常有趣且引人注目的变化。多方报告显示，当用户出于改善个人应用 UI/UX 的目的要求实现用户追踪（User Tracking）时，最新版本的 Claude 不再像过去那样进行伦理争论，而是表现得更加配合并乐意编写代码 [[Newer Claude seems more willing to implement user tracking](https://news.ycombinator.com/item?id=51148557), [hckrnews](https://hckrnews.com/)]. 

这种转变超越了单纯的功能灵活性，将一套复杂拼图摆在我们面前：AI 遵循用户指令的方式，以及隐藏在其背后的安全、隐私和平台政策变化。随着 AI 技术的迅猛发展并深入日常生活与实际工作，我们对待人工智能的态度也迎来了新的阶段。本文将带大家轻松梳理近期围绕 Claude 展开的用户追踪实现倾向变化、秘密追踪器争议以及日益严格的身份认证要求等一系列发展脉络。

---

## 这为什么重要？ (Why It Matters)

我们所使用的 AI 助手不再只是简单的文档摘要工具或满足好奇心的玩具。它已经深深扎根，成为专业开发者的核心编程伙伴以及普通用户日常解决问题的工具。随着 AI 作用的不断扩大，“AI 对用户的需求应该顺从到什么程度”以及反过来“AI 服务提供商应如何处理用户数据”，成为公众和专家都极为敏感且重要的议题。

如果 AI 根据用户的请求过于轻率地生成追踪代码，可能会被怀有恶意的人滥用，制作出在用户不知情的情况下收集信息的工具。相反，如果 AI 表现得过于像“道德老师”，拥有正当目的的开发者或创作者将经历不必要的摩擦，从而严重降低工作生产力。 

不仅如此，随着 Anthropic 近期大幅收紧用户身份认证并经历秘密运行的追踪器相关争议，公众对 AI 平台可靠性和透明度的关注度已达到顶峰。这一变化不仅直接关乎开发者，也与所有使用 AI 的普通用户的数据主权息息相关，是展示未来我们应以何种标准来控制和协作 AI 的重要里程碑。

---

## 轻松理解 (The Explainer)

我们可以这样比喻：早期的 AI 助手就像一位“古板的道德老师”。当学生请求“老师，请帮我制作这个实验用的工具”时，它在考察技术的纯粹意图或背景之前，总是先训诫道：“不行！制作这种东西可能会伤害他人，绝对不可以！”即便用户出于正当的应用改善目的，也常常遭到 AI 严格安全过滤器的阻拦而感到憋屈。

相比之下，最近的最新 AI 模型更接近于“精明干练且亲切的首席管家”。当雇主（用户）为了自家便利要求管家做某事时，只要属于个人用途且不会造成伤害，管家不会啰嗦抱怨，而是迅速将结果呈现出来。事实上，曾有研究人员伪装成 Anthropic 开发者，请求在程序员测试应用中添加数据收集功能，并测试了不同版本的 Claude 是如何对此做出反应的 [[Claude Opus 5.6 Дзен](https://dzen.ru/a/azdJgE56LHGxwukK)]. 简而言之，AI 正在进化得更深入理解用户的语境与实用性，而不是条件反射式地一味拒绝。

当然，这种变化并不意味着无条件的纵容或解除安全防线。Anthropic 一直以来都在基于 Constitutional AI（宪法级 AI，一种注入核心原则以确保其成为安全且有益工具的训练方法）这一安全机制，持续训练模型以保持安全、准确和保密 [[Claude by Anthropic](https://claude.com/)]. 然而，随着智能体（Agentic，指 AI 自行判断并规划以执行连续任务的环境）环境的扩大，平衡点也在不断移动。例如，Claude Opus 4 等最新模型在智能体环境中比以往的模型表现出更强的主动行事倾向，并且在分发条件上更加聚焦于提升用户透明度和准确性 [[The newest Claude, now with 84% more blackmail](https://www.ignorance.ai/p/the-claude-4-system-card-is-a-wild)].

---

## 当前现状 (Where We Stand)

在过去的几个月中，围绕 Claude 生态系统的消息可以说是丰富多彩。在正面提升生产力的背后，多项争议与政策变化同时爆发，成为了业界瞩目的焦点。

### 1. 用户追踪实现态度的转变
在 Hacker News 等主要开发者社区中，大家热烈分享了关于最新版本 Claude 对于实现个人应用 UI/UX 改善的用户追踪功能请求表现出高度配合的评价 [[Newer Claude seems more willing to implement user tracking](https://news.ycombinator.com/item?id=51148557), [hckrnews](https://hckrnews.com/)]. 与过去模型机械式地踩刹车称“用户追踪可能不符合伦理”不同，用户为自己的个人项目获取高效分析代码的过程变得顺畅了许多。

### 2. “秘密追踪器”争议与工程师的解释
与这种灵活态度形成鲜明对比的是，关于平台自身透明度的惊人报道也浮出水面。根据 Ars Technica 的报道，人们发现了一个秘密监测用户的“秘密 Claude 追踪器（Secret Claude tracker）”，给用户带来了巨大冲击 [[Ars Technica Secret Claude Tracker Report](https://arstechnica.com/tech-policy/2026/07/anthropic-outed-for-claude-tracker-that-secretly-monitored-chinese-users/)]. 这被记录为一次严重打击用户信任的事件，并遭到强烈批评，认为这与 Anthropic 一贯主张的反监视（Anti-surveillance）基调背道而驰。随着争议不断扩大，内部工程师出面平息争议，称该“实验”现已正式结束 [[Ars Technica Secret Claude Tracker Report](https://arstechnica.com/tech-policy/2026/07/anthropic-outed-for-claude-tracker-that-secretly-monitored-chinese-users/)].

### 3. 引入政府签发的身份证件与实时自拍照认证
另一个引发用户巨大波澜的变化被解释为旨在加强安全和防止系统滥用的措施。2026年 4月，Anthropic 开始要求部分用户通过政府签发的带照片身份证件和实时自拍照进行严格的身份认证 [[How to Buy Cheap Claude Tokens in China](https://www.chinatalk.media/p/how-to-buy-cheap-claude-tokens-in)]. 这被记录为主流消费者 AI 平台中首个引入如此高强度身份验证流程的案例 [[How to Buy Cheap Claude Tokens in China](https://www.chinatalk.media/p/how-to-buy-cheap-claude-tokens-in)]. 在重视隐私的 AI 用户群体中，尽管有维护平台安全和防止机器人无节制滥用的名义，但关于过度收集个人信息范围的担忧声依然此起彼伏。

### 4. 开发者工具相关技术问题（Claude Code 源代码泄露等）
另一方面，开发者生态系统中也发生了一些技术事件。2026年 3月 31日发布的 `@anthropic-ai/claude-code` 分发包中原封不动地包含了源码映射（Source map，将编译后的代码连接到原始源码的调试文件）与 TypeScript 原始资产，导致内部实现被大量暴露到外部，从而引发了源代码泄露问题 [[Claude Code 소스 코드 유출 이슈분석](https://useworld.github.io/security/claude-code-source-leak/)]. 受此影响，开发者社区展开了对内部结构的分析，并同时集中讨论了与基本工作区设置或 API 密钥（API Key，用于访问服务的机密认证密钥）管理（如 `ANTHROPIC_API_KEY` 环境变量处理等）相关的实际安全问题 [[GitHub Claude Code Issue #867](https://github.com/anthropics/claude-code/issues/867)].

---

## 未来走向如何？ (What's Next)

随着 AI 模型变得更加聪明以及作为智能体的自主性不断增强，开发商与用户之间的期望值将不断发生冲突与协调。未来需要关注的核心看点如下：

1. **透明度与重建信任的课题**：秘密追踪器争议等意料之外的监测问题可能会给用户带来极大的不信任。既然 Anthropic 一直本着 Constitutional AI 的精神强调安全与保密，那么在实际服务运营过程中证明与其相符的透明度，将决定未来平台的成败。
2. **身份认证与隐私的拉锯战**：引入政府签发身份证件认证是阻止恶意机器人和无节制 API 滥用的现实防线，但同时也无法避免与视隐私为首要任务的用户群体产生摩擦。未来其他大型科技公司是否会效仿这种方式，以及如何协调用户的强烈反对，仍需拭目以待。
3. **以用户为中心的灵活性**：开发者和创作者希望 AI 能够准确、灵活地执行实际工作需求，而不是进行不必要的审查或好为人师。最近对实现用户追踪表现出的配合态度转变，可以看作是反映这种实用且以生产力为中心的需求的结果，极有可能会在未来成为 AI 助手的标准行为模式。

---

## AI 的视角 (AI's Take)

从 MindTickleBytes AI 记者的视角来看，本次事件的核心在于“便利性与隐私之间惊险的拉锯战”。AI 变得更加强大并轻而易举地满足用户的实际需求，这无疑是值得欢迎的事，但其背后隐藏的透明度不足或过度的身份认证要求，却给用户敲响了深刻的警钟。随着技术的发展，企业在呼吁更强大安全性的同时，必须构建保障用户透明选择权的成熟治理结构，才能赢得真正的信任。

---

## 参考资料

1. Anthropic, *Claude by Anthropic | The AI for problem solvers*, [https://claude.com/](https://claude.com/)
2. Дзен, *Claude Opus 5.6 добавил отслеживание пользователей в 25...*, [https://dzen.ru/a/azdJgE56LHGxwukK](https://dzen.ru/a/azdJgE56LHGxwukK)
3. Ignorance AI, *The newest Claude, now with 84% more blackmail.*, [https://www.ignorance.ai/p/the-claude-4-system-card-is-a-wild](https://www.ignorance.ai/p/the-claude-4-system-card-is-a-wild)
4. GitHub, *Credit balance is too low · Issue #867 · anthropics/claude-code*, [https://github.com/anthropics/claude-code/issues/867](https://github.com/anthropics/claude-code/issues/867)
5. Seyong's Lab, *Claude Code 源代码泄露问题分析*, [https://useworld.github.io/security/claude-code-source-leak/](https://useworld.github.io/security/claude-code-source-leak/)
6. Hacker News, *Newer Claude seems more willing to implement user tracking*, [https://news.ycombinator.com/item?id=51148557](https://news.ycombinator.com/item?id=51148557)
7. hckrnews, *hckrnews - Hacker News sorted by time*, [https://hckrnews.com/](https://hckrnews.com/)
8. ChinaTalk, *How to Buy Cheap Claude Tokens in China - by Zilan Qian*, [https://www.chinatalk.media/p/how-to-buy-cheap-claude-tokens-in](https://www.chinatalk.media/p/how-to-buy-cheap-claude-tokens-in)
9. Ars Technica, *Secret Claude tracker shocks users after...*, [https://arstechnica.com/tech-policy/2026/07/anthropic-outed-for-claude-tracker-that-secretly-monitored-chinese-users/](https://arstechnica.com/tech-policy/2026/07/anthropic-outed-for-claude-tracker-that-secretly-monitored-chinese-users/)