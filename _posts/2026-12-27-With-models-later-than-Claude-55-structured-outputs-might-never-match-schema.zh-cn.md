---
layout: post
title: "为什么 AI 无法再保证兑现“格式化回答”的承诺：Claude 5.6 的变化"
description: "简单明了地梳理了自 Claude 5.5 之后模型失去 JSON Schema 匹配保证的原因，及其对开发者和带来的影响。"
summary: "从 Claude 5.6（Opus 与 Sonnet）开始，AI 将不再保证能够按照既定规则（JSON Schema）输出回答。本文将探讨全新的“Schema 执行失败（schema_enforcement_failed）”概念及其对服务产生的影响。"
tags: [AI, Claude, Anthropic, StructuredOutputs, JSON]
image: 2026-12-27-With-models-later-than-Claude-55-structured-outputs-might-never-match-schema.jpg
image_alt: "AI 屏幕上显示出表示代码类型输出错误的警告图标和文档的画面"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "比起严格的规则，选择灵活推理的 AI 为开发生态系统出了一道巨大的难题。在失去规则遵守保证的时代，我们需要智慧来安全地守护系统。"
quiz:
  - question: "与 Claude 5.5 及之前的模型相比，Claude 5.6 及之后模型的结构化输出（Structured Outputs）中最大的变化是什么？"
    choices: ["JSON 输出彻底变得不可能了。", "Schema 匹配的保证消失了，可能不符合规范。", "响应速度快了 10 倍。"]
    answer: 1
    explanation: "在 Claude 5.6 及之后的模型中，结构化输出或严格工具调用（strict tool use）将不再保证与提供的 JSON Schema 完全一致。"
  - question: "当发生 Schema 执行失败（schema_enforcement_failed）时，API 响应的 HTTP 状态码是什么？"
    choices: ["400 Bad Request", "500 Internal Server Error", "200 OK"]
    answer: 2
    explanation: "即使 Schema 匹配失败，API 响应仍会返回 200 状态码，且中断原因（stop_reason）中将包含“schema_enforcement_failed”。"
  - question: "如果由于 Schema 执行失败导致返回的响应不符合规范，该请求的费用将如何处理？"
    choices: ["不收取费用。", "即使是失败的响应也会正常计费。", "仅收取一半费用。"]
    answer: 1
    explanation: "根据 Anthropic 的政策，即使 Schema 执行失败的响应，仍会照常收取使用量费用。"
lang: zh-cn
ref: 2026-12-27-With-models-later-than-Claude-55-structured-outputs-might-never-match-schema
---

想象一下，你雇佣了一位非常聪明的秘书，他能在巨大的图书馆里完美地完成文件分类工作。这位秘书过去总是能严格按照指定的格式准确地带来结果。然而从某天起，这位秘书不再满足于按时提交完美的格式化文本，而是开始展现出卓越的洞察力和创意的想法，有时甚至会忽视既定格式，以自由的版式书写文章。当你问他：“秘书先生，你怎么没按格式拿来文件？”时，他会理直气壮地回答：“但内容非常棒啊！” 

这正是最近在人工智能（AI）行业成为热门话题的 Anthropic Claude 模型最新发生的变化。包括 2026 年 12 月 21 日发布的 Claude Opus 5.6 和 Claude Sonnet 5.6 在内，Claude 5.5 之后的模型中发生了一项与**结构化输出（Structured Outputs）**相关的重大变革 [参考资料 5]。 

本文将如品一杯咖啡般轻松明了地为大家拆解：究竟改变了什么？为什么会发生这种情况？以及它对我们的日常生活和软件服务生态意味着什么。

---

## 为什么这很重要？

当我们使用手机应用或网站时，在屏幕背后，程序之间会进行看不见的持续对话。此时，计算机世界中最广泛使用的通用语言就是 **JSON（JavaScript Object Notation，用于在程序之间交换数据的标准化文本格式）**。 

例如，如果在购物应用中向 AI 请求“推荐一套适合今天天气的衣服”，AI 不仅要在用户屏幕上用优美的句子回答，还必须以严格的 JSON 格式（如 `{"item": "jacket", "color": "blue"}`）传递数据，以便计算机能够直接理解和处理。如果 AI 稍微弄错这个格式（例如漏掉括号或引号），整个应用就会报错并崩溃。

