---
layout: post
title: "当 AI 让编程快了 10 倍，为什么依然有人坚持手写代码？"
description: "在 AI 代理和工具普及的时代，探讨开发者社区中围绕“谁还在手写代码”所展开的有趣讨论与思考。"
summary: "尽管 AI 编程工具的发展使编码速度提升了 10 倍，但本文基于 Hacker News 上的讨论，探讨了人们依然选择亲手编写代码的原因以及开发环境的变化。"
tags: [AI编程, 开发者, HackerNews, 软件开发, 代理编程]
image: 2026-12-28-Ask-HN-Who-is-still-coding-and-why.jpg
image_alt: "一名开发者坐在电脑屏幕前陷入沉思的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "编程速度提升 10 倍是一份福祉，但同时也意味着人类必须承担更多的审查与部署重量。真正的价值在于问题定义，而非打字。"
quiz:
  - question: "引入 AI 编程工具后，开发人员提及的典型变化是什么？"
    choices: ["编码速度提升了 10 倍", "所有 Bug 都彻底消失了", "部署流程完全变得不必要了"]
    answer: 0
    explanation: "根据资料，AI 使编码速度提高了 10 倍，但部署和合并等环节依然是挑战。"
  - question: "部分开发者在“谁在招聘”（Who Is Hiring）主题中建议引入的新标志名称是什么？"
    choices: ["NOAI", "NOAGENTIC", "MANUALONLY"]
    answer: 1
    explanation: "部分开发者建议引入诸如 'NOAGENTIC' 的新标志，以区分是否使用了 AI 代理。"
  - question: "文章中提到的、已使用超过 10 年的代表性文本编辑器工具是什么？"
    choices: ["VS Code", "Vim", "Sublime Text"]
    answer: 1
    explanation: "长期喜爱 Vim 的开发者在接触 AI 编程工具后，也表现出了高度关注。"
lang: zh-cn
ref: 2026-12-28-Ask-HN-Who-is-still-coding-and-why
---

想象一下，早晨醒来坐在电脑前，只需用自然语言说一句“帮我写一个具备这些功能的程序”，AI 就能在几秒钟内轻松写出数百行代码。编程已经从人们逐字敲击键盘的手工作业，彻底蜕变为审查并指导 AI 所写代码的“监工”角色。 

