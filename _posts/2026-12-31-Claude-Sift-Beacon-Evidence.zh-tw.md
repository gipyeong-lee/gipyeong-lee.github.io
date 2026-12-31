---
layout: post
title: "我分享的秘密對話外洩？Claude 桌面應用程式「詐欺追蹤器」爭議全貌"
description: "深入剖析安全研究人員在 Claude 桌面應用程式中所發現的第三方詐欺追蹤器 Sift、CNAME 隱蔽（CNAME cloaking）以及隱私外洩證據。"
summary: "探討安全研究結果指出 Claude 桌面應用程式在背景將使用者帳號 ID、硬體指紋及私人對話標題傳送至外部詐欺追蹤器的事件及其影響。"
tags: [AI安全, Claude, 隱私, Anthropic, Sift]
image: 2026-12-31-Claude-Sift-Beacon-Evidence.jpg
image_alt: "電腦畫面上顯示的安全分析資料與象徵隱私保護的視覺插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "企業防範違規使用者之目的與隱私保護之間的透明界線設定，已成為 AI 服務信任的核心課題。"
quiz:
  - question: "在 Claude 桌面應用程式中發現的第三方詐欺追蹤工具名稱是什麼？"
    choices: ["Sift", "Umber Finch", "Glistening Summit"]
    answer: 0
    explanation: "安全研究人員發現的工具是用於詐欺與濫用偵測目的的第三方追蹤器 Sift。"
  - question: "Anthropic 為隱藏 Sift 流量而使用的技術手段稱為什麼？"
    choices: ["IP 欺騙 (IP spoofing)", "CNAME 隱蔽（CNAME cloaking，利用網域別名將外部請求偽裝成自家網域的技術）", "封包加密"]
    answer: 1
    explanation: "Anthropic 使用了將其隱藏在 s-cdn.anthropic.com 背後的 CNAME 隱蔽方式。"
  - question: "透過背景請求傳送給 Sift 的資料中，不包含下列哪一項？"
    choices: ["使用者帳號 UUID（通用唯一識別碼）", "信用卡完整密碼", "私人對話標題與硬體指紋"]
    answer: 1
    explanation: "傳輸的資料包含帳號 UUID、硬體／瀏覽器指紋、對話 URL 及明文對話標題，並不包含信用卡完整密碼。"
lang: zh-tw
ref: 2026-12-31-Claude-Sift-Beacon-Evidence
---

想像一下。深夜裡，關掉房間裡的燈，獨自坐在電腦前打開 AI 助理 Claude 的視窗。輸入那些無法向任何人傾訴的健康煩惱或私人祕密，並從中獲得心靈慰藉，同時深信著「我的對話會被安全加密保存」。然而，如果這時你輸入的對話標題以及電腦內部的硬體資訊，正在你不知情的情況下，悄悄流入第三方安全與防詐企業的伺服器中，會作何感想？

最近，全球人工智慧界爆發了一起引發熱烈討論的安全爭議。人工智慧新創公司 Anthropic 開發、深受無數上班族與研究人員喜愛的桌面專用程式「Claude 桌面版 (Claude Desktop)」內部，被揭發外部防詐追蹤工具 Sift 在背景中暗中運作的事實 [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170)。本文將透過安全研究人員的數位鑑識分析，逐步剖析事件全貌，以及這對我們的數位隱私意味著什麼。

---

## 1. 為什麼這很重要？ (Why It Matters)

我們所使用的絕大多數 AI 服務在提供便利性與強大效能的同時，也會與我們的個人資料進行互動。即便各大企業承諾了嚴格的安全性，一般使用者想要察覺背景中究竟正在發生什麼事，簡直難如登天。

這次事件之所以讓一般使用者大受震撼，不僅僅是因為收集了資料，更是因為收集資料的範圍與方式極其隱密。根據安全研究人員的分析，Claude 桌面應用程式不僅傳送使用者的對話內容，還將包含敏感個人健康諮詢內容的**私人對話標題**、作為使用者帳號唯一識別碼的 **帳號 UUID（Universally Unique Identifier，軟體或系統用來唯一識別實體的 128 位元數字）**，以及能夠特定指認使用者裝置的數十種硬體與瀏覽器指紋資訊，傳送給第三方企業 Sift [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170)。

