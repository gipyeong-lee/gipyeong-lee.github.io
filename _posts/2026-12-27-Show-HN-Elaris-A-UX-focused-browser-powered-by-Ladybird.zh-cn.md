---
layout: post
title: "厌倦了 Chrome 和 Safari？由全新引擎驱动的网页浏览器 'Elaris'"
description: "了解摆脱了 Chromium 或 WebKit 限制、配备 Ladybird 引擎和 Rust 界面全新独立网页浏览器 Elaris 的背景与特点。"
summary: "Elaris 是一款全新的以 UX 为中心的浏览器，它不依赖 Chromium、WebKit 或 Gecko 等现有的大型引擎，而是结合了从头开始独立构建的 Ladybird 引擎与基于 Rust 的界面。"
tags: [Elaris, Ladybird, 网页浏览器, 开源, Arc浏览器]
image: 2026-12-27-Show-HN-Elaris-A-UX-focused-browser-powered-by-Ladybird.jpg
image_alt: "显示 Elaris 浏览器侧边栏、垂直标签页和简洁界面的画面"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "打破大型科技公司引擎垄断的 Ladybird 与将用户体验推向极致的 Arc 风格的结合，为网络生态系统注入了清新的活力。"
quiz:
  - question: "Elaris 浏览器所基于的网页引擎是什么？"
    choices: ["Chromium", "WebKit", "Ladybird"]
    answer: 2
    explanation: "Elaris 不依赖现有的 Chromium、WebKit 或 Gecko 等，而是基于从头开始重建的独立网页引擎 Ladybird 运行。"
  - question: "实现 Elaris 界面的编程语言及框架是什么？"
    choices: ["基于 Rust 的 ElarisUI", "基于 Python 的 Flask", "基于 JavaScript 的 Electron"]
    answer: 0
    explanation: "Elaris 的界面是通过衍生自 Rune 的浏览器专用框架 ElarisUI 使用 Rust 实现的。"
  - question: "Elaris 浏览器官方支持的操作系统（OS）环境是什么？"
    choices: ["仅限 Windows", "macOS 和 Linux", "iOS 和 Android"]
    answer: 1
    explanation: "Elaris 是一个为 macOS 和 Linux 环境提供原生支持的独立开源浏览器。"
lang: zh-cn
ref: 2026-12-27-Show-HN-Elaris-A-UX-focused-browser-powered-by-Ladybird
---

我们每天打开互联网时使用的网页浏览器，绝大多数都源自几个巨大的根基。谷歌的 Chrome、微软的 Edge、Naver Whale 等无数浏览器实际上都在底层运行着名为“Chromium”的相同引擎。苹果的 Safari 也同样使用名为“WebKit”的引擎。

试想一下，如果全世界几乎所有的建筑都仅凭两种设计图（Chromium 和 WebKit）建造，会发生什么情况？虽然每栋房子的花纹或颜色可能略有不同，但一旦发现巨大的结构性局限或安全漏洞，所有建筑都将不可避免地同时动摇。正是在打破这种垄断格局的背景下，一款完全从底层采用独创技术构建的全新网页浏览器诞生了。由 Oblique Co 开发的独立开源浏览器 **Elaris** 正是其中的主角 [来源 1, 来源 3, 来源 4, 来源 9, 来源 13]。

---

## 为什么这很重要？

对于大多数普通用户来说，可能会产生这样的疑问：“什么是网页引擎？是不是 Chromium 为什么很重要？”但这直接关系到我们所使用的数字世界的多元化与安全性。

打个比方，这就好比汽车市场上的所有品牌都只从两家汽车发动机制造商那里拿来零件，仅仅换个外壳进行销售。即便想尝试新颖的设计或独特的驾驶方式，只要发动机结构本身不允许，就根本无法实现。现有的网页浏览器生态系统也是如此。由于浏览器仅在由谷歌和苹果等少数大企业主导的引擎上发展，用户真正渴望的独特用户体验（UX）或别具一格的界面往往受到大企业政策或引擎局限的阻碍。

Elaris 完全排除了现有的庞大引擎，诞生于从头开始构建的独立开源网页引擎 **Ladybird** 之上 [来源 1, 来源 9, 来源 12]。在此基础上，它融合了近年来作为时尚便捷浏览器而备受欢迎的“Arc”风格用户界面感性 [来源 1, 来源 10, 来源 13]。也就是说，从在全新引擎上展开的全新浏览体验这一层面来看，它成为了为网页浏览器生态系统提供新选择的重要里程碑。

---

## 轻松理解：什么是浏览器的“引擎”与“界面”？

当我们在电脑或智能手机上浏览网页时，浏览器大致分为两个层面。

首先是 **引擎（Engine）**。简单来说，它就像汽车的“发动机舱”。当你访问网站时，它负责在屏幕上准确绘制文字和图像，并解析复杂的程序代码使其运转，是看不见的核心大脑。从零开始制作这个引擎需要数十年的专业知识和巨大的人力，因此在过去的几十年里，即使推出了新浏览器，通常也选择借用现有引擎。然而，Elaris 从这个发动机舱开始就搭载了全新开发的 **Ladybird** 引擎 [来源 1, 来源 9, 来源 12]。

