---
layout: post
title: "AI走进我的浏览器：开源浏览器代理'WebBrain'的故事"
description: "了解免费开源AI浏览器代理WebBrain的核心功能与使用方法，它在Chrome和Firefox中同时支持本地LLM和云端API。"
summary: "WebBrain是一款免费开源的浏览器扩展程序，可通过连接Ollama、llama.cpp等本地人工智能与云端模型，实现与网页对话及自动化任务。"
tags: [WebBrain, AI Agent, Local LLM, Ollama, Open Source]
image: 2026-11-29-Show-HN-WebBrain-Open-source-browser-agent-for-local-LLMs-Ollama-llamacpp.jpg
image_alt: "展示在Chrome浏览器侧边栏与AI对话并浏览网页的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "一个运行在你PC中的小型AI正像助手一样协助整个浏览器的时代已经开启。鉴于它能够在无需担心隐私问题的情况下使用本地模型，它将成为真正意义上的个性化AI代理。"
quiz:
  - question: "以下哪一个不是WebBrain支持的浏览器？"
    choices: ["Chrome", "Safari", "Firefox"]
    answer: 1
    explanation: "WebBrain支持Chrome、Firefox及基于Chromium的浏览器。"
  - question: "在WebBrain中无法用于运行本地人工智能的工具是？"
    choices: ["Ollama", "llama.cpp", "Photoshop"]
    answer: 2
    explanation: "WebBrain支持通过Ollama、LM Studio、llama.cpp等进行本地推理。"
  - question: "以下哪项是WebBrain最大的特点之一？"
    choices: ["是付费订阅专属服务", "是开源的且同时支持本地模型与云端API", "完全不需要互联网连接"]
    answer: 1
    explanation: "WebBrain是免费开源的，不仅支持本地LLM，还支持连接用户专属的云端API密钥。"
lang: zh-cn
ref: 2026-11-29-Show-HN-WebBrain-Open-source-browser-agent-for-local-LLMs-Ollama-llamacpp
---

