---
layout: post
title: "AI行业的优等生Anthropic，真的迷失方向了吗？"
description: "轻松解析围绕Claude开发商Anthropic最近激增的API成本、机密文件扫描器争议以及亮眼财务增长背后的故事。"
summary: "探讨Anthropic尽管取得了巨大的财务业绩和企业级市场主导地位，却因高昂的Token价格、机密扫描器争议等面临严厉批评的原因。"
tags: [Anthropic, Claude, AI新闻, 人工智能, 科技热点]
image: 2026-12-30-Anthropic-has-lost-the-plot.jpg
image_alt: "坐在电脑前表情复杂的用户的模样，以及象征AI技术发展明暗对比的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Anthropic的案例表明，用户信任和透明度与技术创新速度一样，是决定企业生存的核心指标。"
quiz:
  - question: "在Anthropic的Windows版Claude Desktop中，因收集用户活动而引发争议的机密扫描器名称是什么？"
    choices: ["umber-finch", "fable-5-scanner", "claude-watcher-pro"]
    answer: 0
    explanation: "包含在Windows版Claude Desktop应用中、用于收集鼠标点击和键盘输入等信息的机密扫描器名称是umber-finch。"
  - question: "与现有的Claude Opus 4.8相比，Fable 5的Token价格如何？"
    choices: ["便宜一半左右", "正好贵一倍", "价格没有差异"]
    answer: 1
    explanation: "Fable 5的输入Token为每百万个10美元，输出Token为每百万个50美元，正好是Claude Opus 4.8的两倍。"
  - question: "Anthropic宣布使用Claude自动完成了公司内部多少比例的业务分析查询？"
    choices: ["50%", "75%", "95%"]
    answer: 2
    explanation: "Anthropic表示，其团队利用Claude智能体自动化了95%的内部业务分析查询，并实现了约95%的准确率。"
lang: zh-cn
ref: 2026-12-30-Anthropic-has-lost-the-plot
---

想象一下，每天与你的工作和日常生活相伴、感觉就像最聪明且最值得信赖的助理的人工智能服务，有一天却被发现因暗中监控用户或带来沉重的账单而成为争议的焦点，你会有什么感受？ 

