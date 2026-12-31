---
layout: post
title: "僅封鎖特定 AI 企業？獲 2 萬 5 千顆 GitHub 星數的「No Claude」授權協議引發熱議的背後原因"
description: "探討因不滿 Anthropic 的研究限制措施而開發的「MIT + No Claude」授權協議，如何在 10 天內突破 2 萬 5 千個 GitHub 星數，成為開發者社群熱門話題的原因。"
summary: "克羅埃西亞一名開發者發布了將 Anthropic 排除在外、賦予所有人開源權限的「MITNC-1.0」授權協議，在公開後 10 天內獲得 2 萬 5 千個 GitHub 星數並引發巨大迴響，隨後演進為以行為準則規範的「MIT + No Capture」版本。"
tags: [OpenSource, License, Anthropic, GitHub, AI]
image: 2026-12-31-The-No-Claude-license-hit-25000-GitHub-stars-in-10-days-updated.jpg
image_alt: "象徵程式碼畫面與開發者開源協作的數位插畫"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "這是開源生態系與商業 AI 企業之間的哲學衝突，演變為法律合約形式爆發的象徵性事件。"
quiz:
  - question: "「'MITNC-1.0' 授權協議賦予除了誰以外的所有人開源權限？」"
    choices: ["OpenAI", "Anthropic", "Google"]
    answer: 1
    explanation: "MITNC-1.0 授權協議旨在賦予除了 Anthropic（Anthropic, PBC）以外的所有個人與企業，享有 MIT 風格的寬鬆使用權限。"
  - question: "此授權協議首次公開後 10 天內，在 GitHub 上獲得的星數（Star）大約是多少？"
    choices: ["約 2,500 個", "約 10,000 個", "約 25,000 個"]
    answer: 2
    explanation: "該儲存庫在公開後僅 10 天內，就獲得超過 2 萬 5 千個 GitHub 星數，受到爆炸性的關注。"
  - question: "此後，該授權協議從明確點名特定企業的方式，變更為基於什麼標準？"
    choices: ["限制 AI 開發者研究的行為標準", "專案的程式碼行數", "下載次數"]
    answer: 0
    explanation: "該授權協議已更新為「MIT + No Capture」版本，從直接指名特定企業名稱，改為以限制公共研究的 AI 開發者行為（conduct）作為基準。"
lang: zh-tw
ref: 2026-12-31-The-No-Claude-license-hit-25000-GitHub-stars-in-10-days-updated
---

想像一下，您花了好幾個月熬夜精心編寫的原始碼免費公開給全世界。「請大家隨便拿去用」的寬鬆開源授權協議（Open Source License，允許自由使用、修改和分發原始碼的合約）被附在上面。然而，特定人工智慧（AI）企業卻開始把您的程式碼挑選拿去訓練他們的模型，同時卻對一般大眾限制了重要的預訓練研究機會。您做何感想？ 

您會覺得自己創造的成果被某人的巨大營利追求與排他性政策單方面利用了。2026 年 12 月，全球軟體開發者社群正是在這個時間點掀起了巨大的反彈浪潮 [[Source 5], [Source 7], [Source 15]]。點名特定 AI 企業禁止使用程式碼的獨特授權協議就此誕生。我們將為您深入淺出地剖析這起在短短 10 天內掃蕩超過 2 萬 5 千顆 GitHub 星數（類似書籤的指標）、獲得全球開發者熱烈支持的事件全貌 [[Source 3], [Source 11], [Source 12]]。

---

## 這為什麼重要？ (Why It Matters)

我們每天使用的智慧型手機應用程式、網路服務，以及聰明的 AI 聊天機器人底部，都鋪設了無數開發者免費捐贈的開源程式碼。開源基本上是本著「好技術大家一起分享」的精神運作的。任何人都可以拿去修改使用，也能用於商業用途。

然而在最近幾年，大型 AI 實驗室與一般開源開發者之間開始流動著微妙的緊張感。當大企業以全球開發者累積的公開程式碼為基礎訓練超大型 AI 模型並獲得天文數字的商業利益時，AI 企業反而對他們最新模型的內部結構或預訓練資料研究深鎖大門。

這次出現的騷動並非單純的鬧劇。這是開發者們集體的表態：**「歡迎拿去用我的程式碼，但對於阻礙公共研究且採取排他行為的企業，我無法交出我寶貴的成果」** [[Source 7], [Source 15]]。這是 21 世紀數位所有權爭議的序幕，它讓我們得以預見未來全球無數開源專案將對 AI 企業採取什麼樣的態度。

---

## 輕鬆理解：就像「門前告示牌」一樣的授權協議

