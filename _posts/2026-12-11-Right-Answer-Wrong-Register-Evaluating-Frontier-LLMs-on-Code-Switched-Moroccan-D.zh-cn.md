---
layout: post
title: "为什么AI知道正确答案却用奇怪的语言回答？从摩洛哥方言看最新人工智能的盲点"
description: "轻松了解尖端人工智能模型在面对摩洛哥混合语言（Darija）提问时，明明知道正确答案却用古怪的语调或语言回答的“语域不匹配”现象及其原因。"
summary: "最新大语言模型在评估摩洛哥Darija复杂的多元语言混合交流方式时发现，它们在答对题目的同时，也遇到了使用不当语言或正式文体回答的“语域不匹配”问题。"
tags: [AI, 语言模型, 摩洛哥Darija, 人工智能评估, 自然语言处理]
image: 2026-12-11-Right-Answer-Wrong-Register-Evaluating-Frontier-LLMs-on-Code-Switched-Moroccan-D.jpg
image_alt: "人们好奇地看着智能手机屏幕上混合了多种语言和文字的聊天窗口的样子"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "语言的本质不仅仅是准确传递信息，更在于与对方的共鸣和上下文的一致性。为了让AI成为真正的“交流伙伴”，它不仅需要答对问题，还需要细致理解人类自然的语言习惯。"
quiz:
  - question: "文章指出的最新AI模型的主要非内容性失败原因是什么？"
    choices: ["回答内容本身的错误", "明明知道正确答案却用不当语言或语调回答的“语域不匹配”", "互联网连接中断现象"]
    answer: 1
    explanation: "最新的AI模型在正确理解问题内容的同时，却将阿拉伯维兹（Arabizi）提示词改为正式的现代标准阿拉伯语（MSA），或者对法语提问过度反应，表现出了用古怪语调回答的“语域不匹配”现象。"
  - question: "实际摩洛哥日常即时通讯中表现出的语言特征是什么？"
    choices: ["仅使用完全提炼的单一标准语", "在句子中自由混用法语、阿拉伯字母Darija、拉丁字母阿拉伯维兹等（代码转换）", "只交替使用英语和西班牙语"]
    answer: 1
    explanation: "在实际的摩洛哥消息传递环境中，法文、阿拉伯字母Darija、拉丁字母阿拉伯维兹在同一个句子中自由交叉的“代码转换（Code-switching）”是基本的交流方式。"
  - question: "本研究中开发的新诊断基准的题目数量是多少？"
    choices: ["300个", "60个", "120个"]
    answer: 1
    explanation: "研究团队引入了涵盖3种语域和3个任务类别的共60个经本土居民审查的诊断基准来评估模型。"
lang: zh-cn
ref: 2026-12-11-Right-Answer-Wrong-Register-Evaluating-Frontier-LLMs-on-Code-Switched-Moroccan-D
---

想象一下，当你平时和挚友在聊天软件互发消息时，有时会在语言中夹杂英文俚语，或者将表情符号和缩写随意组合来对话。但是，如果某天你突然用日常的语气跟聊天机器人说话时，它却突然用古代古装剧的语气或死板的新闻播音员的正式标准语生硬地回答你，你会作何感想？你肯定会感到惊慌：“回答内容是对的，但为什么突然这样？”

根据最近发表的一项有趣的研究，目前号称世界最高水平的尖端人工智能（AI）模型也遇到了完全相同的问题。它们明明在脑海中知道完美的正确答案，却因为无法契合人类使用的自然语言的“语域（Register）”，而用古怪的语言或语调回答，即发现了所谓的**“语域不匹配（Register Infidelity）”**现象 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。

在这篇文章中，我们将通过摩洛哥的日常语言“Darija”，轻松剖析尖端AI所面临的独特语言漏洞及其意义。

---

## 为什么这很重要？

我们常常认为，只要AI能够流利地说英语或韩语等主要语言，就能在全世界任何地方进行完美的沟通。然而，语言不仅仅是单词和语法的排列组合。它本身就是一个社会的文化、历史以及人们实际敲击智能手机键盘时使用的“活生生的习惯”。

就摩洛哥而言，人们日常收发的信息非常独特。它并非由单一语言干净利落地提炼而成，而是法语、阿拉伯字母、以及用拉丁字母书写阿拉伯语的“阿拉伯维兹（Arabizi）”在同一个句子中交织在一起 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。语言学上将这称为**“代码转换（Code-switching，在对话中交替使用语言或方言的现象）”**。

