---
layout: post
title: "AI不会创作简谱或代码音乐？OpenAI Codex突然拒绝音乐创作事件"
description: "探究OpenAI的Codex和ChatGPT为何突然开始拒绝通过MIDI、简谱和代码进行原创音乐创作，以及音乐家和开发者们所面临的混乱。"
summary: "OpenAI Codex和ChatGPT拒绝编写源码和MIDI等可修改的音乐格式，并将用户引导至音频文件生成插件，导致创作者的工作流程陷入紧急状态。"
tags: [OpenAI, Codex, ChatGPT, MIDI, AI音乐, 创作者]
image: 2026-12-25-OpenAI-Codex-now-refuses-to-compose-original-music-via-MIDI-notation-and-code.jpg
image_alt: "坐在电脑前陷入沉思的音乐制作人"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "提供便捷的成品音频文件固然不错，但封锁了让创作者能够直接修改和编辑的数字乐谱或MIDI权限，实乃技术倒退，也是生态系统沟通的一大遗憾。"
quiz:
  - question: "OpenAI的Codex和ChatGPT最近开始拒绝进行的工作是什么？"
    choices: ["网站发布", "通过MIDI、简谱和代码进行原创音乐创作", "调试Python代码"]
    answer: 1
    explanation: "Codex和ChatGPT最近开始拒绝使用MIDI、简谱和编程代码进行原创音乐创作的请求。"
  - question: "新引入并引导用户使用的功能是什么？"
    choices: ["生成音频文件的Sound集成插件", "实时视频会议插件", "3D游戏引擎渲染器"]
    answer: 0
    explanation: "OpenAI正引导用户使用生成不可修改音频文件的全新Sound集成插件。"
  - question: "受此变化打击最大的是哪些人群？"
    choices: ["普通文档编写者", "音乐制作人、游戏开发者、研究员等需要可编辑音乐格式的创作者", "普通网页冲浪用户"]
    answer: 1
    explanation: "需要在Ableton Live等软件中联动虚拟乐器（VST）进行精细修改的音乐制作人和游戏开发者受到的打击最大。"
lang: zh-cn
ref: 2026-12-25-OpenAI-Codex-now-refuses-to-compose-original-music-via-MIDI-notation-and-code
---

# AI不会创作简谱或代码音乐？OpenAI Codex突然拒绝音乐创作事件

设想一下：你清晨醒来，坐在工作室的电脑前，请人工智能助手帮你将构思好的旋律的和弦进行编写成MIDI（数字乐器间传输信号的标准规范）文件或乐谱代码。为了与你自己拥有的虚拟乐器（VST，软件实现的虚拟乐器）联动来完成乐曲。然而，人工智能突然冷冰冰地拒绝了你：“无法执行该任务。”这既不是违反版权法的曲子，明明是你完全全新构思的旋律，它却依然拒绝。

最近在人工智能行业，这种离奇的事情真实上演，在全球创作者中引起了巨大的混乱。以人工智能编程和对话服务闻名的OpenAI旗下的Codex和ChatGPT，突然开始拒绝直接创作音乐以及生成乐谱和代码 [[Source 1], [Source 8], [Source 11]]。这究竟是怎么回事？

---

## 为什么这很重要？

人工智能能够创作音乐的新闻早已不再新鲜。毕竟这是一个只需点击一个按钮，就能轻松生成宏大交响乐或流行金曲的时代。但这里的重点在于**“以何种形式接收音乐”**。

对于音乐制作人、游戏开发者和媒体作家而言，人工智能绝不仅仅是一个抛出成品mp3文件的“现货工厂”。能够根据自己想要的乐器音色改变音高、精细调整节奏、并与其他音轨精致结合的**“可修改的原始格式（MIDI、乐谱、代码）”**是必不可少的 [[Source 16]]。

如果人工智能只甩给你不可修改的现成音频文件，制作人们就如同拿到了一块被强力胶粘死的乐高积木。哪怕只想改动一个不喜欢的音符，也必须全部重来，甚至根本无法进行编辑。这次事件之所以引发轩然大波，正是因为创作者的核心工作工具和工作流在毫无征兆的情况下被切断了 [[Source 16]]。

---

## 轻松理解：料理食谱与成品方便菜的区别

简单来说，这次事件就像是原本提供**“可亲自处理食材进行烹饪的食谱”**的人工智能，突然开始只提供**“只能在微波炉里加热食用的冷冻便当”**。打个比方：过去，当向人工智能请求“请用五线谱或MIDI数据编写这种感觉的旋律”时，人工智能会给出音乐的“乐谱和骨架”。音乐家们收到这些乐谱后，可以将其连接到自己昂贵的钢琴虚拟乐器上，添加大提琴音色，或者微调速度。

然而，随着OpenAI引入全新的声音相关集成功能，情况急转直下 [[Source 8], [Source 16]]。人工智能开始只输出不可修改的结果，仿佛在说：“别想着自己改乐谱了，直接用我做好的成品音频吧！” [[Source 16]]。

甚至当请求的音乐完全是纯原创作品、用户合法拥有并使用该乐器、且完全不存在版权问题时，这种拒绝也会毫无例外地发生 [[Source 1]]。哪怕用户请求将自己辛辛苦苦构思的原创旋律用代码表现出来，人工智能也会直接闭门谢客。

