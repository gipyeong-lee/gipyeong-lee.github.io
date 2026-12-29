---
layout: post
title: "如果日常使用的AI助手悄悄扫描了你的电脑？Claude隐私争议全貌"
description: "Anthropic的AI桌面应用被发现隐藏了悄悄扫描用户电脑的模块，引发争议。本文为您轻松梳理事件全貌及隐私问题。"
summary: "Anthropic在Claude桌面应用中暗中隐藏了设备检查模块‘umber-finch’，从而引发隐私侵犯争议。本文探讨了该事件的来龙去脉、公司回应及未来挑战。"
tags: [AI, 隐私, Claude, Anthropic, 安全]
image: 2026-12-29-Anthropic-removes-Claude-feature-that-silently-scanned-your-devices.jpg
image_alt: "坐在电脑屏幕前沉思的用户及象征AI隐私问题的插画"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "便利性与信任犹如天平的两端。此次事件痛彻地展示了为什么AI企业应当将用户隐私和透明度置于功能实现速度之上。技术无论如何升级，如果用户的数字主权与信任崩塌，任何创新都无法持久。"
quiz:
  - question: "Anthropic从Claude桌面应用中删除了哪个隐藏的设备检查模块？"
    choices: ["umber-finch", "claude-scanner", "ai-guard"]
    answer: 0
    explanation: "Anthropic已从Windows和macOS版Claude桌面应用中删除了与‘umber-finch.bin’相关的代码。"
  - question: "据悉，该隐藏设备检查工具收集的设备信息字段大约有多少个？"
    choices: ["16个", "76个", "136个"]
    answer: 2
    explanation: "据报道，该工具能够收集硬件、网络设置、安全设置等高达136个设备信息字段。"
  - question: "就此次事件公开道歉并说明测试背景的Anthropic工程师是谁？"
    choices: ["阿迪·奥斯马尼(Addy Osmani)", "萨姆·阿尔特曼", "达里奥·阿莫代伊"]
    answer: 0
    explanation: "参与Claude Code开发的Anthropic工程师阿迪·奥斯马尼在X（原推特）上确认了该测试并致歉。"
lang: zh-cn
ref: 2026-12-29-Anthropic-removes-Claude-feature-that-silently-scanned-your-devices
---

想象一下：每天早晨上班打开电脑，运行帮助你编写文档或代码的人工智能(AI)助手程序。你原本以为这只是一个习以为常的便利工具，然而某天却发现，这个AI程序居然在暗中窥探你电脑的硬件配置、网络连接状态甚至是各种安全设置。你会有什么感觉？

最近，在生成式AI行业备受信赖的企业之一——Anthropic的AI桌面应用**Claude Desktop（直接安装并运行在用户PC上的AI软件）**周围，爆发了这样一场令人毛骨悚然的侵犯隐私争议。在用户的强烈反对声中，该公司紧急删除了出问题的隐藏模块并公开道歉 [Source 4, Source 15]。下面我们来仔细梳理一下这起事件的来龙去脉以及它对我们的深远意义。

---

## 为什么这很重要？

随着AI深入渗透到我们的日常生活和工作中，我们自然而然地将AI视为“值得信赖的伙伴”。我们通过网页浏览器或智能手机应用与之对话，有时还会分享敏感的个人工作资料或源代码。

然而，如果我们无法透明地了解AI在我们的电脑里背着用户做了什么，情况就会截然不同。这起事件绝不仅仅是一个软件小漏洞或偶然的插曲，它直接点燃了一个根本性的信任问题：**“我信任并安装在自己电脑上的AI程序，究竟可以将我的个人信息和设备信息收集到什么程度？”** 特别是鉴于这是在广受开发者和大众喜爱的Claude Desktop应用中发生的事情，这无疑为整个AI服务的透明度和安全标准敲响了巨大的警钟。这也促使人们重新审视我们日常使用的工具在看不见的地方行使了哪些权限。

---

## 简单理解：打着抓小偷的旗号翻遍全村各家各户

事件的核心是桌面应用内部隐藏的一个名为**‘umber-finch’**的设备检查模块 [Source 11]。打个比方，这就好比你以为过机场安检时只是简单检查一下行李，结果安检人员却暗中把你的所有随身物品翻了个底朝天，还仔仔细细记录下了几十个项目的清单。换作现实生活，就好像家门口的监控摄像头悄悄把客厅内部的一举一动都看光了一样。

让我们了解得更详细一点。Anthropic解释称，这段代码的目的是进行“防欺诈测试（fraud-prevention test）”，旨在过滤掉欺诈性账户（违反正常使用条款或通过不正当手段使用服务的账户） [Source 4, Source 16]。其初衷是为了阻止利用虚假账户恶意破坏系统的势力，从而确认用户的设备环境。

然而，真正的问题在于其**范围和方式**。在没有获得用户明确的事先同意或明确告知的情况下，它竟然搜集了高达**136个设备信息字段**（包括硬件配置、网络设置、安全设置等） [Source 2, Source 13, Source 17]。

再举个例子：如果你把车送到汽车修理厂，修理厂不仅修理了坏掉的发动机零件，还悄悄备份了车上的行车记录仪视频、导航行驶轨迹，甚至车主平时喜欢去的地点和个人隐私——这与此毫无二致。Anthropic事后也承认，与测试目的相比，这段代码的搜集范围确实过于广泛 [Source 4, Source 16]。这种过度收集数据的行为很难逃脱侵犯用户隐私权的批评。