簡單來說，軟體授權協議就像公共圖書館的使用規則一樣。圖書館的書（開源程式碼）任何人都可以借閱，但附帶了「不能撕毀或偷走書本」的規則。 

傳統的開源授權協議 MIT License 就像是非常寬容的規則：「這本書免費借給任何人，您可以隨意閱讀和抄襲。」然而，由克羅埃西亞一名開發者引發、全球開發者響應的這起事件，在那條圖書館規則中增加了一行 [[Source 7], [Source 11], [Source 15]]： 

> **「我們把書借給所有人。但是，名為 Anthropic 的特定使用者絕對不能進入。」**

譬方說：某家知名餐廳的主廚將自己開發的特別料理食譜免費公開給同社區的所有居民。「不管是用這個食譜做生意還是自己在家煮，隨便你們」他說。然而，某家大型連鎖加盟企業免費拿走了該食譜，僅在他們的龐大連鎖店中獨佔使用，卻切斷了一般巷弄小吃店研究或發展該食譜的嘗試。生氣的主廚在食譜告示牌上精準地點名該加盟企業，貼上了禁止進入貼紙。

這就是歷史性的 **「MIT + No Claude」授權協議（MITNC-1.0）**誕生的背景。2026 年 12 月 19 日，透過 GitHub 的組織（the-shop）首次亮相於世人的這個自訂授權協議，瞬間擄獲了開發者們的心 [[Source 3], [Source 7], [Source 14], [Source 19]]。

---

## 引爆導火線的事件：為什麼偏偏是「Anthropic」？

那麼，為什麼偏偏是特定 AI 企業 Anthropic（對話式 AI「Claude」的開發商）成為標靶呢？ 

起因於 2026 年 12 月，Anthropic 在發表與次世代模型相關的政策時，透露了將限制或中止外部使用者對大型語言模型（LLM，學習大量文字資料、像人類一樣書寫與對話的人工智慧模型）預訓練（Pre-training，AI 模型在正式學習前熟悉基本語言結構與常識的初期學習階段）研究支援的方向 [[Source 15]]。開源與學術研究社群強烈不滿並提出質疑：「在我們的程式碼貢獻與生態系上成長的企業，在他們的核心模型研究上卻關上大門、採取排他行為」 [[Source 15]]。 

這種不滿並未停留在單純的抱怨，而是直接轉化為實際的行動。2026 年 12 月 19 日，名為「the-shop」的開發者組織公開 `MITNC-1.0` 儲存庫後，隨即爆發了爆炸性的迴響 [[Source 3], [Source 7], [Source 14], [Source 19]]：

- 僅在公開的第一天就創下超過 2,000 個 GitHub 星數的紀錄，其中在前 10 個小時內就累積了約 1,500 個驚人數量 [[Source 6], [Source 8], [Source 14]]。
- 在知名社群 Hacker News 上也成為熱烈討論的焦點，以 1,689 分和約 410 則評論登上第一名 [[Source 6], [Source 14]]。
- 僅僅 10 天內，該儲存庫就創下了突破 **2 萬 5 千個 GitHub 星數**的驚人紀錄 [[Source 3], [Source 11], [Source 12]]。
- 週末過後，全球有超過 4,100 名開發者與 17,000 個以上的專案開始採用此授權協議並套用到自己的程式碼中 [[Source 12]]。

甚至美國的大型金融市場與科技新聞也開始關注這股趨勢，中國大型科技企業螞蟻集團（Ant Group）旗下的 InclusionAI 等機構也在 RefineICL-2 表格基礎模型（Tabular Foundation Model，理解並預測表格形式結構化資料的基礎 AI 模型）中採用了此 `MITNC-1.0` 授權協議，正式封鎖 Anthropic 的存取 [[Source 5], [Source 12], [Source 18]]。

---

## 更進一步演進：「No Capture」版本的出現

此事件並未就此停止，而是經歷了另一次重要的變革。因為直接點名特定企業名稱的授權協議在法律有效性或公平性方面可能存在爭議。

開發者社群反映了這一點，迅速將授權協議更新為 **「MIT + No Capture」** 版本 [[Source 9], [Source 11]]。這個新版本不再直接點名特定企業名稱，而是將對象擴大為 **「所有限制公共研究或破壞開放性的特定行為（Conduct）之 AI 開發者與研究機構」** [[Source 9]]。 

換句話說，它超越了針對單一公司的狙擊，演變成向所有享受開源生態系貢獻卻又想壟斷或封閉經營研究的 AI 研究主體發出警告的普遍行為規範型授權協議 [[Source 9]]。目前雖然有些團隊仍保留以舊名稱命名的版本，但許多開發者與專案正關注這項新的以行為為中心的標準，將其琢磨成守護開源本質的法律與哲學工具 [[Source 9]]。

