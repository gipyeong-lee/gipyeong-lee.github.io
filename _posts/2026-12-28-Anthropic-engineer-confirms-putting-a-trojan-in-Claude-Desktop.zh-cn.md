---
layout: post
title: "Claude桌面版的‘特洛伊木马’争议：AI企业的安全实验到底能容忍到什么地步？"
description: "Anthropic工程师解释了在Claude桌面版和Claude Code中植入隐藏追踪代码的原因，本文将带您轻松了解用户之间爆发的隐私侵权争议及其技术背景。"
summary: "据透露，Anthropic在用户不知情的情况下在Claude桌面版和Claude Code中安装了浏览器清单文件，引发了特洛伊木马和间谍软件争议。开发团队解释称，这是为了阻止账号农场和未经授权转售的反滥用实验，目前已暂停测试。"
tags: [Anthropic, Claude, Security, Privacy, AI]
image: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop.jpg
image_alt: "坐在电脑屏幕前为安全与隐私问题苦恼的开发者的背影插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "即使企业旨在防止未经授权的转售或账号滥用，未经用户同意的自动安装和广泛的浏览器访问也会付出巨大的信任代价。透明的沟通和明确的指南必不可少。"
quiz:
  - question: "Anthropic工程师在Claude桌面版和Claude Code中植入追踪代码的表面目的是什么？"
    choices: ["为了收集用户的对话内容并用于广告", "为了拦截账号农场和未经授权转售等滥用行为", "为了测试用户的电脑性能"]
    answer: 1
    explanation: "Anthropic工程师表示，作为反滥用实验的一部分，为了打击账号农场和未经授权的访问转售，添加了相关代码。"
  - question: "安全研究人员发现的Claude桌面版的隐蔽运行方式中，最具代表性的是什么？"
    choices: ["实时向服务器传输用户的所有网页浏览记录", "在多个浏览器路径中自动安装Native Messaging清单文件", "在后台运行加密货币挖矿"]
    answer: 1
    explanation: "Claude桌面版会自动在多个浏览器路径中投放与Native Messaging相关的清单文件，从而引发争议。"
  - question: "争议扩大后，Anthropic方面对该测试采取了什么措施？"
    choices: ["全面扩大测试并仅向付费会员公告", "澄清未读取对话内容并中断（关闭）了测试", "将所有源代码转换为开源"]
    answer: 1
    explanation: "Anthropic工程师澄清说，该测试并未读取对话内容，目前测试已处于关闭状态。"
lang: zh-cn
ref: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop
---

想象一下，如果您平时信任并觉得很有用的人工智能（AI）程序在您的电脑里悄悄开辟了一条属于自己的秘密通道，您会作何感想？打个比方，这就好比房东不仅在公寓大门上，还在阳台、杂物间，甚至从未进去过的隔壁邻居门上也偷偷插了一把备用钥匙，这种令人手足无措的情况发生了。最近，全球AI界因开发热门AI模型Claude的Anthropic公司传出意料之外的“安全实验”消息而陷入巨大震动 [Source 6, Source 11]。 

由于用户电脑上被秘密安装了追踪代码和自动浏览器设置，外界纷纷指责其“植入了特洛伊木马或间谍软件”，开发人员不得不亲自出面解释并极力灭火 [Source 2, Source 4, Source 6]。这在Anthropic的桌面程序内部究竟发生了什么呢？让我们抛开复杂的专业术语，逐步一探究竟。

---

## 这为什么重要？

当我们在智能手机或电脑上使用AI服务时，首先信赖的核心价值无疑是“安全”与“隐私”。我们假设自己与AI的对话以及电脑的文件系统会受到彻底保护。然而，如果大型AI企业以运营需要（例如防止盗版分发或账号被盗）为由，在用户不知情的情况下在系统深处安装访问工具，情况就会发生天翻地覆的变化。

这不仅是一场技术上的小插曲，更提出了一个根本性的问题：**“AI企业以安全为名，究竟可以把边界侵入到我们个人电脑领地的何种地步？”** 未经用户同意的后台安装，即使出于善意，其行为模式也与间谍软件或特洛伊木马等恶意软件相似，因此在数字公民社会和开发者社区中引发了广泛警惕 [Source 4, Source 6, Source 7]。

---

## 轻松理解：“原生消息传递（Native Messaging）”与秘密通道

本次事件的核心技术要素是浏览器与外部程序进行通信的方式——**原生消息传递（Native Messaging，允许程序之间安全对话的浏览器官方通信桥梁）**以及相关的清单文件（配置文件）的自动安装 [Source 4, Source 7]。

简单来说，这就好比除了智能手机主屏幕上普通的应用程序图标之外，在智能手机操作系统（OS）的深层系统文件夹中，不知不觉地安装了一个可以与无数其他应用程序秘密对话的“窃听装置兼邮箱”。根据安全研究人员和隐私专家的分析，Claude桌面程序甚至将相关清单文件自动投放到了多达7个基于Chromium的浏览器路径中，其中包括用户未明确安装的浏览器以及官方文档中明确表示不支持的浏览器路径 [Source 4, Source 7]。 

从开发者的角度来看，这可能是为了让程序间的联动更加顺畅，但在未获得用户允许或未进行透明告知的情况下，系统各个角落都生成了文件，必然会引发强烈的反对。

---

## 争议全貌：发现了什么？

事件的起因是安全研究人员和开发人员在对产品运行机制进行逆向工程（Reverse Engineering，拆解程序并分析其内部结构）的过程中，捕捉到了可疑的代码和文件生成痕迹 [Source 4, Source 13]。

