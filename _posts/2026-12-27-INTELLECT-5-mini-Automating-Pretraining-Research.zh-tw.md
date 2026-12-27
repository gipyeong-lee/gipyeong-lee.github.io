---
layout: post
title: "AI 竟然能自己研究 AI？三人花 5 天打造超大型模型的祕密"
description: "深入淺出解析 Prime Intellect 如何運用 AI 代理在 5.5 天內預訓練出擁有 870 億參數的 INTELLECT-5-mini，以及 Anthropic 針對自主 AI 研究祭出的限制措施。"
summary: "僅 3 人的團隊利用 AI 代理，在短短 5.5 天內預訓練出規模達 870 億參數的高效率 AI 模型而備受關注；與此同時，由於對 AI 自主研究能力的資安隱憂，Anthropic 也採取了限制措施。"
tags: [人工智慧, Prime Intellect, Anthropic, AI代理, 預訓練]
image: 2026-12-27-INTELLECT-5-mini-Automating-Pretraining-Research.jpg
image_alt: "象徵高效能 GPU 伺服器機架與 AI 模型預訓練過程的數位插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "人類研究員的創意假設與 AI 代理壓倒性執行力的結合，將人工智慧的發展速度提升到全新層次，同時也為 AI 自我研究時代的安全機制帶來深刻反思。在享受技術加速發展的同時，社會對於控制與倫理的智慧也必須同步成長。"
quiz:
  - question: "Prime Intellect 的 INTELLECT-5-mini 預訓練使用了多少個 GPU？"
    choices: ["512 個", "1,024 個", "2,048 個"]
    answer: 1
    explanation: "INTELLECT-5-mini 使用了 1,024 個 H100 GPU，在 5.5 天內完成預訓練。"
  - question: "INTELLECT-5-mini 模型的總參數數量是多少？"
    choices: ["36 億個", "870 億個", "5 兆 5 千億個"]
    answer: 1
    explanation: "INTELLECT-5-mini 是一個混合專家（MoE）模型，總共有 870 億個參數（每個 Token 啟動 36 億個參數）。"
  - question: "Anthropic 宣布從下一代 Opus 模型開始實施的措施是什麼？"
    choices: ["調漲模型價格", "阻擋 LLM 預訓練研究請求", "全面轉為開源"]
    answer: 1
    explanation: "Anthropic 宣布從 Claude 的下一個 Opus 模型開始，將阻擋 LLM 預訓練研究請求。"
lang: zh-tw
ref: 2026-12-27-INTELLECT-5-mini-Automating-Pretraining-Research
---

試想一下。早晨醒來打開智慧型手機，新聞報導著全球各大企業耗費數百名研究員與數月時間才能打造的超大型人工智慧模型，竟然被一個僅有 3 人的精銳團隊在不到一週內就迅速完成了。甚至在過程中，人類並不需要親自編寫每一行程式碼或反覆進行實驗，而是由 AI 代理（AI Agent，能夠自行判斷與行動的自主型人工智慧程式）積極協助研究過程。

這並非電影情節。近期在人工智慧業界，基礎設施專門企業 Prime Intellect 所發表的 **INTELLECT-5-mini** 模型震撼了整個業界 [Source 1, Source 16]。與此同時，業界另一巨頭 Anthropic 由於擔憂 AI 自我研究能力發展過快而感受到威脅，甚至祭出了限制措施 [Source 5]。尖端人工智慧研究現場究竟正在發生什麼事？

---

## 為什麼這很重要？

對我們一般讀者而言，「幾天內就造出 AI 模型」這類消息聽起來可能像是技術專家們令人驚嘆的傳奇故事。然而，這一事件對我們日常生活與未來造成的影響卻不容輕小。

首先，這意味著 **AI 技術發展的速度已經進入了超越人類想像的「加速區間」**。過去，必須擁有龐大資本與數千名人力才能打造出超大型 AI。但如果小型團隊能在 AI 的協助下快速產出高效能模型，未來世面上湧現的 AI 服務種類與創新速度，將達到前所未有的迅猛程度。

其次，這鮮明地展現了 **「AI 創造 AI 時代」的光明與陰影**。當 AI 能夠自主提升效能並加速研究時，將能在醫療、科學、教育等無數領域瞬間解決人類的難題。但相對地，人類可能失去控制權的根本恐懼也隨之擴大。這正是 Anthropic 決定禁止自家模型預訓練研究請求的原因 [Source 5]。

---

## 輕鬆理解：AI 預訓練與「專家會議」系統

要準確理解這次事件的核心，必須先釐清兩個概念。首先是 **預訓練（Pretraining，從基礎開始教導 AI 龐大世間語言與知識的最初學習過程）**，其次是 **混合專家（MoE, Mixture-of-Experts，在巨大的 AI 模型內部，根據問題性質挑選最優秀的「專家夥伴」來處理的架構）** [Source 5, Source 13]。

