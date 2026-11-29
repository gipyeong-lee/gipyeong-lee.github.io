---
layout: post
title: "在布满灰尘的 CD-ROM 中重生的 1995 年互联网：由独立开发者构建的独立网页归档项目 'Archive95'"
description: "介绍数字考古项目 Archive95，它从老旧的 CD-ROM 和浏览器缓存中发掘并恢复了连自动爬虫都未曾记录的 1996 年以前的早期网页。"
summary: "讲述独立归档项目 Archive95 的故事，它从 37 张旧 CD-ROM 和备份磁盘中发掘了自动网页爬虫时代之前消失的 1996 年以前的网页历史，并将其复活为 26 万多个页面。"
tags: [互联网历史, 数字归档, 网页历史, Archive95, 开源]
image: 2026-11-29-Show-HN-Archive95-an-independent-archive-of-the-early-web.jpg
image_alt: "象征性地表现了 20 世纪 90 年代早期网页在老旧电脑屏幕上恢复并呈现的图形"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "该项目通过一名开发者 5 年的执着，恢复了连巨头平台和自动化算法都错过的 20 世纪 90 年代早期网页的纯粹性。这不仅是一项技术成就，更是一次打捞人类被遗忘的数字遗产的珍贵数字考古之旅。"
quiz:
  - question: "Archive95 与大型归档库 Wayback Machine 区别开来的核心资料收集方式是什么？"
    choices:
      - "通过互联网自动爬虫程序进行实时页面收集"
      - "从老旧的 CD-ROM、网页浏览器缓存和备份磁盘中精确恢复并汇总数据"
      - "自动备份用户最近撰写的博客文章"
    answer: 1
    explanation: "Wayback Machine 主要依赖自动网页爬虫，而 Archive95 则是通过对手工恢复没有爬虫时期的 CD-ROM、浏览器缓存和备份磁盘等进行收集而建立的。"
  - question: "Archive95 的开发者伊恩·埃德蒙兹（Ian Edmonds）指出哪个时期遭遇了最严重的保存空白，并将其作为专注点？"
    choices:
      - "2010 年智能手机普及之后"
      - "2000 年代互联网泡沫破裂时期"
      - "自动化爬虫技术成熟之前的 1996 年以前的早期"
    answer: 2
    explanation: "在 Wayback Machine 的自动收集全面展开之前的 1996 年以前，其历史保存状态非常脆弱，Archive95 正是专注于填补这一时期的空白。"
  - question: "Archive95 支持的独特兼容性功能之一是什么？"
    choices:
      - "支持连接 1990 年代初的复古网页浏览器，如 'Cello' 等"
      - "支持最新虚拟现实（VR）设备的专属 3D 渲染"
      - "利用人工智能的自动网站生成功能"
    answer: 0
    explanation: "Archive95 的设计不仅支持现代浏览器，还支持 1990 年代初出现的老式网页浏览器（如 Cello），理论上甚至支持 1991 年最初的 WorldWideWeb 浏览器连接。"
lang: zh-cn
ref: 2026-11-29-Show-HN-Archive95-an-independent-archive-of-the-early-web
---

# 连谷歌和 Wayback Machine 都不曾知晓的 1995 年互联网回来了？一位开发者的奇迹般数字考古

大家是否曾想象过，大约 30 年前，互联网这一未知的全新世界首次向公众展示时，人们究竟在浏览什么样的网页？那个时候没有智能手机，也没有在搜索栏里敲入一个词就能涌出数亿条信息的谷歌。人们在电脑屏幕上点击划着蓝色下划线的超链接（Hyperlink，点击即可跳转至其他文档的连接通道），探索着伴随发出“哔——”声的电话线调制解调器（Modem）那端的世界。

然而遗憾的是，那个时期的网页大多消失得无影无踪。当我们今天寻找互联网的过去时，首先想到的巨大数字图书馆——**Wayback Machine（自动收集并保存全球网站历史记录的非营利数字存储库）**，也是在 1996年前后才开始正式收集的 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。那么，在 1996 年之前，网页初次萌芽那个纯真年代的记忆，难道就这样永远消失在数字黑暗之中了吗？

