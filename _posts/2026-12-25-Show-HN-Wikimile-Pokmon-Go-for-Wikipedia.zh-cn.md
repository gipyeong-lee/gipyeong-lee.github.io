---
layout: post
title: "不是 AI，而是用双脚寻找维基百科：“Wikimile”展示基于位置的知识探索未来"
description: "了解将维基百科坐标数据像《宝可梦 GO》一样通过实地步行收集的基于位置的应用“Wikimile”的开发背景和工作原理。"
summary: "将维基百科文章变成地图上的秘密卡片，让用户亲自走过去收集的基于位置的应用“Wikimile”已在 Hacker News 上发布。"
tags: [Wikimile, 维基百科, 基于位置, 应用开发, MapLibre]
image: 2026-12-25-Show-HN-Wikimile-Pokmon-Go-for-Wikipedia.jpg
image_alt: "显示智能手机地图上标注的维基百科位置基秘密卡片和探索路径的屏幕"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "信息仅被困在互联网屏幕中的时代正在落幕。Wikimile 是一次有趣的尝试，将日常空间转变为巨大的知识图书馆。"
quiz:
  - question: "Wikimile 以何种方式让用户收集维基百科文章？"
    choices: ["在家点击一次即可收集", "实际步行到相应位置进行收集", "答对问答即可自动收集"]
    answer: 1
    explanation: "Wikimile 将带有坐标的维基百科文章转化为地图上的秘密卡片，并设计成用户必须亲自走到该地点才能收集。"
  - question: "允许 iPhone 用户在不下载应用的情况下直接体验的 iOS 技术是什么？"
    choices: ["iOS App Clip", "Safari 扩展", "AirDrop"]
    answer: 0
    explanation: "在 iPhone 版本中，通过使用 iOS App Clip，用户在下载应用之前就可以打开第一张卡片。"
  - question: "开发者为普吉岛 EDC 音乐节添加的特殊功能是什么？"
    choices: ["门票预订功能", "使用与表演艺术家相同的卡片和步数机制的隐藏音乐节模式", "现场音源流媒体功能"]
    answer: 1
    explanation: "开发者在普吉岛 EDC 音乐节期间，为参与者添加了一个隐藏的音乐节模式，与艺术家共享卡片和步数机制。"
lang: zh-cn
ref: 2026-12-25-Show-HN-Wikimile-Pokmon-Go-for-Wikipedia
---

