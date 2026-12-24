---
layout: post
title: "100多个AI智能体重建曼哈顿：如何在网页浏览器中骑自行车"
description: "了解Anthropic工程师安莫尔·图克雷尔（Anmol Tukrel）如何通过100多个Claude Opus 5.6智能体协作，将曼哈顿打造成3D网页游戏的故事及其技术意义。"
summary: "100多个AI智能体协作，在浏览器中完美实现了可运行的3D曼哈顿地图自行车模拟器。"
tags: [AI, Claude, 3D, 曼哈顿, 多智能体, Anthropic]
image: 2026-12-24-100-Claude-Opus-56-Agents-Rebuilt-Manhattan-and-It-Runs-in-Your-Browser.jpg
image_alt: "在计算机屏幕上通过3D实现的曼哈顿街道骑自行车行进的虚拟模拟画面"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "超越了单纯的聊天机器人时代，数百个AI组成团队、自主构建复杂实物大小数字空间的智能体经济序幕已经拉开。"
quiz:
- question: 统筹曼哈顿3D项目的工程师以及所使用的核心AI模型分别是什么？
  choices: [山姆·奥特曼与GPT-5, 安莫尔·图克雷尔与Claude Opus 5.6, 埃隆·马斯克与Grok 3]
  answer: 1
  explanation: Anthropic工程师安莫尔·图克雷尔（Anmol Tukrel）利用100多个Claude Opus 5.6智能体完成了该项目。
- question: 在哪里可以体验完成的曼哈顿3D模拟器？
  choices: [专用VR设备商店, 网页浏览器 (bikearoundnyc.com), 智能手机应用商店]
  answer: 1
  explanation: 完成的项目可通过网页浏览器 (bikearoundnyc.com) 供任何人访问并骑自行车探索。
- question: Claude Opus 5.6的代码能力评估指标（FrontierCode 2.0）得分是多少？
  choices: [34.0%, 57.6%, 89.2%]
  answer: 1
  explanation: Claude Opus 5.6在FrontierCode 2.0中获得了57.6%的高分，证明了其出色的编程和智能体自动化能力。
lang: zh-cn
ref: 2026-12-24-100-Claude-Opus-56-Agents-Rebuilt-Manhattan-and-It-Runs-in-Your-Browser
---

想象一下。当你早晨醒来，打开电脑浏览器，没有复杂的安装或程序下载，纽约曼哈顿的街道就呈现在眼前。如果你能在摩天大楼之间翱翔，降落到地面上踩着自行车踏板在真实的道路上骑行，你会相信吗？而且，这个庞大的虚拟城市不是由人工一张一张绘制的，而是由100多个人工智能（AI）智能体自主合作，在短短几天内用代码完成的。

2026年12月21日，一个令全球AI社区和开发者惊叹的惊艳项目公开了 [来源 9, 来源 11]。由Anthropic工程师安莫尔·图克雷尔（Anmol Tukrel）公开的该项目迅速吸引了全球无数人的目光，并在短时间内创下了爆发式的浏览量 [来源 2, 来源 9, 来源 11]。超越了单纯的文本问答，AI自行组建团队、建造整座城市甚至完成验证的这一事件表明，软件开发和虚拟世界制作范式正在发生彻底的变革。

---

## 为什么这很重要？

直到现在，我们接触到的AI大多停留在提出问题时给出答案，或者编写几行简短代码的水平。然而，构建大规模复杂系统——例如成千上万栋建筑、道路、行道树、公共自行车租赁点等交织在一起的虚拟城市，对于人类专家团队来说也是一项耗时数月的极其艰巨的工作。

如果AI无需人类的具体监督，就能像几百位虚拟同事一样各自承担角色，迅速构建起庞大的系统，那会怎么样呢？这次的曼哈顿项目证明了AI已经从单纯的“助手”进化为“自主协作劳动力”，是一个强有力的里程碑。这意味着，在连非专业人士的日常生活中都难以处理的庞大软件、游戏或模拟空间，正大步迈向只需打开一个浏览器窗口就能随时享受的日常服务时代。