令人惊叹的是，一位开发者的执着坚持将这段被遗忘的历史从“坟墓”中挖掘并复活了。开发者伊恩·埃德蒙兹（Ian Edmonds）从 2021 年开始，历时约 5 年，仔细搜寻了废弃的老旧电脑零件、古董 CD-ROM 以及被遗忘的备份磁盘，恢复了 268,205 个早期网页和媒体文件，并向公众推出了独立网页归档项目 **'Archive95'** [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/), [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]。这不是由大企业或政府机构，而是由单枪匹马的个人所创造的这一令人惊叹的独立网页归档项目，其全貌将为您通俗易懂地呈现。

---

## 这为什么重要？ (Why It Matters)

我们常常习惯于相信“互联网上发布过的内容永远不会被删除”。但从技术的角度来看，这只能算对了一半。相反，互联网是一个比人类发明的任何记录媒介都更容易被擦除和破坏的脆弱空间。一旦服务器无力支付费用而断电、域名到期，或是运营商将硬盘格式化，其中包含的文字和照片就会瞬间烟消云散。学术界将这种现象称为**“数字消亡”**，或是由于历史数据全部丢失而导致后人无法回溯历史的**“数字黑暗时代”**。

当然，互联网档案馆（Internet Archive）运营的 Wayback Machine 等优秀项目确实存在 [[InternetArchive: Digital Library of Free & Borrowable Texts, Movies...](https://archive.org/)]。然而，Wayback Machine 的运行原理从根本上植根于**自动爬虫（Automated Crawler，自动阅读网页文档并顺着链接抓取并保存的机器人程序）** [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。也就是说，这是一种机器人在互联网海洋中忙碌穿梭，像拍照一样记录当前开放页面的方式。

问题在于，在自动化爬虫全面展开之前的**1996 年之前的网页** [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。在那个时期，几乎没有自动抓取网页文档的机器人系统，使用互联网的人也寥寥无几。因此，从 1991 年第一个网页诞生到 1995 年期间的网站，要么没有被 Wayback Machine 的雷达捕捉到，要么即使捕捉到了，其数据也极其微小 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。 

Archive95之所以能深深打动我们，原因就在于此。它通过纯粹的**“手工数据挖掘”**而非自动化程序，填补了主流归档未能触及或技术上无法记录的那段时期的空白 [[About Archive95](https://archive95.net/about), [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。这就好比为证明互联网这棵巨树的根系是如何延伸的而补齐了那本失落历史书的第一页。

---

## 轻松理解 (The Explainer)

那些早已消失的互联网地址，究竟是如何在 30 年后的今天被复活的呢？为了方便不熟悉技术的读者理解，我用两个亲切的比喻来解释。

### 1. 街景拍摄车 vs 阁楼相册发掘

打个比方，Wayback Machine 和 Archive95 的区别，就像是**“街景拍摄车”**与**“发掘阁楼相册”**的区别。

Wayback Machine 就像是一辆最新的街景车，在车顶装上相机，定期在全城的街道上巡逻，拍摄街景。自 1996 年汽车开始行驶以来，社区的面貌被相对密集地保留在了照片中。但是，在该汽车问世之前的 1995 年之前的小巷风景，无论怎么翻找，也不可能被那台相机拍摄到 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

相比之下，创建 Archive95 的伊恩·埃德蒙兹并没有拿着相机去街上巡逻，而是翻找了即将拆迁的老房子阁楼和跳蚤市场。在 20 世纪 90 年代中期，由于互联网速度太慢，人们会将网页内容、有用的软件或互联网目录整盘刻录到 **CD-ROM** 上，作为计算机杂志的附录分发或出售 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/), [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]。此外，当时人们使用的电脑硬盘角落里，完好无损地沉睡着为了让用户能够快速重新访问之前浏览过的页面而保存的**浏览器缓存（Browser Cache，网页冲浪期间下载的临时文件存储库）**以及备份磁盘 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/), [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]。

开发者获取了总共 37 个这些被遗弃的 CD-ROM 和布满灰尘的备份磁盘来源，将里面如同冷冻人般被冻结的网页文件和图片一一提取并恢复 [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]。虽然街景车错过了，但他们找回了生动保存在某人旧相册里的 20 世纪 90 年代初期的真实风景。

### 2. 像拼接破碎瓷器一样恢复的 26 万个数字碎片

这样发掘出来的数据不仅仅是堆放着旧文件的压缩包。网页是一个复杂的结构体，不仅有文字，还错综复杂地交织着背景图、图标、通往其他页面的超链接等。30 年前的缓存文件或 CD-ROM 中的资料，其链接地址损坏或文件名混杂的情况比比皆是。

伊恩·埃德蒙兹就像博物馆文物修复专家拼接破碎的白瓷碎片一样，对这些破碎的文件进行了精确恢复 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。通过这种方式复活的文件高达 **268,205 个** [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine), [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

---

## 想象一下：如果乘上时间机器进入 1995 年的互联网？

让我们在脑海中勾勒一个具体的情景。

> **想象一下。**  
> 那是 1995 年深秋的一个晚上。坐在灰色的厚重显示器前，听着 Windows 95 的开机声音。撕开在电脑店买的杂志封底塑料包装，将闪烁着银光的附录 CD-ROM 放入驱动器。驱动器发出“嗡嗡”的转动声，显示器屏幕上打开了色彩斑斓、略显粗糙的按钮和灰色背景的网页浏览器。
> 
> 当时的人们会发布什么样的内容呢？那还是一个既没有华丽视频、也没有闪烁 Flash 动画的时代。大学研究员们发布的简朴研究介绍文章、刚刚踏入互联网门槛的同好们的纯粹自我介绍、将自己喜欢的乐队专辑发售消息用粗糙的表格（Table）标签整理出来的页面，填满了整个屏幕。

访问 Archive95 网站，你就能获得仿佛乘上时间机器穿梭回到 30 年前那一刻的体验 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。 

---

## Archive95 网站包含哪些特殊功能？

如果仅仅是将文件堆放在仓库里，这个项目可能不会赢得全球开发者社区的热烈赞誉。开发者亲自开发了精密的功，让用户能够在现代网页中，甚至以 30 年前的老旧方式探索这些庞大的记录 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

1. **检索全文的全文本搜索（Full-text Search 工具）**  
   这并非只有知道过去网址才能查阅的简单列表。只要在搜索栏中输入文档正文中的特定单词、人名或事件，就能立即找到包含该文本的 20 世纪 90 年代初期的网页 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

2. **按域名划分的目录浏览器（Directory Browser）**  
   这是一个系统化的浏览器，允许用户像打开文件夹一样，按当时存在的网站域名地址逐一浏览内容 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

3. **是谁链接了这个页面？反向链接查看器（Backlink Viewer）**  
   当拥有某个特定的网页 URL 时，可以追溯当时其他哪些网站推荐并悬挂了该网址 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。通过这一点，可以直观地理解 20 世纪 90 年代初的网民们是通过什么路径在网页中航行的，以及网站之间的连接网生态系统。

4. **甚至可以用 30 年前的元老级浏览器访问！（复古浏览器兼容性）**  
   这是该项目中技术上最令人惊叹的点之一。由于现代网页服务器要求安全标准（HTTPS 等）和最新的技术规范，用 20 世纪 90 年代初使用的古代浏览器程序根本无法连接。  
   但 Archive95 的设计使得用户不仅可以通过 90 年代初出现的传奇图形浏览器 **'Cello（切洛）'** 连接，理论上甚至可以使用蒂姆·伯纳斯-李（Tim Berners-Lee）于 1991 年创建的首个浏览器 **'WorldWideWeb'** 直接连接到服务器 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。据开发者介绍，在全球范围内，支持这种极早期复古浏览器连接的网站，除了历史悠久的归档网站之一 `floodgap.com` 之外，几乎是独一无二的 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

此外，开发者还以**开源（Open Source，将程序的蓝图源代码免费且透明地公开给公众的方式）**的形式将网页服务器代码公开在 GitHub 上，以便其他研究人员和开发者能够自由研究和利用该系统 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

---

## 当前现状 (Where We Stand)

Archive95 自 2021 年启动以来，经过了持续的试错和改进过程，开发者伊恩·埃德蒙兹表示，他在过去的一年里终于完成了稳固且稳定的技术基础 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。 

目前 Archive95 保存的规模如下：
- **保存的总页面及媒体文件数**：268,205 个 [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine), [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]
- **发掘使用的数据来源**：37 个独立的旧 CD-ROM、缓存存储库及备份媒体 [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]
- **远程备份数据保存**：该项目的数据同时也备份并连结到了世界最大数字图书馆 Internet Archive 的数据存储库目录中，得以安全保存 [[archive95-web-data directory listing](https://archive.org/download/archive95-web-data/)]。

然而，客观上的局限性也同样存在。该项目并未包含 20 世纪 90 年代初期存在的“所有”网页。由于它是对 37 个特定来源中物理幸存下来的数据进行精确恢复的，因此未包含在这些来源中的当时无数其他网站仍然属于未知领域 [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine), [Data Sources - archive95.net](https://archive95.net/sources/)]。开发者也坦诚地表示，该项目并不是为了完全取代现有的庞大 Wayback Machine，而是旨在扮演填补 Wayback Machine 触及不到领域的可靠**“辅助备份与伙伴（Companion/Backup）”**角色 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

---

## 未来走向 (What's Next)

随着 Archive95 为世人所知，数字保护领域正吹起一股清新的风。该项目的最终导向非常明确。

首先，**拓宽人类对历史上在记录保护方面暴露出最大脆弱性的 1996 年以前早期网页的集体理解** [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。在互联网商业化之前，对于研究充满学术目的和纯粹好奇心的早期网页社区的沟通方式与文化形态的历史学家和研究人员来说，这个归档将是非常宝贵的第一手史料。

其次，**构建降低对巨大单一存储库依赖的独立归档生态系统**。无论多么巨大的公共图书馆，也无法完全摆脱技术故障、黑客攻击或火灾等威胁。像 Archive95 这样以不同来源和方式保存数据的独立项目越多，人类的数字遗产就能得到更安全、更坚固的保护 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

第三，持续扩展古代浏览器模拟和数据发掘。开发者将继续进行研究，以成功实现尚未完全实现的 1991 年最初 WorldWideWeb 浏览器模拟，并继续添加藏在世界各地角落里的其他复古数据源 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

---

## AI 的视角 (MindTickleBytes AI 记者视角)

如今我们面对的互联网由华丽的算法和庞大的平台企业所主导，但 30 年前网页的最初几页，却完全是由个人希望分享知识、渴望连接的朴素纯真热情所填满的。 

一位开发者用 5 年时间像用镊子夹起般恢复废弃的 CD-ROM 和布满灰尘的缓存碎片的 Archive95，温柔地照亮了被便捷的自动化技术阴影所掩盖的数字历史盲区。该项目正静静地证明着：无论技术如何耀眼地发展，最终守护过去珍贵记忆并将其传递到未来的力量，并非机器的算法，而是始于某个个体的执着与爱意。

---

## 参考资料

1. [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)
2. [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)
3. [About Archive95](https://archive95.net/about)
4. [Data Sources - archive95.net](https://archive95.net/sources/)
5. [InternetArchive: Digital Library of Free & Borrowable Texts, Movies...](https://archive.org/)
6. [archive95-web-data directory listing](https://archive.org/download/archive95-web-data/)