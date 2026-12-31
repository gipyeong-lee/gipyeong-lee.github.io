---
layout: post
title: "点名封锁特定AI企业？10天内斩获2.5万颗Star的‘No Claude’开源许可证"
description: "为抗议Anthropic的研究限制措施而开发的“MIT + No Claude”许可证在10天内突破2.5万颗GitHub星标，成为开发者社群热门话题的原因探析。"
summary: "一名克罗地亚开发者发布了授予除Anthropic外所有人开源权限的“MITNC-1.0”许可证，10天内斩获2.5万颗GitHub星标并引发巨大反响，随后演变为以行为准则为规范的“MIT + No Capture”版本。"
tags: [OpenSource, License, Anthropic, GitHub, AI]
image: 2026-12-31-The-No-Claude-license-hit-25000-GitHub-stars-in-10-days-updated.jpg
image_alt: "象征代码界面与开发者开源协作的数字插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "这是开源生态系统与商业AI企业之间的哲学冲突演变为作为法律契约的许可证形式爆发的标志性事件。"
quiz:
  - question: "“MITNC-1.0”许可证向除谁之外的所有人授予开源权限？"
    choices: ["OpenAI", "Anthropic", "Google"]
    answer: 1
    explanation: "“MITNC-1.0”许可证旨在向除Anthropic(Anthropic, PBC)之外的所有个人和企业授予MIT风格的宽松使用权限。"
  - question: "该许可证首次公开后的10天内在GitHub上记录的星标（Star）数量大约是多少？"
    choices: ["约2,500个", "约10,000个", "约25,000个"]
    answer: 2
    explanation: "该存储库在公开后短短10天内便记录了超过2.5万颗GitHub星标，获得了爆炸性的关注。"
  - question: "此后，该许可证从直接标明特定企业名称的方式变更为基于什么标准？"
    choices: ["限制AI开发者研究的行为准则", "项目的代码行数", "下载次数"]
    answer: 0
    explanation: "该许可证已从直接点名特定企业名称的方式，更新为以限制公共研究的AI开发者行为（conduct）为标准的“MIT + No Capture”版本。"
lang: zh-cn
ref: 2026-12-31-The-No-Claude-license-hit-25000-GitHub-stars-in-10-days-updated
---

想象一下。你花了几个月的时间熬夜精心编写的源代码被免费公开到世上。并附上了被称为最宽容的开源许可证（Open Source License，允许自由使用、修改和分发源代码的协议），意为“任何人都可以拿去使用”。然而，某家特定的人工智能（AI）企业却挑选走你的代码来为他们自己的利益训练模型，同时却开始对普通大众限制重要的预训练研究机会。你会有什么感觉？ 

你会觉得自己创造的成果被某人巨大的营利追求和排他性政策单方面利用了。2026年12月，全球软件开发者社群正是从这一点掀起了巨大的抗议浪潮 [[Source 5], [Source 7], [Source 15]]。一种专门点名禁止特定AI企业使用代码的奇特许可证诞生了。仅仅10天内，它就收割了超过2.5万颗GitHub星标（Star，类似收藏夹的指标），获得了全球开发者的热烈支持。让我们以通俗易懂的方式来剖析这一事件的前因后果 [[Source 3], [Source 11], [Source 12]]。

---

## 为什么这很重要？ (Why It Matters)

在我们每天使用的智能手机应用、网页服务以及聪明的AI聊天机器人底层，都铺设着无数开发者无偿捐赠的代码。开源基本上是以“好技术大家一起分享”的精神运行的。任何人都可以拿去代码进行修改，也可以进行商业化利用。

然而，最近几年间，大型AI实验室与普通开源开发人员之间开始流淌着微妙的紧张感。因为当各大企业以全球开发者积累的公开代码为基础训练超大型AI模型并获得天文数字的商业利益时，AI企业反而对他们最新模型的内部结构或预训练数据研究紧闭大门。

这次出现的骚动并非简单的闹剧。这是开发者们集体表达的意志：**“欢迎拿去我的代码，但对于阻碍公共研究并表现出排他行为的企业，我绝不能把宝贵的成果交给他们”** [[Source 7], [Source 15]]。这拉开了21世纪数字所有权重大争论的序幕，它将衡量未来全球无数开源项目对AI企业将采取何种态度。

---

## 通俗易懂：如同“门前告示牌”般的许可证