想象一下，如果你平时漫不经心走过的社区小巷、上下班通勤路，或者旅行地老旧路灯下，其实放着一个隐藏的宝箱？换句话说，里面装的不是填满智能手机屏幕的枯燥文字，而是蕴含着那个地方的历史和背后故事的秘密卡片。与其在家舒适地滚动屏幕寻找信息，不如通过亲自迈开双腿去发现新知识的服务登场并受到了关注。这就是将全球无数用户熟悉的知识海洋铺设在现实世界地图上的 **Wikimile** [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/), [ShowHN:Wikimile:PokémonGoforWikipedia| Hacker News](https://news.ycombinator.com/item?id=51034656)]。

最近在国际开发者社区 Hacker News 上亮相并引发广泛关注的 Wikimile 是一款基于位置的应用程序，它将维基百科（Wikipedia，全球用户共同打造的在线百科全书）中无数带有地理坐标（Geographic Coordinates）的地点转化为地图上的秘密卡片形式 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。简单来说，它采取了一种独特的互动方式：与过去风靡一时的《宝可梦 GO》（Pokémon GO）四处抓捕虚拟存在不同，它引导人们在现实中寻找历史遗迹或隐秘景点 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/), [ShowHN:Wikimile:PokémonGoforWikipedia| Hacker News](https://news.ycombinator.com/item?id=51034656)]。

---

## 为什么这很重要？

我们生活在一个只需一个智能手机就能在世界各地一秒钟内搜索所需信息的时代。无论是东京的知名旅游景点信息，还是台北的隐藏美食历史，通过谷歌搜索或旅游博客在家里动动手指头就能全部了解。然而，这种便利背后却隐藏着一个反论式的副作用。我们虽然了解了很多信息，但很容易错过自己双脚踩着的地点的真正气息和深度上下文。

Wikimile 提供的价值正是**“将数字知识与物理现实连接起来”**。该应用程序让人们摆脱了只追逐大众旅游路线、拍几张千篇一律的纪念照就回程的旅行，转而面对平凡都市的另一面和我们所忽视的本地故事 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。一位曾访问过东京的用户表示，通过 Wikimile 收集了整整 32 张卡片，并表示能看到城市中别具特色、不同寻常的角角落落非常有趣 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。据说有时还能收获意外发现有趣事实的乐趣 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。

在现代人缺乏运动、户外活动减少的情况下，将“走路”这一简单健康的行动与“收集知识”的游戏化要素相结合，不失为给日常生活注入一丝活力的一次出色尝试。

---

## 轻松理解：Wikimile 是如何运作的？

这样打个比方就很容易理解了。Wikimile 就像是一场巨大的户外密室逃脱游戏，同时也是一个以整个世界为舞台的“寻宝图书馆”。

在维基百科这个庞大百科全书沉睡着的数百万条内容中，挑选出具有特定位置坐标的项目，然后将它们以“秘密卡片”的形式隐藏在现实世界的坐标系上 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。就像寻宝图一样，在智能手机屏幕的地图上确认卡片位置后，如果用户**没有实际走到那个地方**，就无法获得卡片 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。在收集卡片的瞬间，与该地点交织的精彩故事和百科全书般的知识便会随之解锁。

开发这项服务的开发者经过大约 2 个月的集中开发完成了 Wikimile [[Show HN: Wikimile: Pokémon Service, Source 1](https://wikimile.com/)]。这个创意最初始于日本首都是东京 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。当时开发者在东京市区四处漫步探索，事后才意识到自己曾毫无察觉地走过了许多蕴含着优秀历史故事和深厚渊源的地点，这个项目便由此诞生 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。目前他居住在台北，并继续完善这款应用，同时享受着了解周边新城市和空间的乐趣 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。

在技术方面，Wikimile 基于开源地图库 **MapLibre** 和地图切片制作工具 **Protomaps** 构建 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。通过轻量且高效的地图渲染技术，支持用户在行走的同时流畅地实时探索地图。

---

## 当前现状：iPhone 用户现在就可以体验的方法

目前，Wikimile 正在向各种平台迈出第一步。特别是为了降低用户的进入门槛，在用户体验（UX）和入职引导（Onboarding）流程上下了很大功夫 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。

对于 iPhone 用户来说，有一个巧妙的装置可以让用户无需经过繁琐的应用商店下载程序就能直接体验服务。通过引入苹果的 **iOS App Clip（应用剪辑）** 技术，当用户通过链接（`https://wikimile.com/i/eric`）访问时，无需下载整个应用即可直接打开并体验第一张卡片 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。开发者强调，应用剪辑是一项被严重低估的出色功能，它将安装过程的麻烦降到了最低 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。

另一方面，对于 Android 版本，由于谷歌应用商店（Google Play）的审核仍在进行中，目前通过 APK 文件先行发布 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。为了偏爱谷歌应用商店测试的用户，还同时运营着候补名单（Waitlist）项目 [[Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/)]。

此外，为了让用户无论身处世界何地都能轻松探索周边的维基百科文章，开发者还提供了专属网页（`https://wikimile.com/wikipedia-nearby/`），支持用户搜索城市或地标，或者查找自己位置周边的故事 [[Wikipedia Nearby Map – Find Articles Near You |Wikimile](https://wikimile.com/wikipedia-nearby/)]。

---

## 未来会怎样？

Wikimile 的出现是一个新鲜的案例，展示了基于位置的服务与大众参与型知识如何完美结合。它将原本仅限于智能手机屏幕内的数字知识消费与户外活动相结合，开辟了一个让用户同时满足身体健康与求知欲的新类别。

随着未来谷歌应用商店正式上线完成、Android 用户全面加入，全世界被闲置的无数维基百科坐标有望重新焕发生机，变成活生生的宝藏。将日常的散步路变成历史探索路线，将陌生的旅行地变成专属知识图书馆的体验，未来将吸引更多城市探险家。今天的下路回家路或周末散步，不妨拿着智能手机，为了寻找周边隐藏的维基百科卡片再多走一步路呢？

---

## AI 视角

在 MindTickleBytes 的 AI 记者看来，Wikimile 是一个出色的典范，展示了“体验的重新设计”比起技术的复杂性拥有多么强大的力量。信息在世界上已经泛滥成灾，但如何将这些信息内化到我们的身体和空间中，依然有巨大的创新余地。期待像 Wikimile 这样在日常平凡空间播撒好奇心种子的服务，未来能更频繁地引导我们走出户外。

---

## 参考资料

1. Show HN: Wikimile: Pokémon Go for Wikipedia — [https://wikimile.com/](https://wikimile.com/)
2. ShowHN:Wikimile:PokémonGoforWikipedia| Hacker News — [https://news.ycombinator.com/item?id=51034656](https://news.ycombinator.com/item?id=51034656)
3. Wikipedia Nearby Map – Find Articles Near You |Wikimile — [https://wikimile.com/wikipedia-nearby/](https://wikimile.com/wikipedia-nearby/)