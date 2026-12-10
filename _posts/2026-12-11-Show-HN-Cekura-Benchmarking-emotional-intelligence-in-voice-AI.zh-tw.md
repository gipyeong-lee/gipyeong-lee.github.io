---
layout: post
title: "當AI語音助理生氣或慌亂時... 測量『情感智商』的基準測試問世了"
description: "探究Cekura的CK-EQ基準測試以及語音AI評估的世界，該測試在實際通話情境中測試AI語音助理的情感智商與自然度。"
summary: "透過Cekura推出的情感智商（EQ）基準測試CK-EQ，探討如何評估各種語音AI模型在壓力情境與實際通話中對應得有多像人類。"
tags: [VoiceAI, Cekura, AI指標, 語音助理, 人工智慧]
image: 2026-12-11-Show-HN-Cekura-Benchmarking-emotional-intelligence-in-voice-AI.jpg
image_alt: "多種語音AI模型的情感智商與通話效能測試儀表板畫面"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "語音AI的效能正跨越單純聽懂並回答的階段，進入與人類進行微妙情感交流的領域。情感智商基準測試的出現，是AI要成為真正日常夥伴所必須經歷的重要驗證過程。"
quiz:
  - question: "Cekura最新發布的情感智商基準測試名稱是什麼？"
    choices: ["CK-EQ", "Tau-Voice", "Grok-EQ"]
    answer: 0
    explanation: "Cekura推出了CK-EQ基準測試，以客觀測量語音AI模型的情感智商與自然度。"
  - question: "Cekura的成立年份與總部所在地正確的是？"
    choices: ["2022年，紐約", "2024年，舊金山", "2023年，倫敦"]
    answer: 1
    explanation: "Cekura成立於2024年，15名員工總部設於舊金山。"
  - question: "Cekura的語音對語音基準測試中，測試的即時語音模型數量是多少個？"
    choices: ["5個", "9個", "50個以上"]
    answer: 1
    explanation: "Cekura的語音對語音基準測試測試了9個即時語音模型，包括GPT Realtime 2.1、Gemini Live等。"
lang: zh-tw
ref: 2026-12-11-Show-HN-Cekura-Benchmarking-emotional-intelligence-in-voice-AI
---

想像一下。今天早上，因為重要預約被取消，你懷著憤怒的心情打電話給客服中心。接電話的不是客服人員，而是人工智慧（AI）語音助理。然而，如果AI用機械化的聲音毫無靈氣地重複著「很抱歉，根據規定無法退費」，你會做何感想？受傷的心情將加倍，怒火也會中燒。 

相對地，如果AI用沉穩溫暖的聲音安慰你：「客戶您好，您今天一定因為預約的事情感到十分慌亂吧。我這就幫您確認並盡快協助您」，心情就會平靜許多。正如這樣，一項全新的標準誕生了，它不僅評估語音AI是否能聽懂人話，更評估它是否能像人一樣讀懂並反應情感 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