以安全和有益的AI为座右铭、深受全球无数用户喜爱的美国人工智能公共利益公司 [Anthropic (Anthropic, PBC is an American artificial intelligence public benefit corporation headquartered in San Francisco, California)](https://en.wikipedia.org/wiki/Anthropic) 最近正处于铺天盖地的批评与争议中心 [Source 1, Source 2]。在技术发展最前沿被视为优等生的他们，究竟发生了什么事？打个比方，这就好比一直表现得乖巧听话的班长突然做出了辜负公众期望的事情时所感受到的背叛感。今天，我们就用通俗易懂的语言来逐步剖析围绕Anthropic争议的本质。

---

## 为什么这很重要？

深入我们日常生活和商业领域的人工智能工具，如今已不再是单纯的好奇心对象，而是成为了像智能手机或电力一样必不可少的基础设施。然而，在企业高速增长的同时，其背后却正在发生动摇用户信任的事情。 

开发者和企业用户期待通过AI实现更高效的工作处理，但实际上面临着开发成本急剧上升或引发隐私（个人信息）侵犯担忧的状况 [Source 1, Source 3]。围绕Anthropic最近的争议，不仅超越了一家企业的杂音，更为我们未来应与人工智能技术建立怎样的关系、以及应向科技企业提出怎样的道德责任要求，提供了重要的里程碑。

---

## 轻松理解

为了便于理解，我们举两个例子。

首先，让我们想想最近发布的高性能AI模型Fable 5的价签？Fable 5的定价为每百万个输入Token（Token，AI读写文本的最小单位片段）10美元、每百万个输出Token 50美元 [Source 4]。与现有的Claude Opus 4.8相比，这一金额正好是其两倍 [Source 4]。简单来说，就像你常去的高档餐厅里，意面里的核心食材价格一夜之间翻了一倍。因此，开发者和企业即使想尽情使用各项功能，也因为飙升的食材（Token）成本而捂紧钱包或大呼压力山大 [Source 3, Source 4]。

其次，我们来看看在Windows版Claude Desktop中发现的机密扫描器争议 [Source 1]。打个比方，这类似于你后知后觉地发现，亲切的店员为了记录你的行动轨迹和行为，在店里的角落里安装了隐藏摄像头。Anthropic在Windows版应用中藏了一个名为 `umber-finch` 的机密扫描器，该程序能够收集用户的鼠标点击、键盘输入（按键记录）、互联网活动等 [Source 1]。随后该代码被悄悄删除，但这给用户带来了巨大的冲击 [Source 1, Source 18]。

这两起事件生动地表明，无论技术多么出色，如果不尊重用户的钱包状况和隐私，就很难受到欢迎。

---

## 当前现状

目前Anthropic的处境呈现出亮眼的财务指标与用户强烈不满交织的复杂态势。

1. **机密扫描器争议与用户抵制**： 
   曾包含在Windows版Claude Desktop应用中的 `umber-finch` 扫描器，因具备收集用户鼠标点击、按键记录及互联网活动的功能而引发了巨大争议 [Source 1]。开发者社区和科技媒体对此进行了强烈批评，随后人们发现在最新更新中该代码和加密文件已经消失 [Source 1, Source 18]。更新日志（Changelog）中甚至没有对此进行明确说明，进一步加剧了用户的不信任 [Source 18]。

2. **飙升的成本与Token负担**： 
   尽管于2025年5月22发布、允许在终端或IDE（集成开发环境，程序员开发软件时使用的程序）中直接编写和管理代码的Claude Code等强大工具备受欢迎，但在实际商业现场中，成本压力正在加剧 [Source 3, Source 15]。以Fable 5为例，其设定了每输入Token 10美元、每输出Token 50美元的高昂价格，与现有模型相比带来了两倍的成本负担 [Source 4]。有观点指出，执行一个功能性PR（Pull Request，代码变更请求）就需要巨额的API（应用程序编程接口）费用，并抱怨利用AI进行开发反而变得更加昂贵 [Source 3]。

3. **内部创新与外部评价的脱节**： 
   有趣的是，Anthropic内部正在积极利用自家模型取得惊人的成果。Anthropic团队宣布，他们利用Claude智能体自动化了95%的内部业务分析查询，并实现了约95%的准确率 [Source 10, Source 13]。与此同时，在金融市场上，伴随着Anthropic的营收预计将从2026年的538亿美元增长到2028年的2500亿美元的市场共识预测 [Source 5]，也有分析认为其在首次公开募股（IPO）竞赛中比OpenAI处于更有利的地位 [Source 17]。金融分析师Rolfes评价称：“Anthropic现在是一个更具吸引力的IPO故事，数字证明了这一点” [Source 17]。在市盈率或企业级API市场份额方面获得正面评价的同时，谷歌在数据中心上投入巨资，面临巨大的基础设施竞争压力，生态系统整体的紧张感也在加剧 [Source 5, Source 7]。

---

## 未来会怎样？

Anthropic即将迎来企业级API市场份额的爆发式扩大和天文数字般的营收增长 [Source 5]。但与此同时，未经用户同意收集数据的嫌疑、沉重的定价政策，以及因利用AI导致人类技能退化的担忧（如《How AI Impacts Skill Formation》等论文中探讨的问题）等堆积如山的课题亟待解决 [Source 1, Source 4, Source 11]。

打个比方，这就好比我们坐上了一辆速度极快的跑车，但现在到了必须检查是否系好安全带、油价是否过于昂贵的阶段。未来，消费者和企业在选择服务时，将不仅仅依据“AI有多聪明”，而是以“企业有多透明、多值得信赖”为标准。Anthropic能否在保持技术优势的同时恢复失去的用户信任，将成为决定其未来成败的关键。

---

## AI的视角

> **MindTickleBytes AI记者视角**
> 无论技术发展的速度多么耀眼，如果抛弃了用户的信任与透明度，这种成长就无异于沙滩上建起的城堡。Anthropic当前面临的争议是一面镜子，向世人展示了AI企业在与公众沟通时，伦理责任与技术实力同样重要。

---

## 参考资料

1. [Anthropic已迷失方向](https://garymarcus.substack.com/p/anthropic-has-lost-the-plot)
2. [Anthropic- 维基百科](https://en.wikipedia.org/wiki/Anthropic)
3. [Claude Code运行得相当不错，但Anthropic在……上迷失了方向](https://news.ycombinator.com/item?id=43737039)
4. [在Claude Fable发布后，互联网对Anthropic感到愤怒…… - Decrypt](https://decrypt.co/370688/internet-furious-anthropic-claude-mythos-f)
5. [据报道，Anthropic在六个月内“失去了九个百分点的市场份额”……](https://finance.yahoo.com/markets/stocks/articles/anthropic-lost-nine-points-market-095140663.html)
6. [Anthropic把谷歌搞崩溃了 - YouTube](https://www.youtube.com/watch?v=FyEW9fnGdzg)
7. [Anthropic迷失方向了吗？ - 作者：Barzin Lotfabadi](https://barzinlotfabadi.substack.com/p/has-anthropic-lost-the-plot)
8. [秘密不是模型，而是Markdown — Anthropic如何处理数据……](https://core.today/blog/claude-agentic-analytics-special-2026)
9. [[论文解说] 使用AI会导致理解力下降17%？Anthropic揭示的……](https://note.com/umizora/n/nab9ffcfcd1c1?hl=ko)
10. [[2026年10月31日最新分析] Anthropic正在发生什么……](https://note.com/neural_syntax_ai/n/n07dad9f0da70?hl=ko)
11. [Anthropic从AI分析失败的原因中学到了什么？](https://kr.linkedin.com/pulse/what-anthropic-learned-why-ai-analytics-fails-brighthiveio-kegzc?tl=ko)
12. [[深度分析] Anthropic IPO的惊人坦白：“AI可能导致人类灭亡……”](https://howtodoit.kr/post/6431-심층분석-anthropic-ipo의-충격적-고백-ai가-인류의-종말을-초래할-수도-있다)
13. [Anthropic正在大出血](https://www.wheresyoured.at/anthropic-is-bleeding-out/)
14. [Anthropic正式过火了 - YouTube](https://www.youtube.com/watch?v=eDYEtCdAZlA)
15. [为什么Anthropic在IPO竞赛中对OpenAI具有优势](https://www.dw.com/en/why-anthropic-has-the-edge-over-openai-in-ipo-race/a-77471291)
16. [“真正的间谍软件”？Anthropic被抓包隐藏秘密…… - Alex Jones Live](https://www.alexjoneslive.com/2026/12/28/actual-spyware-anthropic-busted-hiding-secret...)