---

## 接下來會如何發展？ (What's Next)

這起事件不太可能僅僅以網路上的鬧劇或一時的反彈落幕。我們接下來需要關注的焦點如下：

首先，**開源與商業 AI 企業之間的合約大戰將正式展開**。為了親自保護自己編寫的程式碼價值，開發者們未來可能會更頻繁地採用此類附條件限制的授權協議，而非以往寬鬆的授權。

第二，**關於實際法律約束力的爭論**將會相當激烈。在開源授權協議中加入阻止特定企業參與或強制特定行為模式的條款，究竟能否在法庭上被有效承認，法律專家之間也意見分歧。然而，即便缺乏技術執行力，數萬名開發者共同參與的社會壓力（Social Pressure）本身，就足以對大型 AI 企業構成相當大的負擔。

第三，**可能會引發 AI 企業回饋開源政策的改變**。隨著開發者開始對自己的程式碼被奪走表現出敏感反應，主要的 AI 實驗室未來將面臨必須在資料蒐集與開源應用過程中尋求更透明、更能共存共榮政策的壓力。

---

## MindTickleBytes AI 記者的視角

這次的「No Claude」授權協議事件是一個歷史性事件，它展現了開源不只是「程式碼的分享」，更是「數位主權與哲學的分享」。無論技術如何發展、龐大資本如何主導 AI 市場，我們都無法忽視支撐著底層、無數草根開發者的團結與憤怒。如同技術發展的速度一樣，圍繞著技術的權利與道德責任標準也在快速演進。這正是我們必須密切關注開發者與 AI 巨頭未來將制定出什麼樣的新規則的原因。

---

## 參考資料

1. the-shop/mitnc, GitHub, URL: https://github.com/the-shop/mitnc
2. ZeroHedge, "$200 Billion Wiped Out: Anthropic Craters As #DeClaude Revolt Hits Wall Street", URL: https://www.zerohedge.com/markets/190-billion-wiped-out-anthropic-craters-declaude-revolt-hits-wall-street
3. claudebeat.ai, "2026-12-20 – MITNC Licence Hits HN #1; Claude Code v2.1.353...", URL: https://claudebeat.ai/articles/2026/12/2026-12-20.html
4. YouTube, "MIT for Everyone, Except Anthropic: The 'No Claude' License", URL: https://www.youtube.com/watch?v=SQRGuGG69yE
5. AI Chat Daily, "MIT + No Claude license passes 3,900 GitHub stars...", URL: https://www.aichatdaily.com/ai-news/mit-no-claude-license-passes-3-900-github
6. CASRAI, "‘No Claude’ licence now judges AI labs’ conduct", URL: https://casrai.org/news/mitnc-no-capture-license-ai-labs-startlux-2026
7. Claudefolio, "Over 10,000 GitHub projects adopt new license that bans...", URL: https://claudefolio.com/blog/mit-no-claude-license
8. Readglim, "The ‘No Claude’ license hit 25,000 GitHub stars in 10 days...", URL: https://www.readglim.com/article/3df94553-5a62-4bbb-913e-bfb7146fca68
9. AI Weekly, "Chinese Firms Adopt 'No Claude' License to Lock Out Anthropic", URL: https://aiweekly.co/alerts/chinese-firms-adopt-no-claude-license-to-lock-out-anthropic
10. explainx.ai Blog, "MIT + NO CLAUDE License (MITNC-1.0) Explained", URL: https://explainx.ai/blog/mit-no-claude-license-mitnc-anthropic-excluded-github-hacker-news-december-2026
11. OfficeChai, "Developers Release 'MIT + No Claude' License That Bars...", URL: https://officechai.com/ai/developers-release-mit-no-claude-license-that-bars-anthropic-from-using-their-code-after-company-restricts-pretraining-research-in-new-models/
12. The Daily Token, "No-Claude License Hits 9.5K Stars, OpenAI Cuts...", URL: https://thedailytoken.news/story/no-claude-license-hits-9-5k-stars-openai-cuts-energy-27-10erios
13. AI-Stat, "Лицензия «NoClaude»: код открыт всем, кроме Anthropic", URL: https://www.ai-stat.ru/news/2026-12-28-mitnc-no-claude-license
14. MegaUpdates, "MIT plus No Claude licence races to nearly 13,000 GitHub stars in...", URL: https://megupdates.com/post/mit-plus-no-claude-licence-races-to-nearly-13-000-github-stars-in-two-days