Claude 5.5 之前的模型严格遵守开发者指定的规则（Schema，即定义数据结构与格式的规则），并切实**保证**按约定的 JSON 规格输出回答 [参考资料 7]。然而从 Claude 5.6 开始，这一保证消失了 [参考资料 4]。也就是说，随着 AI 变得更加聪明、推理能力达到极致，它不再被格式的牢笼所束缚，而是能够更加灵活地生成回答，这也意味着它偶尔会偏离既定规则的可能性被打开了 [参考资料 1, 参考资料 5]。

对开发者和企业而言，这意味着应用可能会突然接收到奇奇怪怪的数据格式而无法处理并崩溃的风险，而且即使是不遵守规则的失败响应也会照常收取费用，这无疑带来了巨大的冲击和挑战 [参考资料 9]。

---

## 轻松理解：追求完美版式的面包师与富有创意的厨师

为了便于理解，我们举两个比喻。

### 比喻 1：机器人工厂与定制手作工坊
如果说 Claude 5.5 及之前的模型是按照既定模具精准压制出鱼形饼的**自动化机器人工厂**，那么 Claude 5.6 及之后的模型则更接近经验丰富的**艺术家工坊**。机器人工厂生产的 100 个产品中，100 个都是大小和形状完全相同的鱼形饼（严格的 JSON Schema）。而艺术家工坊虽然绝大多数都能创作出完美的杰作，但有时灵感迸发，可能会稍微超出订单的格子，或者以自己独创的形式雕琢出作品。作品本身的深度和价值可能无比卓越，但“只能在指定格子内书写”这种机械规则却偶尔会被打破。

### 比喻 2：建筑图纸与自由的室内设计师
也可以这样想：严格的 JSON Schema 就像是精确规定了“混凝土必须倒在哪个具体位置”的缜密建筑图纸。直到 5.5 版本的 AI 就像一个一丝不苟的机器人，施工时连设计图的尺寸都不会差出一毫米。然而 Claude 5.6 之后的模型就像优秀的室内设计师一样，对空间进行了全新的重新诠释。在大多数情况下，它们会按照图纸把房间装扮得很漂亮，但有时它们也会提出：“把这里的墙砸通会更酷！”并交出与图纸结构不同的成果 [参考资料 1, 参考资料 5]。

通过这些比喻，我们自然可以推测出 Anthropic 为什么会做出这样的决定。随着 AI 的推理能力进化到一个新高度，为了消除因格式限制而压抑 AI 潜力或创造力的现象，这可以说是不得不采取的权宜之计。

---

## 当前现状：“结构化输出 v2”与全新的错误规范

Anthropic 将此项变更正式公布为名为**“结构化输出 v2（Structured Outputs v2）”**的**破坏性变更（Breaking Change，即可能破坏与现有系统兼容性的大规模更新）** [参考资料 4, 参考资料 6]。 

基于明确的事实，当前现状可归纳如下：

1. **保证的消失**：与 Claude 5.5 及以前的模型不同，在 Claude Opus 5.6 和 Claude Sonnet 5.6 等最新模型中，结构化输出或严格工具调用（strict tool use）将不再保证与用户提供的 JSON Schema 完全一致 [参考资料 1, 参考资料 4, 参考资料 5]。
2. **全新的中断原因（Stop Reason）**：如果 AI 未能遵守 Schema 规则而偏离，API 不会报错并导致服务器崩溃（例如 500 错误），而是返回 **HTTP 状态码 200 OK** [参考资料 1]。取而代之的是，响应内部会包含名为 `stop_reason: "schema_enforcement_failed"` 的全新中断原因 [参考资料 1, 参考资料 5]。在实时流式传输响应中，该中断原因也会通过 `message_delta` 事件进行传递 [参考资料 1]。
3. **计费问题**：在开发者群体中争议最热烈的部分之一是，即使因为 Schema 执行失败而收到了不符合规范的响应，**该失败响应的使用量费用依然会照单全收** [参考资料 9]。例如，Claude Opus 5.6 API 属于每百万输入 token 消耗相当高昂的高性能模型 [参考资料 10]，但即便收到未遵守规则的回答也必须支付费用，因此要求开发者必须设计严密的防御逻辑 [参考资料 9]。
4. **发生频率**：根据 Anthropic 的官方发行说明和开发者文档，此类 Schema 执行失败现象属于**罕见（rare）**发生 [参考资料 6]。也就是说，平时大体上能正常工作，但在交织着复杂严苛条件时可能会间歇性出现。

