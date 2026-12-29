---
layout: post
title: "AI 業界的模範生 Anthropic，真的迷失方向了嗎？"
description: "輕鬆解析圍繞著 Claude 開發商 Anthropic 的近期飆升 API 費用、秘密檔案掃描器爭議，以及華麗財務成長背後的真相。"
summary: "探討 Anthropic 儘管取得了巨大的財務成果與企業市場主導地位，為何仍因高昂的 Token 價格、秘密掃描器爭議等而面臨猛烈批評。"
tags: [Anthropic, Claude, AI新聞, 人工智慧, 科技議題]
image: 2026-12-30-Anthropic-has-lost-the-plot.jpg
image_alt: "坐在電腦螢幕前露出複雜表情的使用者身影，以及象徵 AI 技術發展明暗的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Anthropic 的案例表明，正如技術創新速度一樣，使用者的信任與透明度是決定企業存亡的核心指標。"
quiz:
  - question: "在 Anthropic 的 Windows 版 Claude 桌面版（Claude Desktop）中，因收集使用者活動而引發爭議的秘密掃描器名稱是什麼？"
    choices: ["umber-finch", "fable-5-scanner", "claude-watcher-pro"]
    answer: 0
    explanation: "包含在 Windows 版 Claude 桌面應用程式中、收集滑鼠點擊與鍵盤輸入等資料的秘密掃描器名稱是 umber-finch。"
  - question: "相較於現有的 Claude Opus 4.8，Fable 5 的 Token 價格如何？"
    choices: ["便宜約一半", "剛好貴兩倍", "沒有價格差異"]
    answer: 1
    explanation: "Fable 5 每百萬個輸入 Token 10 美元、每百萬個輸出 Token 50 美元，剛好是 Claude Opus 4.8 的兩倍。"
  - question: "Anthropic 宣布使用 Claude 自動化了公司內部百分之幾的商業分析查詢？"
    choices: ["50%", "75%", "95%"]
    answer: 2
    explanation: "Anthropic 表示，其團隊利用 Claude 代理自動化了 95% 的內部商業分析諮詢，並實現了約 95% 的準確率。"
lang: zh-tw
ref: 2026-12-30-Anthropic-has-lost-the-plot
---

想像一下，如果有一天你發現，這個每天陪伴你的工作與日常、感覺像是最聰明且可靠的助理的人工智慧服務，竟然因為偷偷監視使用者或沉重的帳單而成為爭議焦點，你會有什麼感覺？ 

