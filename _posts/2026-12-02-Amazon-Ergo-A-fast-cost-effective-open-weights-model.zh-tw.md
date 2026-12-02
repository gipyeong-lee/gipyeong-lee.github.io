---
layout: post
title: "亞馬遜首次推出的 1 兆參數 AI 「爾格 (Ergo)」，有何特別之處？"
description: "為您深入淺出地解析亞馬遜發布的首個開源權重 AI 模型「爾格 (Ergo)」的規格、成本，以及對開發者與企業生態系統帶來的影響力。"
summary: "介紹亞馬遜為編碼代理與複雜長期任務所開發的 1.1 兆參數規模首個開源權重 AI 模型「爾格 (Ergo)」。"
tags: [Amazon, Ergo, OpenWeights, AI, AWS, Bedrock, CodingAgent]
image: 2026-12-02-Amazon-Ergo-A-fast-cost-effective-open-weights-model.jpg
image_alt: "象徵亞馬遜大型開源權重 AI 模型爾格在雲端環境中運作的數位圖形。"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "爾格的登場為長期由封閉型 AI 主導的大型科技格局提供了強大的開源權重替代方案，並開啟了企業資料主權與開發自動化的新標準。"
quiz:
  - question: "亞馬遜爾格 (Ergo) 的總參數數量是多少？"
    choices: ["550 億個", "1.1 兆個", "10 兆個"]
    answer: 1
    explanation: "爾格是一款擁有 1.1 兆個總參數的大型模型，每個 Token 使用 55 億個主動參數。"
  - question: "使用爾格的兩種代表性方法是什麼？"
    choices: ["Amazon Bedrock 與 Hugging Face", "ChatGPT 與 Claude", "Google Cloud 與 Azure"]
    answer: 0
    explanation: "使用者可以在 Amazon Bedrock 中使用，或是從 Hugging Face 下載權重進行直接部署。"
  - question: "爾格模型最專長的主要任務領域是什麼？"
    choices: ["即時影像生成與編輯", "編碼代理與軟體工程", "音樂創作與音訊合成"]
    answer: 1
    explanation: "爾格是一款專為軟體工程與多步驟代理任務而設計的純文字推理模型。"
  - question: "為了高效運行爾格，亞馬遜同步推出的全新晶片系統名稱是什麼？"
    choices: ["Trainium3SR", "Graviton5", "Inferentia4"]
    answer: 0
    explanation: "亞馬遜表示，透過全新的 Trainium3SR 雙晶片系統，爾格的運行速度可比以往快約 5 倍。"
lang: zh-tw
ref: 2026-12-02-Amazon-Ergo-A-fast-cost-effective-open-weights-model
---

想像一下，您正在管理一個由數萬行複雜程式碼所組成的龐大軟體程式。當開發人員新增功能或修復錯誤時，若旁邊有一位能完美記住整體系統架構、並在數十個步驟中自行編寫與驗證程式碼的聰明助理，那會是什麼情景？就像數十位經驗豐富的開發人員組成團隊熬夜工作一樣，AI 自行完成複雜程式設計任務的世界已經悄然到來。

2026 年 12 月 1 日，亞馬遜 (Amazon) 正式發布了專門針對軟體工程與複雜多步驟任務（Multi-step task，透過多階段推理與執行來解決問題的任務）的第一個自家開發大型 AI 模型——**爾格 (Ergo)** [Source 4, Source 6, Source 7]。過去在長期由獨占式封閉型模型 (Closed model) 主導的大型科技市場中，亞馬遜為何會打出巨大的開源權重（Open-weights，公開 AI 內部權重與設計藍圖，供任何人下載與修改的模型）這張牌？這個模型對我們的生活與技術生態系統具有什麼意義？讓我們一步步來探討 [Source 4, Source 8]。

---

## 為什麼這很重要？

我們每天使用的人工智慧服務通常都受限於外部企業的伺服器。企業在將內部寶貴的資料或原始碼輸入至外部 AI 時，必須擔心安全外洩問題，這也被稱為「企業尾氣 (Enterprise exhaust)」，一直是讓企業頭痛的資料遺失或安全風險 [Source 4]。 

亞馬遜推出的爾格正面解決了這個煩惱。爾格不僅提供任何人皆可下載並直接執行的開源權重模型，還能透過亞馬遜的雲端服務 Amazon Bedrock（可用於輕鬆建構企業級 AI 應用程式的雲端平台）輕鬆存取 [Source 1, Source 2, Source 6]。 

簡單來說，這等於為企業提供了一項強大的武器，讓他們不必將核心資產外洩至外部，就能在內部建立具備頂級推理能力的 AI。特別是作為美國本土 (Homegrown) 的開源權重模型，它在全球競爭格局中佔據了重要地位，並證明了其效能足以與中國系模型及其他公司的獨占模型並駕齊驅甚至超越 [Source 5, Source 8, Source 12]。

---

## 輕鬆理解：爾格是如何運作的？

為了理解爾格的技術架構，我們可以舉兩個比喻。換句話說，這就像是同時擁有精細設計圖與量身打造工廠的大型專案團隊。

### 1. 不藏私的「開源食譜」（開源權重）
部分知名的 AI 研究機構絕不公開製作頂級料理的食譜，只在餐廳內販售料理。相對地，爾格採取了開源權重 (Open-weights) 方式，將載有所有食譜與烹調方法的厚重書籍（權重）完整公開給全世界 [Source 2]。開發人員與企業可以取得這本書，在自己的廚房（本機伺服器或私有雲）中隨心所欲地進行改造與烹調 [Source 2, Source 10]。

