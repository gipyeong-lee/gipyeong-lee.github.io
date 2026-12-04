---
layout: post
title: "MacBook触控板变成魔杖？如何用单指掌控60多款热门应用"
description: "无需复杂设置，即可用MacBook触控板完美控制60多款热门应用的开源应用“Even More Gestures”全解析"
summary: "由开发者保罗·阿特伯恩（Paul Arterburn）发布的“Even More Gestures”是一款免费的开源菜单栏应用，可让你在Chrome、ChatGPT等60多款应用中直接使用旋转、捏合和滑动手势。"
tags: [Mac, Trackpad, Productivity, OpenSource, EvenMoreGestures]
image: 2026-12-04-Show-HN-Even-More-Gestures-Mac-trackpad-gestures-with-presets-for-60-apps.jpg
image_alt: "在MacBook触控板上通过手势流畅操作画面的场景"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "这是一个优秀的开源项目，它剔除了复杂的工具设置，让任何人都能立即提升生产力。它展示了开发者如何通过解决微小的痛点，来改变全球Mac用户的日常生活。"
quiz:
  - question: "“Even More Gestures”应用是开发者在使用什么工具时为了解决自己的不便而开发的？"
    choices: ["BetterTouchTool", "Keyboard Maestro", "Alfred"]
    answer: 0
    explanation: "开发者保罗·阿特伯恩为了解决以往沉重使用BetterTouchTool时所经历的复杂设置过程，开发了这款应用。"
  - question: "“Even More Gestures”无法在Mac App Store上架的原因是什么？"
    choices: ["因为它是付费应用", "因为它使用了私有多点触控框架（private multitouch framework）", "并非违反苹果安全政策，而只是开发者不想注册"]
    answer: 1
    explanation: "该应用使用了Mac的私有多点触控框架（private multitouch framework），因此无法在App Store上架，需要单独下载并授予辅助功能权限。"
  - question: "关于该应用提供的基本手势说明，正确的是哪个？"
    choices: ["双指旋转切换标签页", "四指点击退出应用", "大拇指滑动调节屏幕亮度"]
    answer: 0
    explanation: "“Even More Gestures”提供了直观的基本手势，例如通过双指旋转（twist）切换标签页，通过捏合（pinch）关闭或打开标签页等。"
lang: zh-cn
ref: 2026-12-04-Show-HN-Even-More-Gestures-Mac-trackpad-gestures-with-presets-for-60-apps
---

试想一下：你正在将放在桌上的MacBook屏幕连接到巨大的显示器或电视上使用 [Source 11]。这是一个忙碌的下午，你一边编写文档、浏览网页，一边打开人工智能聊天机器人的窗口进行对话。为了移动散落在屏幕各个角落的窗口、关闭微小的标签页、呼出隐藏的侧边栏，你是否曾频繁移动鼠标，或者用双手按下复杂的键盘快捷键组合，导致手指发酸打结？屏幕越宽，鼠标光标需要移动的距离就越远，哪怕是微小的窗口操作也容易积累疲劳。

任何Mac用户都清楚触控板（Trackpad）平滑的多点触控手势是多么强大。只需几根手指就能翻页、缩放屏幕、切换桌面，这是鼠标无法替代的Mac专属魅力。然而遗憾的是，这种手势的魔力仅限于Mac的基本界面或部分应用，在我们每天使用的数十款第三方应用中，用户不得不记住各种不同的快捷键。

为了解决这种令人头疼的问题，深耕软件开发数十年的开发者保罗·阿特伯恩（Paul Arterburn）带来了一份令人惊叹的礼物 [Source 1]。这便是将Mac触控板潜力推向极致的免费开源菜单栏应用——**“Even More Gestures”** [Source 12]。

---

## 为什么这很重要？ (Why It Matters)

对于在电脑前度过每一天的现代职场人和创作者来说，“时间”与“手腕疲劳”是最宝贵的资源。在屏幕上寻找菜单、用鼠标瞄准微小的关闭标签页按钮、调动双手按下键盘快捷键等动作，一天之内要重复数百次 [Source 11]。

减少这种微小的阻力（friction）才是真正的生产力提升。打个比方，就像新买的乐器已经完成了完美的调音，刚开箱就能演奏出美妙的音乐。长期以来，Mac用户为了实现强大的手势自定义，一直依赖“BetterTouchTool”等付费的高级工具 [Source 1]。然而，这些工具虽然功能强大，但用户必须亲自动手将手势和快捷键一一映射，经历复杂而枯燥的设置过程 [Source 1]。

“Even More Gestures”无需用户进行复杂的设置，就能将已经过验证的直观预设直接应用到60多款热门应用中 [Source 10]。这款能够保护开发者手腕、大幅提升工作效率的工具，将日常电脑使用的品质提升到了一个新的高度。

---

## 通俗易懂：指尖绽放的魔法 (The Explainer)

理解“Even More Gestures”的工作原理并不难。简而言之，这款应用扮演着“翻译官”的角色，将我们操作智能手机屏幕时那种直观的身体动作与计算机复杂的指令连接起来。就像指挥家在交响乐团面前轻挥指挥棒调控音乐流向一样，你的手指在MacBook触控板上的动作会直接转化为屏幕上的操作。

