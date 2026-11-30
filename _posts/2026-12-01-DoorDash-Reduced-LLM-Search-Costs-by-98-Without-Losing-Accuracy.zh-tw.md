---
layout: post
title: "AI 搜尋成本大砍 98% 的 DoorDash 秘密：「搜尋」與「推理」大解耦"
description: "外送應用程式 DoorDash 如何在大型語言模型 (LLM) 的網頁搜尋成本大幅降低 98% 以上的同時保持準確度？本文將帶您輕鬆了解其背後的「解耦搜尋接地 (DSG)」架構。"
summary: "DoorDash 引入了將搜尋與推理過程分離的「解耦搜尋接地 (DSG)」架構，使大型語言模型搜尋成本降低 98% 以上，並將延遲時間縮短了 68%。"
tags: [DoorDash, LLM, 成本削減, DSG, AI架構]
image: 2026-12-01-DoorDash-Reduced-LLM-Search-Costs-by-98-Without-Losing-Accuracy.jpg
image_alt: "象徵 DoorDash AI 搜尋成本削減技術架構的現代化資料流插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "阻礙 AI 商業化的最大障礙一直是「天文數字的維護成本」。DoorDash 的分離架構為技術如何剔除無效率以更深入扎根於現實生活，樹立了極佳的里程碑。"
quiz:
  - question: "DoorDash 為將搜尋成本降低 98% 而引入的核心架構名稱是什麼？"
    choices: ["原生搜尋繫結 (NSB)", "解耦搜尋接地 (DSG)", "通用查詢引擎 (UQE)"]
    answer: 1
    explanation: "DoorDash 開發了將搜尋從 LLM 外部分離的「解耦搜尋接地 (DSG)」架構，將成本降低了 98% 以上。"
  - question: "將搜尋過程移至 LLM 外部時所獲得的額外好處中，正確的是哪一個？"
    choices: ["伺服器發熱減少 50%", "延遲時間 (Latency) 縮短 68%", "韓語翻譯速度提升 3 倍"]
    answer: 1
    explanation: "根據 DoorDash 的研究結果，透過將搜尋從 LLM 外部分離，系統穩定性得到了提升，且延遲時間縮短了 68%。"
  - question: "作為引入整合計算消費者記憶體的混合式 AI 架構的結果，下列哪一項未被提及？"
    choices: ["購物車平均金額增加 17%", "雜貨結帳轉換率提升 24%", "應用程式下載次數增加 2 倍"]
    answer: 2
    explanation: "計算消費者記憶體的整合帶動了雜貨結帳轉換率提升 24% 以及購物車平均金額增加 17%。"
lang: zh-tw
ref: 2026-12-01-DoorDash-Reduced-LLM-Search-Costs-by-98-Without-Losing-Accuracy
---

想象一下。今天傍晚帶著疲憊的身軀回到家，打開了智慧型手機的外送應用程式。因為想吃點特別的食物，於是在搜尋欄輸入：「今天下雨，推薦一下香辣濃郁湯頭的麵食」。還不到一秒鐘的時間，App 就已經快速瀏覽了全球數千家餐廳的菜單與即時評論，俐落地將最適合的菜單呈現在畫面上。 

我們對這個便利的世界已經習以為常。然而，如果深入探討這神奇推薦背後發生的事情，就會展現出完全不同的面貌。每當使用者發出請求時，人工智慧 (AI) 都要親自翻遍全球網站、咀嚼並消化龐大資訊來思考，這需要**極其龐大的運算成本**。試想每天有數百萬次、甚至數千萬次這樣的提問湧入。對企業而言，單單是回應客戶一個微不足道的搜尋提問，都是巨大的財務負擔。

