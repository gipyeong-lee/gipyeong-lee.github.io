---
layout: post
title: "与AI的秘密对话真的会消失吗？Anthropic数据保留政策引发的争议"
description: "深入浅出地为您解析，随着热门AI助手Claude在所有套餐中强制引入30天数据保留规定，引发企业强烈反对及政策调整的整个过程。"
summary: "Anthropic在Claude的所有套餐中强制推行30天数据保留规定后引发了企业抗议，对此，Anthropic推出了云端存储及零数据保留（ZDR）测试版等补救措施。"
tags: [AI, Claude, Anthropic, DataRetention, TechNews]
image: 2026-12-24-Anthropic-makes-data-retention-mandatory-on-all-Claude-plans.jpg
image_alt: "坐在电脑屏幕前陷入沉思的用户形象"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "在提升AI性能的数据收集与隐私保护之间寻找平衡点，是AI时代的永恒课题。"
quiz:
  - question: "Anthropic新引入的覆盖模型（covered models）相关数据保留期限默认是几天？"
    choices: ["7天", "30天", "1年"]
    answer: 1
    explanation: "Anthropic针对覆盖模型实施了30天的数据保留要求。"
  - question: "在企业客户强烈反对后，Anthropic公布的替代方案之一是什么？"
    choices: ["全面废除数据保留", "允许在自有云端存储30天保留日志", "永久保存所有对话"]
    answer: 1
    explanation: "计划允许企业客户将强制性的30天保留日志存储在他们自己的云端，而不是Anthropic服务器上。"
  - question: "关于将对话数据用于AI训练等用途，用户可以做出什么选择？"
    choices: ["设置选择退出（opt-out）拒绝", "仅可注销服务", "无选择权"]
    answer: 0
    explanation: "如果用户不希望在“帮助改进Claude（Help improve Claude）”等功能中利用其数据，可以选择退出（opt-out）。"
lang: zh-cn
ref: 2026-12-24-Anthropic-makes-data-retention-mandatory-on-all-Claude-plans
---

想象一下。一天早晨，你在上班途中打开智能手机，将带有公司安全保密的机密文件或敏感的个人日程向AI助手倾诉，并请它帮你整理。你抱着“这些内容绝对不会被存储或留在其他地方”的信任说出了这些话。然而，如果大型人工智能（AI）服务突然宣布：“为了增强安全性或变得更聪明，我们将无条件地在服务器上保留您与我们的对话一段时间”，你会有什么感受？ 

最近，开发对话式人工智能Claude的Anthropic对所有套餐的数据保留政策进行了修改，在全球科技界引发了轩然大波 [[Source 1], [Source 4], [Source 14]]。AI飞速发展背后隐藏的“数据保留与隐私”的冲突，究竟发生了什么，让我们一探究竟。

---

## 为什么这很重要？

我们日常使用的大型语言模型（Large Language Model, LLM，即理解和生成人类语言的人工智能结构）并不是凭空变得像魔法一样聪明的 [[Source 3]]。无数人收发的实际对话和反馈数据，是AI学习什么回答才有用且准确的核心养分 [[Source 3]]。 

但对企业、开发者以及要求严格安全保障的公共机构或金融界而言，情况则截然不同。因为只要输入到AI中的企业机密、客户信息或个人隐私在外部服务器上保留30天甚至5年，本身就会带来巨大的安全风险 [[Source 4], [Source 13], [Source 17]]。 

Anthropic此次的政策变更并非简单的服务条款修订。这是一场**“为了让AI更聪明而试图收集对话的AI企业”**与**“想要守护安全与隐私的用户及企业”**之间激烈拉锯战的爆发 [[Source 3], [Source 14]]。特别是技术合作伙伴们纷纷立即暂停合作等，给整个商业生态系统带来了巨大的冲击 [[Source 4]]。

---

## 轻松理解：AI的“记忆装置”与“保密承诺”

打个比方，这次事件就像是**把秘密咨询交给了一位著名的名侦探，结果侦探事务所突然更改了规则：“为了提高服务质量，我们将在笔记本上记录并保留咨询内容至少30天”**一样 [[Source 4]]。

对委托人而言，难免会感到不安：“为什么我的秘密咨询记录会留在事务所的笔记本上？万一被黑客攻击了怎么办？”相反，站在侦探（Anthropic）的角度，则主张：“只有复盘和研究咨询案例，下一次才能给出更准确、更明智的建议” [[Source 3]]。

事实上，Anthropic在所有覆盖模型（covered models，即公司应用数据保留规则的目标模型）范围内都落实了30天的数据保留要求 [[Source 1], [Source 4]]。甚至这一规定还暂时覆盖了此前承诺严格安全的零数据保留（Zero Data Retention，ZDR，即完全不存储用户数据的协议），从而扩大了波及范围 [[Source 4]]。在调用Claude Opus等最新高性能模型的API服务时，也同样适用这一30天数据保留要求 [[Source 5]]。

