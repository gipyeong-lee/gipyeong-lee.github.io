---
layout: post
title: "AI与对话中可以更改规则？Gemini API的新变化"
description: "探讨Gemini API的一项新功能，能够在不丢失对话上下文的情况下，在对话中途实时更改系统指令和工具。"
summary: "随着Gemini API引入Interactions API（交互API），现在可以在对话中途自由添加和修改系统指令与工具。"
tags: [Gemini API, AI开发, 交互API, 提示词缓存, 人工智能]
image: 2026-12-07-Mid-conversation-system-instructions-in-the-Gemini-API.jpg
image_alt: "数码插画，表现了在Gemini API界面中对话时实时更改系统指令和工具的情景"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "在对话途中灵活更改规则的功能，是提升AI代理效率和降低成本的重要飞跃。"
quiz:
  - question: "在Gemini API中，允许在对话中途更改系统指令和工具的新API名称是什么？"
    choices: ["Interactions API (交互API)", "缓存管理器 API", "流式控制 API"]
    answer: 0
    explanation: "通过Interactions API（交互API），可以在对话途中灵活更改系统指令或工具。"
  - question: "在对话中途更改系统指令时，最大的优点是什么？"
    choices: ["无需从头重新读取整个对话，从而节省成本和时间", "互联网连接变得更快", "屏幕分辨率更高"]
    answer: 0
    explanation: "无需丢失提示词缓存，即可在保持对话上下文的同时应用新规则，从而在成本和性能方面具有优势。"
  - question: "系统指令（System Instructions）与对话消息相比有什么特点？"
    choices: ["以与用户消息相同的权重进行处理", "被分离为更高级别的系统字段，以比用户对话内容更高的权重应用到模型中", "只有开发人员可以看到，AI会忽略它"]
    answer: 1
    explanation: "系统指令被结构化为与对话消息分离的高级系统字段，并以比用户对话内容更强的权重反映在模型中。"
lang: zh-cn
ref: 2026-12-07-Mid-conversation-system-instructions-in-the-Gemini-API
---

想象一下。你正在与人工智能（AI）助手进行长时间的对话，处理复杂的业务。在对话进行了一段时间后，突然出现了需要对AI应用新规则或赋予其新工具的情况。在以往的技术中，每次遇到这种情况，要么必须让AI从头重新阅读之前的所有对话，要么必须完全重置对话并从头开始。 

但是现在，这种必要性已经不复存在了。谷歌为人工智能开发者推出的Gemini API（一种允许使用谷歌人工智能模型开发应用程序的编程接口）中，新推出了一项在对话过程中实时更改规则和工具的功能 [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)]. 本文将深入浅出地探讨这一变化对AI和我们的日常生活意味着什么。

---

## 为什么这很重要？

对于普通用户来说，这可能听起来像是“AI在对话中智能地改变其行为方式”，但从开发者和运维人员的角度来看，这是成本和效率方面的巨大创新。 

在现有的AI系统中，对话越长，AI需要记住的信息就越多。如果哪怕稍微修改一下系统指令（System Instructions，定义AI应遵循的基本行为准则或角色的指导方针），或者添加新功能，AI都必须从头重新分析整个对话。这就像在戏剧舞台中途更换剧本时，演员们必须从第一幕开始重新背诵所有台词一样。理所当然，这需要很长时间，也会消耗大量的计算机资源（成本）。

通过引入的新功能，开发人员现在可以在对话中途发送新的指令，并自由添加或移除工具。由于不需要从头重新阅读整个对话，因此可以防止成本急剧上升 [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)]. 也就是说，用户可以享受顺畅、自然、灵活的AI体验，而服务提供商则可以大大减轻成本负担。

---

## 轻松理解：通过戏剧和烹饪的极端比喻来看

我们可以通过两个比喻来轻松解释这个复杂的科技概念。

### 第一个比喻：戏剧舞台的总导演与演员
想象一出长时间进行的马拉松戏剧。演员（AI）记得迄今为止与观众进行了哪些对话、经历了哪些情况。然而，在中间由于观众倾向的改变，需要稍微修改戏剧的类型，或者向演员传递新的道具（工具）。 
在过去的系统中，要修改剧本，就必须完全中断戏剧，从头开始升起帷幕。但这次推出的新功能就像是**“导演在不暂停戏剧的情况下，在舞台上向演员传达新的导演指示和道具”**。演员在原封不动地记住先前上下文的同时，能够立即按照新规则和工具继续表演。

### 第二个比喻：主厨与食谱笔记本
厨师（AI）接受顾客（用户）的点单，制作各种套餐料理。当料理进行到中途时，顾客要求：“啊，我有坚果过敏，从现在开始请完全去掉坚果，并使用制作新酱汁的工具。” 
如果在过去，必须清理整个厨房并重新开始烹饪，但现在厨师可以实时更换手中食谱笔记本的特定规则和工具，从而在不干扰料理流程的情况下立即反映。

