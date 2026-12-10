---
layout: post
title: "当AI语音助手感到愤怒或惊慌时……衡量‘情感智能’的基准测试出炉了"
description: "通过Cekura的CK-EQ基准测试，了解在真实通话场景下测试AI语音助手情感智能与自然度的方法，并探索语音AI评估的世界。"
summary: "Cekura推出的情感智能（EQ）基准测试CK-EQ，展示了评估各种语音AI模型在压力情境与真实通话中表现得有多像人类的方法。"
tags: [VoiceAI, Cekura, AI指标, 语音助手, 人工智能]
image: 2026-12-11-Show-HN-Cekura-Benchmarking-emotional-intelligence-in-voice-AI.jpg
image_alt: "测试各种语音AI模型情感智能与通话性能的仪表盘界面"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "语音AI的性能正在超越单纯听懂并回答的阶段，进入与人类进行微妙情感交流的领域。情感智能基准测试的出现，是AI成为真正日常伴侣所必须经历的关键验证过程。"
quiz:
  - question: "Cekura新发布的情感智能基准测试名称是什么？"
    choices: ["CK-EQ", "Tau-Voice", "Grok-EQ"]
    answer: 0
    explanation: "Cekura推出了CK-EQ基准测试，旨在客观衡量语音AI模型的情感智能与自然度。"
  - question: "关于Cekura的成立年份与总部所在地，下列哪项是正确的？"
    choices: ["2022年，纽约", "2024年，旧金山", "2023年，伦敦"]
    answer: 1
    explanation: "Cekura成立于2024年，15名员工总部位于旧金山。"
  - question: "Cekura的语音到语音基准测试中测试了多少个实时语音模型？"
    choices: ["5个", "9个", "50个以上"]
    answer: 1
    explanation: "Cekura的语音到语音基准测试测试了包括GPT Realtime 2.1、Gemini Live等在内的9个实时语音模型。"
lang: zh-cn
ref: 2026-12-11-Show-HN-Cekura-Benchmarking-emotional-intelligence-in-voice-AI
---

试想一下：今天早上，你因为一个重要的预约被取消而带着满腔怒火拨打客服电话。接听电话的不是人类客服，而是一个人工智能（AI）语音助手。然而，如果AI用机械的语气毫无灵魂地重复着“非常抱歉，根据规定无法退款”，你会作何感想？内心的委屈必然加倍，怒火也会瞬间中烧。

但相反，如果AI用平静而温暖的语气回应：“您好，今天因为这个预约让您受惊/为难了吧。我马上为您核实并尽快协助您处理”，你的心情或许就会平复许多。正如这样，评估语音助手是否能超越单纯的听懂指令，像人类一样体察并回应情绪的新标准已经诞生 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628).

