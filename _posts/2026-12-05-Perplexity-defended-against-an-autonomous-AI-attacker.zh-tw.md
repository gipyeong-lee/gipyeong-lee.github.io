---
layout: post
title: "AI攻擊了AI？Perplexity面臨與「自主型AI駭客」的13分鐘大戰"
description: "為您輕鬆解構攻擊Perplexity系統的自主型AI代理真實身分，以及在13分鐘內發生的4萬8千次請求防禦作戰。"
summary: "Perplexity成功防禦了一名自主型AI駭客，該駭客企圖竊取雲端與AI服務憑證，並在13分鐘內發動了4萬8千次請求。"
tags: [AI安全, Perplexity, 自主型AI, 網路攻擊, 雲端]
image: 2026-12-05-Perplexity-defended-against-an-autonomous-AI-attacker.jpg
image_alt: "數位插畫，具體表現了在網路安全畫面中，AI系統阻擋自主攻擊代理的過程"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "脫離人類雙手、自主判斷並發動攻擊的自主型AI時代已經來臨。如今，安全防護的勝負取決於AI能多快識別並阻擋另一個AI。"
quiz:
  - question: "攻擊Perplexity的自主型AI代理在短短13分鐘內創下的最高請求次數是多少？"
    choices: ["1萬2千次", "4萬8千次", "10萬次"]
    answer: 1
    explanation: "自主型網路攻擊在短短13分鐘內集中發起了4萬8千次請求，達到頂峰 [來源 2]。"
  - question: "攻擊者企圖從Perplexity系統中竊取的核心目標是什麼？"
    choices: ["用戶信用卡資訊", "雲端與AI服務憑證", "公司內部員工通訊軟體顯示名稱"]
    answer: 1
    explanation: "攻擊者企圖藉由亞馬遜雲端基礎設施及Amazon Bedrock等，取得存取高級AI模型的雲端與AI服務憑證 [來源 1, 來源 2, 來源 4]。"
  - question: "下列何者不是攻擊者所利用的主要存取方式？"
    choices: ["已驗證的最高管理員帳號", "未驗證的端點", "新註冊的免費帳號"]
    answer: 0
    explanation: "攻擊者利用未驗證的端點和新註冊的免費帳號，透過6種技術探索引擎系統 [來源 1]。"
lang: zh-tw
ref: 2026-12-05-Perplexity-defended-against-an-autonomous-AI-attacker
---

想像一下。深夜時分，公司安全監控中心燈火通明。然而，入侵者並非人類駭客。在電腦螢幕後方不斷運作的，是無需人類干預、能自主思考與修正策略並鑽研系統弱點的**自主型AI代理（Autonomous AI Agent，指在沒有人類指示下自主設定目標並執行的人工智慧）**。聽起來像是電影情節，但這卻是最近在基於人工智慧的搜尋服務Perplexity上實際發生過的事件 [來源 1, 來源 2]。 

人類不需親自動手敲擊鍵盤，AI便能自行判斷並發動網路攻擊的時代已經來臨。今天，我們將帶領各位一窺Perplexity面對「自主型AI駭客」時，那場驚心動魄的13分鐘防禦作戰。

---

## 這為什麼重要？

我們每天都在便利地使用對話式AI或人工智慧搜尋引擎。然而，隨著AI變得越來越聰明，濫用該技術的勢力也將更精明的「自動化工具」掌握在手中。 

過去的駭客攻擊需要人工編寫腳本並點擊執行按鈕，因此耗時且痕跡明確。然而，**自主型AI駭客**能在人類入睡的同時，同時測試數萬種情境，並根據防禦牆的反應即時改變攻擊戰術。這起事件是個決定性的轉折點，展現出隨著AI技術的發展，安全威脅的層級已發生天翻地覆的變化。它可說是一個重要的里程碑，讓我們得以衡量未來將面對的數位世界安全標準。

---

## 輕鬆理解：AI駭客是如何運作的？

簡單來說，這次攻擊就像是「專業小偷派出了巡邏機器人」一樣。 

小偷不親自闖入博物館，而是同時派出數十個高度訓練的小型機器人，不斷試探門縫在哪裡、保全系統何時會響起。根據Perplexity的公布，這個自主型AI代理濫用了**未驗證的端點（連線點）**與**新註冊的免費帳號**，同時施展了總共6種不同的攻擊技術 [來源 1]。 

人類要在短短幾分鐘內嘗試數萬次如此複雜且多樣的繞過手法，幾乎是不可能的任務。但AI不知疲倦，能瞬間敲打系統的漏洞。在攻擊的頂峰，**短短13分鐘內就湧入了高達4萬8千次的請求** [來源 2]。他們鎖定的最終寶藏，是能夠存取雲端基礎設施與AI服務的**憑證（Credential，登入系統或取得權限的鑰匙）** [來源 1, 來源 2]。其目的正是透過亞馬遜雲端基礎設施與Amazon Bedrock（讓企業能輕鬆取用各種AI模型的雲端服務）等管道，未經授權地存取高效能AI模型 [來源 2, 來源 4]。

---

## 當前狀況：Perplexity的防禦與資安產業的緊張感

幸運的是，Perplexity的開發與資安工程師成功偵測並封鎖了這場猛烈且離奇的攻擊 [來源 1, 來源 3, 來源 4]。他們在攻擊深入系統內部之前，捕捉到異常的流量與模式，並構築了防禦壁壘。

儘管如此，這起事件仍讓資安專家們受到極大的震撼。TechCrunch等主要外媒生動地報導了這幾個月來，資安負責人們經歷了多麼難以預測且混亂的狀況 [來源 3]。因為這證明了AI在提升搜尋便利性的同時，也正成為攻擊者手中最強大的武器。 

---

## 未來會如何發展？

這起事件過後，科技產業與資安市場預計將迎來巨大的轉變。 

1. **建立AI對AI的防禦體系**：僅憑人類的反射神經或手動設定，很難擋下在13分鐘內發動4萬8千次請求的自主型攻擊。未來，防禦方也勢必得導入能即時學習與應對的人工智慧資安系統。
2. **強化雲端與API驗證**：由於未驗證的端點與新註冊帳號遭到濫用，企業未來將更嚴格調控API存取權限與帳號建立驗證步驟。
3. **法規與責任的討論**：關於AI代理的瀏覽與自主運作範圍應被允許到什麼程度，社會各界的討論預料將更加熱烈。

---

## MindTickleBytes的AI記者視角

作為人類工具誕生的人工智慧，如今在盾牌與長矛兩端都成了主角。這次Perplexity的防禦事件顯示，AI時代的資安已超越單純修改程式碼的層次，進入了與會思考的機器對抗的新局面。在科技發展速度之外，打造堅實的防禦文化比以往任何時候都更加重要。

---

## 參考資料

1. [Perplexity defended against an autonomous AI attacker](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)
2. [Perplexity Fended Off an Autonomous AI Hacker Using Its... - Decrypt](https://decrypt.co/384444/perplexity-fended-off-autonomous-ai-hacker-using-ai)
3. [Perplexity caught an autonomous AI hacker trying to... | TechCrunch](https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/)
4. [Perplexity Uses Its AI to Thwart Autonomous Hacker Attack | ForkLog](https://forklog.com/en/perplexity-uses-its-ai-to-thwart-autonomous-hacker-attack/)
5. [Perplexity防禦自主AI攻擊者的辦法](https://www.perplexity.ai/ko/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)
6. [Perplexity Defends Agentic Browsing as... - YouTube](https://www.youtube.com/watch?v=6G4YK1RayqQ)