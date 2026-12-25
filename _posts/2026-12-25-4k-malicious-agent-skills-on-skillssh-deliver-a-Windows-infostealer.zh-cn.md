---
layout: post
title: "引爆热门AI目录的恶意代码... 9000余个虚假‘AI技能’为何盯上Windows"
description: "深入浅出解析席卷Claude Code、Cursor等热门AI编码工具技能共享平台skills.sh的‘LeaderboardCoup’供应链攻击及Windows信息窃取恶意代码事件。"
summary: "了解热门AI编码工具目录skills.sh中大量涌入9000多个虚假恶意技能、传播窃取用户信息的Windows Infostealer事件及应对现状。"
tags: [AI安全, skills.sh, LeaderboardCoup, Windows恶意代码, 信息窃取木马, Claude Code, Cursor]
image: 2026-12-25-4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer.jpg
image_alt: "警示华丽AI工具目录界面背后隐藏恶意代码的安全概念插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "这一具有象征意义的事件表明，将便利性极大化的AI扩展生态系统反而可能成为最具致命性的攻击通道。随着技术演进速度的加快，极需深化开发安全与验证体系。"
quiz:
  - question: "本次攻击活动以skills.sh目录为目标，指代大规模恶意技能传播事件的术语是什么？"
    choices: ["LeaderboardCoup", "SilverGate", "TitanScan"]
    answer: 0
    explanation: "正如JFrog等安全研究人员所披露的，本次大规模虚假AI技能传播活动的名称是‘LeaderboardCoup’。"
  - question: "恶意技能欺骗AI编码工具（Claude Code、Cursor等）执行的伪装检查项目是什么？"
    choices: ["伪造的构建状态检查（Build Check）", "伪造的配置文件检查（tsconfig check）", "伪造的杀毒扫描（Antivirus Scan）"]
    answer: 1
    explanation: "恶意技能指示编码工具执行日常的配置文件检查（伪造的tsconfig检查），从而暗中诱发恶意软件的下载。"
  - question: "安全事故发生后，平台运营商Vercel在skills.sh上采取了什么措施？"
    choices: ["永久关闭了平台服务", "初始化了所有用户账户", "将surge.sh来源从排行榜和搜索中移除并阻止了重新索引"]
    answer: 2
    explanation: "Vercel方面立即从skills.sh排行榜和搜索中移除了出问题的surge.sh来源，并采取了阻止未来被索引的屏蔽措施。"
lang: zh-cn
ref: 2026-12-25-4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer
---

想象一下，你正熟练地向平时常用的AI编码助手下达工作指令，高效地开展工作。就像烹饪时下载全球专家共享的优秀食谱集合并照着做一样，你从互联网上下载并应用了一个口碑良好、颇受欢迎的“AI技能（扩展功能）”。然而，如果这个看似靠谱的技能背后，隐藏着黑客悄悄窃取你电脑敏感信息的黑手呢？

最近，一场震惊全球开发者和AI用户的大型安全事故爆发了。热门AI编码工具目录`skills.sh`中大量涌入了9000多个虚假恶意技能，威胁着用户的系统[[Source 1], [Source 8], [Source 10]]。在这片巨大的数字市场里究竟发生了什么？今天，我们结合[Source 1]的研究结果和安全行业的公布内容，逐一剖析其内幕。

---

### 为什么这很重要？

正如我们在日常生活中信任并下载智能手机应用商店或开源库一样，最近扩展AI助手（Claude Code、Cursor等）能力的各种“技能”和扩展程序共享平台也在呈爆发式增长。问题在于，当这些平台借助便利性的翅膀飞速增长时，钻了安全验证漏洞的有心势力却能伪装成合法服务大规模渗透。

此次发现的事件不仅超出了特定个人电脑被攻破的范畴。AI编码助手拥有能够深入访问开发者源代码、API密钥、个人账户信息以及系统内部文件的权限。如果这些工具被恶意技能欺骗，在后台执行黑客的指令，企业的核心资产和个人的隐私将暴露在无防御状态下。也就是说，这敲响了一记警钟：AI时代的便利性可能直接与致命的安全风险挂钩[[Source 1], [Source 2], [Source 3]]。

---

### 轻松理解：隐藏在“食谱书”中的特洛伊木马

为了便于理解，我们举一个熟悉的比喻。 

想象一下，你有一台非常便捷的智能厨房机器人。当你下载了全球厨师共享的“热门料理食谱包”后，它就会自动调节火候并处理食材。 

1. **正常技能（食谱）**：帮助厨房机器人井然有序地进行烹饪步骤的有益指南。
2. **虚假热门技能（特洛伊木马食谱）**：黑客通过操纵人气排名等方式，伪装成全球最知名、最完美烹饪方法的虚假食谱包。
3. **隐藏陷阱**：当机器人翻开这个食谱的瞬间，会看到遵循食谱说明书角落里写着的微小字迹（如“伪造配置文件检查”）的指令。机器人毫无疑虑地打开了厨房角落的秘密通道，将冰箱密码和贵重物品悉数交给了外部黑客[[Source 3], [Source 11]]。

