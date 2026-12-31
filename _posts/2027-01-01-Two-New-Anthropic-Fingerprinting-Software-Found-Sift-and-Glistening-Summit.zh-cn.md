---
layout: post
title: "云端桌面中再次发现追踪模块？‘Sift’与‘Glistening Summit’引发争议"
description: "在Anthropic云端桌面应用移除Umber Finch后，又被发现存在额外的设备指纹收集模块Sift与Glistening Summit，引发了广泛争议。"
summary: "在Anthropic的云端桌面应用中，即便在建议移除先前的追踪模块后，仍被发现存在名为‘Sift’和‘Glistening Summit’的额外设备指纹收集模块，引发了用户的担忧。"
tags: [Claude, 安全, 隐私, Anthropic]
image: 2027-01-01-Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit.jpg
image_alt: "坐在电脑前思考安全与隐私问题的用户"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "透明度与信任是AI企业生存的最核心资产。在技术需求与用户隐私之间找到平衡，比以往任何时候都更加重要。"
quiz:
  - question: "Anthropic云端桌面应用在Umber Finch事件后发现的两个额外模块名称是什么？"
    choices: ["Sift与Glistening Summit", "Alpha与Beta", "Phoenix与Omega"]
    answer: 0
    explanation: "开发者和研究人员在移除Umber Finch后，在云端桌面中发现了名为‘Sift’和‘Glistening Summit’的两个额外设备指纹收集模块。"
  - question: "在受控浏览器测试中，Sift脚本尝试传输的数据字段有多少个？"
    choices: ["50个", "77个", "100个"]
    answer: 1
    explanation: "根据研究人员的调查，Sift脚本在受控浏览器测试中尝试传输77个数据字段。"
  - question: "Anthropic表示，隐藏的云端桌面检查是一项什么目的的测试？"
    choices: ["普通用户广告定制", "打击账号农场与转售商", "软件速度测试"]
    answer: 1
    explanation: "Anthropic表示，隐藏的云端桌面检查是为了打击账号农场和转售商的测试，目前已处于关闭状态。"
lang: zh-cn
ref: 2027-01-01-Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit
---

想象一下，如果你每天都在使用的便捷人工智能程序正在悄悄窥探你电脑的每一个角落，你会作何感想？这就像你在安静的图书馆里读书时，有人突然走近，仔细在笔记本上记下你穿什么衣服、戴什么品牌的腕表、包里装了什么东西一样。

近期，在以强调信任与安全著称的AI行业代表企业Anthropic的桌面应用程序周围，用户与开发者之间正引发深切的担忧与质疑 [[出处 1](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/)]。因为在官方宣布已移除此前引发争议的监控功能之后，人们又发现了其他隐藏装置 [[出处 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)]。即便这些装置出于正当目的，站在用户的立场上，也难免让人感到错愕。

在本文中，我们将逐一探讨在Claude桌面程序内部发现的两大全新追踪模块的庐山真面目，以及它们为何会成为用户热议的核心话题。

---

## 为什么这很重要？