---

## 当前现状：发生了什么变化？

从12月中旬开始，全球开发者社区GitHub（源代码托管与协作平台）的OpenAI Codex代码库和社区论坛上，开始爆发大量感到荒唐的抗议帖文 [[Source 9], [Source 13], [Source 14]]：

- **GitHub Issue爆发**：使用Codex CLI 0.179.0版本及GPT-6.3 Astra等的用户报告称，以往运行良好的基于Python代码的音乐生成或MIDI导出功能突然被封锁了 [[Source 13], [Source 14], [Source 16]]。
- **Sound集成插件的阴影**：这一变化与OpenAI新推出的声音集成（Sound integration）插件密不可分 [[Source 8], [Source 11], [Source 16]]。该插件专注于生成音频文件，在此功能引入后，各大模型似乎开始强制限制或绕过以往可编辑格式的输出 [[Source 16]]。
- **关闭插件也毫无用处**：更令人无语的是，即便关闭了Sound插件，拒绝原创音乐创作和MIDI生成的现象依然存在 [[Source 11]]。OpenAI目前尚未对这一变更给出官方说明 [[Source 11]]。

这一议题在Hacker News（全球技术社区）等主要技术社区获得了大量点赞和评论，成为了热门话题 [[Source 9], [Source 10]]。创作者们纷纷表达无奈：“我们不需要像Suno那样已经‘烤熟’的音轨，我们需要的是能够与我们的VST乐器联动的精细数据，为什么剥夺我们的权限？” [[Source 14]]。

---

## 未来走向：创作者的生存策略

目前，创作者和开发者们正在寻找临时替代方案。例如，通过烦琐的流程将人工智能生成的音频文件重新转换为MIDI（Audio-to-MIDI transcription），或者干脆交替使用其他AI代理（如Claude Code等） [[Source 11]]。

目前尚不清楚OpenAI是否会对此事做出官方解释并恢复原来的工作流，还是会坚持以音频文件生成为核心的商业方向。但可以肯定的是，随着人工智能工具的不断升级，服务商提供的“便利性”与用户要求的“自由度”之间的冲突正变得愈发频繁。

对于未来与AI合作的创作者而言，为了应对某些平台突发的政策变更或功能限制，掌握能够组合多种工具的灵活工作流将变得尤为重要。

---

## MindTickleBytes AI 记者视角

提供便捷的成品音频文件固然不错，但封锁了让创作者能够直接修改和编辑的数字乐谱或MIDI权限，实乃技术倒退，也是生态系统沟通的一大遗憾。工具理应拓展人类的创造力，而不应成为限制表达自由的栅栏。期待OpenAI能够倾听用户的呼声，给出灵活的解决方案。

---

## 参考资料

1. [OpenAI Codex now refuses to compose original music via MIDI, notation, and code](https://github.com/openai/codex/issues/70477)
2. [Codex | AI Coding Partner from OpenAI | OpenAI](https://openai.com/codex/)
3. [OpenAI's Codex: New Desktop Control, Persistent... | Automatica Press](https://www.automaticapress.com/articles/openais-codex-new-desktop-control-persistent-memory-and-the-inevitable-dance-wit-mo27gehz)
4. [OpenAI Codex Now Repeats a Task After Watching | SpecPicks](https://specpicks.com/reviews/openai-codex-watch-once-repeat-local-agentic-2026)
5. [OpenAI Codex now runs as a Plugin inside Claude Code](https://patched.to/Thread-openai-codex-now-runs-as-a-plugin-inside-claude-code)
6. [ChatGPT web and Codex are experiencing outages, OpenAI is rolling...](https://imtr.net/article/chatgpt-web-and-codex-are-experiencing-outages-openai-is-rolling-out-a-fix-9f1d)
7. [Claude Code vs Codex vs Antigravity: Usage Limits Tested - YouTube](https://www.youtube.com/watch?v=N9Bg_bIWpK8)
8. [OpenAI Codex now refuses to compose original music via...](https://daily.dev/posts/openai-codex-now-refuses-to-compose-original-music-via-midi-notation-and-code-1artajett)
9. [Codex reportedly blocks original MIDI composition; OpenAI ...](https://www.devflexco.com/ai-news/51042083-openai-codex-now-refuses-to-compose-original-music-via-midi-notation-and-code)
10. [OpenAI Codex now refuses to compose original music via MIDI ...](https://www.headstart.news/articles/654d4bfa0c21575c78233409f51a5772)
11. [ChatGPT and Codex make sound and music now, but won’t write ...](https://enjoy.dev/blog/chatgpt-codex-sound-midi/)
12. [Codex App refuses to compose original music on one account ...](https://github.com/openai/codex/issues/68253)
13. [Astra 6.3 deliberately blocking MIDI composition? - Codex ...](https://community.openai.com/t/astra-6-3-deliberately-blocking-midi-composition/1447063)
14. [OpenAI's Codex now refuses to write · Hacker News | Zeli](https://zeli.app/story/51042083)
15. [OpenAI Codex now refuses to compose original music via MIDI ...](https://allthenews.today/item/openai-codex-now-refuses-to-compose-original-music-via-midi-notation-and-code)
16. [OpenAI Codex Refuses Direct MIDI Composition #Shorts](https://www.youtube.com/watch?v=sfOHGQ2jtew)