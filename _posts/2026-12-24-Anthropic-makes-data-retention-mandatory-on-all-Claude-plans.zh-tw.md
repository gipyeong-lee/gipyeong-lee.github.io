---
layout: post
title: "與 AI 進行的秘密對話真的會消失嗎？Anthropic 數據保留政策爭議"
description: "人氣 AI Claude 在所有方案中導入 30 天數據保留強制規定，引發企業反彈與政策調整過程的詳細解析。"
summary: "Anthropic 在 Claude 所有方案中導入 30 天數據保留義務後引發企業反彈，隨後推出了雲端儲存及零數據保留（ZDR）測試版等配套措施。"
tags: [AI, Claude, Anthropic, DataRetention, TechNews]
image: 2026-12-24-Anthropic-makes-data-retention-mandatory-on-all-Claude-plans.jpg
image_alt: "坐在電腦螢幕前沉思的使用者"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "在 AI 性能提升所需的數據收集與隱私保護之間尋找平衡點，是 AI 時代永恆的課題。"
quiz:
  - question: "Anthropic 新導入的涵蓋模型（covered models）相關數據保留期限預設為幾天？"
    choices: ["7天", "30天", "1年"]
    answer: 1
    explanation: "Anthropic 針對涵蓋模型實施了 30 天的數據保留要求。"
  - question: "在企業客戶反彈後，Anthropic 所發表的替代方案之一為何？"
    choices: ["全面廢除數據保留", "允許將 30 天保留日誌儲存於自家雲端", "永久保留所有對話"]
    answer: 1
    explanation: "Anthropic 計劃允許企業客戶將強制性的 30 天保留日誌儲存在自己的雲端，而非 Anthropic 伺服器上。"
  - question: "關於將對話數據用於 AI 訓練等用途，使用者可以做出的選擇是什麼？"
    choices: ["設置退出（opt-out）拒絕", "僅能註銷服務", "沒有選擇權"]
    answer: 0
    explanation: "如果使用者不希望在「幫助改善 Claude（Help improve Claude）」等功能中使用數據，可以選擇退出（opt-out）。"
lang: zh-tw
ref: 2026-12-24-Anthropic-makes-data-retention-mandatory-on-all-Claude-plans
---

試想一下。某天早晨，在上班途中打開智慧型手機，向 AI 助理傾訴公司有機密保護的文件或敏感的個人行程，並請其協助整理。懷著「這些內容絕對不會被儲存或留在其他地方吧」的信念。然而，大型人工智慧（AI）服務卻突然宣告：「為了增強安全性或變得更聰明，我們將無條件在伺服器上保留您與我們之間的對話一定期限」，此時各位做何感想？ 

近期，開發對話型人工智慧 Claude 的 Anthropic 調整了所有方案的數據保留政策，震驚了全球科技界 [[Source 1], [Source 4], [Source 14]]。在 AI 飛躍發展背後隱藏著的「數據保留與隱私」衝突，究竟發生了什麼事，讓我們一起來了解。

---

## 為什麼這很重要？

我們日常生活中使用的大型語言模型（Large Language Model, LLM，理解並生成人類語言的人工智慧架構）並不是像變魔術一樣憑空變聰明的 [[Source 3]]。無數人之間交流的實際對話與回饋數據，是 AI 學習哪種回答有用且準確的核心養分 [[Source 3]]。 

然而，對企業、開發者以及要求嚴格安全性的公家機關或金融業而言，情況則完全不同。因為我輸入到 AI 中的企業機密、客戶資訊或個人隱私，只要想到它在外部伺服器上保留了 30 天甚至是 5 年，光是這點本身就是巨大的安全風險 [[Source 4], [Source 13], [Source 17]]。 

Anthropic 這次的政策變更並非單純的使用條款修訂。這是**「為了讓 AI 更聰明而試圖收集對話的 AI 企業」**與**「守護安全與隱私的使用者及企業」**之間拉鋸戰的爆發事件 [[Source 3], [Source 14]]。特別是身為技術合作夥伴微軟隨即暫時中斷合作等，對整個商業生態系造成了巨大的衝擊 [[Source 4]]。

---

## 輕鬆理解：AI 的「記憶裝置」與「保密協議」

簡單來說，這次事件就像是**將祕密諮詢託付給知名名偵探後，偵探事務所卻改變規則稱「為了提高服務品質，我們將把諮詢內容記錄並保留在筆記本中至少 30 天」**一樣 [[Source 4]]。

站在委託人的立場，難免會感到不安：「為什麼我的秘密諮詢紀錄會留在事務所的筆記本裡？萬一被駭客入侵該怎麼辦？」相反地，站在偵探（Anthropic）的立場，則主張「必須複習並研究諮詢案例，下次才能給出更準確、更有智慧的建議」 [[Source 3]]。

事實上，Anthropic 在涵蓋模型（covered models，公司套用數據保留規則的目標模型）全面實施了 30 天的數據保留要求 [[Source 1], [Source 4]]。甚至這項規定連過去承諾嚴格安全的零數據保留（Zero Data Retention, ZDR，不儲存任何使用者數據的協議）協定也一併暫時覆蓋，導致風波擴大 [[Source 4]]。在使用最新高效能模型如 Claude Opus 5.6 等 API 服務時，也同樣適用此 30 天數據保留要求 [[Source 5]]。

