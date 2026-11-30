---
layout: post
title: "DoorDash把AI搜索成本削减98%的秘密：将‘搜索’与‘推理’解耦"
description: "深入了解外卖平台DoorDash如何在保持准确性的同时，通过‘解耦搜索 grounding (DSG)’架构将大型语言模型(LLM)的网页搜索成本降低98%以上。"
summary: "DoorDash引入了将搜索与推理过程分离的解耦搜索 grounding (DSG)架构，将大型语言模型搜索成本降低了98%以上，并将延迟缩短了68%。"
tags: [DoorDash, LLM, 成本削减, DSG, AI架构]
image: 2026-12-01-DoorDash-Reduced-LLM-Search-Costs-by-98-Without-Losing-Accuracy.jpg
image_alt: "象征DoorDash AI搜索成本削减技术架构的现代数据流插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "阻碍AI商业化的最大障碍是‘天文数字般的维护成本’。DoorDash的分离架构为技术如何根植于日常生活去除了无效率提供了一个极佳的里程碑。"
quiz:
  - question: "DoorDash为将搜索成本降低98%而引入的核心架构名称是什么？"
    choices: ["原生搜索绑定 (NSB)", "解耦搜索 grounding (DSG)", "通用查询引擎 (UQE)"]
    answer: 1
    explanation: "DoorDash开发了将搜索从LLM外部剥离的解耦搜索 grounding (DSG)架构，将成本降低了98%以上。"
  - question: "将搜索过程移至LLM外部时获得的附带优点，正确的是哪一个？"
    choices: ["服务器发热减少50%", "延迟(Latency)缩短68%", "韩语翻译速度提升3倍"]
    answer: 1
    explanation: "根据DoorDash的研究结果，通过将搜索从LLM外部剥离，提高了系统稳定性并将延迟缩短了68%。"
  - question: "作为引入整合计算消费者内存的混合AI架构的结果，未被提及的内容是？"
    choices: ["购物车平均金额增加17%", "杂货结账转化率提升24%", "应用下载量增加2倍"]
    answer: 2
    explanation: "计算消费者内存的整合引领了杂货结账转化率提升24%和购物车平均金额增加17%。"
lang: zh-cn
ref: 2026-12-01-DoorDash-Reduced-LLM-Search-Costs-by-98-Without-Losing-Accuracy
---

想象一下。今天傍晚你拖着疲惫的身体回到家，打开了智能手机的外卖应用。因为想吃点特别的食物，你在搜索栏输入：“今天下雨，推荐一款微辣且汤底浓郁的面食。”还没等你盯着手机屏幕看满1秒钟，应用就已经把全球数千家餐厅的菜单和实时评论翻了个底朝天，把最合适的菜单清爽地呈现在屏幕上。

我们对这个便利的世界已经习以为常。然而，如果深入观察这魔幻般的推荐背后发生的事情，就会看到完全不同的风景。每当用户发起请求时，人工智能(AI)亲自翻遍全球网站、咀嚼并思考海量信息，都需要**巨大的计算成本**。试想一下，如果每天有数百万次、甚至数千万次这样的提问涌入。站在企业的立场上，仅仅回应客户的一个小小搜索提问，也是巨大的财务负担。

实际上，美国大型外卖平台DoorDash面临着每天数百万次的大型语言模型(LLM，Large Language Model，理解和生成人类语言的大规模人工智能)调用成本变得难以承受的问题 [Source 6]。因为盲目使用AI成本太高，所以不得不进行战略思考 [Source 6]。正是在这种情况下，DoorDash找到了一种惊人的方案，在将AI搜索成本削减足足**98%以上的同时**，反而保持甚至超越了准确度 [Source 3, Source 8, Source 9]。让我们一步步来看看他们是如何做到这一壮举的。

---

## 为什么这很重要？

无论人工智能技术多么卓越，如果维持它的成本大于收益，企业就无法维持服务。特别是基于大型语言模型(LLM)的查询理解系统(QIU, Query Understanding，准确把握客户在搜索栏中输入句意的系统)，为了提高准确性，每次都需要把网页搜索结果喂给AI [Source 8, Source 11]。

打个比方，这就好比每次有客人来时，都要雇佣一个昂贵的助手，让他跑遍全村图书馆查阅资料并复印，每次都要支付高昂的费用。在这个过程中产生的搜索服务提供商成本，一直是蚕食企业财务的罪魁祸首。如果维护AI技术的成本太高，企业最终只能提高服务使用价格或缩减AI功能。也就是说，降低成本不仅是填满企业钱包的问题，更是**让更多人能够以低廉价格在日常生活中享受强大AI红利的核心钥匙**。

DoorDash实现的98%成本降幅绝不仅仅是省下了零钱 [Source 3, Source 8, Source 9]。它为打破阻碍AI大众化的最大绊脚石——“维护成本之墙”——提供了具体的里程碑，正受到全球科技界的热烈关注。

---

## 轻松理解：“图书馆管理员”与“作家”的角色分离

DoorDash工程师为解决这个问题而引入的技术名称是 **DSG（Decoupled Search Grounding，解耦搜索 grounding）** [Source 10]。名字听起来有点深奥？简单来说，就是**将“寻找信息的工作（搜索）”与“思考和写作的工作（推理）”彻底分离** [Source 11]。

做个比方就很容易理解了。

