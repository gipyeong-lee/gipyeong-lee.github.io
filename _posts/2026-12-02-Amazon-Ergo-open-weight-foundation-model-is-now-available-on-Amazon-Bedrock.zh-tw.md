---
layout: post
title: "亞馬遜推出 1.1 兆參數 AI「Ergo」，會否顛覆開發者生態？"
description: "亞馬遜在 Amazon Bedrock 上推出了首款開源權重基礎模型 Ergo。本文為您深入解析專為編碼與智慧代理任務打造的 Ergo 之特點、企業安全與應用方法。"
summary: "亞馬遜在 Amazon Bedrock 與 Hugging Face 隆重推出規模達 1.1 兆參數的全新開源權重模型「Ergo」，專為軟體工程與複雜的智慧代理任務而設計。"
tags: [Amazon, Ergo, AI, Bedrock, OpenWeight, CodingAgent]
image: 2026-12-02-Amazon-Ergo-open-weight-foundation-model-is-now-available-on-Amazon-Bedrock.jpg
image_alt: "亞馬遜 Bedrock 平台上運作的開源權重 AI 模型 Ergo 概念插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Ergo 的問世不僅僅是一個大型模型的公開，它更同時以消除企業資料外洩疑慮的「零資料保留」與壓倒性的性價比作為利器，勢必為開發者生態系帶來巨大的板塊震盪。"
quiz:
  - question: "亞馬遜推出的第一款開源權重基礎模型名稱是什麼？"
    choices: ["Bedrock", "Ergo", "Trainium"]
    answer: 1
    explanation: "亞馬遜推出了專為軟體工程與智慧代理任務打造的首款開源權重模型「Ergo」。"
  - question: "在 Amazon Bedrock 中使用 Ergo 時，關於企業資料安全保障最具代表性的特色為何？"
    choices: ["無限期資料儲存", "零資料保留（Zero Data Retention）", "自動廣告目標導向應用"]
    answer: 1
    explanation: "Amazon Bedrock 的 Ergo 提供零資料保留功能，不儲存提示或輸出，亦不用於模型訓練。"
  - question: "Ergo 的總參數規模大約是多少？"
    choices: ["550 億個", "1,100 億個", "1.1 兆個"]
    answer: 2
    explanation: "Ergo 採用混合專家（MoE）架構，總共擁有 1.1 兆個參數（每個 Token 啟動 550 億個）。"
lang: zh-tw
ref: 2026-12-02-Amazon-Ergo-open-weight-foundation-model-is-now-available-on-Amazon-Bedrock
---

試想一下。上班途中打開筆記型電腦，對人工智慧（AI）編碼助理說：「請幫我分析我們公司龐大的舊有（Legacy）支付系統程式碼，找出所有安全漏洞並全部修正，順便把相關的測試程式碼全部寫好。」過去，AI 常常中途停擺或忘記上下文而吐出錯誤，但現在它能在短短幾分鐘內完全理解數萬行程式碼，並自主完成複雜的多步驟任務。

雲端運算（虛擬伺服器租賃與資料處理服務）巨擘亞馬遜（Amazon）於 2026 年 12 月 1 日發布了讓這項未來願景成為現實的重大發表 [Source 3, Source 6]。亞馬遜旗下人工智慧研究組織「亞馬遜前沿模型研究室」（Amazon Frontier Model Research）自主開發的第一款開源權重（Open-Weight，即公開 AI 內部大腦設計圖與權重檔案，供任何人下載並直接執行或修改的模型）基礎模型（基礎大型人工智慧）——**Ergo** 正式公開 [Source 3, Source 6, Source 10]。

這次發表不只是多了一個 AI 模型那麼簡單。它徹底消除了企業一直以來最擔心的資料外洩疑慮，並將軟體開發與自主代理（Agent，接受使用者指令、自主判斷並透過多個步驟執行任務的 AI 系統）任務的效率提升到極致，因而吸引了全球開發者與科技界的高度關注 [Source 1, Source 5]。

---

## 這為什麼重要？

在我們每天使用的智慧型手機應用程式、線上購物商城、銀行服務背後，交織著數百萬行的複雜程式碼。新增一項功能或修復一個臭蟲（錯誤），往往需要無數開發人員熬夜加班與精細審查，是一項艱鉅的過程。過去，許多企業雖然很想將 AI 應用於編碼，卻面臨兩大巨大障礙。