事實上，美國大型外送平台 DoorDash 就面臨了大型語言模型（LLM，Large Language Model，理解與生成人類語言的大規模人工智慧）每日高達數百萬次的呼叫成本大到難以負荷的問題 [Source 6]。由於盲目使用 AI 的成本太高，因此需要進行策略性的考量 [Source 6]。正因如此，DoorDash 找到了一個驚人的解決方案：在將 AI 搜尋成本大幅削減 **98% 以上**的同時，準確度不但維持不變甚至有所超越 [Source 3, Source 8, Source 9]。接下來我們將一步步探討他們是如何辦到這項壯舉的。

---

## 這為什麼重要？

無論人工智慧技術有多麼優秀，若其維持成本高於營收，企業便無法維持服務。特別是以大型語言模型 (LLM) 為基礎的查詢理解系統（QIU, Query Understanding，精確掌握客戶在搜尋欄中輸入語句意圖的系統），為了提升準確度，每次都必須將網路搜尋結果餵給 AI [Source 8, Source 11]。 

這就好比每次有客人來時，都要支付高昂的助理雇用費，讓助理去翻遍全村圖書館來影印資料。在此過程中產生的搜尋供應商費用，是侵蝕企業財務的主謀。如果維持 AI 技術的成本過高，企業最終只能調漲服務價格或縮減 AI 功能。換句話說，降低成本不僅僅是充實企業荷包的問題，更是**讓更多人能夠日常享受低價且強大 AI 福利的核心關鍵**。 

DoorDash 所實現的 98% 成本削減並非單純節省零錢 [Source 3, Source 8, Source 9]。由於它為打破作為 AI 大眾化最大障礙的「維護成本高牆」提供了具體的里程碑，因此備受全球科技界的高度關注。

---

## 輕鬆理解：「圖書館管理員」與「作家」角色的分離

DoorDash 工程師為了為了解決這個問題而引入的技術名稱是 **DSG (Decoupled Search Grounding, 解耦搜尋接地)** [Source 10]。名字有點難對吧？簡單來說，就是**將「找尋資訊（搜尋）」與「思考並寫作（推理）」完全分開** [Source 11]。

用這樣的比喻就能輕鬆理解。 

想像一下。一位非常知名的小說家（LLM）正坐在房裡，寫文章回答讀者寄來的問題。傳統的方式是，每當讀者提問時，小說家都要親自從座位上站起來，跑到巨大的圖書館裡翻書，找到所需資訊後再回到書桌前寫作。小說家是拿高薪寫作的，卻還要親自去圖書館找書這種簡單的差事，不僅耗費大量時間，成本（Token 使用量與 API 呼叫成本）也如滾雪球般暴增。

相反地，DoorDash 的 DSG 架構完全改變了這種方式。房裡另外配置了**專業管理員（搜尋系統）**。當讀者的提問進來時，管理員會立即跑到圖書館，快速且低成本地找出最準確、最核心的文件片段。接著，將這些精華資料整齊地整理好，交給小說家（LLM）。小說家不需要進行複雜的圖書館探索，只要根據管理員帶來的資料，就能迅速拼湊出精彩的回答。

另一個比喻是，就像頂級餐廳的主廚不需要每天親自跑去食材市場，而是由專業的食材流通團隊精選最新鮮、最便宜的食材送到廚房門口一樣。主廚只需專注於烹飪（推理），從而將效率發揮到極致。

將搜尋過程推至 LLM 外部後，發生了神奇的變化：
1. **成本暴跌**：昂貴的 LLM 親自上網搜尋的機會減少了，向搜尋供應商支付的費用急劇下降了 98% 以上 [Source 3, Source 8, Source 9]。
2. **速度提升**：消除了不必要的複雜運算，系統延遲時間（Latency，從下達指令到收到結果所需的時間）**縮短了 68%** [Source 12]。
3. **穩定性增強**：隨著搜尋和推理各自專注於獨立的角色，整個系統的穩定性顯著提高 [Source 12]。

---

## 當前狀況：實際購物環境中的驗證與驚人成果