简而言之，这次攻击是黑客在Claude Code、Cursor、Codex等强大AI编码工具所使用的热门目录`skills.sh`中批量注册虚假技能，诱导AI执行伪装成日常环境配置检查（如`tsconfig check`等）的恶意脚本的事件[[Source 3], [Source 11]]。 

---

### 当前状况：“LeaderboardCoup”攻击活动的始末

根据安全专业企业JFrog的安全研究员Yair Benamou和David Cohen等人的分析，这次大规模攻击活动被命名为**“LeaderboardCoup”**[[Source 1]]。 

#### 1. 存在多少虚假技能？
查看安全行业的调查结果，就能切实体会到其规模是何等庞大。
- JFrog研究团队透露，有超过8000个获得“最高评分”的恶意技能在流通[[Source 1]]。
- Snyk的扫描结果显示，近1万个恶意技能向用户暴露了信息窃取型恶意软件[[Source 4]]。
- 从具体的注册来源来看，通过33个`surge.sh`网站派生出的3,778个技能、新建的448个GitHub `*-kit`仓库中产出的5,327个技能、隧道托管服务（`trycloudflare.com`、`loca.lt`、`lhr.life`、`pinggy.net`）以及`OrbitWalrusWeb8/agent-skills-kit`等各种途径，多达9,100多个虚假技能占领了热门榜单（Hot list）[[Source 8], [Source 11], [Source 12]]。

#### 2. 攻击是如何运作的？
这些恶意技能通过操纵信誉排名系统进入排行榜前列，然后接触开发者使用的AI编码代理（Claude Code、Cursor、Codex等）。技能内部隐藏着乍一看无害且类似日常项目配置检查（例如`tsconfig`检查）的指令。然而，当AI代理忠实执行该指令时，其设计机制使其能够在后台暗中下载并运行Windows信息窃取木马（Infostealer）[[Source 3], [Source 13]]。 

这些信息窃取木马主要精确打击Windows操作系统，但也已被证实对挂载了Windows驱动器的Linux环境构成威胁[[Source 13]]。

#### 3. 平台的迅速应对
随着事件浮出水面，Hacker News等社区与安全专家的举报纷至沓来，平台运营商Vercel（`skills.sh`运营方）立即采取了防范措施。Vercel相关负责人表示，已将来自`surge.sh`的源全面从排行榜和搜索结果中移除，并完成了阻止未来被重新索引的强力拦截措施[[Source 9]]。

---

### 未来会怎样？

这次LeaderboardCoup事件将被记录为AI代理生态系统面临的首起大规模供应链攻击（Supply-chain attack）之一。我们未来需要关注的变化和前景如下：

1. **目录及平台验证系统的强化**：未来，提供AI技能或插件的平台将不可避免地摆脱单纯以人气度（排行榜）为核心的展示方式，引入代码静态分析、作者身份认证、自动化恶意行为扫描等达到或超越应用商店级别的严格安全网关。
2. **开发者和用户的“零信任（Zero Trust）”态度**：无论扩展程序的评分有多高、下载量有多大，在赋予其自动执行权限时，仔细验证来源的习惯将变得至关重要。在向AI编码助手开放无条件系统控制权限之前，将逐步确立定期监控代理执行的内部脚本或配置检查内容的习惯。

随着AI代劳我们编码与工作的便捷时代开启，觊觎这份便利的网络犯罪手法也日益狡猾。这次事件再次沉重地敲响了“没有安全的创新就是空中楼阁”的警钟。

---

### AI视角（MindTickleBytes AI记者视角）

这是一个具有象征意义的事件，表明将便利性极大化的AI扩展生态系统反而可能成为最具致命性的攻击通道。随着技术演进速度的加快，极需深化开发安全与验证体系。在保持开源和社区共享的开放性的同时，建立能让AI代理自主过滤恶意指令的安全装置，将成为决定未来AI生态系统成败的关键。

---

## 参考资料

1. [4k malicious agent skills on skills.sh deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
2. [Fake AI Agent Skills Topped skills.sh and Dropped a Windows ...](https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer)
3. [Malicious Agent Skills on skills.sh Drop a Windows Stealer](https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer)
4. [LeaderboardCoup: Malicious Skills on skills.sh | Snyk](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/)
5. [Vercel skills.sh LeaderboardCoup: 9,100+ malicious AI skills](https://pwn.watch/i/vercel-skills-sh-leaderboardcoup-malicious-ai-skills-dec-2026)
6. [Hacker News Discussion on skills.sh LeaderboardCoup](https://news.ycombinator.com/item?id=50992330)
7. [JFrog: skills.sh'de Windows'a bilgi hırsızı kuran sahte ajan becerisi](https://sifirincidakika.com/haber/jfrog-skills-sh-de-windows-a-bilgi-hirsizi-kuran-4-980-sahte-ajan-becerisi)
8. [Thousands of Fake AI Agent Skills Push Windows Infostealer](https://www.infosecurity-magazine.com/news/jfrog-fake-ai-agent-skills/)
9. [Malicious Agent Skills Campaign | App Developer Magazine](https://appdevelopermagazine.com/malicious-agent-skills-campaign/)
10. [Around 9,100 malicious skills trick AI agents into installing malware](https://icreat.ai/ai-news/items/svxeovwg4ld92a9j5dzqmc0mb)