总部位于硅谷的初创公司Cekura是一家为语音和聊天人工智能（AI）代理提供测试、评估和基准测试基础设施的企业 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628), [Cekura:VoiceAIand ChatAIagents: Testing and... | Y Combinator](https://www.ycombinator.com/companies/cekura-ai), [LaunchHN:Cekura(YC F24) – Testing and monitoring for...](https://daily.dev/posts/launch-hn-cekura-yc-f24-testing-and-monitoring-for-voice-and-chat-ai-agents-jrw70dnta). 该公司由Tarush Agarwal、Shashij Gupta和Sidhant Kabra于2024年共同创立，目前有15名团队成员在旧金山开展业务 [Cekura:VoiceAIand ChatAIagents: Testing and... | Y Combinator](https://www.ycombinator.com/companies/cekura-ai)。他们最近推出的 **CK-EQ（情感智能基准测试，Emotional Intelligence Benchmark）** 是客观衡量语音AI“情感智能”的创新基准 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

## 为什么这很重要？

我们已经在日常生活中遇到了各种各样的AI语音助手。从智能手机的语音通话功能到企业客服的自动应答系统，AI现在正通过“声音”而非文字与我们交流。然而，对于想要引入语音AI的企业和开发者而言，最大的苦恼一直是：“究竟应该选择哪种模型，才能显得最自然、最像真人？” [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。据Cekura回顾过去两年客户的评估笔记发现，模型选择问题也是最频繁、最关键的话题 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

打个通俗的比方，这就像是为公司招聘新员工。相比于简历上写满了华丽履历（文本处理能力、知识储备量）却不懂变通的人，能够在与真实客户通话时避免激化矛盾、灵活应对并抚慰对方情绪的“沟通能力”显然更为重要。如果语音AI完全无法读懂客户的愤怒或惊慌失措，反而在不合时宜的时机发笑或用冰冷的语气回答，企业的品牌形象必将遭受沉重打击。

因此，将语音AI的对话自然度与情感表现进行客观量化的基准测试，将成为决定AI未来能有多大程度渗透进我们日常生活核心的里程碑。

## 轻松理解：如何衡量AI的情感智能？

Cekura在评估语音AI性能时，主要关注两大核心维度：**任务完成度（Task Completion）** 与 **自然度/情感智能（Naturalness/EQ）** [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

第一个维度“任务完成度”是衡量AI是否能真正完成被赋予的任务（例如：修改预约、处理退款等） [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。虽然过去也有用于此类测量的工具，但Cekura提供的CK-Task基准测试不使用计算机模拟的虚拟对话，而是使用**真实录制的数据**来提高准确性 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628), [CekuraBench — Capabilities, Use Cases, and FAQ | Superpower Daily](https://superpowerdaily.com/tools/cekura-bench).

第二个维度正是本次引起广泛关注的 **CK-EQ** [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。简单来说，就是将AI放在一种虚拟的演技考场中。评估流程如下：
1. **设定压力场景**：设定金融服务支持、医疗保健支持、销售代表、个人助理等四大主要行业领域，并精心设计非日常且容易产生压力的棘手场景 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。
2. **进行真实通话**：不是依靠虚拟模拟，而是由真实的人类通话员直接拨打电话，对语音AI模型进行考验 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。
3. **专家评估**：基于这些真实通话记录，由人类评审团根据严格的评分标准（Rubric）对AI模型的情感智能与自然度进行评审 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

这可以比作照片编辑软件。照片的分辨率或亮度调节等技术数值可以由计算机算法自动测量。然而，照片所传达的“感动”或“氛围”最终需要人类亲眼去观察和感受。Cekura的CK-EQ正是将AI的“声调、时机、共情能力”这些定性要素交由人类评审团打分，从而转化为客观指标 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

## 现状：超过50个模型的实时语音对话测试

目前，Cekura运营的 **CekuraBench** 正从自然度、性能和成本等多个维度，对来自OpenAI、谷歌（Google）、英伟达（Nvidia）、xAI等主要人工智能（AI）服务商的50多个语音模型进行综合评估 [CekuraBench —voiceAIbenchmarks— Product... | What Ships](https://whatships.com/videos/cekura-bench/). 

特别是在语音到语音（集成语音识别与合成的模型）基准测试中，他们将包括GPT Realtime 2.1、谷歌的Gemini Live、xAI的Grok、Phonic等在内的9个实时语音模型作为完整的电话客服代理部署并进行测试 [CekuraBench — Capabilities, Use Cases, and FAQ | Superpower Daily](https://superpowerdaily.com/tools/cekura-bench), [CekuraBench: Speech-to-speech modelbenchmarkson... | ChatGate](https://chatgate.ai/post/cekura-bench). 在多达82种不同的压力场景下，每个模型都要经过3次重复测试，以验证其可靠性 [CekuraBench — Capabilities, Use Cases, and FAQ | Superpower Daily](https://superpowerdaily.com/tools/cekura-bench), [CekuraBench: Speech-to-speech modelbenchmarkson... | ChatGate](https://chatgate.ai/post/cekura-bench).

此外，Cekura通过与语音合成和对话技术公司Cartesia建立合作伙伴关系，打造了一个允许用户添加自定义语音ID、克隆个性化角色，并在大规模下测试AI代理的环境 [Cartesia \Cekuraenhances their automatedvoiceQA platform with...](https://www.cartesia.ai/customers/cekura/), [Cartesia \Cekuraenhances their automatedvoiceQA platform with...](https://www.cartesia.ai/customers/cekura). 像这样，Cekura不仅限于性能比拼，还协助企业在正式发布服务前，将自动化质量管理（QA）的效率提升10倍 [Cekura|AIVoiceAgent Testing and Observability](https://www.cekura.ai/?via=topaitools), [Cartesia \Cekuraenhances their automatedvoiceQA platform with...](https://www.cartesia.ai/customers/cekura).

## 未来走向如何？

过去的语音机器人不过是只会机械地吐出固定句子的死板工具，就像传统的语音导航提示音一样。然而，随着实时语音对话模型的发展，AI现在正迈入一个需要感知人类喘息声、语尾消散的瞬间甚至是惊慌神色的时代。

正如Cekura首席执行官（CEO）Tarush Agarwal所言，未来人工智能（AI）市场决胜的关键将不再仅仅是运算能力，而是“哪款模型能与人类进行最自然、充满共情的对话” [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628). 

读者朋友们在今后与企业客服或AI助手通话时，也不妨留意一下：AI在回答问题的同时，对你的情绪变化做出了多大程度的灵活反应。在不远的将来，“AI曾安慰过我”的故事或许将不再是什么新鲜事。

## AI视角

> MindTickleBytes AI记者视角
> 语音AI的竞争舞台正在从“准确传递信息”急剧转向“情感共鸣与自然交流”。Cekura的CK-EQ等基准测试将成为AI超越单纯工具、进化为理解人类情感的伙伴时不可或缺的指南针。请大家共同关注这项技术超越冰冷代码、披上温暖声音的发展历程。

## 参考资料

1. [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)
2. [Cekura| Evals,Benchmarksand RL Environments forVoiceAI](https://www.cekura.ai/)
3. [Cekura|AIVoiceAgent Testing and Observability](https://www.cekura.ai/?via=topaitools)
4. [Cekura:VoiceAIand ChatAIagents: Testing and... | Y Combinator](https://www.ycombinator.com/companies/cekura-ai)
5. [CekuraBench —voiceAIbenchmarks— Product... | What Ships](https://whatships.com/videos/cekura-bench/)
6. [CekuraBench — Capabilities, Use Cases, and FAQ | Superpower Daily](https://superpowerdaily.com/tools/cekura-bench)
7. [CekuraBench:VoiceAIBenchmarkFeatures, Pricing & Use Cases](https://www.nextfor.ai/products/cekura-bench)
8. [Contact Us |Cekura](https://www.cekura.ai/contact)
9. [LaunchHN:Cekura(YC F24) – Testing and monitoring for...](https://daily.dev/posts/launch-hn-cekura-yc-f24-testing-and-monitoring-for-voice-and-chat-ai-agents-jrw70dnta)
10. [Cartesia \Cekuraenhances their automatedvoiceQA platform with...](https://www.cartesia.ai/customers/cekura/)
11. [Measure and improve real-worldvoiceAIperformance | HumeAI](https://www.hume.ai/)
12. [How to Keep Track of EveryVoiceAICall (feat.Cekura, n8n) - YouTube](https://www.youtube.com/watch?v=ScreuK1jRgI)
13. [Cartesia \Cekuraenhances their automatedvoiceQA platform with...](https://www.cartesia.ai/customers/cekura)
14. [CekuraBench: Speech-to-speech modelbenchmarkson... | ChatGate](https://chatgate.ai/post/cekura-bench)