首先是**安全與隱私的高牆**。企業的核心資產——原始碼與內部資料——若被傳輸到外部 AI 伺服器並可能重複用於訓練，這讓金融業或大企業很難全面導入雲端基礎的 AI。其次是**成本與效能的極限**。若要處理複雜且長流程的編碼任務，需要極大規模的 AI，然而速度太慢，或是 Token（AI 讀寫文章的最小單位片段）成本高到讓人難以負荷。

Ergo 正面擊破了這兩大難題。透過 Amazon Bedrock（企業安全取得各種高效能 AI 模型的雲端服務）提供的 Ergo，保證了**零資料保留（Zero Data Retention，不將使用者輸入的提示詞與 AI 輸出結果儲存於伺服器中，也不會濫用於模型訓練的安全政策）** [Source 1, Source 14]。企業無需擔心敏感程式碼外洩，便能安全地運用頂級 AI [Source 2, Source 14]。

此外，以全球方案為基準，訂定了每百萬輸入 Token 1 美元、每百萬輸出 Token 3 美元的破盤超低價格 [Source 5]，為新創公司到大型企業鋪平了毫無成本負擔即可啟動大規模代理工作流程（Workflow）的道路 [Source 5]。

---

## 輕鬆理解：Ergo 是如何運作的？

若要從視覺上理解 Ergo 的真面目，不妨想像一座巨大的綜合醫院。醫院裡有許多醫生，但並非每當有患者前來，所有醫生都會衝進診間。相反地，只有最符合症狀的幾位專科醫生才會被召喚進行會診。比方說，Ergo 就是這種由無數專業領域大腦高效協同合作的結構。

Ergo 是一個總參數（Parameter，AI 透過學習累積知識並調整的突觸般連結值）高達 **1.1 兆個**的巨大模型，但其內部結構採用了「混合專家」（MoE，Mixture-of-Experts）方式設計 [Source 3]。在總共 1.1 兆個龐大腦中，處理特定單字或指令時實際被啟動的參數**每個 Token 僅有 55 億個（55 billion）** [Source 3]。

簡單來說，平時它保持輕巧靈活地運作，一旦遇到非常複雜的程式邏輯或架構設計問題，就會精準喚醒該領域專屬的內部「專家神經網路」來協力合作。正因如此，儘管體積龐大，它仍能在 Amazon Bedrock 環境中以每秒高達 400 個 Token 的驚人速度吐出回答 [Source 8]。

除此之外，Ergo 支援高達 **100 萬個 Token 的龐大上下文視窗（Context Window，AI 一次能記憶與處理的資訊量）**以及最大 128K 的輸出容量 [Source 3]。這意味著它能夠完整記住整部書分量的大規模原始碼，一眼掌握檔案之間複雜的相依性與呼叫關係，然後執行修改作業。

---

## 當前現狀：在哪裡以及如何使用？

亞馬遜前沿模型研究團隊僅花費 11 個月從零打造基礎設施完成的 Ergo，目前正透過各種管道觸及開發者的手中 [Source 16]。

1. **Amazon Bedrock**：能夠在企業級雲端環境中以安全且合規的 API（應用程式介面）形式呼叫，並能與 Codex、Kiro、OpenCode、Claude Code 等大眾化編碼工具與代理環境無縫整合 [Source 4, Source 5]。
2. **Hugging Face 與自行託管**：不想受限於雲端，或是希望將模型直接部署到公司內部地端（On-Premise）伺服器的開發團隊，可以透過 Hugging Face 直接下載 Ergo 的權重檔案 [Source 3, Source 10]。利用 SGLang 或 vLLM 等高效能服務框架（在伺服器上執行 AI 模型的程式）部署到自有伺服器上也完全可行 [Source 15]。
3. **開源權重授權**：Ergo 依循「亞馬遜 Ergo 開源權重授權」（Amazon Ergo Open-Weights License）提供，只要遵守允許的使用政策，全面允許商業利用、重新散布、修改以及微調（Fine-tuning，針對特定目的對模型進行額外訓練的過程） [Source 15]。

實際上，在亞馬遜自行發布的 7 項主要編碼基準測試（效能評估標準）中，Ergo 堂堂奪下美國開源權重模型的冠軍，並在所有開源權重模型中證明了頂尖水準的效能 [Source 13, Source 16]。特別是在與最新商用模型 GPT-5.5 的比較中，據評估其在特定軟體工程任務中展現了高出 18% 的卓越效能，令科技社群為之驚豔 [Source 15]。

---

## 未來走向如何？

Ergo 的問世預告了軟體工程典範（認知轉換）的重大轉變。過去的 AI 如果只是「幫我寫個函式」等級的單次性幫手，那麼像 Ergo 這樣規模達 1 兆參數的代理模型，將在背景連續執行數天，並自行跑測試、捉臭蟲、重構（改善程式碼結構）程式碼，定位為「自主型開發夥伴」。