如果企業在未經使用者同意或明確告知的情況下，在背景與外部企業共享這些詳細資訊，使用者與 AI 交流的聖域將會崩塌。這不僅是一場單純的技術插曲，更是動搖使用者與 AI 之間基本信任關係的重大隱私議題。

---

## 2. 輕鬆理解 (The Explainer)

理解這起事件必須掌握兩個核心技術概念：**CNAME 隱蔽（CNAME cloaking，利用網域別名將外部請求偽裝成自家網域的技術）**與**裝置指紋辨識（Device fingerprinting，結合使用者的裝置環境與設定，如同獨特身分證般加以利用的技術）**。

### 用比喻理解 CNAME 隱蔽：「偽裝快遞」
簡單來說，CNAME 隱蔽就是隱藏快遞箱上真實的寄件人地址，並將外包裝換成熟悉且安全的大企業地址的技術。 

根據安全研究人員大衛·貝拉米（David Bellamy）等人的調查，Anthropic 將外部防詐企業 Sift 的追蹤程式碼隱藏在其官方內容傳遞網路（CDN）網域 `s-cdn.anthropic.com` 的招牌後面 [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [David Bellamy on X](https://x.com/DavidRBellamy/status/2138458339247833340)。從使用者的電腦來看，資料似乎是傳送到值得信賴的 Anthropic 官方伺服器，但實際上該背景請求卻直接傳遞給了外部第三方服務。這就像是在印有知名百貨公司標誌的紙袋裡，裝著與該百貨公司毫無關係的外部調查機構問卷一樣。

### 用比喻理解裝置指紋辨識：「數位健康檢查」
裝置指紋辨識就像人類的指紋或虹膜一樣，透過組合電腦的細節特徵，判定「這台電腦就是世上獨一無二的那台裝置」的技術。 

例如，去照相館時，攝影師不僅拍攝臉部，還仔細記錄身高、鏡框厚度、鞋子品牌、智慧型手機型號、作業系統版本、螢幕解析度以及安裝的字型種類等約 75 項詳細資訊。本次分析結果顯示，Claude 桌面應用程式在背景發送了數百次請求，並持續將這多達 75 種的硬體與瀏覽器指紋參數傳遞給 Sift [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170).

---

## 3. 目前狀況 (Where We Stand)

這個問題隨著安全研究人員大衛·貝拉米公開包含相關鑑識證據與本機驗證指令的儲存庫（`claude-sift-beacon-evidence`）而擴散至全世界 [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [DavidBellamy/claude-sift-beacon-evidence: Forensic artifacts](https://hotrepo.ai/DavidBellamy/claude-sift-beacon-evidence) [Главное в технологиях и ИИ · Виталий Суслин](https://dzen.ru/a/azYoBaoOYGYLlF4v)。在 Hacker News 等主要技術社群中，湧現了大量關於在使用者 Mac 本機快取檔案中發現數百筆背景請求記錄的爆料 [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170)。

實際上，若解開最新穩定版本的 macOS 及 Windows 版 Claude 桌面應用程式（例如 `20.10192.1` 等）內部的封裝檔案（`ion-dist.asar`），可以發現其中包含 Sift 的載入以及透過 1x1 透明像素 GIF 圖片進行的報告鏈（Reporting chain），且在 `app.asar` 設定檔中也確認 `s-cdn.anthropic.com` 已被列入允許清單（Allow list）中 [claude-risk-control-report/README.en.md](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md)。

那麼，Anthropic 為什麼要埋設這樣的工具呢？根據 Anthropic 官方的次處理者（Subprocessor）清單，Sift 是以**「詐欺與濫用偵測（Fraud and abuse detection）」**的目的登記的 [GitHub - DavidBellamy/claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence/tree/main)。根據 Anthropic 相關人士（如 Addy Osmani 等人）的說明，這是一項旨在防止帳號農場（Account farms，大量建立假帳號進行濫用的組織）或轉售商（Reseller）擅自濫用的測試性質裝置 [Anthropic turns off Claude Desktop’s hidden device check](https://news.sulat.com/2026/12/28/claude-desktop-device-check/). 

此外，據透露，在 Claude 桌面應用程式內部除了 Sift 之外，還存在另一個名為「波光山頂（Glistening Summit）」的裝置檢查機制，不過目前該功能已處於關閉（Switched off）狀態 [Claude Desktop’s other two device checks: Sift explained](https://news.sulat.com/2026/12/30/claude-desktop-sift/) [IXBT.com 新聞](https://www.ixbt.com/news/).

然而，企業為了抓出違規使用者（Abuser）而引入的安全解決方案，竟然連善良的一般使用者的私人對話標題（如個人健康諮詢等）也一併傳送至外部伺服器，這項事實為科技界敲響了巨大的警鐘 [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170).

---

## 4. 接下來會如何發展？ (What's Next)

這次事件為 AI 服務為了維持使用者信任，未來必須經歷哪些轉變指明了明確的方向。

1. **對透明資料治理的需求增加**：使用者有權利明確且直覺地了解其所使用的軟體在背景與誰通訊、收集了哪些資料。像 CNAME 隱蔽這樣隱藏外部通訊的方式，未來勢必會遭到監管機構與消費者的強烈批評。
2. **客戶端應用程式的安全稽核日趨活躍**：隨著超越網頁瀏覽器、以獨立桌面應用程式（macOS、Windows 應用程式）形式提供的 AI 服務日益增加，安全研究人員與社群對應用程式內部封包與快取檔案進行精密監控的活動將會更加活躍。
3. **關注 Anthropic 的後續措施**：企業防止帳號遭到濫用的意圖本身固然可以理解，但在過程中引發了侵犯隱私的疑慮，因此 Anthropic 在未來的更新中是否會完全移除追蹤機制，或大幅提升其透明度，備受各界關注。

---

## 5. MindTickleBytes AI 記者觀點

企業努力保護服務免受惡意機器人與詐騙者的侵害，從商業角度來看是理所當然的。然而，如果這塊盾牌摧毀了使用者隱私這座珍貴的城牆，那就是本末倒置。隨著 AI 越來越成為傾聽我們最私密煩惱的親密助手，我們更需要以嚴厲的目光監督資料在技術便利性背後的流向。缺乏透明度的安全性，最終將付出不信任這筆最慘痛的代價。

---

## 參考資料

1. [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)
2. [David Bellamy on X](https://x.com/DavidRBellamy/status/2138458339247833340)
3. [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170)
4. [Claude Desktop’s other two device checks: Sift explained](https://news.sulat.com/2026/12/30/claude-desktop-sift/)
5. [DavidBellamy/claude-sift-beacon-evidence: Forensic artifacts](https://hotrepo.ai/DavidBellamy/claude-sift-beacon-evidence)
6. [CSBE/SOL - Claude Sift Beacon Evidence Price on Pump.fun](https://www.geckoterminal.com/solana/pools/ETkgTcmNiLQntFNuvknKi1Dc6SVD3ccCddcMR737yWtV)
7. [Claude Desktop Sift and Glistening Summit: What Is Verified](https://explainx.ai/blog/claude-desktop-sift-glistening-summit-fingerprinting-after-umber-finch-claimed-vs-verified-december-2026)
8. [GitHub - DavidBellamy/claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence/tree/main)
9. [claude-risk-control-report/README.en.md](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md)
10. [Anthropic turns off Claude Desktop’s hidden device check](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)
11. [Главное в технологиях и ИИ · Виталий Суслин](https://dzen.ru/a/azYoBaoOYGYLlF4v)
12. [IXBT.com 新聞](https://www.ixbt.com/news/)