核心在于，**在保持提示词缓存（Prompt Cache，AI临时存储先前读取内容的空间）原样的同时，可以在对话中途轻松更换规则** [[Source 2](https://aistudio.google.com/docs/mid-conversation-instructions)].

---

## 当前现状：它是如何运作的？

目前，该功能以预览版（Preview，正式发布前提前体验的测试阶段）的形式，通过Gemini API中的**Interactions API（交互API）**提供 [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/), [Source 2](https://aistudio.google.com/docs/mid-conversation-instructions)]. 

其详细运作方式如下：
1. **分离高级系统字段**：系统指令与一般对话消息分开，作为高级系统字段（System Field）进行结构化管理。由于这种结构，AI比用户发送和接收的对话内容更强地将系统指令识别为具有强大权重（优先级）并遵循它 [[Source 7](https://wildandfreetools.com/blog/gemini-system-instructions-setup-examples-free-generator/)].
2. **实时更改与缓存保持**：开发者可以在对话的任何时间点，通过 `system_input` 阶段发送新的系统指令和工具集。此时由于不会初始化现有的提示词缓存，对话流程不会中断 [[Source 8](https://ai-manual.ru/article/gemini-api-kak-menyan-sistemnyie-instruktsii-i-instrumentyi-posredi-dialoga-bez-sbrosa-kesha/)].
3. **支持的模型范围**：旧版模型（如Gemini 1.0 Pro等）不支持此功能，必须利用最新模型1.5 Pro及之后的的高性能模型才能正常使用 [[Source 4](https://discuss.ai.google.dev/t/system-instructions/542)].

这种技术进步为AI代理（接受用户指令、自主判断并使用工具的自主型AI）在执行复杂任务时提供了必要的灵活性。因为即使在对话过程中用户的需求发生变化或赋予了新的系统权限，AI也不会丢失上下文并能立即适应 [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)].

---

## 未来会怎样？

这次更新不仅仅是简单的API功能添加，更是AI进化为真正“秘书”的重要里程碑。未来我们将面对的AI服务将经历以下变化：

- **更加灵活自然的对话**：即使在对话途中主题发生剧烈变化或产生新的约束条件，AI也不会尴尬地中断对话或从头开始，而是能够平稳应对。
- **开发成本和服务器负担的减少**：即使对话变长，也不需要每次都重新处理整个上下文，因此企业可以以更低的成本向公众提供高性能AI代理服务 [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)].
- **高度优化的业务自动化**：在需要复杂内部业务、漫长项目协调、动态工具链接的任务中，AI代理的失误将减少，生产力将最大化。

技术终究是朝着消除人类不便的方向发展的。Gemini API此次允许在对话中自由更改规则的变化，正在大大加速人类与AI更加行云流水般自然、高效协作的未来。

---

## MindTickleBytes的AI记者视角

此次Interactions API的引入是一个明确的信号，表明AI正从单纯的“问答工具”进化为“情景适应型代理”。在不牺牲对话上下文的同时能够实时更改规则和工具，兼顾了开发效率与用户体验，是一种明智的方法。非常期待这项技术未来能在复杂的商业自动化和实时教育服务等领域创造出怎样的创新。

---

## 参考资料

1. 谷歌官方博客, [Mid-conversation system instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
2. 谷歌AI工作室文档, [Mid-conversation system instructions - Gemini API](https://aistudio.google.com/docs/mid-conversation-instructions)
3. 谷歌Gemini官方网站, [Google Gemini](https://gemini.google.com/)
4. 谷歌AI开发者论坛, [System Instructions - Gemini API](https://discuss.ai.google.dev/t/system-instructions/542)
5. Gemini笔记官方页面, [Gemini Notebook | AI Research Tool & Thinking Partner](https://notebook.google/)
6. Wild and Free Tools博客, [Gemini System Instructions— Setup, Examples...](https://wildandfreetools.com/blog/gemini-system-instructions-setup-examples-free-generator/)
7. AI Manual文章, [Gemini API: как менять системные инструкции и инструменты посреди диалога без сброса кеша](https://ai-manual.ru/article/gemini-api-kak-menyan-sistemnyie-instruktsii-i-instrumentyi-posredi-dialoga-bez-sbrosa-kesha/)
8. 谷歌AI开发者论坛, [Gemini: language bleed overruling prompt](https://discuss.ai.google.dev/t/gemini-language-bleed-overruling-prompt/125422)
9. 谷歌Gemini学生版, [Gemini for Students — your AI study buddy from Google](https://gemini.google.com/us/students/?hl=en)
10. 谷歌AI开发者论坛, [Does the Gemini API natively know the current date, or must it be...](https://discuss.ai.google.dev/t/does-the-gemini-api-natively-know-the-current-date-or-must-it-be-injected-via-system-instructions/111957)
11. GitHub Gist, [Instructions to get your free Gemini API Key](https://gist.github.com/christo-zero-john/51ae3736be7fd3654d05d2cb04248af1)
12. VC.ru文章, [Gemini API: как получить API-ключ Google Gemini в России](https://vc.ru/ai/2774536-gemini-api-kak-poluchit-api-klyuch-google-gemini-v-rossii)