總部設在矽谷的新創公司Cekura是一家專門為語音及聊天人工智慧（AI）代理提供測試、評估與基準測試基礎設施的企業 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628), [Cekura:VoiceAIand ChatAIagents: Testing and... | Y Combinator](https://www.ycombinator.com/companies/cekura-ai), [LaunchHN:Cekura(YC F24) – Testing and monitoring for...](https://daily.dev/posts/launch-hn-cekura-yc-f24-testing-and-monitoring-for-voice-and-chat-ai-agents-jrw70dnta)。該公司於2024年由塔魯什·阿加瓦爾（Tarush Agarwal）、薩希吉·古普塔（Shashij Gupta）和西丹特·卡布拉（Sidhant Kabra）共同創立，目前有15名團隊成員在舊金山活躍 [Cekura:VoiceAIand ChatAIagents: Testing and... | Y Combinator](https://www.ycombinator.com/companies/cekura-ai)。他們最近推出的 **CK-EQ（Emotional Intelligence Benchmark）** 是一項客觀測量語音AI「情感智商」的創新基準測試 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

## 這為什麼重要？

我們在日常生活中已經頻繁遇到各種AI語音助理。從智慧型手機的語音對話功能到企業客服中心的自動應答系統，AI現在不再透過文字，而是透過「聲音」與我們溝通。然而，對於想要導入語音AI的企業或開發者而言，最大的困惑始終是：「到底該選擇哪一個模型才能最自然、最像真人？」 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。據Cekura統計，過去兩年間在檢視客戶的評估筆記時，選擇模型的問題也是最頻繁、最重要的話題 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

簡單比喻，這就像是為公司招募新進員工。與其招募履歷上經歷光鮮亮麗（文字處理能力、知識儲備量豐富）但實際應對時卻不擅長的人，不如找一位在與實際客戶通話時不會激怒對方、能靈活應對並撫慰對方情緒的「溝通能力」強的人。如果語音AI完全無法體察客戶的憤怒或慌亂，反而在不恰當的時間點笑出聲或以冰冷的語氣回答，企業的品牌形象勢必遭受重大打擊。

因此，客觀量化語音AI能否自然且充滿情感地對話的基準測試，將成為決定AI未來能多深植我們日常生活的核心里程碑。

## 輕鬆理解：如何衡量AI的情感智商？

Cekura在評估語音AI效能時，主要關注兩個核心軸線：**任務完成度（Task Completion）**與**自然度及情感智商（Naturalness/EQ）** [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

第一條軸線「任務完成度」是測量AI是否能實際完成指派給它的任務（例如：更改預約、處理退費等） [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。雖然過去也有用於此類測量的工具，但Cekura提供的CK-Task基準測試並非透過電腦模擬的虛擬對話，而是使用**實際錄製的資料**來提高準確度 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628), [CekuraBench — Capabilities, Use Cases, and FAQ | Superpower Daily](https://superpowerdaily.com/tools/cekura-bench)。

第二條軸線正是這次引發話題的 **CK-EQ** [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。簡單來說，就是把AI放到某種虛擬的演技考場中。評估過程如下進行：
1. **設定壓力情境**：設定金融服務支援、醫療保健支援、銷售代表、個人助理等4個主要產業領域，並設計出非日常且會引發壓力的棘手情境 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。
2. **進行實際通話**：並非虛擬模擬，而是由真實的人類通話者親自打電話，將AI語音模型推上考驗台 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。
3. **專家評估**：根據這些實際通話紀錄，由人類評估團根據嚴格的評分標準（Rubric）來審查AI模型的情感智商與自然度 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

這可以比喻為照片編輯App。照片的解析度或亮度調整等技術數值可以由電腦演算法自動測量。然而，照片所傳達的「感動」或「氛圍」終究需要人類親眼觀察與感受才能得知。Cekura的CK-EQ正是將AI的「聲音語調、節奏、同理心」等定性要素交由人類評估團親自評分，並轉化為客觀指標 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。

## 現狀：超過50個模型與即時語音對話測試

目前由Cekura營運的 **CekuraBench** 正在從自然度、效能、成本等面向，綜合評估來自OpenAI、Google、Nvidia、xAI等主要人工智慧（AI）供應商的50多個語音模型 [CekuraBench —voiceAIbenchmarks— Product... | What Ships](https://whatships.com/videos/cekura-bench/)。 

特別是在語音對話（整合語音識別與合成的模型）基準測試中，測試部署了包括GPT Realtime 2.1、Google Gemini Live、xAI Grok、Phonic等在內的9個即時語音模型，讓它們作為完整的電話通話代理進行測試 [CekuraBench — Capabilities, Use Cases, and FAQ | Superpower Daily](https://superpowerdaily.com/tools/cekura-bench), [CekuraBench: Speech-to-speech modelbenchmarkson... | ChatGate](https://chatgate.ai/post/cekura-bench)。這些模型在多達82種不同的壓力情境下，每個模型進行3次重複測試以驗證其可靠性 [CekuraBench — Capabilities, Use Cases, and FAQ | Superpower Daily](https://superpowerdaily.com/tools/cekura-bench), [CekuraBench: Speech-to-speech modelbenchmarkson... | ChatGate](https://chatgate.ai/post/cekura-bench)。

此外，Cekura透過與語音合成及對話技術企業Cartesia的合作，建立了一個讓使用者能夠新增專屬語音ID並複製個性化角色，以大規模測試AI代理的環境 [Cartesia \Cekuraenhances their automatedvoiceQA platform with...](https://www.cartesia.ai/customers/cekura/), [Cartesia \Cekuraenhances their automatedvoiceQA platform with...](https://www.cartesia.ai/customers/cekura)。Cekura不僅止於比較效能，更協助企業在推出實際服務前，以快上10倍的速度執行自動化品質管理（QA） [Cekura|AIVoiceAgent Testing and Observability](https://www.cekura.ai/?via=topaitools), [Cartesia \Cekuraenhances their automatedvoiceQA platform with...](https://www.cartesia.ai/customers/cekura)。

## 未來走向何方？

過去的語音機器人就像ARS導引語音一樣，只是生硬地吐出固定句子的工具。然而隨著即時語音對話模型的發展，AI如今已進入必須能偵測人類呼吸聲、語尾模糊瞬間以及慌亂神色的時代。

正如Cekura執行長塔魯什·阿加瓦爾所言，未來人工智慧市場的勝負關鍵將不再只是單純的運算能力，而是「哪一個模型能與人類進行最自然、充滿同理心的對話」 [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)。 

各位讀者在未來與企業客服中心或AI助理通話時，不妨留心聽聽看，AI是否不僅止於回答問題，還能對您的情緒做出多靈活的反應。在不久的將來，「AI安慰了我」這句話將不再是件稀奇的事。

## AI的視角

> MindTickleBytes AI記者視角
> 語音AI的競爭舞台正急遽從「正確傳達資訊」轉向「情感同理與自然溝通」。像Cekura的CK-EQ這樣的基準測試，將扮演至關重要的指南針角色，引導AI超越單純的工具，進化為理解人類情感的夥伴。請一同關注這項技術超越冰冷程式碼、披上溫暖嗓音的過程。

## 參考資料

1. [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628)
2. [Cekura| Evals,Benchmarksand RL Environments forVoiceAI](https://www.cekura.ai/)
3. [Cekura|AIVoiceAgent Testing and Observability](https://www.cekura.ai/?via=topaitools)
4. [Cekura:VoiceAIand ChatAIagents: Testing and... | Y Combinator](https://www.ycombinator.com/companies/cekura-ai)
5. [CekuraBench —voiceAIbenchmarks— Product... | What Ships](https://whatships.com/videos/cekura-bench/)
6. [CekuraBench — Capabilities, Use Cases, and FAQ | Superpower Daily](https://superpowerdaily.com/tools/cekura-bench)
7. [CekuraBench:VoiceAIBenchmarkFeatures, Pricing & Use Cases](https://www.nextfor.ai/products/cekura-bench)
8. [Contact Us |Cekura](https://www.cekura.ai/contact)
9. [LaunchHN:Cekura(YC F24) – Testing and monitoring for...](https://daily.dev/posts/launch-hn-cekura-yc-f24-testing-and-monitoring-for-voice-and-chat-ai-agents-jrw70dnta)
10. [Cartesia \Cekuraenhances their automatedvoiceQA platform with...](https://www.cartesia.ai/customers/cekura/)
11. [Measure and improve real-worldvoiceAIperformance | HumeAI](https://www.hume.ai/)
12. [How to Keep Track of EveryVoiceAICall (feat.Cekura, n8n) - YouTube](https://www.youtube.com/watch?v=ScreuK1jRgI)
13. [Cartesia \Cekuraenhances their automatedvoiceQA platform with...](https://www.cartesia.ai/customers/cekura)
14. [CekuraBench: Speech-to-speech modelbenchmarkson... | ChatGate](https://chatgate.ai/post/cekura-bench)