这种变化不仅仅是为了满足技术好奇心。它标志着我们正在迎来一个新时代：超越了编写零散代码的阶段，无数独立的智能体有机协作，构建出庞大架构的“智能体集群（Agent Swarm）”时代已经开启 [来源 9]。人类指挥整体方向，AI群体完美分工处理实务的全新协作模式已经全面启动。

---

## 轻松理解：100位建筑师与机器人验证团队的工作方式

为了更容易理解这个复杂的过程，我们可以做一个简单的比喻。在建造大型公寓大区时，如果一个人既要画设计图、又要砌砖还要做电气施工，那将永远无法完工。但是，如果在现场投入100多名专业技术人员会怎么样呢？建筑师、土木工程师、景观设计师、电气技师以及负责安全检查的监理人员，各自划分专业领域，同时井然有序地行动。

本次项目中使用的 **Claude Opus 5.6（Anthropic最智能的最新AI模型）** 智能体正是那100位专家 [来源 2, 来源 9, 来源 13]。

- **分工的魔法**：100多个AI智能体分析公开的地图数据，有的智能体确定道路位置，有的智能体为建筑物的高度和外观编写代码，还有的智能体精确部署了遍布纽约各地的670多个自行车租赁点 [来源 11]。
- **自我修正的机器人自行车**：最有趣的是，AI们并没有止步于编写代码。它们亲自编写了“机器人自行车”模拟代码，并进行了虚拟自行车驾驶测试 [来源 11]。在驾驶过程中如果发现道路中断或遇到障碍物，智能体们会自主查找错误并修改代码（Bug修复），经历了一系列自我纠错（Gauntlet Loop）的过程 [来源 11, 来源 12]。

简而言之，AI们相互对话、交流代码，对虚拟曼哈顿进行了“建造、破坏、重新修改”，将其打磨成了完美状态。在这个过程中，人类无需为了修改细节代码而熬夜，而是能够集中精力扮演统筹整体完成度的总导演角色。

---

## 当前现状：进入浏览器中的曼哈顿

安莫尔·图克雷尔展示的这一项目目前可以通过网站 (bikearoundnyc.com) 供任何人直接体验 [来源 11, 来源 12]。打开网页浏览器访问，无需高性能游戏安装或复杂的显卡设置，即可基于网页技术（如Three.js等）自由翱翔于精致的3D曼哈顿上空 [来源 10, 来源 11]。

在空中飞行时如果看到心仪的街道，降落后马上可以坐上自行车鞍座，穿梭于真实的纽约道路结构、行道树以及多达670个自行车租赁点之间，感受生动的现场感 [来源 11]。该项目在社交媒体和网络社区公开后，因其不仅展现了技术的惊奇，更具有“任何人都可以立即在浏览器中运行的实体成果”这一强大魅力，瞬间获得了数十万次的浏览量 [来源 9, 来源 12]。

作为底层基础的 **Claude Opus 5.6** 模型本身的性能也备受行业瞩目。作为Anthropic的最新旗舰模型，Opus 5.6大幅增强了编程和智能体自动化能力，在评估复杂棘手编程问题解决能力的“FrontierCode 2.0”指标中获得了57.6%的分数 [来源 6, 来源 8, 来源 13]。此外，在物理研究基准测试“FrontierPhysics”中也达到了34%，证明了其相较于上一代飞跃式的智力提升 [来源 6]。正是由于这种压倒性的推理和编程能力与100多个智能体协作体系相结合，才使得重建曼哈顿这样一座庞大城市的工作在短短几天内得以完成 [来源 11]。

---

## 未来将如何发展？

100多个AI智能体协作重建城市的这一事件，是未来彻底改变我们创造和消费软件方式的前兆。

首先，**开发的民主化**将加速推进。过去，要实现整个城市的3D模拟需要大规模开发工作室和大量人力，但现在，熟练的工程师只需担任指挥官角色，统筹AI智能体集群（Swarm），就能在几小时或几天内将想象中的世界实现为现实中的网页应用。

其次，**从静态内容向“即可运行的动态构件（Live Artifact）”的转换**将成为大势所趋 [来源 12]。未来，我们不会仅仅停留在观看说明文或YouTube视频上，而是在阅读文章的同时，直接在其中探索虚拟城市、操作模拟，并与AI一起即兴打造属于自己的定制化工具。这种实时互动体验将从根本上改变信息消费的形式。

