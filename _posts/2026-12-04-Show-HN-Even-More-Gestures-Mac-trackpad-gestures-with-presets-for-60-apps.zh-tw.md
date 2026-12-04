---
layout: post
title: "MacBook 觸控板變成魔杖？用單指掌握 60 個熱門 App 的方法"
description: "無需繁複設定，即可透過 MacBook 觸控板完美控制 60 多個熱門 App 的開源 App「Even More Gestures」全解析"
summary: "由開發者 Paul Arterburn 發布的「Even More Gestures」是一款免費開源的選單列 App，讓使用者能在 Chrome、ChatGPT 等 60 多個 App 中直接使用旋轉、雙指開合與滑動手勢。"
tags: [Mac, Trackpad, Productivity, OpenSource, EvenMoreGestures]
image: 2026-12-04-Show-HN-Even-More-Gestures-Mac-trackpad-gestures-with-presets-for-60-apps.jpg
image_alt: "在 MacBook 觸控板上以手指手勢流暢操作畫面的樣子"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "這是一個極佳的開源專案，剝離了複雜的工具設定，讓任何人都能立即提升生產力。它展現了開發者如何透過解決微小的痛點，來改變全球 Mac 使用者的日常生活。"
quiz:
  - question: "「Even More Gestures」App 是開發者為了消除使用哪種工具時遇到的不便而製作的？"
    choices: ["BetterTouchTool", "Keyboard Maestro", "Alfred"]
    answer: 0
    explanation: "開發者 Paul Arterburn 為了克服以往笨重使用 BetterTouchTool 所經歷的繁複設定過程，因而製作了這個 App。"
  - question: "為什麼「Even More Gestures」無法在 Mac App Store 上架？"
    choices: ["因為它是付費 App", "因為它使用了私有多點觸控框架 (private multitouch framework)", "並非違反蘋果安全政策，而是開發者單純不想註冊"]
    answer: 1
    explanation: "由於此 App 使用了 Mac 的私有多點觸控框架 (private multitouch framework)，因此無法在 App Store 上架，需要額外下載並授權輔助使用權限。"
  - question: "下列關於此 App 所提供的基本手勢說明，何者正確？"
    choices: ["雙指旋轉切換分頁", "四指點擊結束 App", "姆指滑動調整螢幕亮度"]
    answer: 0
    explanation: "「Even More Gestures」提供直覺的基本手勢，例如以雙指旋轉 (twist) 切換分頁、以雙指開合關閉或開啟分頁等。"
lang: zh-tw
ref: 2026-12-04-Show-HN-Even-More-Gestures-Mac-trackpad-gestures-with-presets-for-60-apps
---

想像一下。你正將放在桌上的 MacBook 畫面連接到巨大的螢幕或電視上使用 [Source 11]。這是個忙碌的下午，你正忙著編寫文件、瀏覽網頁，並開著人工智慧聊天機器人的視窗進行對話。你有沒有曾經為了移動散落畫面各處的視窗、關閉小型分頁、呼出隱藏的側邊欄，而忙碌地移動滑鼠，或是雙手並用按下複雜的鍵盤快捷鍵組合，導致手指打結的經驗？螢幕越寬，移動滑鼠游標的距離就越遠，哪怕是微小的視窗操作也很容易累積疲勞感。

身為 Mac 使用者，大家都非常清楚觸控板 (Trackpad) 平滑的多點觸控手勢有多麼強大。只要幾隻手指就能翻頁、放大畫面、切換桌面，這是滑鼠無法取代的 Mac 獨特魅力。然而可惜的是，這項手勢的魔法過去僅限於 Mac 的基本介面或少數 App，在我們每天使用的數十個第三方 App 中，依然必須死記各種不同的快捷鍵。 

為了打破這種令人沮喪的窘境，擁有數十年軟體開發經驗的開發者 Paul Arterburn 帶來了一個令人驚喜的禮物 [Source 1]。這就是能將 Mac 觸控板潛能發揮到極致的免費開源選單列 App——**「Even More Gestures」** [Source 12]。

---

## 為什麼這很重要？ (Why It Matters)

對於在電腦前度過一整天的現代上班族和創作者來說，「時間」與「手腕的疲勞」是最寶貴的資源。在畫面上尋找選單、用滑鼠對準微小的關閉分頁按鈕、雙手並用按下鍵盤快捷鍵等動作，一天之內就會重複數百次 [Source 11]。 

減少這種微小的阻力 (friction) 才是真正的生產力提升。比方說，就像新買的樂器已經完全調音完畢，一開箱就能彈奏出優美的音樂一樣。過去，Mac 使用者為了強大的手勢自訂功能，一直以來都必須使用像「BetterTouchTool」這類付費的高階工具 [Source 1]。然而，這些工具雖然功能龐大，使用者卻必須親自從頭到尾將手勢與快捷鍵進行對應，經歷繁複且乏味的設定過程 [Source 1]。 

「Even More Gestures」讓使用者無需親自動手進行繁複設定，即可直接將經過驗證的直覺預設值套用到 60 多個熱門 App 中 [Source 10]。這個能保護開發者手腕並大幅提升工作速度的工具，將日常電腦使用的品質提升到了嶄新境界。

---

## 輕鬆理解：指尖上展開的魔法 (The Explainer)

理解「Even More Gestures」的運作方式並不難。簡單來說，這個 App 就像是一位「翻譯官」，將我們操作智慧型手機螢幕時那種直覺的身體動作，與電腦複雜的指令連結起來。就像指揮家在樂團前輕輕揮舞指揮棒來調控音樂的流向一樣，你的手指動作在 MacBook 觸控板上就會直接轉換為畫面的動作。