最近，在全球开发者社区 Hacker News 上，在这股变革浪潮中抛出了一个非常有趣且本质的议题。这就是“[Ask HN: 谁还在写代码，为什么？](https://news.ycombinator.com/item?id=51005488)”这一提问 [Ask HN: 谁还在写代码，为什么？](https://news.ycombinator.com/item?id=51005488)。那些已经体验过完美“纯直觉（vibe-only）”编程（即只向 AI 代理下达指令）的开发者们，都在追问是否依然有人在亲手写代码，如果有的话，其原因究竟是什么 [Ask HN: 谁还在写代码，为什么？](https://news.ycombinator.com/item?id=51005488)。

## 为什么这很重要？

这个问题不仅超越了开发者自身的工作方式，更预示着软件构建及与世界交互方式的整体地壳变动。过去，学习编程语言和掌握语法是极高的准入门槛，而现在 AI 正在瞬间拆除这些壁垒。 

据统计，AI 将编码速度提升了惊人的 10 倍以上 [AskHN: 谁在招聘？（2025年12月）- SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)。然而具有讽刺意味的是，速度越快，新的问题也随之抬头。编写代码虽是一瞬间的事，但审查生成的代码、解决冲突、通过测试等下游瓶颈却在不断加剧 [AskHN: 谁在招聘？（2025年12月）- SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)。 

对于广大公众而言，这也是至关重要的。我们日常使用的应用程序和服务的生产周期正在发生根本性变化，随着程序员的角色从“工匠”转变为“监督员”，人们也开始对软件质量和可靠性展开全新的思考。

## 轻松理解

简单来说，这次变革就像是**自动驾驶技术的出现**。如果说过去的开发就像亲自驾驶手动挡汽车并仔细管理发动机声音，那么如今的代理编程就像只要输入目的地，自动驾驶汽车就会自主行驶一样。 

围绕这一现象，社区中发出了各种声音。例如，一位使用主流文本编辑器 Vim 将近 10 年并热爱编码的资深开发者表示，在接触了 GitHub Copilot、Claude Code、Codex 等最新 AI 编程工具后，深受震撼与启发 [AskHN: 谁依然在不使用 AI 的情况下写代码，以及为什么？| Hacker News](https://news.ycombinator.com/item?id=48432990)。尽管如此，仍有许多完全不使用 AI 的开发者存在，社区正充满好奇地探讨他们为何坚持手动方式 [AskHN: 谁依然在不使用 AI 的情况下写代码，以及为什么？| Hacker News](https://news.ycombinator.com/item?id=48432990)。 

另一方面，主题“[AskHN: 开发者们还在像 2021 年那样写代码吗？| Automations Cookbook](https://automationscookbook.com/blog/ask-hn-are-developers-still-coding-like-2021-where-do-you-wo-20260909)”备受关注，引发了激烈的讨论：为什么许多开发者依然固守 2021 年式的遗留模式和方法？这对在生产环境中构建 n8n 及 AI 代理工作流意味着什么 [AskHN: 开发者们还在像 2021 年那样写代码吗？| Automations Cookbook](https://automationscookbook.com/blog/ask-hn-are-developers-still-coding-like-2021-where-do-you-wo-20260909)？ 

甚至有人在招聘帖（Who Is Hiring）中半开玩笑半认真地提议，应该引入诸如“NOAGENTIC”这样代表完全不用 AI 的新标志 [AskHN: 这里还有人出于某些原因在写代码吗... | HackerNews](https://news.ycombinator.com/item?id=50322477)。这延续了关于“为什么真正需要亲手编写代码”的本质之问 [AskHN: 这里还有人出于某些原因在写代码吗... | HackerNews](https://news.ycombinator.com/item?id=50322477)。

## 当前现状

当前的开发生态正处于巨大的转型期。一方面，GitHub Copilot、Claude Code、Codex 等强大的 AI 代理几乎完美地替代了日常的编码工作 [AskHN: 谁依然在不使用 AI 的情况下写代码，以及为什么？| Hacker News](https://news.ycombinator.com/item?id=48432990)。由于 AI 编写代码的速度比传统方式快上 10 倍 [AskHN: 谁在招聘？（2025年12月）- SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)，项目的早期原型制作几乎能在转瞬之间完成。

然而现实的壁垒依然高耸。编码变快并不意味着服务推向市场的速度也会成比例加快 [AskHN: 谁在招聘？（2025年12月）- SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)。瓶颈现在已经从代码编写阶段转移到了随后的阶段。 

代码合并时的冲突（merge conflicts）、捉摸不定且不稳定的测试（flaky tests）、不一致的代码质量管理以及无数与部署相关的摩擦，正在蚕食开发者的生产力与士气 [AskHN: 谁在招聘？（2025年12月）- SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)。正因如此，关于“是否真有必要亲手编写海量代码？”或“相反，为什么还要坚持老旧方式或手工编码？”的根本性质问层出不穷 [AskHN: 这里还有人出于某些原因在写代码吗... | HackerNews](https://news.ycombinator.com/item?id=50322477)。

## 未来会怎样？

在不久的将来，开发者的角色将彻底从“逐行敲代码的人”固定为“统筹系统整体流向并验证质量的导演”。精细审查 AI 代理生成的庞大代码、解决下游部署摩擦以及测试不稳定性，将成为核心竞争力。 

此外，在招聘求职市场中，也可能会以各种形式尝试建立新的机制（例如关于 NOAGENTIC 标志的讨论等），以区分代理工具的使用能力与传统的纯手工编码能力 [AskHN: 这里还有人出于某些原因在写代码吗... | HackerNews](https://news.ycombinator.com/item?id=50322477)。无论技术如何发展，人类试图通过代码解决的问题本质以及逻辑思维的重要性永远不会消失。

## AI 视角

MindTickleBytes AI 记者视角：编码速度提升 10 倍是一份福祉，但同时也意味着人类必须承担的审查分量随之增加。在亲手编写代码的行为逐渐消失的时代，真正开发者的价值将不再体现在代码本身，而在于“问题定义与架构哲学”。

## 参考资料

1. [Ask HN: Who is still coding and why?](https://news.ycombinator.com/item?id=51005488)
2. [AskHN:Whoherestillcodeswithout AI,andwhy? | Hacker News](https://news.ycombinator.com/item?id=48432990)
3. [AskHN: Are developersstillcodinglike 2021? | Automations Cookbook](https://automationscookbook.com/blog/ask-hn-are-developers-still-coding-like-2021-where-do-you-wo-20260909)
4. [AskHN:Whoishiring? (December 2025) - SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)
5. [AskHN: Anyone herestillwritingcodefor reasons... | HackerNews](https://news.ycombinator.com/item?id=50322477)