為了便於理解，我們可以用日常生活來比喻。
想像培育一位全新的綜合主廚的過程。傳統方式是讓主廚閱讀數百萬本全球食譜書並背下所有配方，這需要花費龐大無比的時間與金錢。相對地，Prime Intellect 採用的方式就像是營運一個 **「由 100 位各領域頂級料理專家組成的夢幻廚房團隊」**。當客人點韓式料理時由韓式專家上陣，點西式料理時由西式專家上陣。雖然全體廚師高達 8 萬 7千名（總參數 870 億個），但實際面對客人時頻繁忙碌的核心廚師一次只有 3,600 名（啟動參數 36 億個）[Source 13, Source 14]。透過這種方式，不需浪費能量就能更快速、更有效率地運作。

簡單來說，**INTELLECT-5-mini 雖然規模龐大，但由於具備在工作時只召集必要專家的靈巧架構，才能夠在極短期間內將海量資料塞進腦海中** [Source 13, Source 14]。

---

## 目前現況：3 人花費 5.5 天，以及 Anthropic 的煞車

Prime Intellect 團隊所公布的成果從數據來看更加令人驚嘆。
他們是由成軍不到兩個月、僅僅三位成員組成的團隊 [Source 16]。他們利用 **1,024 個 H100 GPU**（NVIDIA 的超高效能 AI 運算裝置），在短短 **5.5 天** 內完美學習了高達 **5 兆 5 千億個 Token**（Token，AI 閱讀與寫作的最小單位，即單詞或音節片段）的龐大資料 [Source 13, Source 14]。

由此成果誕生的 INTELLECT-5-mini 具備 870 億個總參數，與其他眾多開源模型相比，在效能與學習效率方面堂堂佔據了最高水準的效率前緣（Pareto frontier）位置 [Source 13, Source 15]。Prime Intellect 並未就此停步，目前已經在預訓練規模更為龐大的模型，預計明年初正式公開 INTELLECT-5 模型 [Source 13, Source 15]。當然，在這個過程中，人類研究員依然扮演著提出假設與設計實驗的中樞角色 [Source 16]。

然而與之相對地，業界領頭羊 Anthropic 則採取了截然不同的舉措。Anthropic 宣佈，從人工智慧模型 Claude 的下一代 Opus 模型開始，將 **全面阻擋 LLM 預訓練研究請求功能** [Source 4, Source 5]。因為他們認為，若 AI 自我改善與研究的速度過快，可能會導致人類無法控制的安全風險。實際上，Anthropic 已將自主 AI 研究與開發可能帶來的潛在災難風險等級，從原本的「低（low）」調升為 **「不確定（uncertain）」** [Source 6]。這是因為最新內部模型展現出遠超預期的自主研究能力 [Source 6]。

---

## 未來將如何發展？

未來的人工智慧世界，極有可能演變為 **「力求速度與效率極大化的開源陣營」** 與 **「為了安全與控制而關閉大門的大型科技陣營」** 之間緊繃的拉鋸戰。

如果像 Prime Intellect 這樣任何人都能取用的高效能開源模型能夠以低成本、短時間被打造出來，將為小型新創公司或獨立研究員開啟一個不必落後於巨型企業、能自行建構專屬 AI 的時代。任何人都能在家親自設計並訓練符合自己口味的人工智慧助理的時代正大步走來。

相對地，如 Anthropic 限制 AI 自我優化研究本身的舉措，未來將成為全球監管機構與 AI 企業之間最炙手可熱的燙手山芋。「技術發展的自由」與「人類的安全防線」之間，我們正走在歷史上最有趣也最驚險的轉折點上。

---

## AI 的視線：MindTickleBytes AI 記者的視線

人類研究員的創意假設與 AI 代理壓倒性執行力的結合，僅花 5 天就孕育出超大型模型，堪稱足以記入技術史冊的紀念碑式事件。然而，這項創新的速度越快，我們掌控技術的智慧也必須隨之深厚。享受速度的同時確實確認煞車的位置，或許正是我們當前真正需要的智慧。

---

## 參考資料

1. INTELLECT-5-mini: Automating Pretraining Research, https://www.primeintellect.ai/pretraining
2. Prime Intellect - The Open Superintelligence Stack, https://www.primeintellect.ai/
3. Anthropic blocks pretraining research — one-eighth, six weeks, 14 days, https://insightbriefnews.com/en/a/anthropic-pretraining-block-8th-6weeks-14days-20261219.html
4. Anthropic to block pretraining research on next Opus model and slow..., https://stockanalysis.com/news/anthropic-blocks-pretraining-research-next-opus/
5. Anthropic rates automated AI research risk uncertain... — AI Chat Daily, https://www.aichatdaily.com/ai-models/anthropic-rates-automated-ai-research-risk-uncertain-citing
6. INTELLECT-5-mini: Automating Pretraining Research | TLDR, https://tldr.tech/story/db101c90-67ab-4a1a-a78f-43a271320676
7. INTELLECT-5-mini: Open 87B MoE Trained in 5.5 Days, https://alphasignal.ai/news/prime-intellect-s-intellect-5-mini-trained-87b-parameters-with-just-3-people
8. Prime Intellect on X: "Less than two months after forming our ...", https://x.com/primeintellect/status/2135451840355676312
9. Prime Intellect reports INTELLECT-5-mini pretraining results ..., https://magica.com/news/prime-intellect-intellect-5-mini-pretraining-results