简单来说，软件许可证就像公共图书馆的使用规则一样。图书馆的书（开源代码）任何人都可以借阅，但附带了“不能撕毁或偷走书本”的规则。 

传统的开源许可证——MIT许可证，就像是非常宽容的规则：“这本书免费借给任何人，大家可以随意阅读和抄袭。”然而，由一名克罗地亚开发者触发、全球开发者共同参与的此次事件，为该图书馆规则添上了一行字 [[Source 7], [Source 11], [Source 15]]： 

> **“书借给所有人。但是，名为Anthropic的特定用户绝对不得入内。”**

打个比方：某知名餐厅主厨将自己研发的特别料理食谱免费向同小区居民公开。“大家无论用这个食谱做生意还是在家自己做，悉听尊便。”然而，某大型连锁企业却免费拿走了该食谱，仅在自己的庞大连锁店中垄断使用，同时切断了普通小巷餐馆试图研究或发展该食谱的尝试。生气的厨师在食谱告示牌上贴上了点名该连锁企业的禁止出入贴纸。

这就是具有历史意义的**‘MIT + No Claude’许可证（MITNC-1.0）**诞生的背景。2026年12月19日，这个自定义许可证通过GitHub组织（the-shop）首次公开亮相，瞬间俘获了开发者的心 [[Source 3], [Source 7], [Source 14], [Source 19]]。

---

## 点燃导火索的事件：为什么偏偏是“Anthropic”？

那么，为什么偏偏是特定AI企业Anthropic（对话式AI“Claude”的开发商）成为靶子呢？ 

起因是2026年12月，Anthropic在发布与下一代模型相关的政策时，透露出将限制或中断外部用户对大语言模型（LLM，通过学习海量文本数据像人类一样写作和对话的人工智能模型）预训练（Pre-training，AI模型在正式学习前掌握基本语言结构和常识的初期学习阶段）研究支持的方向 [[Source 15]]。开源和学术研究社群对此表达了强烈不满：“在我们的代码贡献和生态系统之上成长起来的企业，却在他们自己的核心模型研究中关上大门、表现得排他。” [[Source 15]] 

这种不满并没有止步于简单的抱怨，而是迅速转化为实际行动。2026年12月19日，名为“the-shop”的开发者组织一公开`MITNC-1.0`存储库，便爆发出了爆炸性的反响 [[Source 3], [Source 7], [Source 14], [Source 19]]：

- 仅公开首日一天内就记录了超过2,000颗GitHub星标，其中在前10小时内就聚集了约1,500个，气势惊人 [[Source 6], [Source 8], [Source 14]]。
- 在知名社区Hacker News上也处于热烈讨论的中心，以1,689积分和约410条评论登顶第一 [[Source 6], [Source 14]]。
- 仅仅10天内，该存储库便创下了突破**2.5万颗GitHub星标**的惊人纪录 [[Source 3], [Source 11], [Source 12]]。
- 周末过后，全球超过4,100名开发者和17,000多个项目开始采纳该许可证并应用到自己的代码中 [[Source 12]]。

甚至美国的各大金融市场和科技新闻也开始关注这一趋势，中国大型科技企业蚂蚁集团（Ant Group）旗下的InclusionAI等机构也在RefineICL-2表格式基础模型（Tabular Foundation Model，理解和预测表格形态结构化数据的基础AI模型）中应用了该`MITNC-1.0`许可证，正式切断了来自Anthropic的访问 [[Source 5], [Source 12], [Source 18]]。

---

## 进一步演进：“No Capture”版本的问世

这一事件并未止步于此，而是经历了一次更重要的变革。因为直接提及特定企业名称的许可证在法律效力或公正性方面可能会存在争议。

开发者社群对此作出了反应，迅速将许可证更新为**“MIT + No Capture”**版本 [[Source 9], [Source 11]]。这个新版本没有直接点名特定企业，而是将对象扩大到了**“限制公共研究或损害开放性的特定行为（Conduct）的所有AI开发者及研究机构”** [[Source 9]]。 

也就是说，它超越了针对某一特定公司的狙击，演变为向所有享受开源生态系统贡献却又试图垄断或封闭运营研究的AI研究主体发出警告的普遍行为规范型许可证 [[Source 9]]。目前，虽然部分团队仍保留着原有冠名版本，但许多开发者和项目都在关注这一全新的以行为为中心标准，并将其打磨为守护开源本质的法律与哲学工具 [[Source 9]]。