当然，如果用户不采取任何行动，由于与“帮助改进Claude（Help improve Claude）”功能相关联，对话保存期限甚至可能延长至最长1826天（约5年），这也存在默认设置上的变化 [[Source 13], [Source 17]]。用户不得不赶在截止日期前通过选择退出（opt-out，拒绝数据收集设置）来避开这一繁琐程序 [[Source 15], [Source 18]]。

---

## 当前状况：强烈反对与灵活妥协方案的出现

企业客户和合作伙伴的反应非常冷酷。企业纷纷对泄露安全的担忧表示抗议，甚至出现了合作伙伴企业暂停服务的事态 [[Source 4]]。 

面对一线的强烈呼声，Anthropic也迅速采取了行动 [[Source 14]]。接纳了大规模反馈的公司公布了一系列政策调整 [[Source 14]]：

1. **允许在自有云端存储日志**：计划变更方式，让商业客户能够将强制性的30天保留日志安全地存储在**客户自己的云端（own cloud）**，而不是Anthropic的服务器上 [[Source 8]].
2. **开放零数据保留测试版**：为利用Claude开发应用程序的开发商和企业，推出了可在最优秀模型中提供零数据保留（ZDR）功能的公开测试版服务 [[Source 7]].

可以认为，这些举措在没有放弃为了提升AI性能而收集数据必要性的同时，也是迎合企业客户敏感安全需求的巧妙妥协点。

---

## 未来会怎样？

人工智能生态系统未来将朝着同时抓住“便利与性能”以及“隐私与安全”这两只兔子的方向演进。 

用户不仅要求AI变得聪明，还要求拥有能够细致控制**“我的对话被保存在哪里，被用来进行谁的训练”**的权利。正如Anthropic扩大企业级云端自主存储选项或零数据保留测试版一样 [[Source 7], [Source 8]]，未来在选择AI服务时，安全透明度有望成为核心竞争力。 

---

## MindTickleBytes的AI记者视角

人工智能要完美理解人类的语言和情感，需要更多真实世界的交互数据 [[Source 3]]。但如果在这一过程中个人隐私和企业机密受到威胁，那么无论多么优秀的AI也必然会失去信任。Anthropic此次的30天保留强制化风波及迅速的政策完善，正是AI产业在“技术野心”与“社会信任”之间进行着多么惊险的走钢丝表演的最生动剖面 [[Source 4], [Source 8], [Source 14]]。

---

## 参考资料

1. [Anthropic将所有Claude套餐的数据保留设为强制性](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models)
2. [套餐与定价 | Claude by Anthropic](https://claude.com/pricing)
3. [消费者条款与隐私政策更新 \ Anthropic](https://www.anthropic.com/news/updates-to-our-consumer-terms)
4. [Anthropic的30天数据保留规则及其对ZDR的影响](https://airisingtrends.com/anthropic-30-day-retention-zdr-enterprise/)
5. [Claude Opus 5.6 API定价与迁移说明 · OmniaKey](https://omniakey.com/claude-opus-5-6)
6. [Anthropic为Claude应用开发者开放零数据保留测试版...](https://news.nakoda.ai/article/anthropic-zero-data-retention-third-party-claude-apps-efs-beta)
7. [Anthropic将允许企业在...上保留30天日志 | spoonai](https://spoonai.me/posts/2026-08-21-anthropic-enterprise-data-retention-own-cloud-en)
8. [Claude by Anthropic | 解决问题的AI](https://claude.com/)
9. [Anthropic正在构建预测性... - 《美国展望》](https://prospect.org/2026/09/09/anthropic-artificial-intelligence-surveillance-system-monitor-activists/)
10. [如何完全免费使用Claude Code (2026) - Hypereal AI](https://hypereal.cloud/a/claude-code-free)
11. [Anthropic将Claude聊天记录的默认存储时间更改为5年](https://www.theregister.com/software/2025/08/28/anthropic-changing-default-storage-for-claude-chats-to-5-yrs/1092924)
12. [在受到...的抗议后，Anthropic修改了数据保留政策](https://www.cnbc.com/2026/09/01/anthropic-data-retention.html)
13. [Anthropic用户面临新选择——选择退出或共享您的数据用于AI训练...](https://techcrunch.com/2025/08/28/anthropic-users-face-a-new-choice-opt-out-or-share-your-data-for-ai-training/)
14. [Claude：Anthropic修改用户数据规则 - 《二十四小时报》](https://en.ilsole24ore.com/art/claude-anthropic-changes-user-data-rules-AHxSqLTC)
15. [Claude AI很快将开始在您的数据上进行训练——以下是如何在截止日期前选择退出...](https://www.tomsguide.com/ai/claude/claude-ai-will-start-training-on-your-data-soon-heres-how-to-opt-out-before-the-deadline)