我们每天打开和关闭数十个网页。为了阅读新闻文章、总结长篇报告并查找所需信息，我们的鼠标滚动永无止境。如果在这个过程中，有一个专属助手静静地陪在身旁，一起阅读屏幕并回答问题，会是怎样的体验呢？最近在开发者社区引起广泛关注的 **WebBrain** 就是将这一愿望变为现实的有趣工具 [参考美国Hacker News介绍文章 - [Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)](https://github.com/webbrain-one/webbrain)]。

在这篇文章中，我们将探讨复杂人工智能技术术语背后的本质，并以温暖的视角阐述WebBrain如何改变我们的网页浏览方式。

---

## 为什么这很重要？

随着人工智能（AI）服务的普及，我们习惯在浏览器标签页中打开像 ChatGPT 这样的对话模型来使用。然而，每当有疑问时，复制网页内容并粘贴到聊天窗口的过程相当繁琐。此外，许多人还担心自己正在查看的敏感网页文档或个人数据被传输到云端服务器。

WebBrain 正是为了解决这些不便而诞生的**免费开源 AI 浏览器代理（Browser Agent，在用户浏览器上读取网页并自主执行任务的程序）** [[Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)](https://github.com/webbrain-one/webbrain)]。其最大的特点在于，它不依赖外部云端服务器，而是可以连接直接在个人电脑（本地）上运行的人工智能模型 [Open-source AI browser agent — chat with pages, automate tasks...](https://chromewebstore.google.com/detail/webbrain/ljhijonmfahplgbbacgcfnaihbjljhhb]。 

简单来说，这就相当于在网页侧边栏安装了一位在本地电脑中安全运行的聪明助手。对于重视数据隐私（Privacy）的用户来说，这无疑是个好消息。

---

## 轻松理解：WebBrain 是如何运作的？

为了帮助大家轻松理解 WebBrain 的工作原理，我们可以用两个比喻来解释。

### 1. 图书馆管理员与个人阅读灯的比喻
想象一下，你正在阅读一本非常厚重的百科全书。传统的方式是将书复印并带到图书馆中央咨询台（云端 AI）去提问。而 WebBrain 则像是一个**坐在你桌前、随着你翻页实时掌握内容并回答问题的个人阅读灯管理员**。只要你的电脑性能允许，所有的对话都在你的桌面上进行，无需担心信息泄露到外部 [Use Ollama or LM Studio with a Chrome AI agent · Nanobrowser Docs](https://nanobrowser.ai/docs/local-models)。

### 2. 引擎与汽车的关系
打个比方，WebBrain 以浏览器扩展程序（Extension，扩展浏览器功能的微型程序）的形式运行 [WebBrain — Free Open-Source AI Browser Agent (Self-Hostable...)](https://dev.to/emre_sokullu_730c775406a4/webbrain-free-open-source-ai-browser-agent-self-hostable-alternative-to-claude-in-chrome-sider-33ka)。该程序本身充当读取屏幕并下达指令的“方向盘”。而人工智能的“引擎”部分则可由用户自行选择。 

其底层是 **llama.cpp（允许在计算机上轻量运行开源大语言模型的基底开放引擎）**，并可以结合将其包装得更易用的工具，例如 **Ollama（帮助用户在本地环境中无需复杂配置即可轻松运行开源AI的平台）** 或 **LM Studio（基于图形界面轻松运行和管理本地人工智能模型的程序）** 作为引擎 [Локальный ИИ на компьютере: Ollama, LM Studio или llama.cpp...](https://blog.fillikam.com/guides/lokalnyy-ii-lm-studio-ollama-llama-cpp/)。 

也就是说，以开源引擎 llama.cpp 为基础，套上了 Ollama 或 LM Studio 这样便捷的包装，而 WebBrain 则充当将它们连接到浏览器侧边栏的桥梁 [Локальный ИИ на компьютере: Ollama, LM Studio или llama.cpp...](https://blog.fillikam.com/guides/lokalnyy-ii-lm-studio-ollama-llama-cpp/)。

---

## 当前现状：它能做什么，又该如何使用？

目前，WebBrain 作为一款免费的开源项目，可在 Chrome、Firefox 以及基于 Chromium（Chrome 底层的开源浏览器引擎）的浏览器中自由使用 [[Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)](https://github.com/webbrain-one/webbrain), [WebBrain - Use local llama.cpp or bring a cloud-model key while...](https://ai-toolbase.com/en/tools/webbrain/)].

其主要功能包括：
- **页面理解与对话 (Page Understanding)**：阅读并理解当前打开的网页，在侧边栏窗口提问即可获得即时回答 [WebBrain — Free Open-Source AI Browser Agent (Self-Hostable...)](https://dev.to/emre_sokullu_730c775406a4/webbrain-free-open-source-ai-browser-agent-self-hostable-alternative-to-claude-in-chrome-sider-33ka)。
- **信息提取与任务自动化**：从网页中筛选所需数据，或将包含多个步骤的复杂工作流（Workflow，一系列工作流程）自动化 [[Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)](https://github.com/webbrain-one/webbrain)]。
- **灵活的模型选择**：不仅支持本地环境（Ollama、LM Studio、llama.cpp 等），如果需要，还可以输入 OpenAI、Anthropic Claude、Gemini、OpenRouter 等云端模型的个人 API 密钥（API Key，用于程序间连接的密钥），与云端高性能模型进行联动 [Open-source AI browser agent — chat with pages, automate tasks...](https://chromewebstore.google.com/detail/webbrain/ljhijonmfahplgbbacgcfnaihbjljhhb, [WebBrain - Use local llama.cpp or bring a cloud-model key while...](https://ai-toolbase.com/en/tools/webbrain/)].

---

## 未来会怎样？

过去，要想使用人工智能，必须完全依赖科技巨头提供的云服务。然而，像 WebBrain 这样的开源工具的发展表明，用户正朝着根据自身硬件性能和隐私偏好自主掌握人工智能主导权的方向发展。

未来，随着个人电脑性能的进一步提升，无需经过沉重的云服务器、即可在浏览器上瞬间处理大量网页任务的本地 AI 代理将变得更加普及。无论是开发者还是普通用户，都能在不用担心隐私侵犯的情况下，免费使唤浏览器中的聪明助手，这样一个时代正大步向我们走来。

---

## MindTickleBytes 的 AI 记者视角

一个运行在你PC中的小型AI正像助手一样协助整个浏览器的时代已经开启。鉴于它能够在无需担心隐私问题的情况下使用本地模型，它将成为真正意义上的个性化AI代理。

---

## 参考资料

1. [Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)](https://github.com/webbrain-one/webbrain)
2. [Open-source AI browser agent — chat with pages, automate tasks...](https://chromewebstore.google.com/detail/webbrain/ljhijonmfahplgbbacgcfnaihbjljhhb)
3. [WebBrain — Free Open-Source AI Browser Agent (Self-Hostable...)](https://dev.to/emre_sokullu_730c775406a4/webbrain-free-open-source-ai-browser-agent-self-hostable-alternative-to-claude-in-chrome-sider-33ka)
4. [WebBrain - Use local llama.cpp or bring a cloud-model key while...](https://ai-toolbase.com/en/tools/webbrain/)
5. [Локальный ИИ на компьютере: Ollama, LM Studio или llama.cpp...](https://blog.fillikam.com/guides/lokalnyy-ii-lm-studio-ollama-llama-cpp/)