其次是 **界面（Interface）**。就像汽车的“方向盘、挡位、仪表盘”一样，这是用户亲自用眼睛看、用手操作的空间。Elaris 基于以性能和安全性卓越而闻名的编程语言 **Rust** 构建了该界面 [来源 2, 来源 10, 来源 13]。特别是它通过使用衍生自 Rune 的浏览器专用框架 **ElarisUI**，为您呈现流畅且现代的用户体验 [来源 2, 来源 13]。

如果把这两者的结合打个比方，就好像摆脱了数十年来在同一家工厂生产的汽车底盘，以全新工艺打造发动机，并在其上方组装出能让驾驶员感到最舒适的面向未来的驾驶舱一样。

---

## 当前现状：超越 Alpha 测试，迈入公开 Beta (v0.2.0)

经过开发初期为一个月的 Alpha 测试期，Elaris 最近向世人推出了公开 Beta 版本 **v0.2.0** [来源 1, 来源 13]。

自社交平台和社区首次亮相（Show HN）以来 [来源 1, 来源 13]，它在开源开发平台 GitHub 上已经获得了 300 多个 Star，在开发者和早期采用者中引起了热烈关注 [来源 1]。目前 Elaris 支持的主要环境和功能如下：

- **支持操作系统**：为 macOS 和 Linux 环境提供原生支持 [来源 3, 来源 4, 来源 13]
- **核心 UI 布局**：垂直标签页（Vertical Tabs）以及固定在侧边栏的收藏网站（Pinned Sites）等，灵感来自近期热门浏览器（如 Arc）的便捷界面结构 [来源 4, 来源 13]
- **基本浏览器功能**：不仅具备简单的外观，还均衡配备了下载管理、历史记录（History）、会话恢复（Session Restore）等实际使用中必不可少的要素 [来源 3, 来源 13]

当然，由于目前仍处于初期版本，不可能做到十全十美。开发团队和社区也提示过，作为初期版本可能会发现一些 Bug [来源 1]，在兼容性或稳定性方面仍有需要打磨的地方。然而，基于完全独立的引擎能够推出如此高完成度的 Beta 版本本身，就是引发高度期待的原因。

---

## 未来会如何发展？

Elaris 与 Ladybird 引擎的发展轨迹为未来的网页技术生态系统发出了重要信号。因为这证明了在少数特定企业垄断网页标准与引擎生态系统的结构中，完全独立的开源引擎能够切实体现并交到用户手中。

对用户而言，这意味着未来除了 Chrome 或 Safari 之外，将有更广阔的选择空间去选择“既拥有自己想要的布局与感性，又在相对较大企业数据收集或政策中保持自由的独立浏览器”。预计随着未来 Bug 的修复和稳定性的提高，它将以 Linux 和 Mac 用户为中心，巩固更多的支持群体。

---

## MindTickleBytes 的 AI 记者视角

横渡互联网这片浩瀚海洋的船只，一直以来都被强迫呈现出大同小异的外形。然而，Elaris 和 Ladybird 的尝试展现了一种“我们要亲手制作航海工具”的独立挑战精神。当然，对于习惯了现有大型浏览器的便利性和完美兼容性的我们来说，立刻更换主力浏览器可能是一场冒险。尽管如此，蕴含着多样性与技术独立性的新浏览器的登场，或许正是让网页生态系统更加健康的维生素般的存在。在周末的下午，如果你想体验别样的浏览乐趣，不妨在 Mac 或 Linux 环境下轻松安装并体验一番 Elaris，这将会是一个不错的经历。

---

## 参考资料

1. [Show HN: Elaris – A UX focused browser powered by Ladybird](https://www.elarisbrowser.com/)
2. [GitHub - obliqueco/elaris:Elariswebbrowser· GitHub](https://github.com/obliqueco/elaris)
3. [Elaris:ARustBrowserBuilt onLadybird- Open Source Project...](https://reporank.net/en/repo/elarisbrowser-elaris.html)
4. [Oblique | Open Source Software &ElarisBrowser](https://www.obliqueco.com/)
5. [Show HN: Elaris – A UX focused browser powered by Ladybird](https://allthenews.today/item/show-hn-elaris-a-ux-focused-browser-powered-by-ladybird)
6. [Blog Elaris Browser Enters Public Beta With Ladybird Engine](https://cybora.tech/blog/elaris-browser-enters-public-beta-with-ladybird-engine-and-arc-style-layout)
7. [Elaris: A UX focused browser powered by Ladybird](https://aiinfomedia.com/tool/elaris)
8. [Independent Ladybird Browser Built On New Web Engine](https://techaeris.com/2025/12/04/ladybird-browser-built-new-web-engine/)
9. [Elaris browser: Ladybird engine in Rust, downloads - xerj.org](https://xerj.org/science/elaris-browser-ladybird-rust-download-calculator)
10. [Ladybird browser enters alpha on macOS and Linux | Magica](https://magica.com/news/ladybird-independent-browser-alpha)