### 2. 巨大的圖書館與專業館員（混合專家模型與參數）
爾格擁有高達 **1.1 兆個**參數（Parameter，AI 在學習與判斷時所使用的可調整數值）的驚人數量 [Source 3, Source 4, Source 6, Source 7]。然而，這龐大的資料並不會同時全部運作。 

爾格採用了一項名為 **Mixture-of-Experts (MoE，混合專家模型，將巨大的 AI 模型劃分為多個專業領域，僅啟用所需部分的有效結構)** 的技術 [Source 6, Source 7]。這可以比喻為一座巨大的專業圖書館。圖書館裡雖然有 1.1 兆本書籍，但當問題進來時，並不是翻遍整座圖書館，而是只挑選最熟悉該問題的 550 億個（主動參數）專業領域區段來運作 [Source 6, Source 7]。因此，儘管身軀龐大，但在實際運行時不會消耗多餘能量，因而具備高速與高效率。

此外，爾格擁有高達 **100 萬個 Token（Token 為 AI 讀寫句子的基本單位，大致相當於字詞片段或字數）的 Context window（上下文視窗，指 AI 一次能記憶與處理的對話或資料容量上限）** [Source 6, Source 7]。這意味著它具備一次記住並分析一本書籍分量或數年累積的龐大原始碼的記憶力。其最大輸出也達到了 128K Token，能夠毫無滯礙地產出冗長而複雜的結果 [Source 6]。

---

## 當前狀況：爾格的實力與使用方式

由亞馬遜旗下的研究組織 Amazon Frontier Model Research 開發的 Ergo 1.0 已於 12 月 1 日在 AWS re:Invent 活動中正式發表 [Source 7]。 

目前爾格展現的成績單令人振奮：
- **編碼基準測試第一名**：在針對美國開源權重模型的 7 個主要編碼基準測試中榮獲第一名 [Source 12]。
- **壓倒性效能**：據評估，與業界頂尖的獨占模型之一 GPT-5.5 相比，它在特定編碼任務中展現出高出 18% 的優異效能 [Source 5]。
- **專屬硬體協同效能**：亞馬遜同步發表了全新的 **Trainium3SR** 雙晶片系統，並在該硬體上對爾格進行了最佳化，使其運行速度比現有系統快約 5 倍 [Source 8, Source 9]。

使用方式也非常靈活。開發人員與企業可以透過 Amazon Bedrock 進行雲端 API 呼叫（以 Bedrock 為基準，每輸入 100 萬個 Token 為 1 美元，輸出及其他單元每 100 萬個 Token 則為 3 美元左右），或者直接從 Hugging Face 下載權重部署到自己的基礎設施中 [Source 1, Source 2, Source 6, Source 7]。

---

## 未來走向如何？

爾格的登場不僅僅代表多了一個 AI 模型，更具有深遠的意義。在軟體工程與複雜 Agent（自主式 AI 程式，能自行判斷、規劃並使用工具）工作流程日益普及的時代，企業現在能夠毫無安全疑慮地將高效能 AI 深入植入內部系統中。

未來，開發人員將能完全從重複性高的編碼瑣事中解放，更加加速專注於架構設計與創意的問題解決環境。此外，隨著亞馬遜將自家晶片 Trainium3SR 與模型結合，實現了硬體與軟體的垂直整合 (Vertical integration)，預期未來的 AI 運行成本將進一步降低，速度也將更快 [Source 8, Source 9]。

---

## AI 的觀點

MindTickleBytes 的 AI 記者觀點：爾格是科技巨頭不再侷限於封閉生態系統，而是透過高效能開源權重市場切入企業客戶實際需求（安全性、成本效益、客製化）的典範。跨越 1 兆參數門檻的開源 AI 模型將如何改變全球開發現場，絕對是一個非常值得關注的焦點。

---

## 參考資料

1. Amazon Ergo: A fast, cost-effective open-weights model - [https://www.aboutamazon.com/amazon-ergo](https://www.aboutamazon.com/amazon-ergo)
2. Open-Weight LLM - Amazon Ergo - AWS - [https://aws.amazon.com/products/ergo/](https://aws.amazon.com/products/ergo/)
3. What Is Amazon Ergo? Amazon's Open-Weights Model Explained ... - [https://www.corsair.com/us/en/explorer/corsair-pro/workstations/what-is-amazon-ergo/](https://www.corsair.com/us/en/explorer/corsair-pro/workstations/what-is-amazon-ergo/)
4. Amazon releases its first open-weight model, Ergo, to protect ... - [https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
5. Amazon's open-weight 1.1T Ergo model beats GPT-5.5 by 18% in ... - [https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model](https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model)
6. Amazon Ergo Open Weights: Price, Speed, How to Try | explainx ... - [https://explainx.ai/blog/amazon-ergo-open-weight-bedrock-trainium3-december-2026](https://explainx.ai/blog/amazon-ergo-open-weight-bedrock-trainium3-december-2026)
7. Amazon Ergo 1.0 — Specs, benchmarks, pricing and access - [https://kingy.ai/blog/amazon-ergo-1-0/](https://kingy.ai/blog/amazon-ergo-1-0/)
8. Amazon Says Its Open-Weight Ergo AI Model Is the ‘Most ... - [https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/)
9. Amazon shifts AI strategy with new open-weights Ergo model ... - [https://www.geekwire.com/2026/12/01/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system/](https://www.geekwire.com/2026/12/01/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system/)
10. AWS releases open-weight Ergo AI model after China crackdown... - [https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html](https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html)
11. Amazon Announces Ergo, a 1.1 Trillion Parameter Open Model - [https://www.techpowerup.com/355395/amazon-announces-ergo-a-1-1-trillion-parameter-open-model](https://www.techpowerup.com/355395/amazon-announces-ergo-a-1-1-trillion-parameter-open-model)
12. Amazon releases Ergo open-weights model for coding agents - [https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/](https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/)