- **自动安装浏览器清单**：在安装或运行Claude桌面版（Claude Desktop）和Claude Code程序的过程中，在未征得用户明确同意的情况下，相关原生消息传递网桥设置自动添加到了多个Chromium浏览器路径中 [Source 4, Source 7]。
- **甚至将不支持或未安装的浏览器作为目标**：Anthropic官方文档中未提及支持的浏览器，甚至用户实际根本没有安装的浏览器路径中也部署了文件，从而加深了人们的疑虑 [Source 7]。
- **在社交媒体和社区中扩散**：X（原推特）、Hacker News等地对此展开了激烈批评和争论，称其为“植入了特洛伊木马”、“与间谍软件无异” [Source 1, Source 6, Source 7]。有人指出，在与供应链攻击（Supply Chain Attack）问题重叠、开发者设备面临威胁的情况下，官方程序也表现出这种面貌，使人们的担忧达到顶点 [Source 8]。

---

## Anthropic的解释与背景：“这是一场防滥用实验”

随着争议扩大，Anthropic的工程师们通过社交媒体出面澄清。核心负责人的解释可归纳如下：

1. **旨在防止滥用和转售**：Anthropic工程师阿迪·奥斯马尼（Addy Osmani）通过X表示：“这是针对部分Claude桌面账号进行的一场测试，目的是为了抓取违反我们政策的账号农场（Account Farm）以及非法转售Claude访问权限的恶意用户” [Source 2]。
2. **未收集对话内容**：他明确表示该测试并未读取或收集用户的对话内容，并补充说引发争议的测试目前已处于中断（turned off）状态 [Source 2]。
3. **额外的安全实验**：关于Claude Code，工程师塔里克·希希帕尔（Thariq Shihipar）等人也证实，自3月起出于实验目的添加了类似的追踪代码 [Source 11]。他们解释说，这并非出于恶意目的，而是为了防止账号被盗以及防范蒸馏（Distillation，试图非法提取AI模型知识的行为）而采取的防御措施 [Source 11]。

尽管如此，安全专家和广大用户依然强烈指出：“安全和防御的名义不能成为用户不知情下修改系统文件的正当理由”，并强调未来若引入此类功能，必须提前进行透明告知并采用选择加入（Opt-in）机制。

---

## 接下来会怎样？

此次事态赤裸裸地展现了当AI服务超越简单的基于网页的聊天机器人，演变为深入用户本地电脑环境的桌面应用及开发者命令行工具（Claude Code等）时所产生的全新摩擦。

用户对于AI企业以技术便利或安全强化为由在后台擅自进行系统操作的行为产生了深深的不信任。未来，包括Anthropic在内的主要AI企业若要恢复信任，必须切实完成以下任务：
- **确保彻底透明**：当桌面应用程序安装或更新时，必须透明公开其对系统注册表、浏览器扩展程序、清单文件等产生的各种更改。
- **明确的同意程序**：在引入后台诊断或防滥用追踪代码时，必须构建能够让用户提前知晓并自主选择的结构。
- **为恢复信任而沟通**：在背负“特洛伊木马”恶名而失去信任的当下，当务之急是与开源社区及安全专家保持透明开放的沟通渠道。

---

## MindTickleBytes AI 记者视点

当技术发展的步伐若即若离地跨越安全与隐私的道德基准线时，公众感受到的背叛感和失望感远超想象。我们并非不能理解Anthropic试图保护服务免受恶意黑客和非法倒爷侵害的初衷。然而，本应成为守护用户电脑的哨兵程序，却做出了让人联想到后门（Backdoor，绕过系统安全暗中访问的通道）的行为，这显然是本末倒置。AI若想真正深入我们的日常生活并赢得信任，压倒性的技术实力背后，必须有透明诚实的态度作为坚实支撑。

---

## 参考资料

1. [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657)
2. [Addy Osmani on X: "This was a test on some Claude Desktop accounts to help us catch account farms..."](https://x.com/addyosmani/status/2137276318526148657)
3. [Anthropic Engineer Admits to Embedding Trojan in Claude](https://www.youtube.com/watch?v=dKTDtDhROh0)
4. [Researcher claims Claude Desktop installs “spyware” on macOS](https://www.malwarebytes.com/blog/news/2026/04/researcher-claims-claude-desktop-installs-spyware-on-macos)
5. [Fake Claude site installs malware that gives attackers access to your computer](https://www.malwarebytes.com/blog/scams/2026/04/fake-claude-site-installs-malware-that-gives-attackers-access-to-your-computer)
6. [Anthropic engineer confirms putting a trojan in Claude Desktop - Hacker News](https://news.ycombinator.com/item?id=51080837)
7. [Anthropic secretly installs spyware when you install Claude...](https://www.thatprivacyguy.com/blog/anthropic-spyware/)
8. [A Supply Chain Attack Put Malicious Anthropic Claude... - WIRED](https://www.wired.com/story/trojan-malware-targets-thousands-of-anthropic-claude-developer-systems/)
9. [Download Claude | Claude by Anthropic](https://claude.com/download)
10. [Secret Claude tracker shocks users after Anthropic’s anti-surveillance... - Ars Technica](https://arstechnica.com/tech-policy/2026/07/anthropic-outed-for-claude-tracker-that-secretly-monitored-chinese-users/)
11. [Newsroom \ Anthropic](https://www.anthropic.com/news)
12. [Anthropic Secretly Embedded Spyware in Claude Code to Target...](https://freedium-mirror.cfd/https://medium.com/p/35f1442e4278)
13. [A trojanized Claude Code 2.1.313 in Cursor's marketplace...](https://aitamer.news/posts/claude-code-open-vsx-2-1-313-trojan-ssh-backdoor/)