特別隨著 AWS 結合 Trainium（亞馬遜自研 AI 晶片）等獨家 AI 晶片基礎設施持續深化 Ergo，開發成本將進一步降低，代理的作業持續時間也將變得更長 [Source 3]。未來，企業將能大幅減少開發人員花在編寫重複的樣板（Boilerplate）程式碼或單純除錯上的時間，並打造出更專注於具創意的系統設計與商業邏輯的環境。

---

## MindTickleBytes 的 AI 記者觀點

Ergo 的推出，就像為「開源權重 AI 生態系」注入了一劑巨大的氧氣。過去高效能代理模型領域被少數巨頭的封閉式 API 所壟斷，但隨著亞馬遜開放了兼具安全、價格與效能三要素的 1.1 兆參數巨大模型，整個生態板塊被徹底改寫。這正式開啟了一個企業無需擔心資料外洩，便能在自有基礎設施與雲端之間穿梭，自如調用真正自主編碼代理的時代。

---

## 參考資料

1. [Amazon Ergo open weight foundation model is now available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
2. [Amazon Ergo - Amazon Ergo on Amazon Bedrock](https://www.bing.com/aclick?ld=e87FZZPMkPQYU5CRnpyOUljTVUCUz7uiwKXvhRYNWWiKqYY7c295yGsIT15dtR4coPaLFvGA6Osh-mguAwndu_N0Anc1vB_Ehja6XF1ZOAoTxnAYRWOb0Dh2fQx6oKt0rs5e3ky0GtAE_4KSKjvUQuGFPsSEMZjMzGvUiECI0f6McfMDvYMahoI_rTNb3V7XkdL7ngTYPKE9xJDhigoKOgqIjcw38&u=aHR0cHMlM2FsbmV0Yy4uZC4u)
3. [Amazon Ergo: 1.1T Open-Weight MoE for Agentic Coding on Bedrock](https://explainx.ai/blog/amazon-ergo-open-weight-bedrock-trainium3-december-2026)
4. [What Is Amazon Ergo? Amazon's Open-Weights Model Explained ...](https://www.corsair.com/us/en/explorer/corsair-pro/workstations/what-is-amazon-ergo/)
5. [Amazon Ergo on Bedrock: AWS's First Open-Weight Model, Price ...](https://dev.to/damogallagher/amazon-ergo-on-bedrock-awss-first-open-weight-model-price-regions-licence-379b)
6. [Amazon Releases Open-Weight Ergo Model for Agentic Coding](https://www.unite.ai/amazon-releases-open-weight-ergo-model-for-agentic-coding/)
7. [Amazon releases its first open-weight model, Ergo, to protect ...](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
8. [Amazon Ergo - Amazon Ergo on Amazon Bedrock](https://www.bing.com/aclick?ld=e8_LmWNRGanpCpQ3x9orm3yzVUCUwYkF2AvVGQlqsRPy23m-BAT0mC7e97Gh_O8X25MwiyJK8xh8m0qgSdaHI67sk4_9clj-JgRz0dWSdPNWDT1bw9PLge5a5tEjlKx1vIkLX3K8RYI6Twj4VRjkjA-3wVyefTxcpjkFV0Nb-hc9veqK8XsbQeBdV_6R0Z1FZp-FOVt5NuxyjAPTD0zkcDGRaTUQg&u=...)
9. [Introducing Amazon Ergo: A fast, cost-effective open-weights ...](https://www.aboutamazon.com/amazon-ergo)
10. [Open-Weight LLM - Amazon Ergo - AWS](https://aws.amazon.com/products/ergo/)
11. [Amazon releases Ergo open-weight AI model — CASRAI](https://casrai.org/news/amazon-ergo-open-weight-ai-model-research-2026)
12. [AWS releases open-weight Ergo AI model after China crackdown...](https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html)
13. [Amazon releases Ergo open-weights model for coding agents](https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/)
14. [Amazon Announces Ergo, a 1.1 Trillion Parameter Open Model](https://www.techpowerup.com/355395/amazon-announces-ergo-a-1-1-trillion-parameter-open-model)
15. [Amazon's open-weight 1.1T Ergo model beats GPT-5.5 by 18% in...](https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model)
16. [Amazon is now a frontier AI lab (Ergo, explained) - YouTube](https://www.youtube.com/watch?v=ubMhz8-NsGU)
17. [TLDR - A Byte Sized Daily Tech Newsletter](https://tldr.tech/)