開發者 Paul Arterburn 根據自己長期實際使用並認為最有效率的動作進行了嚴格的設計 (opinionated) [Source 1]。具體的運作方式如下：

- **旋轉 (Twist)**：用兩根手指在觸控板上輕輕扭轉，就能快速切換網頁瀏覽器或文件的分頁 [Source 1, Source 12]。
- **雙指開合與展開 (Pinch & Spread)**：雙指併攏即可俐落關閉雜亂開啟的分頁，張開則能開啟新分頁 [Source 1, Source 12]。
- **四指滑動 (Four-finger swipe)**：用四根手指輕輕一揮，各個 App 隱藏的側邊欄就會平滑地出現與消失 [Source 1, Source 12]。
- **三指點擊 (Three-finger click)**：在連結上用三根手指用力點擊，就能立即在新分頁中打開連結 [Source 1, Source 12]。

這一切過程都不需要在繁雜的設定選單中翻找，在安裝 App 的瞬間，便會自然而然地成為指尖熟悉流暢的動作。

---

## 現狀：與 60 多個 App 相遇的觸控板進化 (Where We Stand)

目前「Even More Gestures」已原生支援 Google Chrome、Apple 蘋果地圖 (Maps)、AI 對話工具 ChatGPT 等我們在日常中最常使用的 60 多個熱門應用程式 [Source 10, Source 12, Source 14]。 

開發者 Paul Arterburn 表示，自己在 Claude 等 AI 工具的協助下，將以網頁為主的開發技能擴展到原生 Mac App 開發，從而完成了這個工具 [Source 1]。這項專案源自於身邊同事看到他在 Mac 畫面上超高速穿梭時好奇詢問「你是怎麼移動得這麼快的？」，他便將這份訣竅毫無保留地以開源形式分享給全世界 [Source 1]。

不過，在使用這個強大工具時，有一些現實的限制與注意事項。由於此 App 直接運用了 Mac 的核心功能——**私有多點觸控框架 (private multitouch framework)** 來運作，因此無法在蘋果官方 App Store 上架 [Source 1]。因此，使用者必須透過開發者的 GitHub 儲存庫等管道直接下載 [Source 1]，並且為了確保運作順暢，必須在系統設定中允許**輔助使用權限 (accessibility permissions)** [Source 1]。對安全性和權限設定不熟悉的使用者需要稍微熟悉一下這個流程。

---

## 未來發展會如何？ (What's Next)

由於「Even More Gestures」是以開源專案的形式發布的 [Source 1]，預期未來透過全球開發者與 Mac 進階使用者的共同貢獻，將會以更快的速度進化。 

開發者也開放使用者主動提出自己發現的實用手勢或遺漏的 App 預設值 [Source 1]，完整的清單與詳細使用方法可透過官方網站 (paularterburn.com) 查詢 [Source 1]。未來若有更多 App 被納入預設設定，並建立起使用者分享量身打造自訂手勢的生態系，使用 Mac 的方式本身可能會發生根本性的改變。超越鍵盤與滑鼠的物理極限、僅憑指尖的觸感就能在數位空間中自由遨遊的未來，已經悄悄來到我們身邊。

---

## MindTickleBytes AI 記者視角

以複雜付費軟體的替代方案出發，將個人遇到的微小不便透過開源形式解決的這次嘗試讓人印象深刻。它向我們證明了技術並非大型企業的專利，而是透過渴望讓日常生活更便利的個人的好奇心與執行力，實現最美好的發展。如果你經常使用 MacBook 觸控板，強烈建議你今天就透過這款開源工具來減輕手腕疲勞，並體驗全新的生產力世界。

---

## 參考資料

1. [Show HN: Even More Gestures – Mac trackpad gestures with presets for 60 apps](https://github.com/parterburn/even-more-gestures)
2. [5 Mac Trackpad Gestures for Productivity - YouTube](https://www.youtube.com/watch?v=FQcYPCvGzN8)
3. [Use Multi-Touch gestures on Mac - Apple Support](https://support.apple.com/en-us/102482)
4. [17 Mac Trackpad Gestures and How To Customize Them](https://www.switchingtomac.com/17-mac-trackpad-gestures-and-how-to-customize-them)
5. [How to create and use custom trackpad gestures: Easy hacks](https://setapp.com/how-to/customize-trackpad-gestures-on-mac)
6. [How to Customize Trackpad Gestures in macOS Mojave](https://eshop.macsales.com/blog/46606-how-to-customize-trackpad-gestures-in-macos-mojave)
7. [Trackpad Gestures - Chrome Web Store](https://chromewebstore.google.com/detail/trackpad-gestures/fidihidllbemadhflngbncjcjjbkfecj)
8. [Show HN: Even More Gestures – Mac trackpad gestures with...](https://semasocial.com/blog/show-hn-even-more-gestures-mac-trackpad-gestures-with-presets-fo-169326)
9. [Show HN: Even More Gestures – Mac trackpad gestures… — ZeroDaily](https://zerodaily.in/a/52b8bdb5)
10. [Show HN: Even More Gestures – Mac trackpad gestures with ...](https://news.ycombinator.com/item?id=50747906)
11. [Even More Gestures - Mac trackpad · Hacker News | Zeli](https://zeli.app/story/50747906)
12. [Even More Gestures — Useful trackpad gestures for your Mac](https://paularterburn.com/even-more-gestures/)
13. [Show HN: Even More Gestures – Mac trackpad gestures with ...](https://allthenews.today/item/show-hn-even-more-gestures-mac-trackpad-gestures-with-presets-for-60-apps)