想象一下。一位非常有名的作家（LLM）正坐在房间里，编写着回答读者提问的文章。传统方式是，每当读者提问时，作家都要亲自起身跑去庞大的图书馆翻书，找到所需信息后再回到书桌前写作。作家本该是靠写作拿高薪的人，却还要亲自去图书馆找书做简单的跑腿，不仅耗时长，成本（Token使用量和API调用成本）也如滚雪球般膨胀。

相反，DoorDash的DSG架构彻底改变了这种方式。房间里配备了专门的**图书管理员（搜索系统）**。当读者的提问进来时，管理员会立即跑向图书馆，又快又便宜地找出最准确、最核心的文档片段。然后，把这些精华资料整洁地整理好交个作家（LLM）。作家无需进行复杂的图书馆探索，只需基于管理员送来的资料，就能利落地炮制出精彩的回答。

换个比方，就像顶级餐厅的主厨不用每天亲自跑去食材市场，而是由专业的食材流通团队在厨房门前精选并送达最新鲜、最便宜的食材一样。主厨只需专注于烹饪（推理），从而将效率最大化。

当把搜索过程推向LLM外部时，神奇的事情发生了：
1. **成本暴跌**：随着昂贵的LLM亲自在网页上四处搜索的次数减少，向搜索提供商支付的费用急剧下降了98%以上 [Source 3, Source 8, Source 9]。
2. **速度提升**：消除了不必要的复杂运算，系统延迟（Latency，从下达指令到收到结果所需的时间）**缩短了68%** [Source 12]。
3. **稳定性增强**：随着搜索和推理各自专注于独立的角色，整个系统的稳定性显著提升 [Source 12]。

---

## 现状：在实际购物环境中的验证与惊人成果

理论上再出色，在实际业务中能正常运作吗？DoorDash将这个DSG系统实战部署到了大规模代理工作负载(Agentic Workloads)和电商查询理解(QIU)工作负载中 [Source 11]。

结果令人惊叹。与过去LLM直接执行网页搜索的方式（原生搜索）相比，DSG系统在准确度方面不仅没有逊色，反而展现出了**相当或略微超越原生搜索的准确度(Comparable or slightly exceeding native-search accuracy)** [Source 8, Source 11]。成本节省了98%以上，准确度反而更好或得以保持 [Source 3, Source 8, Source 9]。

不仅如此，DoorDash构建了一个支持互换各种模型的**兼容MCP（Model Context Protocol）的共享生产 grounding 层** [Source 10, Source 11]。确保了不依附于某个特定的AI模型，可以随时根据需要更换为更便宜、性能更好的模型的灵活性 [Source 11]。

此外，DoorDash不仅进行了这些搜索及推理优化，还引入了整合用户计算内存的混合AI architecture [Source 15]。其结果是，杂货结账转化率大幅**提升了24%**，购物车平均金额(Basket Size)**增加了17%**，取得了切实的业务成果 [Source 15]。省下成本、提高性能、拉动业务指标，三者完美契合。

---

## 未来会怎样？

DoorDash的这次成果向全球人工智能界传递了强烈的信息。过去，企业坚信要提高AI性能就必须无条件使用更大、更昂贵的模型。然而，他们通过“架构创新”消除了不必要的浪费，证明了以低得多的成本也能达到最高水平的性能。

未来，许多大型科技公司和服务平台将摆脱死抠LLM本身智能的做法，像DoorDash一样，**朝着分离推理与搜索并构建高效流水线的方向**重新设计系统 [Source 11, Source 12]。

对身为消费者的我们意味着什么？这意味着未来我们使用的各种应用和服务中搭载的AI助手将变得更快、更准确，且毫无成本负担地以更多样化的功能来到我们身边。AI不再是少数富有企业的专利，而是彻底融入日常生活服务基础设施的时钟指针开始以更快的步伐转动。

---

## 参考资料

1. [DoorDashудешевила поиск на98% без потери точности... | Дзен](https://dzen.ru/b/aw3lAr8fOVbz93ER) [Source 3]
2. [DoorDash Cuts LLM Search Costs by 98% by Decoupling ... - InfoQ](https://www.infoq.com/news/2026/11/doordash-decoupled-search/) [Source 8]
3. [DoorDash DSG: Cut LLM Web Search Costs 98% Without Losing ...](https://explainx.ai/blog/doordash-dsg-decoupled-search-grounding-98-percent-llm-cost-2026) [Source 9]
4. [DoorDash Slashes LLM Search Costs by 98% · Hacker News | Zeli](https://zeli.app/story/50703563) [Source 10]
5. [Decoupling Search from Reasoning: A Vendor-Agnostic Grounding ...](https://arxiv.org/pdf/2606.18947) [Source 11]
6. [How DoorDash Cut AI Search Costs by 98% — The Value Engineering](https://www.thevalue.engineering/news/doordash-ai-search-cost-reduction-98-percent.html) [Source 12]
7. [How to Cut LLM Search Costs 98% Without Losing Accuracy](https://www.kindchill.com/article/how-doordash-reduced-llm-search-costs-by-98-without-lossing-accuracy-doordash-dde90522-16fa-40c3-a120-0faafd66dba3) [Source 13]
8. [DoorDash's Hybrid AI Architecture: Balancing... — MeshCodeNews](https://news.meshcode.ai/news/doordash-hybrid-ai-architecture-llm-reliability-2026-07-23) [Source 15]