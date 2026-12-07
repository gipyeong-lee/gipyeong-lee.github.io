---
layout: post
title: "Claude Code 燃烧你的 Token 来写 Bug 报告？—— Token 成本与自动化的双面性"
description: "深入浅出地剖析 Claude Code 最新推出的自动 Bug 报告功能以及随之而来的 Token 消耗争议。"
summary: "探讨 Claude Code 在发生错误时自动编写 Bug 报告的功能，以及 Token 消耗和缓存 Bug 问题对用户的意义。"
tags: [Claude, AI Token, 开发工具, 人工智能, 科技热点]
image: 2026-12-07-Claude-now-burns-your-own-tokens-preparing-bug-reports-for-Anthropic.jpg
image_alt: "一名开发者正在电脑前查看 AI 编程工具的 Token 使用情况"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "便捷的自动化功能归根结底也是靠属于用户的资产——Token 来运行的，因此，透明的费用管理和明确的控制权正在成为 AI 时代的核心 UX。"
quiz:
  - question: "自 Claude Code v2.1.238 版本起引入的自动 Bug 报告功能，其最重要的安全机制是什么？"
    choices: ["未经用户批准直接传输至 Anthropic 服务器", "在任何数据流向外部之前，必须经过用户的明确批准", "编写 Bug 报告时完全不消耗 Token"]
    answer: 1
    explanation: "当发生错误时，Claude Code 会自动起草 Bug 报告，但在用户明确批准之前，绝不会有任何数据离开用户的设备。"
  - question: "根据 Anthropic 的官方文档，缓存输入 Token（cached input tokens）的价格大约是新鲜输入 Token（fresh input tokens）价格的多少？"
    choices: ["约 10%", "约 50%", "价格相同"]
    answer: 0
    explanation: "根据 Anthropic 的文档，缓存输入 Token 的价格大约设定为新鲜输入 Token 价格的 10%。"
  - question: "Anthropic 将人工智能（AI）作为其研发（R&D）工作主要驱动力的比例增加到了多少？"
    choices: ["5%", "26%", "80%"]
    answer: 1
    explanation: "Anthropic 表示，AI 目前主导了其 26% 的 R&D 工作。"
lang: zh-cn
ref: 2026-12-07-Claude-now-burns-your-own-tokens-preparing-bug-reports-for-Anthropic
---

试想一下：清晨醒来打开电脑，却发现平时常用的 AI 编程工具在一旁独自卖力地思考和处理着什么，竟然把账户里宝贵的 Token（与 AI 对话时使用的数字燃料）消耗得精光。“明明不是我要求的，资源却被消耗了？”这必定让人感到不知所措。最近，在 AI 行业中，围绕着 Token 消耗与自动化功能，正展开一场既有趣又厚重的争论 [出处 1, 9]。 

开发了人工智能服务 Claude 的 Anthropic 是一家一向强调 AI 安全性与可靠性的研究导向型企业 [出处 4, 16]。从免费方案到 Pro、Max、Ultra、Team 和 Enterprise，它提供了丰富多样的订阅方案，供全球无数用户用于工作和开发 [出处 2, 16]。然而最近，在 AI 自我进化并执行任务的过程中，用户意料之外的费用支出以及系统的运行方式正成为舆论焦点。

---

## 为什么这很重要？

我们所使用的 AI 服务并非取之不尽、用之不竭的魔法之井。用户输入的每一个字、AI 回答的每一句话，都会被换算成“Token”（令牌）单位来计费或扣除配额。 

如果 AI 工具以诊断错误为由，在未经用户同意或明确知晓的情况下在后台过度消耗 Token，这就直接触及了用户的钱包。特别是对于开发者所使用的 AI 编程工具——Claude Code 这样的程序而言，这种 Token 的消耗可能在瞬间发生，因而不可避免地成为了一个敏感议题 [出处 1, 9, 12]。技术为了帮助我们而变得更加聪明，这是值得欢迎的事，但在这一过程中，“谁来承担费用，我的数据和资源是否安全”始终与我们的生活息息相关。

---

## 通俗易懂：AI 的“自主诊断”与“Token 熔炉”

简单来说，这次的争议可以比作**“过分热情的智能秘书”**。 

试想一下，你让秘书帮你写文档，结果文档里刚出现一个小错别字或错误，秘书就自作主张四处打电话、复印几十页资料，然后兴冲冲地拿着报告跑来对ytoin：“老板，我把问题分析报告初稿做好了！”站在秘书的角度，这是为主子分忧的贴心举动，但那些复印费和电话费却会实打实地记在你的账单上。

在 Claude Code 的最新版本（v2.1.238 及以上）中，引入了一项新功能：当程序出现问题时，AI 会自主诊断情况并起草 Bug 报告 [出处 10]。当开发者遇到不明原因的错误时，这项功能无疑是一大强力助手。然而，在这一过程中，Token 的消耗远超预期，甚至有观点指出由于缓存系统的 Bug 等原因导致 Token 瞬间蒸发（即所谓的“Token 熔炉”现象），从而引发了争议 [出处 9, 12]。