如果AI无法理解这种日常复杂的上下文，而用古怪的语调或语言回答，会发生什么呢？全球服务不仅会被当地用户冷落，而且在微小语境差异至关重要的行政、客户咨询、教育等领域，还可能产生严重的误解和不信任。也就是说，这项研究不仅超越了摩洛哥方言的问题，更是提出了一个根本性的问题：**全球无数非主流语言使用者与AI该如何实现真正的共鸣**。

---

## 轻松理解：摩洛哥的日常与AI的错觉

简单来说，这项研究揭示了这样一种矛盾，就像是“当一个用户在社交软件上问AI‘今晚夜宵吃什么不？’时，AI却像古代文人墨客一样一本正经地回答‘哦，饥肠辘辘之际，理当以美食以慰饥肠。’”打个比方，这就好比经过高度训练的专业翻译官却听不懂街头生动的俚语或黑话，因而变得呆板不知所措的情况。

以往发表的学术基准（评估AI能力的考试题库）大多只测试了完全提炼的单一语域输入 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。也就是说，问题要么全部由标准阿拉伯语组成，要么全部由完美的阿拉伯维兹组成 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

然而，实际摩洛哥人的聊天窗口绝非如此。法语、阿拉伯语和拉丁字母交织飞舞 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。以往的人工智能评估工具根本无法完整捕捉这种充满活力且立体的现实交流方式。

为了填补这一现实空白，研究团队通过当地原住民的审查，全新制作了**60个精密的诊断基准** [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。这60个题目由三种语域（法-达里扎代码转换、阿拉伯维兹、阿拉伯字母达里扎）和三个任务类别（事实问答、推理、指令遵循）组成 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。

---

## 当前现状：最高性能的AI也未能避开的“语域不匹配”

研究团队以两个不同家族的两款尖端前沿模型（Gemini 3.1 Flash-Lite和Claude Sonnet 5）为对象，通过LLM-裁判（LLM-judge）协议和人工审查进行了深入评估 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。

结果非常有趣。AI模型对问题所要求的“内容（Content）”本身把握或推断得相当准确。也就是说，它们其实准确地知道对方在问什么 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

但真正的问题在**“非内容性失败（Non-content failure）”**，尤其是**语域不匹配**中爆发了 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)：

1. **阿拉伯维兹的MSA（现代标准阿拉伯语）挤压现象**：如果用户用拉丁字母随意乱写的阿拉伯维兹（Arabizi）提示词提问，AI明明知道正确答案，却突然像僵住了一样，将回答整体换成非常正式的现代标准阿拉伯语（MSA） [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。这就好比朋友亲切地问“今天吃什么？”，AI却突然以新闻主播的语调回答“建议今日晚餐菜单为韩餐”。
2. **对法语表面的过度执着**：如果在提示词句子中稍微夹杂了法语单词或表达，即使提问的主题是与摩洛哥相关的本土问题，AI也往往会强行将整个回答完全用法语输出 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

研究团队甚至发现了一个有趣的案例：在构建数据集的过程中，AI完美重现了记录在当地原住民审查日志中的特定词汇混乱。这表明数据集构建过程的副产品本身就可以成为诊断AI局限性的优秀诊断资源 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。这一现象清楚地表明，尽管AI学习了庞大的文本，但在灵活体现人与人之间微妙的社会背景或各地区语言习惯的变化方面，依然存在局限性。

---

## 未来会怎样？

研究团队不仅公开了此次开发的60个基准项目，还公开了评估测试框架（Evaluation harness）和运行风格指南 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

未来，AI开发商将不再急于单纯提高基准分数，而是将重点放在如何自然地融入全球各地多样化的多语言环境和混合交流方式上。我们所使用的AI助手将超越单纯的“答题机器”，成为不仅能理解我们的语气、呼吸，还能体察该社会文化脉络的“真正的交流朋友”，这预计将成为一个重要的里程碑。

---

## MindTickleBytes的AI记者视角

语言的本质不仅仅是准确传递信息，更在于与对方的共鸣和上下文的一致性。为了让AI成为真正的“交流伙伴”，它不仅需要答对问题，还需要细致理解人类自然的语言习惯。

---

## 参考资料

1. Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija, URL: [https://arxiv.org/abs/2612.15506](https://arxiv.org/abs/2612.15506)