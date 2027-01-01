---
layout: post
title: "经典名作《猴岛的秘密》，AI仅用两天时间在Game Boy Advance (GBA)上将其复活"
description: "了解 mi1gba 项目的始末：Claude 仅用两天时间编写了全部代码，让经典冒险游戏《猴岛的秘密》在实际的 Game Boy Advance (GBA) 设备上完美运行。"
summary: "开发者与 Claude (Opus 5.6) 一起，仅用两天时间编写了全部代码，完成了 SCUMM 解释器“mi1gba”，让玩家能够在便携游戏机 GBA 上从头到尾完美体验经典冒险游戏《猴岛的秘密》。"
tags: [AI, Claude, GameBoyAdvance, RetroGaming, CodingAgent]
image: 2027-01-02-Show-HN-mi1gba-run-Monkey-Island-1-on-a-gba.jpg
image_alt: "在旧款便携游戏机屏幕上运行的经典冒险游戏画面"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "这是一个典型的案例，展示了人工智能编码助手在明确定义的目标下能够发挥多么惊人的自主性。超越单纯的代码生成、自主查找并修复漏洞的 Agent 时代正在大步向我们走来。"
quiz:
  - question: "编写 mi1gba 项目所有代码的 AI 模型是什么？"
    choices: ["GPT-4", "Claude (Opus 5.6)", "Gemini Pro"]
    answer: 1
    explanation: "开发者利用 Anthropic 的双倍 Token 限制，让 Claude (Opus 5.6) 编写了全部代码。"
  - question: "mi1gba 是为哪款游戏机开发的 SCUMM 解释器？"
    choices: ["Game Boy Advance (GBA)", "任天堂 Switch", "PlayStation Portable (PSP)"]
    answer: 0
    explanation: "mi1gba 的开发旨在让经典冒险游戏《猴岛的秘密》在实际的 Game Boy Advance (GBA) 硬件上运行。"
  - question: "在开发过程中，Claude 是如何发现并解决 bug 的？"
    choices: ["由人类开发者直接编写所有 bug 的代码", "根据游戏攻略编写自动游玩整个游戏的脚本，自主查找 bug", "在网络论坛上搜索解决方案"]
    answer: 1
    explanation: "Claude 根据开发者提供的攻略，亲自编写了通关整个游戏的脚本，并在该过程中发现并修复了大量 bug。"
  - question: "mi1gba 为适应 GBA 操作而修改的 UX/UI 特征是什么？"
    choices: ["保留鼠标光标", "取消十字光标，改用 D-Pad 直接操作主角", "引入触摸屏输入"]
    answer: 1
    explanation: "去除了原有的十字光标，改用 GBA 的 D-Pad 直接操作主角盖布雷什，并重构了 UX 和 UI。"
  - question: "完成这个项目花费了多长时间？"
    choices: ["仅两天", "6个月", "1年以上"]
    answer: 0
    explanation: "从早晨偶然的创意萌芽开始，仅用两天时间便完成了。"
  - question: "mi1gba 不支持的功能是什么？"
    choices: ["全语音配音", "英语和意大利语文本", "离线多人对战模式"]
    answer: 2
    explanation: "虽然支持全语音配音、MIDI/录制音乐、英/意语文本以及特别版提示系统，但并未提及多人对战模式。"
  - question: "用户可以运行脚本，利用自己拥有的原始游戏文件生成什么？"
    choices: ["ROM 文件", "补丁文件", "模拟器可执行文件"]
    answer: 0
    explanation: "代码库中包含一个脚本，允许用户从各自合法拥有的不同原始游戏文件组合中生成 ROM。"
  - question: "该项目中使用的解释器类型是什么？"
    choices: ["SCUMM 解释器", "Python 解释器", "Java 虚拟机"]
    answer: 0
    explanation: "为了运行《猴岛的秘密》，构建了 SCUMM 解释器。"
lang: zh-cn
ref: 2027-01-02-Show-HN-mi1gba-run-Monkey-Island-1-on-a-gba
---