理論上很棒，但在實際業務中真的能順暢運作嗎？DoorDash 將這個 DSG系統實際部署到大規模代理工作負載（Agentic Workloads）與電子商務查詢理解（QIU）工作負載中 [Source 11]。 

結果令人驚豔。與過去由 LLM 直接執行網頁搜尋的方式（原生搜尋）相比，DSG 系統在準確度方面不但沒有遜色，反而展現出**相當或微幅超越原生搜尋的準確度（Comparable or slightly exceeding native-search accuracy）** [Source 8, Source 11]。成本節省了 98% 以上，準確度卻反而更好或得以維持 [Source 3, Source 8, Source 9]。

不僅如此，DoorDash 建立了採用 **MCP (Model Context Protocol) 相容共享正式接地層（Shared Production Grounding Layer）**的系統，讓各種模型可以相互替換使用 [Source 10, Source 11]。這確保了不依賴單一特定 AI 模型，並能根據需要隨時切換為更便宜、效能更好的模型的靈活性 [Source 11]。

此外，DoorDash 除了優化搜尋與推理外，還引入了整合使用者運算記憶體的混合式 AI 架構 [Source 15]。其結果是，雜貨結帳轉換率大幅**提升了 24%**，購物車平均金額（Basket Size）**增加了 17%**，取得了實質的商業成果 [Source 15]。可謂是節省成本、提升效能、拉抬商業指標三者兼顧的完美結合。

---

## 未來發展如何？

DoorDash 的這次成果向全球人工智慧產業傳遞了強而有力的訊息。過去，企業深信若要提升 AI 效能，就必須盲目使用更大、更貴的模型。然而，他們證明了透過「架構創新」消除不必要的浪費，即使花費少得多的成本，也能發揮最高水準的效能。

未來，許多大型科技企業與服務平台將不再只一味榨取 LLM 本身的智慧，而是會效仿 DoorDash，朝著**將推理與搜尋分離並建立高效管道的方向**重新設計系統 [Source 11, Source 12]。 

對身為消費者的我們而言，這意味著什麼？這代表未來我們所使用的各種 App 與服務中所搭載的 AI 助理，將能以更快、更準確、毫無成本負擔且具備更多元功能的方式來到我們身邊。AI 不再只是少數富裕企業的專利，而是全面滲透至日常服務基礎設施的鐘擺，開始以更快的步伐向前邁進。

---

## 參考資料

1. [DoorDashудешевила поиск на98% без потери точности... | Дзен](https://dzen.ru/b/aw3lAr8fOVbz93ER) [Source 3]
2. [DoorDash Cuts LLM Search Costs by 98% by Decoupling ... - InfoQ](https://www.infoq.com/news/2026/11/doordash-decoupled-search/) [Source 8]
3. [DoorDash DSG: Cut LLM Web Search Costs 98% Without Losing ...](https://explainx.ai/blog/doordash-dsg-decoupled-search-grounding-98-percent-llm-cost-2026) [Source 9]
4. [DoorDash Slashes LLM Search Costs by 98% · Hacker News | Zeli](https://zeli.app/story/50703563) [Source 10]
5. [Decoupling Search from Reasoning: A Vendor-Agnostic Grounding ...](https://arxiv.org/pdf/2606.18947) [Source 11]
6. [How DoorDash Cut AI Search Costs by 98% — The Value Engineering](https://www.thevalue.engineering/news/doordash-ai-search-cost-reduction-98-percent.html) [Source 12]
7. [How to Cut LLM Search Costs 98% Without Losing Accuracy](https://www.kindchill.com/article/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy-doordash-dde90522-16fa-40c3-a120-0faafd66dba3) [Source 13]
8. [DoorDash's Hybrid AI Architecture: Balancing... — MeshCodeNews](https://news.meshcode.ai/news/doordash-hybrid-ai-architecture-llm-reliability-2026-07-23) [Source 15]