技术已经走进了我们触手可及的浏览器窗口中。接下来又会有怎样令人惊叹的虚拟世界在AI智能体的手中诞生，着实令人期待。

---

## AI的视角：MindTickleBytes AI记者视角

这次曼哈顿3D重建项目是一个具有象征意义的事件，它表明AI已经超越了单纯执行人类命令的被动工具，进化成了能够自主分工和验证的“集体智慧”。在技术发展速度每天都超越我们想象的今天，重要的不是技术本身的复杂性，而是它能为我们的日常生活和体验带来多大程度的丰富。我们应当密切关注，这个通过一个浏览器窗口就能让人在纽约骑行骑车的创新协作模式，将如何改变我们的日常生活和工作方式。

---

## 参考资料

1. [100+ Claude Opus 5.6 Agents Rebuilt Manhattan, and It Runs in Your Browser](https://www.reddit.com/r/TopologyAI/comments/1yqtcem/100_claude_opus_56_agents_rebuilt_manhattan_and/)
2. [100 AIAgentsRecreated New York City WithClaudeOpus5.6](https://www.youtube.com/watch?v=__rqEB7NEjc)
3. [IntroducingClaudeOpus5.6andClaudeSonnet5.6\ Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
4. [ClaudeOpus5.6- API Pricing & Benchmarks | OpenRouter](https://openrouter.ai/anthropic/claude-opus-5-6)
5. [A drivable three.js rally simulatorbuiltwithClaudeOpus5.6](https://www.riskyrecipe.com/en/posts/rally-simulator/)
6. [ClaudeOpus5.6takes the #1 spot on the Artificial... | Artificial Analysis](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6)
7. [ClaudeOpus5.6in Roblox Studio | Ropilot](https://ropilot.ai/claude-opus-5-6-roblox)
8. [Anthropic launchesClaudeOpus5.6and Sonnet5.6](https://aistockwire.com/blog/anthropic-ant-claude-opus-5-6-sonnet-5-6-ai-research-safeguards-december-2026)
9. [100+ Claude Agents Rebuilt Manhattan: 3 Lessons | CellCog](https://cellcog.ai/blog/claude-agents-rebuilt-manhattan/)
10. [100+ Claude Opus 5.6 agents rebuild Manhattan, and you can ...](https://www.msn.com/en-us/news/other/100-claude-opus-56-agents-rebuilt-manhattan-and-you-can-bike-through-it/ar-AA2k84sz)
11. [AI Agents Rebuild Manhattan as Bikeable 3D City in Days](https://x.com/i/trending/2135232481213513842)
12. [100+ Claude Opus 5.6 Agents Rebuilt NYC 3D - YouTubeClaude Opus \ AnthropicDoes "Claude Opus 5.6" Really Exist? — What Primary Sources ...Claude Opus 5’s Gauntlet Loop: How Multi-Agent Iteration ...](https://www.youtube.com/shorts/tfJLduOdZuc)
13. [Claude Opus \ Anthropic](https://www.anthropic.com/claude/opus)
14. [Does "Claude Opus 5.6" Really Exist? — What Primary Sources ...](https://note.com/gaohong/n/n54c2b538ec20?hl=en)
15. [Claude Opus 5’s Gauntlet Loop: How Multi-Agent Iteration ...](https://we0.ai/articles/claude-opus-5-s-gauntlet-loop)
16. [ClaudeOpus5.6Models - Intelligence... | Artificial Analysis](https://artificialanalysis.ai/models/claude-opus-5-6)
17. [What's new inClaudeSonnet5.6-ClaudePlatform Docs](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6)
18. [ClaudeOpus5— модель Anthropic для кода :: BotHub](https://bothub.chat/claude-opus-5)
19. [CL4R1T4S/ANTHROPIC/CLAUDE-OPUS-5.5.md at main...](https://github.com/elder-plinius/CL4R1T4S/blob/main/ANTHROPIC/CLAUDE-OPUS-5.5.md)