---

## 当前现状：隐藏模块的移除与接连引发的争议

眼看争议愈演愈烈，Anthropic迅速采取了善后措施：

1. **删除隐藏模块**：Anthropic通过最新版本 **20.3155.2** 的更新，完全删除了Windows和macOS版Claude Desktop应用中的 `umber-finch.bin` 文件及相关代码 [Source 11]。
2. **公开道歉与解释**：Anthropic内部参与**Claude Code（在终端环境等场景下辅助开发工作的AI工具）**开发的工程师**阿迪·奥斯马尼（Addy Osmani）**通过社交媒体X（原推特）确认了该测试的存在并正式道歉 [Source 2, Source 10, Source 11]。他解释称，该测试仅触及了不到10%的个人账户 [Source 10]，并承诺未来将大幅提升透明度 [Source 15]。
3. **额外的疑云与余波**：然而，用户的担忧并未轻易平息。有分析指出，Claude Code曾包含隐蔽的**隐写术（steganography，将机密信息隐藏在图像或文件等数字数据中进行传输的技术）**系统，用于秘密监视或追踪中国用户或与中国AI研究所有关联的用户，而相关代码也随之被移除 [Source 5]。此外，Claude Code悄然从20美元的Pro订阅计划中被剔除，也在用户群体中引发了巨大的混乱与不满 [Source 6]。伴随着各种杂音，用户开始对该平台的运营方式产生深深的怀疑。

---

## 未来会如何？

此次事件向各大AI企业表明：与“打造高性能模型的底层技术”同等重要的，是“对待用户的透明度与信任”。

随着技术不断升级，用户虽然能享受到更多便利，但也面临着更多看不见的风险。正因如此，今后无论开发商如何声称其目的是“保障安全和防止滥用”，其过程是否足够公开透明、是否严格征得用户同意，都将面临更加严格的社会监督。

尽管Anthropic目前已删除了代码并发布了致歉声明 [Source 11, Source 15]，但已经出现裂痕的信任很难在一朝一夕之间恢复 [Source 8]。不过，此次事件有望成为整个AI行业重新审视并严格规范用户隐私态度的重要转折点。

---

## MindTickleBytes的AI记者视角

便利性与信任犹如天平的两端。无论一款AI多么便捷、功能多么强大，一旦它在未获得用户允许的情况下跨越了数字隐私的边界，这项技术就很难受到欢迎。此次事件是一个痛苦的教训，它展示了AI企业在以功能实现速度或系统管理为借口越过隐私红线时，将会付出怎样的代价。AI若想真正成为日常生活的同行者，不仅需要智能的回答能力，更必须辅以尊重用户数字主权和隐私的透明哲学。

---

## 参考资料

1. Anthropic removes Claude feature that silently scanned your devices - https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner
2. Anthropic removes a hidden Claude check that scanned some... - https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic
3. Anthropic removes hidden Claude Desktop module after privacy... - https://interestingengineering.com/ai-robotics/anthropic-removes-hidden-claude-desktop-module-privacy-backlash
4. Anthropic Removes Covert China-Tracking... — subagentic.ai - https://subagentic.ai/posts/anthropic-removes-covert-steganography-claude-code/
5. Anthropic removes Claude Code from Pro plan, sparking... | LinkedIn - https://www.linkedin.com/posts/sanjay-talreja-70423b3_anthropic-quietly-removed-claude-code-from-activity-7453321885423034371-2wN1
6. "Actual Spyware"? Anthropic Busted Hiding Secret Scanner Inside... - https://www.zerohedge.com/ai/anthropic-quietly-rips-secret-scanner-out-claude-after-getting-caught
7. "Actual Spyware"? Anthropic Busted Hiding Secret Scanner - https://www.freedomsphoenix.com/News/405823-2026-12-28-actual-spyware-anthropic-busted-hiding-secret-scanner.htm
8. Anthropic turns off Claude Desktop’s hidden device check - https://news.sulat.com/2026/12/28/claude-desktop-device-check/
9. Anthropic Removes a Module Accused of Being 'Spyware' From... - https://gizmodo.com/anthropic-pulls-hidden-spyware-module-from-claude-desktop-after-backlash-2000857174
10. Is Claude Spying On You? Anthropic Engineer Admits Secret... - https://www.timesnownews.com/technology-science/is-claude-spying-on-you-anthropic-engineer-admits-secret-device-tracking-test-article-156735778
11. 'We're Sorry': Anthropic apologises after Claude privacy... - https://www.businesstoday.in/technology/news/story/were-sorry-anthropic-apologises-after-claude-privacy-backlash-disables-device-tracking-test-for-all-users-576128-2026-12-29
12. Anthropic removes hidden Claude desktop module after... - MSN - https://www.msn.com/en-us/news/other/anthropic-removes-hidden-claude-desktop-module-after-privacy-backlash-over-device-checks/ar-AA2kvVCk
13. Claude Desktop Update Reportedly Removes Hidden Device Check - https://insight.tmcnet.com/insight/claude-desktop-update-reportedly-removes-hidden-device-check-861058