开发者保罗·阿特伯恩经过长期亲自使用，严格设计（opinionated）了他认为最高效的动作 [Source 1]。具体的工作方式如下：

- **旋转（Twist）**：用双指在触控板上轻轻扭转，网页浏览器或文档的标签页就会快速切换 [Source 1, Source 12]。
- **捏合与展开（Pinch & Spread）**：合拢手指即可整洁地关闭杂乱打开的标签页，张开手指则能打开新标签页 [Source 1, Source 12]。
- **四指轻扫（Four-finger swipe）**：用四指轻轻滑动，各应用的隐藏侧边栏就会平滑地显现或消失 [Source 1, Source 12]。
- **三指点击（Three-finger click）**：在链接上用三指用力点击，即可直接在新标签页中打开链接 [Source 1, Source 12]。

这一切过程无需翻阅复杂的设置菜单，在安装应用的那一刻起，就会以手指自然熟悉的动作呈现在你面前。

---

## 现状：与60多款应用相遇的触控板进化 (Where We Stand)

目前，“Even More Gestures”原生支持Google Chrome、Apple Maps以及AI对话工具ChatGPT等我们在日常生活中最常用的60多款热门应用程序 [Source 10, Source 12, Source 14]。

开发者保罗·阿特伯恩表示，他在Claude等AI工具的帮助下，将以网页为中心的开发技能扩展到原生Mac应用开发，最终完成了这款工具 [Source 1]。这一切源于周围同事看到他在Mac屏幕上极速穿梭时好奇地问“你怎么能移动得这么快”，于是他将这一诀窍毫无保留地以开源形式分享给了世界 [Source 1]。

不过，在使用这款强大的工具时，也有一些现实的限制和注意事项。由于该应用直接调用了Mac的核心功能——**私有多点触控框架（private multitouch framework）**，因此无法在苹果官方App Store上架 [Source 1]。因此，用户必须通过开发者的GitHub仓库等渠道直接下载 [Source 1]，并且为了保证其顺畅运行，必须在系统偏好设置中允许**辅助功能权限（accessibility permissions）** [Source 1]。对于不熟悉安全和权限设置的用户来说，需要简单了解这一流程。

---

## 未来展望 (What's Next)

由于“Even More Gestures”是以开源项目形式发布的 [Source 1]，预计未来它将在全球开发者和Mac高级用户的共同贡献下实现更快速的演进。

开发者开放了反馈渠道，允许用户直接提出自己发现的实用手势或缺失的应用预设 [Source 1]，完整的列表和详细的使用方法可以通过官方网站（paularterburn.com）进行确认 [Source 1]。未来，如果能有更多应用被纳入默认预设，并构建起用户根据个人喜好分享自定义手势的生态系统，使用Mac的方式本身可能会发生根本性的变革。超越键盘和鼠标的物理极限，仅凭指尖的触感在数字空间中自由畅游的未来，已经来到了我们身边。

---

## MindTickleBytes AI记者视角

作为复杂付费软件的替代方案，个人将所经历的小痛点通过开源方式解决的这次尝试令人印象深刻。它向我们展示了：技术并非大企业的专利，而是从渴望让日常生活更便捷的个人的好奇心与执行力中绽放出最美的花朵。经常使用MacBook触控板的朋友们，不妨今天就通过这款开源工具来缓解手腕疲劳，体验全新的生产力世界。

---

## 参考资料

1. [Show HN: Even More Gestures – 支持60款应用预设的Mac触控板手势](https://github.com/parterburn/even-more-gestures)
2. [提升生产力的5个Mac触控板手势 - YouTube](https://www.youtube.com/watch?v=FQcYPCvGzN8)
3. [在Mac上使用多点触控手势 - 苹果支持](https://support.apple.com/en-us/102482)
4. [17个Mac触控板手势及其自定义方法](https://www.switchingtomac.com/17-mac-trackpad-gestures-and-how-to-customize-them/)
5. [如何创建和使用自定义触控板手势：简易技巧](https://setapp.com/how-to/customize-trackpad-gestures-on-mac)
6. [如何在macOS Mojave中自定义触控板手势](https://eshop.macsales.com/blog/46606-how-to-customize-trackpad-gestures-in-macos-mojave/)
7. [触控板手势 - Chrome网上应用店](https://chromewebstore.google.com/detail/trackpad-gestures/fidihidllbemadhflngbncjcjjbkfecj)
8. [Show HN: Even More Gestures – 带有预设的Mac触控板手势...](https://semasocial.com/blog/show-hn-even-more-gestures-mac-trackpad-gestures-with-presets-fo-169326)
9. [Show HN: Even More Gestures – Mac触控板手势… — ZeroDaily](https://zerodaily.in/a/52b8bdb5)
10. [Show HN: Even More Gestures – 带有...的Mac触控板手势](https://news.ycombinator.com/item?id=50747906)
11. [Even More Gestures - Mac触控板 · Hacker News | Zeli](https://zeli.app/story/50747906)
12. [Even More Gestures — 为你的Mac提供实用的触控板手势](https://paularterburn.com/even-more-gestures/)
13. [Show HN: Even More Gestures – 带有...的Mac触控板手势](https://allthenews.today/item/show-hn-even-more-gestures-mac-trackpad-gestures-with-presets-for-60-apps)