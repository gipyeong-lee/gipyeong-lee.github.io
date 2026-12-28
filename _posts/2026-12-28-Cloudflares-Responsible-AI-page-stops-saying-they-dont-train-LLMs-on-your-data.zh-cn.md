---
layout: post
title: "Cloudflare 为什么悄悄删除了“绝不使用客户数据训练 AI”的承诺？"
description: "本文为您解读 Cloudflare 的负责任 AI 页面悄悄移除‘不使用客户数据训练 LLM’承诺的原因，以及对开发人员和企业的影响。"
summary: "Cloudflare 在其负责任 AI 页面中删除了‘不使用客户数据训练大语言模型’的长期承诺。本文探讨了结合其推出自有模型背景下的这一变化及背后的深意。"
tags: [Cloudflare, AI训练, 隐私, LLM, 数据保护]
image: 2026-12-28-Cloudflares-Responsible-AI-page-stops-saying-they-dont-train-LLMs-on-your-data.jpg
image_alt: "显示监控 Cloudflare 信任页面更改情况画面的数字插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "企业修改信任页面文案不仅是简单的营销调整，更反映了其为适应实际服务架构和确保 AI 竞争力而做出的战略转型。如今，比起华丽的营销话术，仔细核对服务条款与 DPA（数据处理协议）并切实维护自身明确的退出（Opt-out）权利，变得比以往任何时候都更加重要。"
quiz:
  - question: "在 2026 年 12 月 8 日至 15 日期间，Cloudflare 的负责任 AI 页面中消失的核心内容是什么？"
    choices: ["承诺不使用客户数据训练大语言模型（LLM）", "Cloudflare 前 CEO 辞职的消息", "所有云服务提价的通知"]
    answer: 0
    explanation: "Cloudflare 删除了原有的承诺文案，即客户无需担心其数据被用于模型训练。"
  - question: "Cloudflare 最近推出的新模型是基于哪个原始模型进行微调（Fine-tuning）的？"
    choices: ["OpenAI 的 GPT 模型", "第三方通义千问（Qwen）模型", "谷歌的 Gemini 模型"]
    answer: 1
    explanation: "Cloudflare 通过对第三方通义千问（Qwen）模型进行微调，发布了自有的 Clef、Clef-flash 和 Clairic 模型。"
  - question: "针对企业信任页面（Trust Page）文案的更改，专家建议真正重要的信息在哪里？"
    choices: ["社交媒体帖子", "服务条款、DPA、AI 网关等合同条款", "YouTube 宣传视频"]
    answer: 1
    explanation: "信任页面更接近于营销文案，而实质性的数据处理和隐私承诺则明确写在 DPA 或服务条款等合同条件中。"
lang: zh-cn
ref: 2026-12-28-Cloudflares-Responsible-AI-page-stops-saying-they-dont-train-LLMs-on-your-data
---

想象一下，在你每天使用的互联网服务和网站背后，有一家庞大的云服务公司负责保障安全与速度。它长期承诺：“我们绝不将客户数据用于人工智能（AI）训练。”然而有一天，这句承诺悄无声息地从官网上消失了，你会有什么感想？ 

这是最近在国际云服务与安全巨头 Cloudflare 官方网站上发生的事情。我们将为您通俗易懂地梳理这起引发无数开发者和企业震惊与关注的事件全貌。

---

## 为什么这很重要？ (Why It Matters)

当我们使用智能手机或电脑访问网站时，在此过程中传输的大量数据都会经过云服务器。其中可能包含企业的机密文档、私人消息以及支付信息等敏感数据。 

如果提供云服务的企业开始将这些客户数据用作让 AI 模型变得更聪明的“教科书”，会发生什么？人们不可避免地会产生担忧：在便捷的 AI 功能背后，珍贵的个人隐私可能会被泄露或被用于非本意的训练。Cloudflare 的这一举措不仅仅是修改了网站上的一句文案，更是一个具有象征意义的事件，它展现了整个云行业在 AI 时代如何重新定义数据的处理方式 [来源: Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411)。特别是考虑到作为处理全球相当一部分网络流量的基础设施企业，其政策的转变给致力于捍卫数据主权的企业和开发者带来了不小的波澜。

---

## 轻松理解 (The Explainer)

为了方便理解，我们打个比方。 

假设有一家非常著名的烹饪培训班。这家学员长期公开承诺：“学员在课上制作的食谱或私人酱料秘方，院长绝不用于写书或进行其他烹饪研究。”学员们因此放心大胆地用自己的秘密食谱做菜。

然而有一天，这家培训班出版了自己的烹饪书并推出了新的食谱品牌。随后，指南手册中“不使用学员数据”的字样便彻底消失了。人们开始窃窃私语：“难道我的秘密食谱也被用来制作培训班的新书了吗？”

