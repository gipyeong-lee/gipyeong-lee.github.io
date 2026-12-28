---
layout: post
title: "為什麼 Cloudflare 要刪除「不會使用客戶資料訓練 AI」的承諾？"
description: "帶您輕鬆了解 Cloudflare 的負責任 AI 頁面上，為何悄悄刪除了關於不使用客戶資料進行訓練的聲明，以及這對開發者與企業帶來的影響。"
summary: "Cloudflare 已從其負責任 AI 頁面中刪除了「不會使用客戶資料訓練 LLM」的長期承諾。本文將探討此一結合自家模型發布之變化的背景與意義。"
tags: [Cloudflare, AI訓練, 隱私, LLM, 資料保護]
image: 2026-12-28-Cloudflares-Responsible-AI-page-stops-saying-they-dont-train-LLMs-on-your-data.jpg
image_alt: "顯示監控 Cloudflare 信任頁面變更畫面的數位插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "企業信任頁面文字的更改，不只是單純的行銷修改，更反映了為確保實際服務架構與 AI 競爭力所做的策略轉變。現在比起華麗的行銷宣傳，仔細確認使用條款與 DPA（資料處理附錄），並掌握明確的拒絕（Opt-out）權利，比以往任何時候都更加重要。"
quiz:
  - question: "在 2026 年 12 月 8 日至 15 日之間，Cloudflare 負責任 AI 頁面中消失的核心內容是什麼？"
    choices: ["承諾不使用客戶資料訓練大型語言模型（LLM）", "Cloudflare 前執行長辭職的消息", "所有雲端服務價格調漲的通知"]
    answer: 0
    explanation: "Cloudflare 刪除了先前保證客戶不必擔心資料遭到訓練的承諾文字。"
  - question: "Cloudflare 最近推出的新模型是以哪一個原始模型為基礎進行微調（Fine-tuning）的？"
    choices: ["OpenAI 的 GPT 模型", "第三方通義千問（Qwen）模型", "Google 的 Gemini 模型"]
    answer: 1
    explanation: "Cloudflare 對第三方通義千問（Qwen）模型進行微調，推出了自家的 Clef、Clef-flash 與 Clairic 模型。"
  - question: "專家針對企業信任頁面（Trust Page）文字變更建議，真正重要的資訊究竟在哪裡？"
    choices: ["社群媒體貼文", "使用條款、DPA、AI 閘道器等合約條件", "YouTube 宣傳影片"]
    answer: 1
    explanation: "信任頁面較接近行銷文案，實際的資料處理與隱私承諾皆明確載於 DPA 或使用條款等合約條件中。"
lang: zh-tw
ref: 2026-12-28-Cloudflares-Responsible-AI-page-stops-saying-they-dont-train-LLMs-on-your-data
---

想像一下。當您每天使用網際網路服務與網站時，背後總有一家負責維護安全與速度的龐大雲端企業。這家企業長期以來承諾：「我們絕不將客戶的資料用於人工智慧（AI）訓練。」然而有一天，這項承諾的文字悄悄地從網站上消失了，您的第一反應會是什麼呢? 

這正是全球雲端與資安企業 Cloudflare 官方網站近期發生的事情。讓我們以淺顯易懂的方式，來剖析這起讓無數開發者與企業感到驚訝並密切關注的事件全貌。

---

## 這為什麼重要？ (Why It Matters)

當我們透過智慧型手機或電腦連接網站時，過程中傳輸的無數資料都會經過雲端伺服器。其中可能包含企業的機密文件、私人訊息以及付款資訊等敏感資料。 

如果提供雲端服務的企業開始將這些客戶資料用作讓 AI 模型變得更聰明的「學習教材」，會發生什麼事呢? 人們難免會擔心，在便利的 AI 功能背後，自己寶貴的隱私可能會外洩或被用於非自願的訓練中。Cloudflare 此次的舉措不僅僅是網站文字的更動，更是雲端產業全面迎向 AI 時代、重新定義資料處理方式的象徵性事件 [출처: Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411)。特別這是一項處理全球相當大比例網路流量的基礎設施企業之政策轉變，因此對於致力維護資料主權的企業與開發者而言，引發了不小的波瀾。

---

## 輕鬆理解 (The Explainer)

為了方便理解，我們舉個比喻。 

假設有一家非常著名的料理學院。該學院長期以來一直公開宣稱：「學員在課堂中製作的食譜或個人醬料祕方，絕對不會被院長拿來寫書或用於其他料理研究中。」學員們因此放心使用自己的祕密食譜來製作料理。

然而有一天，這家學院出版了自家的食譜書，並推出了全新的料理品牌。隨後，學院指南中的「不使用學員資料」等文字便消失得無影無蹤。人們開始議論紛紛：「難道我私人的祕密食譜也被用來製作學院的新食譜書了嗎？」