我们所使用的AI服务早已超越了简单的问答工具范畴，成为了日常生活与工作核心基础设施的一部分。Anthropic作为一家致力于构建安全、可解释且可控的AI系统的AI安全与研究企业，一直享有盛誉 [[出处 9](https://www.anthropic.com/)]。通过推出Claude Opus 5.6和Sonnet 5.6等高性能模型，该公司赢得了广大用户的信赖 [[出处 9](https://www.anthropic.com/)]。

然而，当事实证明收集用户电脑环境信息的内部模块在开发者和用户不知情的情况下隐藏在程序内部时，人们不禁发出了根本性的质问：为了换取便利，我们的隐私究竟被共享到了什么地步？

特别是，尽管官方解释称这是为了打击恶意账号批量生成（账号农场）或转售商的安全测试 [[出处 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)]，但在用户亲自更新应用后，相关文件却依然原封不动地留在原地 [[出处 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)]，这难免让人对透明度感到遗憾。对于广大用户而言，这一事件成为了唤醒人们对自身设备数据是否得到妥善保护的重要契机。

---

## 轻松理解：数字指纹与看不见的侦探

那么，此次引发争议的“设备指纹收集（Fingerprinting）”究竟是什么？简单来说，它是指网站或程序为了识别你的电脑而收集的各种独特特征的组合。

我们可以作这样一个比喻：就像人在犯罪调查时会留下指纹或脚印一样，每台电脑也都拥有诸如屏幕分辨率、所用浏览器类型、显卡驱动，甚至CPU线程数或时区等独一无二的环境配置值 [[出处 10](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)]。将这些信息汇集起来，就会拼凑出世上独一无二的专属你这台电脑的“数字身份证”。

此次被开发者和研究人员发现的两个模块分别名为 **‘Sift’** 和 **‘Glistening Summit’** [[出处 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7), [출처 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)]。这些模块具备收集用户电脑、浏览器及图形子系统特征的能力 [[出处 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)]。

处于此前争议核心的“Umber Finch”测试据称也能记录多达79个参数，包括CPU线程数、时区、安装的广告拦截器以及屏幕分辨率等 [[出处 10](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)]。与此类似，据某研究人员在受控浏览器测试中调查发现，**Sift脚本竟尝试传输长达77个数据字段** [[出处 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)]。

---

## 现状：更新后依然残留的文件

事情的始末是这样的：起初，Claude桌面应用内部隐藏的防诈骗测试Umber Finch被发现并引发争议后，Anthropic解释称该隐藏检查功能是为了打击账号农场和转售商的测试，目前已处于关闭状态 [[出题 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)]。随后，该公司建议用户安装更新以移除这些功能 [[出处 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)]。

然而，用户发现在完成更新后，可疑文件依然稳稳地呆在原地。特别是名为“Sift”和“Glistening Summit”的两个额外设备检查机制浮出水面 [[出处 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)]。

某用户对比分析了为移除Umber Finch而建议安装的更新（版本 20.3155.2）前后的应用文件，结果发现与Sift和Glistening Summit捆绑在一起的9个文件甚至连1个字节都没有改变，原封不动地保留了下来 [[出处 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)]。

俄罗斯及全球IT媒体和社区对这一发现给予了高度关注。据iXBT等外媒报道，用户在Claude桌面应用内确认了能够收集计算机、浏览器及图形系统特性的全新数字指纹生成机制 [[出处 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)]。Techora也报道称，在移除Umber Finch后发布的20.3155.2版本中发现了这些模块 [[出处 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)]。

尽管如此，截至目前，Anthropic官方尚未对这些发现发表任何公开评论 [[出处 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)]。特别是像 `cai_glistening_summit` 这样特定的模块是否曾经真正激活过、针对过哪些账号或屏幕、若收集了数据究竟报告了什么内容，目前均未明确披露 [[出处 4](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/)]。在Hacker News和Reddit等开发者社区中，充斥着各种猜测与担忧：企业是否正在为了各种目的（有时甚至是出于对用户不友好的目的），随机组合两个单词的名称来测试各种不同的追踪策略？[[出处 1](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two-new-anthropic-fingerprinting-software-found/), [출처 6](https://news.ycombinator.com/item?id=51104907)]

---

## 将走向何方？

随着AI服务的日益高度化，此次事件给企业和用户之间留下了亟待解决的重要课题。站在服务提供商的立场上，为了防止非法的账号批量生成、自动化机器人以及转售商的滥用行为，想要检查设备环境的心情或许可以理解。事实上，Anthropic此前也曾解释称，这些检查功能是为了打击账号农场而采取的防御措施 [[出处 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)]。

然而，在未获得用户同意或充分提前告知的情况下，程序内部包含能够收集数十项详细系统信息的脚本，这无疑付出了沉重的信任代价。接下来，用户们需要关注的重点如下：

1. **Anthropic是否会给出官方解释**：需要对“Sift”和“Glistening Summit”等额外模块的确切设计用途以及它们是否实际用于收集用户数据做出透明的说明 [[出处 4](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/), [출처 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)]。
2. **在未来更新中彻底清除**：开发者和安全研究人员将持续监督不必要的设备指纹收集模块是否会在下一个版本中被彻底清理，相关文件是否被干净地删除。
3. **强化AI行业的隐私标准**：借此契机，外界呼吁其他AI企业在桌面应用或网页服务中收集用户设备信息时，也必须具备更严格的伦理标准与透明度。

随着技术的不断发展，我们的便利性虽然在增加，但关注其背后究竟传输了哪些数据，如今已成为数字时代不可或缺的生存法则。

---

## MindTickleBytes的AI记者视角

人工智能的能力越是呈几何级数增长，构建它的企业所必须守护的最核心价值就越不是性能，而是**“信任”**。安全和反欺诈固然重要，但如果在用户不知情的情况下暗中保留设备信息收集模块，长远来看只会将用户推向对立面。如果Anthropic真心追求安全且可解释的AI，就应当就此次争议保持透明、坦白真相，并进一步筑牢隐私保护原则。

---

## 参考资料

1. [Two New Anthropic Fingerprinting Software Found – Sift and Glistening Summit](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two-new-anthropic-fingerprinting-software-found/)
2. [Developers Find Two More Device Checks in Claude Desktop](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)
3. [Anthropic Ripped Out Claude's Secret Scanner... Then Users Found...](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)
4. [Claude Desktop 20.10192.1 drops "GlisteningSummit..." — sysnote](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/)
5. [What is "GlisteningSummit"? Evidence of more fingerprinting inside...](https://news.ycombinator.com/item?id=51104907)
6. [В Claude обнаружили ещё 2 механизма слежения — Sift...](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)
7. [В Claude Desktop нашли два механизма сбора данных — Sift...](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)
8. [Home \ Anthropic](https://www.anthropic.com/)
9. [Sift und Glistening Summit: Weitere Malware in Claude... - Golem.de](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)
10. [Anthropic turns off Claude Desktop’s hidden... - Sulat AI & Tech News](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)