當然，如果使用者未採取任何行動，對話儲存期限可能會與「幫助改善 Claude（Help improve Claude）」功能連結，延長至最多 1,826 天（大約 5 年），這也是預設設定的變化之一 [[Source 13], [Source 17]]。使用者必須在截止日期前透過退出（opt-out，拒絕數據收集設定）來避開這項設定，也經歷了一陣麻煩 [[Source 15], [Source 18]]。

---

## 當前狀況：強烈反彈與靈活妥協方案的出現

企業客戶與合作夥伴的反應相當冷酷。企業紛紛提出安全外洩疑慮並進行反彈，如前所述，甚至還發生了合作企業暫時停止 Claude 服務的事態 [[Source 4]]。 

面對現場的強烈抗議聲浪，Anthropic 也迅速採取了行動 [[Source 14]]。接受大規模回饋的公司隨後發表了一系列政策調整 [[Source 14]]：

1. **允許將日誌儲存於自家雲端**：計劃改變方式，讓商業客戶能夠將強制性的 30 天保留日誌安全地儲存在**客戶自己的雲端（own cloud）**上，而非 Anthropic 的伺服器 [[Source 8]]。
2. **開放零數據保留測試版**：為了利用 Claude 開發應用程式的開發商與企業，推出了即使在最頂級模型中也能提供零數據保留（ZDR）的公開測試服務（例如針對 Claude Fable 5.2 等最新模型） [[Source 7]]。

這項措施可說是在不放棄為提升 AI 性能而收集數據之必要性（[Source 3]）的同時，為了滿足企業客戶敏感安全需求的巧妙妥協點。

---

## 未來發展如何？

未來的人工智能生態系將朝著同時抓牢「便利與性能」以及「隱私與安全」兩隻兔子的方向演進。 

使用者不僅要求 AI 變聰明，更要求擁有能夠精細控制**「我的對話被儲存在哪裡、被用於誰的訓練」**的權利。正如 Anthropic 擴大企業用雲端自備儲存選項或零數據保留測試版一樣 [[Source 7], [Source 8]]，未來在選擇 AI 服務時，安全性與透明度預計將成為核心競爭力。 

---

## MindTickleBytes 的 AI 記者觀點

人工智慧要完美理解人類的語言與情感，需要更多真實世界的互動數據 [[Source 3]]。然而，若在這個過程中個人隱私與企業機密受到威脅，無論多麼優秀的 AI 也勢必失去信任。Anthropic 這次的 30 天保留強制化風波與迅速的政策補強，正是展現出 AI 產業在「技術野心」與「社會信任」之間進行著多麼驚險拔河的生動切面 [[Source 4], [Source 8], [Source 14]]。

---

## 參考資料

1. [Anthropic makes data retention mandatory on all Claude plans](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models)
2. [Plans& pricing |ClaudebyAnthropic](https://claude.com/pricing)
3. [Updates to Consumer Terms and Privacy Policy \Anthropic](https://www.anthropic.com/news/updates-to-our-consumer-terms)
4. [Anthropic's 30-DayRetentionRule and What It Broke for ZDR](https://airisingtrends.com/anthropic-30-day-retention-zdr-enterprise/)
5. [ClaudeOpus 5.6 API pricing and migration notes · OmniaKey](https://omniakey.com/claude-opus-5-6)
6. [AnthropicOpens ZeroDataRetentionBeta forClaudeApp Makers...](https://news.nakoda.ai/article/anthropic-zero-data-retention-third-party-claude-apps-efs-beta)
7. [AnthropicWill Let Enterprises Keep the 30-Day Logs on... | spoonai](https://spoonai.me/posts/2026-08-21-anthropic-enterprise-data-retention-own-cloud-en)
8. [ClaudebyAnthropic| The AI for problem solvers](https://claude.com/)
9. [AnthropicIs Building a Predictive... - The American Prospect](https://prospect.org/2026/09/09/anthropic-artificial-intelligence-surveillance-system-monitor-activists/)
10. [How to UseClaudeCode Completely Free (2026) - Hypereal AI](https://hypereal.cloud/a/claude-code-free)
11. [Anthropic changing default storage for Claude chats to 5 yrs](https://www.theregister.com/software/2025/08/28/anthropic-changing-default-storage-for-claude-chats-to-5-yrs/1092924)
12. [Anthropic changes data retention policy after pushback from ...](https://www.cnbc.com/2026/09/01/anthropic-data-retention.html)
13. [Anthropic users face a new choice – opt out or share your ...](https://techcrunch.com/2025/08/28/anthropic-users-face-a-new-choice-opt-out-or-share-your-data-for-ai-training/)
14. [Claude: Anthropic changes rules on user data - Il Sole 24 ORE](https://en.ilsole24ore.com/art/claude-anthropic-changes-user-data-rules-AHxSqLTC)
15. [Claude AI will start training on your data soon — here's how ...](https://www.tomsguide.com/ai/claude/claude-ai-will-start-training-on-your-data-soon-heres-how-to-opt-out-before-the-deadline)