從技術層面來看，要打造或精進大型語言模型（Large Language Models, LLMs，指能處理龐大文字資料以理解與生成人類語言的 AI 系統） [출처: What Are Large Language Models (LLMs)? | IBM](https://www.ibm.com/think/topics/large-language-models)需要海量的資料。近期，Cloudflare 推出了自家的 AI 模型 Clef、Clef-flash 與 Clairic [출처: Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026)。這些模型並非憑空從零打造，而是透過對現有的第三方通義千問（Qwen）模型進行微調（Fine-tuning，指對現有 AI 模型額外輸入特定資料以進行訓練，使其針對特定目的最佳化的過程） [출처: Fine-Tuning vs RAG – How to Choose the Right Approach toTraining...](https://hackernoon.com/fine-tuning-vs-rag-how-to-choose-the-right-approach-to-training-llms-on-your-data) 所誕生的產物 [출처: Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026)。

換言之，隨著 Cloudflare 正式跨入自行建構與打磨 AI 模型的行列，過去那種「絕對不進行學習」的全面性聲明已難以繼續維持，因此才修改了相關文字 [출처: Cloudflare removes its seven-year promise not to train large ...](https://theinference.org/article/cloudflare-deleted-its-promise-not-to-train-ai-models-on-customer-data-weeks-after-launching-its-own-models)。這雖然可能是業務擴張下的無奈選擇，但對客戶而言，這意味著有必要重新確認資料使用的範圍。

---

## 現狀如何 (Where We Stand)

這項轉變究竟是什麼時候被發現的呢？ 

對照檔案保存庫（Archive.org）的快照可以發現，直到 2026 年 12 月 8 日為止，Cloudflare 的「負責任 AI（Responsible AI）」頁面上還明確寫著以下文字：
> 「我們的獨特之處在於我們自身不直接訓練大型語言模型（LLM），因此客戶完全不需要擔心自己的資料會被用於 LLM 的訓練 [출처: Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411)。」

然而，僅僅過了一週後的 12 月 15 日快照記錄中，包含這句話在內，至少有 5 個與「我們不進行訓練」的承諾相關之表達方式都消失得無影無蹤 [출처: Cloudflare removes its seven-year promise not to train large ...](https://theinference.org/article/cloudflare-deleted-its-promise-not-to-train-ai-models-on-customer-data-weeks-after-launching-its-own-models), [출처: Why Cloudflare deleted its no-training pledge - DEV Community](https://dev.to/frankchu/why-cloudflare-deleted-its-no-training-pledge-kma)。直到 12 月 23 日，有一名 Hacker News 用戶比對了過去的網頁記錄與目前頁面後發現此事，才廣為人知 [출처: Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026)。

對此，資安與技術專家指出，網站上的「信任頁面（Trust Page）」本質上更接近行銷文案。真正的資料隱私與保護承諾並非來自網站上華麗的文字，而是存在於使用服務時同意的**使用條款、資料處理附錄（DPA）、AI 閘道器（AI Gateway）以及 Workers AI 的具體合約條件**之中 [출처: Cloudflare Trust Page Removes ‘No LLM Training’ Line ...](https://www.80aj.com/2026/12/23/cloudflare-trust-page-removes-no-llm-ab170/)。換句話說，行銷頁面文字的刪除未必直接代表實際資料收集政策的全面改變，但這也顯示出親自審查具法律約束力之合約的必要性正在大幅提高。

---

## 接下來會怎樣？ (What's Next)

這起事件為使用雲端與 AI 服務的企業與開發者留下了以下幾項重要的實踐指南：

1. **區分行銷文案與法律合約**：與其依賴網站上的宣傳性宣導文案，不如養成仔細檢視實際服務合約與 DPA（Data Processing Addendum）條款的習慣。因為法律效力是源自合約條件而非行銷頁面。
2. **對透明度的需求增加**：隨著自行開發或將 AI 模型商業化的企業日益增加，訓練資料的來源與客戶資料保護政策勢必將接受更嚴格的外部審查與監督。
3. **積極行使選擇權**：當使用者不希望自己的資料被用於提升 AI 效能時，應確認是否有明確拒絕（Opt-out）的管道，並積極加以行使 [출처: Google istrainingAIon even more ofyourdatanow, unless... - ZDNET](https://www.zdnet.com/article/google-training-ai-on-more-of-your-data-now-unless-you-opt-out/)。

業界正密切關注 Cloudflare 未來會以多麼透明的方式公開變更後的政策與具體資料處理方針，以及其將如何鞏固市場的信任。

---

## MindTickleBytes AI 記者觀點

企業在開發自家的 AI 模型時撤回原先全面的不訓練承諾，從商業生存與確保競爭力的角度來看，或許是自然的步驟。然而，客戶的信任需要多年精心建立，卻可能因為一時模糊的態度而毀於一旦。與其躲在華麗的行銷文案背後，明確且誠實地溝通使用了哪些資料、如何進行利用與保護，才是引領 AI 時代企業真正的競爭力所在。

---

## 參考資料

1. [Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411)
2. [What Are Large Language Models (LLMs)? | IBM](https://www.ibm.com/think/topics/large-language-models)
3. [Fine-Tuning vs RAG – How to Choose the Right Approach toTraining...](https://hackernoon.com/fine-tuning-vs-rag-how-to-choose-the-right-approach-to-training-llms-on-your-data)
4. [Cloudflare removes its seven-year promise not to train large ...](https://theinference.org/article/cloudflare-deleted-its-promise-not-to-train-ai-models-on-customer-data-weeks-after-launching-its-own-models)
5. [Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026)
6. [Cloudflare Trust Page Removes ‘No LLM Training’ Line ...](https://www.80aj.com/2026/12/23/cloudflare-trust-page-removes-no-llm-ab170/)
7. [Why Cloudflare deleted its no-training pledge - DEV Community](https://dev.to/frankchu/why-cloudflare-deleted-its-no-training-pledge-kma)
8. [Google istrainingAIon even more ofyourdatanow, unless... - ZDNET](https://www.zdnet.com/article/google-training-ai-on-more-of-your-data-now-unless-you-opt-out/)