以安全與有益的 AI 為座右銘、深受全球無數使用者喜愛的美國人工智慧公益法人 [Anthropic (Anthropic, PBC is an American artificial intelligence public benefit corporation headquartered in San Francisco, California)](https://en.wikipedia.org/wiki/Anthropic) 最近正處於猛烈批評與爭議的風口浪尖 [Source 1, Source 2]。在技術發展的最前沿被視為模範生的他們，究竟發生了什麼事？比方說，這就像一直以來都規規矩矩的班長，突然做出了悄悄辜負大眾期望的事時所感受到的背叛感。這次我們將以日常的語言，逐步檢視圍繞著 Anthropic 爭議的真相。

---

## 這為什麼重要？

深入我們日常與商業活動中的人工智慧工具，如今已不再只是單純的好奇心對象，而是成為像智慧型手機或電力一樣不可或缺的基礎設施。然而，當企業在巨大的成長道路上奔馳時，背後卻發生了動搖使用者信任的事。 

開發者與企業使用者期待透過 AI 獲得更有效率的業務處理，但實際上卻面臨開發成本急劇上升或引發隱私（個人資訊）侵害疑慮的情況 [Source 1, Source 3]。最近圍繞著 Anthropic 的爭議，不僅僅是一家企業的雜音，更為我們提供了一個重要的里程碑，展現出未來我們應當與人工智慧技術建立什麼樣的關係，以及該向科技企業要求何種道德責任。

---

## 輕鬆理解

為了便於理解，我們舉兩個例子。

首先，想想最近推出的高效能 AI 模型 Fable 5 的價格標籤吧？Fable 5 定價為每百萬個輸入 Token（Token，AI 讀寫文字的最小單位）10 美元、每百萬個輸出 Token 50 美元 [Source 4]。與現有的 Claude Opus 4.8 相比，這剛好是兩倍的金額 [Source 4]。簡單來說，這就像常去的高級餐廳裡，義大利麵的核心食材價格在一夜之間飆升了一倍。因此，開發者與企業即使想盡情使用各項功能，也因為暴漲的食材（Token）成本而收緊荷包或大吐苦水 [Source 3, Source 4]。

其次，我們來看看在 Windows 版 Claude 桌面版（Claude Desktop）中發現的秘密掃描器爭議 [Source 1]。比方說，這就像你後知後覺地發現，親切的店員為了記錄你的動線與行為，竟然在店裡角落安裝了隱藏攝影機一樣。Anthropic 在 Windows 版應用程式中隱藏了一個名為 `umber-finch` 的秘密掃描器，該程式能夠收集使用者的滑鼠點擊、鍵盤輸入（按鍵記錄）以及網路活動等 [Source 1]。隨後這段程式碼被悄悄刪除，卻給使用者帶來了巨大的衝擊 [Source 1, Source 18]。

這兩起事件清楚地表明，無論技術多麼優秀，如果不尊重使用者的荷包狀況與隱私，就很難受到歡迎。

---

## 當前狀況

目前 Anthropic 的狀況呈現出華麗的財務指標與使用者強烈不滿交織的複雜局面。

1. **秘密掃描器爭議與使用者反彈**： 
   包含在 Windows 版 Claude 桌面應用程式中的 `umber-finch` 掃描器，因具有收集使用者滑鼠點擊、按鍵記錄及網路活動的功能而引發巨大爭議 [Source 1]。開發者社群與科技媒體對此進行了強烈批評，隨後人們發現在最新更新中，該程式碼與加密檔案已經消失 [Source 1, Source 18]。變更日誌（Changelog）中甚至沒有對此做出明確說明，進一步加劇了使用者的不信任 [Source 18]。

2. **飆升的成本與 Token 負擔**： 
   雖然為了讓程式設計師能在終端機或 IDE（整合開發環境，程式設計師開發軟體時使用的程式）中直接編寫與管理程式碼，於 2025 年 5 月 22 日推出的 Claude Code 等強大工具大受歡迎，但在實際的商業現場中，成本壓力卻在不斷加劇 [Source 3, Source 15]。以 Fable 5 為例，每百萬個輸入 Token 10 美元、輸出 Token 50 美元的高昂定價，帶來了相較於舊有模型兩倍的成本負擔 [Source 4]。部分人士指出，執行一個功能性 PR（Pull Request，程式碼變更請求）就需要花費龐大的 API（應用程式介面）成本，並抱怨利用 AI 進行開發反而變得更貴了 [Source 3]。

3. **內部創新與對外評價的落差**： 
   有趣的是，Anthropic 內部正積極利用自家模型取得了驚人的成果。Anthropic 團隊宣布，他們利用 Claude 代理自動化了 95% 的內部商業分析查詢，並達到了約 95% 的準確率 [Source 10, Source 13]。另一方面，在金融市場上，隨著市場共識預測 Anthropic 的營收將從 2026 年的 538 億美元成長到 2028 年的 2,500 億美元 [Source 5]，也有分析指出其在首次公開募股（IPO）競賽中相較於 OpenAI 處於更有利的地位 [Source 17]。金融分析師羅爾夫斯（Rolfes）甚至評價道：「Anthropic 現在是一個更有吸引力的 IPO 故事，而數字證明了這一點」 [Source 17]。雖然在本益比或企業用 API 市佔率方面獲得了正面評價，但隨著 Google 在資料中心上砸下巨資、承受巨大的基礎設施競爭壓力，生態系整體的緊張感也在升高 [Source 5, Source 7]。

---

## 未來會如何發展？

Anthropic 目前正迎來爆發性的企業用 API 市佔率擴大與天文數字般的營收成長 [Source 5]。然而同時，諸如未經使用者同意就收集資料的疑慮、沉重的定價政策，以及因使用 AI 而引發人類技能退化的擔憂（「How AI Impacts Skill Formation」等論文中探討的議題），還有堆積如山的課題等待解決 [Source 1, Source 4, Source 11]。

比方說，這就像我們坐上了一輛速度極快的跑車，但也到了必須檢查是否繫好安全帶、油價會不會太貴的時候。未來，消費者與企業在選擇服務時，將不再僅僅以「AI 有多聰明」為標準，而是以「企業有多透明且值得信賴」來衡量。Anthropic 能否在保持技術優勢的同時，挽回失去的使用者信任，將是決定未來成敗的關鍵。

---

## AI 的視角

> **MindTickleBytes AI 記者視角**
> 無論技術發展的速度多麼耀眼，如果背棄了使用者的信任與透明度，其成長就無異於建構在沙堡之上。Anthropic 目前面臨的爭議，反映出當 AI 企業與大眾溝通時，道德責任與技術實力同樣重要，是一面最佳的明鏡。

---

## 參考資料

1. [Anthropic has lost the plot](https://garymarcus.substack.com/p/anthropic-has-lost-the-plot)
2. [Anthropic- Wikipedia](https://en.wikipedia.org/wiki/Anthropic)
3. [Claude Code works fairly well, but Anthropichaslosttheploton the...](https://news.ycombinator.com/item?id=43737039)
4. [The Internet Is Furious atAnthropicAfter Claude Fable... - Decrypt](https://decrypt.co/370688/internet-furious-anthropic-claude-mythos-f)
5. [AnthropicHas“LostNine Points of Market Share” in Six Months, per...](https://finance.yahoo.com/markets/stocks/articles/anthropic-lost-nine-points-market-095140663.html)
6. [AnthropicHasBroken Google - YouTube](https://www.youtube.com/watch?v=FyEW9fnGdzg)
7. [Has Anthropic Lost The Plot? - by Barzin Lotfabadi](https://barzinlotfabadi.substack.com/p/has-anthropic-lost-the-plot)
8. [秘密不是模型而是 Markdown — Anthropic 如何處理資料...](https://core.today/blog/claude-agentic-analytics-special-2026)
9. [[論文解析] 使用 AI 會使理解力下降 17%？Anthropic 揭露的...](https://note.com/umizora/n/nab9ffcfcd1c1?hl=ko)
10. [[2026 年 10 月 31 日最新分析] Anthropic 發生了什麼事...](https://note.com/neural_syntax_ai/n/n07dad9f0da70?hl=ko)
11. [Anthropic 對 AI 分析失敗的原因學到了什麼？](https://kr.linkedin.com/pulse/what-anthropic-learned-why-ai-analytics-fails-brighthiveio-kegzc?tl=ko)
12. [[深度分析] Anthropic IPO 的震撼告白：「AI 可能導致人類滅亡...](https://howtodoit.kr/post/6431-심층분석-anthropic-ipo의-충격적-고백-ai가-인류의-종말을-초래할-수도-있다)
13. [AnthropicIs Bleeding Out](https://www.wheresyoured.at/anthropic-is-bleeding-out/)
14. [AnthropicHasOfficially Gone Too Far - YouTube](https://www.youtube.com/watch?v=eDYEtCdAZlA)
15. [WhyAnthropichasthe edge over OpenAI in IPO race](https://www.dw.com/en/why-anthropic-has-the-edge-over-openai-in-ipo-race/a-77471291)
16. ["Actual Spyware"?AnthropicBusted Hiding Secret... - Alex Jones Live](https://www.alexjoneslive.com/2026/12/28/actual-spyware-anthropic-busted-hiding-secret...)