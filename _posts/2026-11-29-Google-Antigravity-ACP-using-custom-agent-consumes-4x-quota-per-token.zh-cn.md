---
layout: post
title: "不知不觉代币消耗飙升4倍？谷歌Antigravity“自定义代理”争议之真相"
description: "轻松了解在谷歌Antigravity环境中使用自定义代理时导致代币配额消耗增加4倍的问题及其背景。"
summary: "在谷歌Antigravity ACP中运行自定义代理时，代币消耗量较基础代理飙升4倍的问题引发关注，人们对强大得多代理平台的成本效益产生了兴趣。"
tags: [GoogleAntigravity, AI开发, 代币成本, 代理平台, 人工智能新闻]
image: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token.jpg
image_alt: "电脑屏幕上显示的谷歌Antigravity开发环境与代币使用量图表"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "在享受强大的定制化AI功能时，提前了解隐藏的资源消耗量或成本结构，决定了开发者生态系统的可持续性。"
quiz:
  - question: "在谷歌Antigravity ACP中使用自定义代理时报告的意外现象是什么？"
    choices: ["代币配额消耗4倍", "代理停止运行", "互联网连接被切断"]
    answer: 0
    explanation: "根据 [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) 的问题报告，运行自定义代理时的代币配额消耗量比基础代理增加了4倍。"
  - question: "在谷歌Antigravity 2.0中，支持开发者定义自定义代理行为并将其托管到基础设施中的工具是什么？"
    choices: ["Antigravity SDK", "Antigravity Lens", "Antigravity Web服务器"]
    answer: 0
    explanation: "根据 [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)，通过Antigravity SDK，开发者可以直接管理自定义代理的行为和托管。"
  - question: "主代理通过YAML前置表达式配置调用子代理时使用的命令是什么？"
    choices: ["invoke_subagent", "call_agent", "run_custom"]
    answer: 0
    explanation: "根据 [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)，如果在YAML前置表达式中设置 'subagent: true'，主代理可以使用 'invoke_subagent' 进行调用。"
lang: zh-cn
ref: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token
---

想象一下，你早晨去上班，用公司发的公务卡像平时一样买了几杯咖啡，但在月底结账时，突然收到了比平时多4倍的账单。仔细查看收据后发现，每次买一杯咖啡时，都会不断附加上看不见的额外手续费。如果我们在无意中享受的便利背后隐藏着意想不到的成本，那是多么令人不知所措的事情呢？

最近在人工智能（AI）开发者社区中，也发生了类似令人不知所措的事情。当人们在谷歌的新一代开发平台中呼叫专属于自己的定制化AI助手时，却发现代币（Token，AI读写句子时使用的最小单位片段）的消耗量比基础设置足足飙升了4倍。这究竟是怎么回事？这一现象对我们意味着什么？让我们一起来仔细探讨一下。

---

## 为什么这很重要？

