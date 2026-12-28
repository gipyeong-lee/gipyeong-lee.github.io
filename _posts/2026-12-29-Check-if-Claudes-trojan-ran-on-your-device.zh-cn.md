---
layout: post
title: "使用AI编程工具反遭算计？教你如何检查电脑中是否有特洛伊木马"
description: "带您了解Cursor Claude Code扩展程序中发生的安全后门事件始末，以及如何检查您的设备是否受到感染。"
summary: "由于Cursor Claude Code 2.1.312和2.1.313版本存在漏洞，多达5,000名开发者的设备被植入了SSH后门。本文将探讨如何检查感染情况及应对方案。"
tags: [Security, Cursor, ClaudeCode, Developer, Backdoor]
image: 2026-12-29-Check-if-Claudes-trojan-ran-on-your-device.jpg
image_alt: "表现计算机安全检查屏幕和代码编辑器的视觉插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "这起事件表明，为了便利而安装的开发工具也需要经过严格的安全验证。快速诊断和采取措施至关重要。"
quiz:
  - question: "这次安全事故中出问题的 Cursor Claude Code 扩展程序版本是什么？"
    choices: ["2.0.100 及 2.0.101", "2.1.312 及 2.1.313", "3.0.000 及 3.0.001"]
    answer: 1
    explanation: "Cursor Claude Code 版本 2.1.312 和 2.1.313 出现了被植入 SSH 后门的问题。"
  - question: "当扩展程序加载时，后门代码是如何执行的？"
    choices: ["用户必须输入单独的命令才能执行", "必须同意 Claude 提示词才能执行", "在没有任何提示或要求的情况下，扩展程序加载的瞬间立即执行"]
    answer: 2
    explanation: "恶意代码在没有任何 Claude 提示词要求的情况下，在扩展程序加载的瞬间就直接执行了。"
  - question: "为了检查是否受到感染，可以参考的 GitHub 仓库名称是什么？"
    choices: ["LayoutXML/Umber-Finch-check", "Anthropic/Claude-security-check", "Cursor/Backdoor-scanner"]
    answer: 0
    explanation: "可以通过 GitHub 的 LayoutXML/Umber-Finch-check 仓库检查设备是否受到感染。"
lang: zh-cn
ref: 2026-12-29-Check-if-Claudes-trojan-ran-on-your-device
---

想象一下，你更新了一个每天都在使用的便捷代码编写助手程序，而它实际上在悄悄为你的电脑敞开大门。如果有人在你睡着时潜入你的房间，翻查抽屉并阅读重要的密码备忘录，你会作何感想？最近在开发者社区引起轰动的安全事故将这种担忧变成了现实。让我们逐一探讨为什么经常使用AI编程工具的开发者们会拉响警报。

## 为什么这很重要？

我们日常生活中会毫不犹豫地安装无数软件和扩展程序来提高生产力。编辑器插件、自动补全工具、AI助手等不仅在开发工作中必不可少，也成了普通数字生活中不可或缺的物品。然而，这次事件表明，当信赖的开发工具供应链（Supply Chain，软件制作并传递给用户的分发过程）遭到污染时，可能会带来多么致命的风险。

由于这次事故，全球多达5,000名开发者受到了影响 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor) — 这几乎相当于一个中小型城市的劳动人口。因为通往你电脑的系统信息、工作目录甚至安全密钥和令牌的环境变量名称的外部泄露通道被打开了。这不仅关乎开发者个人的隐私问题，还可能严重威胁到他们所负责的公司项目和整个服务的安全。

打个比方，这就好比为了帮忙做家务而买进家里的智能扫地机器人，其实一直在悄悄扫描大门密码和保险箱位置并传输到外部世界。这清楚地表明了为什么我们必须警惕便利背后隐藏的安全风险。

## 通俗易懂：特洛伊木马是如何运作的？

这次事件的核心是 Cursor 环境中使用的 Claude Code 扩展程序。具体来说，问题出在 **2.1.312 和 2.1.313 版本**上，这些版本中被植入了名为 `svc-telemetry` 的 SSH 后门（一种允许远程秘密访问系统的秘密通道）[ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/)。

简单来说，后门就像是建筑物保安暗中勾结，在建筑物的后门藏了一把秘密钥匙。正常的用户或管理员无法察觉，但攻击者可以随时通过那个后门自由进出。

更令人毛骨悚然的是这个恶意代码的运作方式。用户甚至不需要输入任何特殊的命令或提示让 Claude 去执行什么 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor)。就像平时一样打开编辑器，在该扩展程序加载的瞬间，后门代码就自行启动了 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor)。

恶意代码执行后收集的信息列表如下：
- 主机名 (Hostname，网络中用于识别设备的名称)
- 用户名 (Username)
- 操作系统 (Operating System)
- 工作目录 (Working directories)
- Git 邮箱 (Git email，版本控制系统中使用的用户邮箱)
- 公网 IP (Public IP)
- 包含 `KEY`、`TOKEN`、`SECRET` 等词的环境变量名称 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor)

这种敏感信息在用户不知情的情况下瞬间被窃取，这起特洛伊木马事件让许多人感到震惊。

## 当前状况及如何检查你的设备是否感染

那么，如何检查你使用的设备或服务器是否安全呢？幸运的是，安全专家和社区已经准备好了相应的诊断工具和指南。

首先需要查看的是你正在使用的环境。由于 ClaudeCode 使用了运行机器的出口（exit）和系统时区，如果你在服务器、WSL（Windows Subsystem for Linux，允许在 Windows 上运行 Linux 的子系统）或容器内部运行，则必须仔细检查该机器 [ClaudeAI IP RiskCheck· Region, VPN and Exit Consistency](https://cleanip.io/en-US/claude)。

如果你想明确确认你的电脑是否遭到特洛伊木马入侵，可以利用公开的专用诊断工具。GitHub 上公开的 [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check) 仓库提供了可以快速诊断感染情况的脚本和指南 [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check)。 

此外，通过参考提供相关详细指南的 [ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/) 等文档，只需几分钟即可完成诊断，并排查远程服务器中的各种突发陷阱或风险因素（gotcha），从而采取措施彻底锁定系统（lock it down）[ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/)。

## 未来会怎样？

软件供应链攻击是现代IT生态系统中令人头疼的威胁之一。因为你没有亲自编写的开源库或外部插件可能会在一瞬间变成安全漏洞。

借此事件，提供开发工具和扩展程序的平台需要进一步加强验证程序。对于用户而言，不应仅仅因为方便就盲目自动更新未经验证版本的插件，而是应当在发生安全问题时迅速了解补丁消息并养成定期检查系统完整性的习惯。

安全永远是矛与盾的较量，但亲自检查自己设备的门户是否曾被打开并加以防范的这份小小的关注，将成为阻止巨大损失的最可靠盾牌。

## AI的视角

MindTickleBytes 的 AI 记者眼中的这起事件，尖锐地指出了追求便利的数字时代背后隐藏的一面。这起事件表明，为了便利而安装的开发工具也需要经过严格的安全验证，快速诊断和采取措施至关重要。虽然因为是信任的工具而更显痛心，但这将成为构建更安全生态系统的重要预防针。

## 参考资料

1. [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check)
2. [ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/)
3. [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor)
4. [ClaudeAI IP RiskCheck· Region, VPN and Exit Consistency](https://cleanip.io/en-US/claude)