想象一下。周末的清晨，脑海中突然闪过一个念头：想在小时候揣在口袋里的巴掌大便携游戏机上，重温那些经典的怀旧游戏。然而，如果要从头到尾亲自编写代码，可能需要熬好几个通宵。但如果向人工智能随口抛出一个创意，它仅用两天时间就在真实设备上交出了一份从头到尾完美运行的成果，会是怎样一种体验？[参考来源](https://github.com/iamjackg/mi1gba)

这种看似只存在于想象中的事情真的发生了。一位开发者借助人工智能编码助手的手，将经典冒险游戏完美地移植到了便携复古设备上。今天，我们将一起探讨这个令人惊叹的项目的始末，以及它对我们的深远意义。[参考来源](https://aimatter.in/2027/01/01/claude-wrote-all-the-code-to-run-monkey-island/)

---

## 为什么这很重要？

对于没有受过计算机科学或编程专业教育的普通读者来说，“AI 编写了游戏代码”这一消息听起来可能有些抽象。然而，这一事件真正的重大意义在于，它**超越了“单纯的文本生成”，将“在现实世界具有物理限制的硬件上运行的复杂软件”完美地打造成为现实中的实体**。[参考来源](https://github.com/iamjackg/mi1gba)

过去，如果想将 PC 端的名作游戏移植到几十年前制造的旧款游戏机（例如便携式 Game Boy Advance）上，往往需要无数程序员日夜奋战，克服设备内存不足和性能受限的重重难关。而本项目仅凭一名开发者与人工智能对话并将其创意具体化的过程，就在实际硬件上打造出了从头到尾流畅可玩的成果[参考来源](https://github.com/iamjackg/mi1gba), [参考来源](https://daily.rclabs.in/i/show-HN-mi1gba-run-Monkey-Island-1-on-a-gba-af6877)。 

这释放出一个强烈的信号：未来，只要普通人胸怀独特的创意，就不会再被复杂的的技术壁垒所阻挡，能够亲手打造出自己想要的数字工具或内容的时代理已大步临近。[参考来源](https://aimatter.in/2027/01/01/claude-wrote-all-the-code-to-run-monkey-island/)

---

## 轻松理解：厨师与自动翻译机的相遇

为了让人更容易理解这一技术成就，我们可以做两个比喻。

### 第一个比喻：将外语巨著食谱转化为口袋迷你烤箱的专属食谱
简单来说，制作 SCUMM 解释器（一种让计算机程序能够理解并执行特定游戏语言的翻译器程序），就像是将原本只能在大型餐厅巨型烤箱中制作的传统烹饪法，完全重写，使其在性能严重不足的便携迷你露营炉上也能完美呈现出完全相同的味道。由于原版游戏是以复杂的计算机环境为前提制作的，若想让其在屏幕尺寸小、性能受限的旧款便携游戏机上运行，就必须彻底重新翻译无数个组件和指令的语言。[参考来源](https://github.com/iamjackg/mi1gba)

### 第二个比喻：交给资深助手的建筑设计
再举个例子。想象一下，你是一位伟大的建筑师。你构思出了只存在于脑海中的小型街机箱体设计，并在早晨随口向人工智能助手请求道：“请把这款经典游戏让它也能在这个小型便携设备上完美运行。”接着，助手日夜赶工，搭建好基础框架、装上门板、甚至完美完成了内部布线，然后把钥匙交给你说：“老板，完工了，请亲自测试一下。”这就是这种感觉。[参考来源](https://github.com/iamjackg/mi1gba)

开发者透露，在推进该项目时，他利用了 Anthropic 的双倍 Token 限制（能够一次性记忆和处理远超以往的大量代码），尝试了真正的“氛围编程（vibe coding，即依靠感官与直觉将编程工作全权委托给 AI 的方式）”。因此，开发者得以将精力集中在把握整体设计方向和进行测试上。[参考来源](https://github.com/iamjackg/mi1gba), [参考来源](https://aimatter.in/2027/01/01/claude-wrote-all-the-code-to-run-monkey-island/)

---

## 当前现状：实现了什么，如何实现的？

此次公开的项目名为 **mi1gba**。该项目是一个 SCUMM 解释器，旨在让经典冒险游戏《猴岛的秘密（The Secret of Monkey Island）》能够在任天堂便携游戏机 Game Boy Advance (GBA) 的实机上完美运行。[参考来源](https://github.com/iamjackg/mi1gba), [参考来源](https://daily.rclabs.in/i/show-HN-mi1gba-run-Monkey-Island-1-on-a-gba-af6877)

这里令人惊叹的是，它不仅仅是模仿了游戏的画面，以下各项细节功能也全部在真实设备上得到了实现：

1. **完美的可玩性**：从游戏开始到结局，可以毫无卡顿地进行实际游玩。[参考来源](https://github.com/iamjackg/mi1gba)
2. **丰富的多媒体支持**：包含全语音配音（voice acting）、MIDI 或录制音乐、英语和意大利语文本，甚至连特别版的提示系统也一应俱全。[参考来源](https://github.com/iamjackg/mi1gba), [参考来源](https://daily.rclabs.in/i/show-HN-mi1gba-run-Monkey-Island-1-on-a-gba-af6877)
3. **定制化 UX/UI 改版**：原本 PC 版本采用的是点击鼠标光标进行推进的方式，但为了适应小屏幕和按钮较少的 GBA 操作方式，项目果断去除了十字光标。取而代之的是，玩家可以使用 D-Pad（十字键）直接操作主角盖布雷什，并为此重新雕琢了界面。这一过程同样是由开发者与人工智能紧密合作完成的。[参考来源](https://github.com/iamjackg/mi1gba)
4. **自动化的 Bug 修复脚本**：最有趣的环节之一在于，人工智能（Claude）并非仅仅生成一次代码就结束了。当开发者将游戏攻略交给 AI 后，AI 根据该攻略亲手制作并运行了**自主游玩整个游戏的测试脚本**。它在这一过程中自动寻找并修复了无数的 bug，将完成度推向了极致。[参考来源](https://github.com/iamjackg/mi1gba/blob/main/README.md)
5. **提供 ROM 生成工具**：代码库中还包含一个脚本，允许用户从各自合法拥有的原始游戏文件的各种组合中，直接生成 GBA 专用的 ROM 文件。[参考来源](https://github.com/iamjackg/mi1gba)

开发者回忆称，这一切都是在短短几天内、从早晨随兴输入的一个 Prompt（提示词）开始并迅速完成的。为了追踪开发过程的时间线以及创意究竟出自谁手，他甚至让人工智能记录了一份类似开发日志（Diary）的文件。[参考来源](https://github.com/iamjackg/mi1gba)

---

## 未来会怎样？

这样的案例清晰地展示了未来软件开发版图将如何发生改变。 

过去需要投入大量开发者才能完成的遗留系统移植或特定硬件专用模拟器开发工作，如今只要给定明确且定义良好的目标（narrow, well-defined target），通过人工智能编码 Agent 的自主执行，就能在几天内产出成果。[参考来源](https://aimatter.in/2027/01/01/claude-wrote-all-the-code-to-run-monkey-island/)

今后，个人怀有的独创性创意因技术或时间不足而被埋没的情况将逐渐减少。任何人都能与 AI 助手一起，轻松打造出想象中的复古项目或个性化定制工具，“个人开发者黄金时代”正以更快的速度向我们走来。拿出兜里的旧游戏机，亲手握住由 AI 唤醒的童年回忆的日子已经近在眼前了。[参考来源](https://github.com/iamjackg/mi1gba), [参考来源](https://aimatter.in/2027/01/01/claude-wrote-all-the-code-to-run-monkey-island/)

---

## 参考资料

1. [Show HN: mi1gba – 在 GBA 上运行《猴岛的秘密 1》](https://github.com/iamjackg/mi1gba)
2. [mi1gba/README.md at main · iamjackg/mi1gba · GitHub](https://github.com/iamjackg/mi1gba/blob/main/README.md)
3. [Claude 编写了在 Game Boy 上运行《猴岛的秘密》的全部代码 ...](https://aimatter.in/2027/01/01/claude-wrote-all-the-code-to-run-monkey-island/)
4. [Show HN: mi1gba – 在 GBA 上运行《猴岛的秘密 1》 | AI Daily by ...](https://daily.rclabs.in/i/show-HN-mi1gba-run-Monkey-Island-1-on-a-gba-af6877)
5. [mi1gba: run Monkey Island 1 on a gba — AI Info Media](https://aiinfomedia.com/tool/mi1gba)