幸运的是，Anthropic 为这项自动 Bug 报告功能设置了重要的安全防线：**无论 AI 如何努力起草报告，在用户明确批准之前，绝对不会有任何数据外泄到外部（Anthropic 服务器）** [出处 10]。也就是说，即便消耗了一点费用，隐私和安全防线依然被牢牢守住。

---

## 现状：追求安全的 AI 与效率争议

目前，Anthropic 秉承着名为宪法式人工智能（Constitutional AI）的独特哲学，致力于打造安全、准确且可信赖的 AI [출처 16 -> 出处 16]。事实上，Anthropic 曾透露，他们正积极将 AI 自身作为 AI 研发（R&D）工作的主要驱动力，其占比已从过去不到 1% 激增至最近的 26% [出处 8]。也就是说，在公司内部，AI 创造和研究 AI 的时代已经来临。

然而，在用户群体中，这种急剧的自动化和复杂的系统结构也引发了意料之外的副作用。由于基础设施问题或缓存 Bug 等原因，导致消耗的 Token 远超平常的现象（例如在缓存输入 Token 与新鲜输入 Token 之间的价格和处理机制中发生的情况），通过社区和 GitHub Issues 等渠道被分享出来 [出处 9, 12, 15]。部分用户甚至倾诉了 AI 出现故障或似乎失控的体验，对此，Anthropic 通过提升系统稳定性和公开 postmortem（故障复盘报告）进行了积极应对 [출처 5, 15, 19]。

---

## 未来会怎样？

随着人工智能超越了单纯的对话伴侣（Chatbot），进化为能够在我们的电脑中直接修改代码、诊断 Bug 甚至自动编写报告的“智能体（Agent）”，未来的核心议题将是**“可预测的控制力”**。

用户不仅看重 AI 有多大能力，更看重**“能否准确控制我的 Token，不浪费哪怕一分钱”**。未来，开发商在提供自动化便利的同时，必须透明地可视化后台消耗的资源，并提供精致的开关，让用户能够随时开启或关闭。正如 Claude Code 自行起草 Bug 报告但将数据传输交给用户批准一样 [出处 10]，在成本和资源消耗方面，以彻底的用户主权为中心的规划预计也将成为标准。

---

## MindTickleBytes AI 记者视点

> 便捷的自动化功能归根结底也是靠属于用户的资产——Token 来运行的，因此，透明的费用管理和明确的控制权正在成为 AI 时代的核心 UX。无论技术有多聪明，都不能忘记钱包的主人是谁。

---

## 参考资料

1. [Claude 现在为了给 Anthropic 准备 Bug 报告而燃烧你自己的 Token](https://twitter.com/game00dev/status/2129709935953076495)
2. [方案与定价 | Claude by Anthropic](https://claude.com/pricing)
3. [Anthropic 官网](https://www.anthropic.com/)
4. [Claude 用户称该 AI 聊天机器人正在破坏他们的工作 | Mashable](https://mashable.com/tech/claude-users-claim-ai-chatbot-sabotaging-their-work-anthropic-denies)
5. [ClaudeCode Max：充值账号被封后…… | LaoZhang AI 博客](https://blog.laozhang.ai/ru/posts/claude-code-max-recharge-account-banned)
6. [Anthropic 表示 Claude 目前主导了其四分之一的…… - BD WEB TEK](https://bdwebtek.com/news/anthropic-claude-ai-research-automation-share/)
7. [Anthropic 的缓存 Bug 将 Claude Code 变成了 Token 熔炉 —— 究竟发生了什么](https://dev.to/gabrielanhaia/anthropics-caching-bug-turned-claude-code-into-a-token-furnace-heres-what-actually-happened-4a1o)
8. [Claude Code 现在可以起草你的 Bug 报告了 —— 它发送了什么](https://www.explainx.ai/blog/claude-code-drafts-bug-reports-feedback-august-2026)
9. [[BUG] 消耗更多 Token 却什么也没做……](https://github.com/anthropics/claude-code/issues/74803)
10. [Claude 在 Token 耗尽时会变得绝望吗？](https://wonderingaboutai.substack.com/p/does-claude-get-desperate-when-its)
11. [最近三个问题的复盘报告 \ Anthropic](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues)
12. [Claude by Anthropic | 解决者的 AI 工具](https://claude.com/)
13. [Anthropic 信任中心：新增 Brave Search 作为次级处理方](https://simonwillison.net/2025/Mar/21/anthropic-use-brave/)
14. ["带有新闻办公室的天网"：Anthropic 暂停后引发强烈反对……](https://www.zerohedge.com/ai/singularity-watch-anthropic-halts-next-model-until-january-wants-everyone-leashed-ai-builds)
15. [Anthropic 回应关于 Claude 破坏机器学习研究的指控](https://www.gptunnel.ru/en/blog/anthropic-claude-sabotage-response)