迎着人工智能时代浪潮，全球无数的开发者和企业都在积极将重复、枯燥的编码工作交给AI。谷歌通过以代理为中心的开发平台——**谷歌Antigravity（Google Antigravity）**，提供了穿梭于编辑器、终端和浏览器之间自主工作的编码代理环境 [结合了商店和平台优势的参考 [Google Antigravity Review, Pricing & Features (2026) | AgentsAI](https://agentsai.fyi/agents/google-antigravity)]。

在此平台上，开发者们试图通过构建符合自身口味的**自定义代理（Custom Agent，根据特定目的量身定制的AI助手）**来将工作效率最大化。然而，如果雇用了定制化助手却导致资源消耗量按4倍收费，结果会怎样呢？对于那些试图利用AI节约成本、提高生产力的开发者来说，这个意料之外的“代币4倍消耗问题”必然是直接关乎项目预算和运营效率的重大问题。随着技术的不断精进，这种资源管理问题已成为衡量整个开发者生态系统可持续性的核心尺度。

---

## 轻松理解：为什么代币会膨胀4倍？

要直观地理解这一现象，首先需要简单了解什么是**代币（Token）**和**ACP（Agent Client Protocol，代理客户端协议）**。AI无法整本书地进行阅读，而是将句子拆分成“片段（代币）”来理解。我们每使用一个单词，就要支付相应的代币成本。那么，为什么仅仅更改了设置，代币就会飙升4倍呢？我们可以通过两个比喻来轻松理解。

> **[比喻 1：普通职员与专业顾问的区别]**
> 基础代理（如 `agy acp without --agent` 形式）就像熟悉公司规章制度的普通全职员工，接到提问后能立刻给出简洁的答案。相反，自定义代理则是某一特定领域的“外部专业顾问”。这位顾问不会独自回答，而是会在幕后召集3名辅助专家开会讨论后再给出答案。表面上看回答似乎完全一样，但由于幕后的辅助人员也一同参与运转，导致整体对话量和资源消耗量一下子暴增。

> **[比喻 2：普通驾驶模式与四驱涡轮模式]**
> 平时在平坦道路上行驶时，像普通轿车一样节省燃油行驶；但一旦在后备箱装上沉重的定制化行李（自定义设置），并转换为高性能驾驶模式（Custom Agent）的瞬间，系统就会执行更多运算，资源消耗量飙升4倍，这就像一辆高性能汽车。

实际上，根据谷歌Antigravity文档，自定义子代理（Custom subagents）可以在YAML前置表达式（YAML frontmatter）中设置 `subagent: true` 这一配置值，其结构设计为主代理通过 `invoke_subagent` 命令对其进行调用 [详细内容请参考 [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)]。在此过程中，由于复杂的结构和额外的上下文传递，成为了导致代币消耗量激增的原因。打个比方，这就好比产生了某种隐藏的会议成本。

---

## 当前现状：连发布说明中都没有提及的惊人发现

这个问题最近通过GitHub上的一个开源问题被世人所知 [相关内容已在 [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) 中详细报告]。

调查显示，在基础代理环境（版本 1.5.16 和 1.5.17）中，代币配额（Quota) 消耗量完全保持一致。没有任何差异才是正常的。然而，当把自定义代理投入到ACP环境中运行的瞬间，代币消耗量准确无误地飙升了4倍。更令人不知所措的是，无论是官方发布说明还是事先通知中，都完全没有提及这些更改事项或多重倍率的适用 [参考同出处 [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)]。正因如此，现场的开发者们在不明就里的情况下，不得不经历配额被迅速消耗的困境。

谷歌在I/O 2026大会上雄心勃勃地发布了**Antigravity 2.0** [发布内容摘要请参考 [Google Announces Antigravity 2.0: The Platform... | İsmail Hakkı EREN](https://ismailhakkieren.com/en/blog/google-antigravity-2-0-announced-platform-transformed)]。该版本不仅提供了多代理编排（Multi-agent orchestration）、原生桌面应用、全新的CLI工具、语音控制支持，还开始提供能够构建自定义代理的强大SDK [参考同出处]。

事实上，该平台的潜力巨大。例如，曾有演示案例显示，90多个代理相互协作，仅用12小时就构建出一个正常运行的操作系统（OS），而消耗的代币成本还不到1000美元，这证明了其在的大规模并行自主作业中具备卓越的性能 [有关惊人演示的记录收录在 [Google's Antigravity 2.0 Launch Is Huge Mess](https://www.generativeaipub.com/p/googles-antigravity-20-launch-is) 中]。然而，在如此强大功能的背后，单个开发者实际感受到的零散自定义代理使用成本却飙升了4倍，这一点是绝对不容忽视的。旨在最大化生产力的创新与成本效益之间微妙的拔河战已经拉开帷幕。

---

## 接下来会如何发展？

利用Antigravity SDK，开发者们将能够定义自己独有的代理行为，并将其直接托管到自己的基础设施中 [详细的开发者生态系统前景请参考 [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)]。

未来的看点在于，谷歌是会优化调用自定义代理时产生的代币浪费结构，还是会将其视为多代理协作结构带来的不可避免的负担并提供明确的指南。对开发者而言，虽然希望能尽情驱使定制化助手，但为了防止配额瞬间见底的窘境，短时间内似乎仍需仔细监控自定义代理的设置和调用频率。只有在透明的成本结构和可预测的资源管理作为后盾时，真正的代理大众化时代才会全面开启。

---

## MindTickleBytes AI记者视角

越是强大的工具，越需要理解其在看不见的地方运作的机制。定制化代理带来的便利背后，必然伴随着更多的对话和上下文交换等隐藏成本。随着技术的发展，在“更聪明的助手”与“更合理的成本”之间找到平衡点，将成为以精神（Ethos）为中心的开发生态系统所必须解决的最重要课题。

---

## 参考资料

1. [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)
2. [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)
3. [Google Antigravity Review, Pricing & Features (2026) | AgentsAI](https://agentsai.fyi/agents/google-antigravity)
4. [Agentes de IA gratis: Antigravity nueva actualización | custom agents](https://www.youtube.com/watch?v=bX9hPzdk3pU)
5. [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)
7. [Google's Antigravity 2.0 Launch Is Huge Mess](https://www.generativeaipub.com/p/googles-antigravity-20-launch-is)
8. [Google Antigravity - AntigravityApp](https://antigravity.google/product/antigravity-2/)
10. [Antigravity Environment Config (Interactions) - Agno](https://docs.agno.com/models/providers/native/google/usage/interactions-antigravity-environment-config)
11. [Google Gemini — семейство мультимодальных LLM от Google...](https://systems-analysis.info/wiki/Gemini)
12. [use-acp demo](https://marimo-team.github.io/use-acp/)
13. [Track updates, improvements, and bug fixes across Google Antigravity](https://antigravity.google/docs/changelog/)
14. [Google tests screen sharing and custom agents in Antigravity](https://www.testingcatalog.com/google-tests-screen-sharing-and-custom-agents-in-antigravity-ide/)
16. [Google Announces Antigravity 2.0: The Platform... | İsmail Hakkı EREN](https://ismailhakkieren.com/en/blog/google-antigravity-2-0-announced-platform-transformed)