---

## 未来会怎样？

这一变化正在利用 AI 构建和运营服务的全球开发生态系统中引起巨大波澜。未来我们应当关注的变革方向如下。

首先，**开发方式的全面转型**不可避免。过去我们可以放心认为“AI 给出的回答理所当然是既定的 JSON 格式，所以直接存入数据库就行” [参考资料 7]，而现在一旦收到响应，就必须在代码中务必添加检查是否发生 `schema_enforcement_failed` 的安全机制（校验与异常处理逻辑） [参考资料 5]。 

其次，**模型选择的考量**将更加深远。在必须具备超高性能和复杂高维推理时，应当使用 Claude 5.6 系列（Opus 5.6、Sonnet 5.6），但必须构建防范格式错误的健壮异常处理机制 [参考资料 5, 参考资料 9]；而在数据格式严格性至关重要的简单自动化管道中，则需要考虑保留 Claude 5.5 等旧模型或进行谨慎权衡。 

最后，预计未来 AI 服务为了在“完美的机械规则遵守”与“自然的深度高维推理”之间取得平衡，将进一步发展出各种防御性编程技术和错误恢复算法。

---

## MindTickleBytes AI 记者视点

AI 变聪明，有时意味着跳出了人类设定的狭窄规则笼子。Claude 5.6 的这次变革，可以说是人工智能从单纯的“指令执行机器”向“灵活思维体系”进化的过渡期中所产生的自然阵痛。尽管这给开发者和服务运营者都带来了不便与额外的工作量，但这也是突破严格格式约束、迈向更广阔智力地平线不可避免的一步。只有深刻理解并防范便利背后隐藏的系统结构性变化，才能在即将到来的 AI 时代中明智地破浪前行。

---

## 参考资料

1. [在 Claude 5.5 之后的模型中，结构化输出可能永远无法匹配 Schema](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches)
2. [结构化输出 - Claude 平台文档](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/later-models)
3. [Anthropic 宣布 Claude 5.6 取消保证 JSON 输出并将在失败时计费 ...](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html)
4. [Claude Opus 5.6 及 Claude 上的结构化输出变更 ...](https://claude.com/changelog/structured-outputs-v2)
5. [Claude 5.6 结构化输出现在可能会导致 Schema 失败：请检查 ...](https://dev.to/paullovelace/claude-56-structured-outputs-can-now-fail-your-schema-check-stopreason-before-you-parse-154h)
6. [Claude 5.6 取消了输出将匹配 JSON Schema 的保证](https://ai.info/news/anthropic-claude-5-6-structured-output-guarantee)
7. [在 Claude 5.6 取消 JSON 保证后开发者纷纷反对 ...](https://www.techcityauthority.com/2026/12/claude-5-6-drops-json-sche.html)
8. [Claude 5.6 JSON 输出现在可能会错过您的 Schema，且您需付费...](https://www.prompthackers.co/ai-news/claude-5-6-structured-outputs-schema-failed)
9. [Claude Opus 5.6 API：每百万输入 token 价格 233,92 ₽](https://bettertoken.ai/ru/claude-opus-5-6-api/)
10. [Claude Sonnet 5.5 在 Artificial... 上排名第二 | Artificial Analysis](https://artificialanalysis.ai/articles/claude-sonnet-5-5)
11. [Claude Haiku 5.5 对比 GPT-6 Luna：基准测试、定价... - CometAPI](https://www.cometapi.com/claude-haiku-5-5-vs-gpt-6-luna/)
12. [Claude Sonnet 5.5 对比 GPT-5.6 Sol：基准测试、定价及哪个更...](https://llm-stats.com/models/compare/claude-sonnet-5-5-vs-gpt-5-6-sol)