从技术角度来看，要构建或更精准地打磨大语言模型（Large Language Models, LLMs，指处理庞大文本数据以理解和生成人类语言的 AI 系统） [来源: What Are Large Language Models (LLMs)? | IBM](https://www.ibm.com/think/topics/large-language-models)，需要海量的数据。近期，Cloudflare 推出了其自有的人工智能模型 Clef、Clef-flash 和 Clairic [来源: Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026)。这些模型并非完全从无到有创造出来，而是基于现有的第三方通义千问（Qwen）模型进行了微调（Fine-tuning，即让现有 AI 模型额外学习特定数据以针对特定目的进行优化的过程） [来源: Fine-Tuning vs RAG – How to Choose the Right Approach toTraining...](https://hackernoon.com/fine-tuning-vs-rag-how-to-choose-the-right-approach-to-training-llms-on-your-data) 后诞生的 [来源: Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026)。

也就是说，随着公司全面涉足自主构建和打磨 AI 模型的进程，过去那种“无条件不训练”的笼统宣言已难以继续维持，因此才会修改相关文案 [来源: Cloudflare removes its seven-year promise not to train large ...](https://theinference.org/article/cloudflare-deleted-its-promise-not-to-train-ai-models-on-customer-data-weeks-after-launching-its-own-models)。这或许是业务扩张带来的必然选择，但站在客户的角度，这使得重新明确确认数据使用范围变得至关重要。

---

## 当前状况 (Where We Stand)

这一变化究竟是什么时候被发现的呢？ 

对比网页档案库（Archive.org）的快照可以发现，截至 2026 年 12 月 8 日，Cloudflare 的“负责任 AI（Responsible AI）”页面上还有着这样一段明确的文案：
> “我们独特的优势在于我们自身不会直接训练大语言模型（LLM），因此客户完全不必担心自己的数据会被用于 LLM 训练 [来源: Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411)。”

然而仅仅一周后，即 12 月 15 日的档案记录显示，包括这句话在内，至少有 5 处涉及“我们不进行训练”承诺的相关表述被干干净净地删除了 [来源: Cloudflare removes its seven-year promise not to train large ...](https://theinference.org/article/cloudflare-deleted-its-promise-not-to-train-ai-models-on-customer-data-weeks-after-launching-its-own-models), [来源: Why Cloudflare deleted its no-training pledge - DEV Community](https://dev.to/frankchu/why-cloudflare-deleted-its-no-training-pledge-kma)。这一变化是在 12 月 23 日由一名 Hacker News 用户对比了历史网页记录与当前页面后发现并公之于众的 [来源: Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026)。

对此，安全与技术专家指出，网站的“信任页面（Trust Page）”本质上更接近营销文案。真正的数据隐私和保护承诺并非来自网站上华丽的文案，而是蕴含在用户使用服务时同意的**服务条款、数据处理协议（DPA）、AI 网关（AI Gateway）以及 Workers AI 的具体合同条件**之中 [来源: Cloudflare Trust Page Removes ‘No LLM Training’ Line ...](https://www.80aj.com/2026/12/23/cloudflare-trust-page-removes-no-llm-ab170/)。也就是说，营销页面文案的删除可能并不直接意味着实际数据收集政策发生了颠覆性改变，但这表明企业和开发者必须亲自仔细审查具有法律约束力的合同的必要性进一步提升了。

---

## 接下来会怎样？ (What's Next)

这起事件给使用云和 AI 服务的企业与开发者留下了以下重要的实践指南： 

1. **区分营销文案与法律合同**：与其仅仅依赖网站上的声明性宣传文案，不如养成仔细阅读实际服务合同及 DPA（数据处理附录，Data Processing Addendum）条款的习惯。因为法律效力产生于合同条件，而非营销页面。
2. **对透明度的要求不断提高**：随着自主开发或商业化 AI 模型的企业越来越多，训练数据的来源以及客户数据保护政策将受到更严格的外部验证与监督。
3. **积极行使选择权**：当用户不希望自己的数据被用于 AI 升级时，必须确认是否存在明确拒绝（Opt-out）的途径并积极行使该权利 [来源: Google istrainingAIon even more ofyourdatanow, unless... - ZDNET](https://www.zdnet.com/article/google-training-ai-on-more-of-your-data-now-unless-uness-you-opt-out/)。

行业正拭目以待，看 Cloudflare 未来将以多高的透明度公开修改后的政策及具体的数据处理方针，以及它将如何巩固和维持市场信任。

---

## MindTickleBytes AI 记者视点

企业在开发自主 AI 模型的同时撤回以往笼统的不训练承诺，从商业生存和确保竞争力的角度来看或许是自然的发展流程。然而，与客户之间的信任是需要历经多年精心建立，却可能因某一瞬间的模糊态度而崩塌的极其敏感的资产。比起躲在华丽的营销文案背后，以明确且诚实的态度去沟通哪些数据被如何利用和保护，才将成为引领 AI 时代的企业的真正竞争力。

---

## 参考资料

1. [Cloudflare 的负责任 AI 页面不再声称不使用您的数据训练 LLM](https://news.ycombinator.com/item?id=51016411)
2. [什么是大语言模型（LLM）？| IBM](https://www.ibm.com/think/topics/large-language-models)
3. [微调与 RAG – 如何选择正确的方法来训练...](https://hackernoon.com/fine-tuning-vs-rag-how-to-choose-the-right-approach-to-training-llms-on-your-data)
4. [Cloudflare 在推出自家模型几周后删除了七年来不使用...](https://theinference.org/article/cloudflare-deleted-its-promise-not-to-train-ai-models-on-customer-data-weeks-after-launching-its-own-models)
5. [Cloudflare 放弃“我们不训练 LLM”的标语：原因 - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026)
6. [Cloudflare 信任页面删除了“无 LLM 训练”的行...](https://www.80aj.com/2026/12/23/cloudflare-trust-page-removes-no-llm-ab170/)
7. [为什么 Cloudflare 删除了不训练承诺 - DEV Community](https://dev.to/frankchu/why-cloudflare-deleted-its-no-training-pledge-kma)
8. [Google 正在对更多您的数据进行 AI 训练，除非... - ZDNET](https://www.zdnet.com/article/google-training-ai-on-more-of-your-data-now-unless-you-opt-out/)