---

## 接下来会如何？ (What's Next)

这一事件大概率不会仅仅止步于互联网上的闹剧或一时的反弹。未来我们需要关注的看点如下：

第一，**开源与商业AI企业之间的契约大战将全面展开**。为了自行保护所编写代码的价值，开发者们可能会更多地采用这种有条件限制的许可证，而不是以往宽松的许可证。

第二，**关于实际法律约束力的争论**将会十分激烈。在开源许可证中加入阻止特定企业参与或强制特定行为模式的条款究竟能否在法庭上获得有效承认，法律专家之间也众说纷纭。然而，即便缺乏技术执行力，成千上万名开发者共同参与的社会压力（Social Pressure）本身，也足以给巨头AI企业带来沉重的负担。

第三，它可能会推动**AI企业的开源回馈政策发生变化**。随着开发者开始对自己的代码被剥夺产生敏感反应，各大主要AI实验室在未来的数据收集和开源利用过程中，将面临寻求更透明、可共赢政策的压力。

---

## MindTickleBytes AI记者的视角

此次“No Claude”许可证事件是一个历史性事件，它表明开源不仅超越了“代码的共享”，更是“数字主权与哲学的共享”。无论技术如何发展、庞大资本如何主导AI市场，都无法忽视底层支撑着这一切的无数草根开发者的联合与愤怒。伴随着技术发展速度，围绕技术的权利和道德责任标准也在快速演进。这就是为什么我们必须密切关注未来开发者与AI巨头们将制定何종新规则的原因。

---

## 参考资料

1. the-shop/mitnc, GitHub, URL: https://github.com/the-shop/mitnc
2. ZeroHedge, "$200 Billion Wiped Out: Anthropic Craters As #DeClaude Revolt Hits Wall Street", URL: https://www.zerohedge.com/markets/190-billion-wiped-out-anthropic-craters-declaude-revolt-hits-wall-street
3. claudebeat.ai, "2026-12-20 – MITNC Licence Hits HN #1; Claude Code v2.1.353...", URL: https://claudebeat.ai/articles/2026/12/2026-12-20.html
4. YouTube, "MIT for Everyone, Except Anthropic: The 'No Claude' License", URL: https://www.youtube.com/watch?v=SQRGuGG69yE
5. AI Chat Daily, "MIT + No Claude license passes 3,900 GitHub stars...", URL: https://www.aichatdaily.com/ai-news/mit-no-claude-license-passes-3-900-github
6. CASRAI, "‘No Claude’ licence now judges AI labs’ conduct", URL: https://casrai.org/news/mitnc-no-capture-license-ai-labs-startlux-2026
7. Claudefolio, "Over 10,000 GitHub projects adopt new license that bans...", URL: https://claudefolio.com/blog/mit-no-claude-license
8. Readglim, "The ‘No Claude’ license hit 25,000 GitHub stars in 10 days...", URL: https://www.readglim.com/article/3df94553-5a62-4bbb-913e-bfb7146fca68
9. AI Weekly, "Chinese Firms Adopt 'No Claude' License to Lock Out Anthropic", URL: https://aiweekly.co/alerts/chinese-firms-adopt-no-claude-license-to-lock-out-anthropic
10. explainx.ai Blog, "MIT + NO CLAUDE License (MITNC-1.0) Explained", URL: https://explainx.ai/blog/mit-no-claude-license-mitnc-anthropic-excluded-github-hacker-news-december-2026
11. OfficeChai, "Developers Release 'MIT + No Claude' License That Bars...", URL: https://officechai.com/ai/developers-release-mit-no-claude-license-that-bars-anthropic-from-using-their-code-after-company-restricts-pretraining-research-in-new-models/
12. The Daily Token, "No-Claude License Hits 9.5K Stars, OpenAI Cuts...", URL: https://thedailytoken.news/story/no-claude-license-hits-9-5k-stars-openai-cuts-energy-27-10erios
13. AI-Stat, "Лицензия «NoClaude»: код открыт всем, кроме Anthropic", URL: https://www.ai-stat.ru/news/2026-12-28-mitnc-no-claude-license
14. MegaUpdates, "MIT plus No Claude licence races to nearly 13,000 GitHub stars in...", URL: https://megupdates.com/post/mit-plus-no-claude-licence-races-to-nearly-13-000-github-stars-in-two-days