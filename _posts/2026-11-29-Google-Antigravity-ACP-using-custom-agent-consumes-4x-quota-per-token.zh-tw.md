---
layout: post
title: "不知不覺間 Token 消耗暴增 4 倍？Google Antigravity「自訂代理」爭議的真相"
description: "輕鬆了解在 Google Antigravity 環境中使用自訂代理（Custom Agent）時，Token 配額消耗量激增 4 倍的問題及其背景。"
summary: "隨著在 Google Antigravity ACP 中運行自訂代理時，Token 消耗量較預設代理暴增 4 倍的問題被提出，強大多代理平台的成本效益備受關注。"
tags: [GoogleAntigravity, AI開發, Token成本, 代理平台, 人工智慧新聞]
image: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token.jpg
image_alt: "顯示在電腦螢幕上的 Google Antigravity 開發環境與 Token 使用量圖表"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "在享受強大客製化 AI 功能時，事先掌握隱藏的資源消耗量與成本結構，將左右開發者生態系統的可持續性。"
quiz:
  - question: "在 Google Antigravity ACP 中使用自訂代理時，所回報的未預期現象為何？"
    choices: ["Token 配額消耗量達到 4 倍", "代理停止運作", "網際網路連線中斷"]
    answer: 0
    explanation: "[Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) 根據此 Issue 指出，運行自訂代理時，回報了 Token 配額較預設代理消耗 4 倍的現象。"
  - question: "在 Google Antigravity 2.0 中，協助開發者定義自訂代理行為並將其託管至基礎設施的工具為何？"
    choices: ["Antigravity SDK", "Antigravity Lens", "Antigravity Web Server"]
    answer: 0
    explanation: "[Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke) 根據報導，透過 Antigravity SDK，開發者可以親自管理自訂代理的行為與託管。"
  - question: "當主代理透過 YAML Frontmatter 設定呼叫子代理時，所使用的指令為何？"
    choices: ["invoke_subagent", "call_agent", "run_custom"]
    answer: 0
    explanation: "[Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/) 根據文件說明，如果在 YAML Frontmatter 中設定 `subagent: true`，主代理就能使用 `invoke_subagent` 進行呼叫。"
lang: zh-tw
ref: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token
---

想像一下。早上上班時，用公司發的企業信用卡像平常一樣買了几杯咖啡，結果到了月底結帳日，突然收到比平常多出 4 倍的帳單。仔細查看收據後發現，每次買一杯咖啡，都會持續被附加看不見的額外手續費。就像這樣，在我們無意間享受便利的背後，如果藏著意想不到的成本，會是多麼令人錯愕的事？

最近在人工智慧（AI）開發者社群中，也發生了類似令人錯愕的事情。在 Google 的下一代開發平台上呼叫專屬的客製化 AI 助理時，竟發現 Token（AI 讀寫句子時使用的最小單位碎片）的消耗量比預設設定暴增了足足 4 倍。究竟發生了什麼事？這個現象對我們代表著什麼意義？讓我們一步步來探討。

---

## 為什麼這很重要？

迎向人工智慧時代，全球無數的開發者與企業正積極將重複且枯燥的編碼工作交給 AI。Google 透過以代理為核心的開發平台 **Google Antigravity**，提供能在編輯器、終端機與瀏覽器之間穿梭、自主工作的編碼代理環境 [參見結合了商店與平台優勢的 [Google Antigravity Review, Pricing & Features (2026) | AgentsAI](https://agentsai.fyi/agents/google-antigravity)]。

在此平台中，開發者們試圖打造符合自身需求的**自訂代理（Custom Agent，針對特定目的進行客製化設定的 AI 助理）**來將工作效率最大化。然而，如果雇用客製化助理卻導致資源消耗量暴增 4 倍，會怎麼樣呢？對於想利用 AI 節省成本並提升生產力的開發者而言，這起未預期的「Token 4倍消耗問題」無疑是直接影響專案預算與營運效率的重大問題。隨著技術日益成熟，這類資源管理問題已成為衡量整個開發者生態系統可持續性的核心指標。

---

## 輕鬆理解：為什麼 Token 會膨脹 4 倍？

要直觀地理解這個現象，首先必須輕鬆帶過 **Token** 與 **ACP（Agent Client Protocol，代理客戶端協定）**究竟是什麼。AI 無法直接整本閱讀書籍，而是將句子拆解成「碎片（Token）」單位來理解。這相當於我們每使用一個字，就要支付一次 Token 成本。那麼，為什麼只改變了設定，Token 就會飆升 4 倍呢？讓我們透過兩個比喻來輕鬆探討。

> **[比喻 1：一般員工與專業顧問的差別]**
> 預設代理（形式如 `agy acp without --agent`）就像是熟悉公司規章的普通正職員工。接到提問後，便會立刻給出簡潔的回答。相反地，自訂代理則是特定領域的「外部專業顧問」。這位顧問不會獨自回答，而是會在背後召集 3 名輔助專家經過開會討論後才給出答案。表面看起來似乎是相同的回答，但由於在背後工作的輔助人力也跟著一起運作，導致整體對話量與資源消耗量一口氣暴增。

> **[比喻 2：一般行駛模式與四輪驅動渦輪模式]**
> 平時行駛在平坦道路時，就像一般轎車一樣省油地行駛；但一旦在後車廂裝上沈重的客製化行李（自訂設定），並切換至高效能行駛模式（Custom Agent）的瞬間，系統便會執行更多運算，資源消耗量瞬間飆升 4 倍，就像這樣的汽車一樣。

事實上，根據 Google Antigravity 文件指出，自訂子代理（Custom subagents）可以在 YAML Frontmatter 中設定 `subagent: true` 的設定值，且其設計結構為主代理透過 `invoke_subagent` 指令來進行呼叫 [詳情請參閱 [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)]。在這個過程中，由於進行了複雜的結構與額外的上下文傳遞，因而成為導致 Token 消耗量激增的原因。比喻來說，這就像是產生了某種隱藏的開會成本。

---

## 現狀：連版本資訊（Release Notes）中都沒有的驚人發現

這個問題最近透過 GitHub 上的某個開源 Issue 被公諸於世 [相關內容已詳細記載於 [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)]。 

調查指出，在預設代理環境（版本 1.5.16 與 1.5.17）中，Token 配額（Quota）的消耗量完全保持一致。照理說應該沒有任何差異。然而，當將自訂代理投入 ACP 環境中運行時，Token 消耗量卻準確暴增了 4 倍。更令人錯愕的是，針對這項變更事項或多重倍率的套用，官方版本資訊或事前通知中完全隻字未提 [參見同一出處 [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)]。這導致一線開發者們在毫不知情的情況下，面臨配額快速耗盡的窘境。

Google 在 I/O 2026 大會上野心勃勃地發表了 **Antigravity 2.0** [發表內容摘要請參閱 [Google Announces Antigravity 2.0: The Platform... | İsmail Hakkı EREN](https://ismailhakkieren.com/en/blog/google-antigravity-2-0-announced-platform-transformed)]。在此版本中，不僅提供多代理編排（Multi-agent orchestration）、原生桌面應用程式、全新 CLI 工具、語音控制支援，還開始提供能夠建構自訂代理的強大 SDK [參見同一出處]。 

實際上，這個平台的潛力極其巨大。舉例來說，曾有過這樣的展示案例：超過 90 個代理相互合作，僅花費 12 小時就建構出一個可運作的作業系統（OS），而消耗的 Token 成本甚至不到 1,000 美元，足見其在大規模平行自主任務中展現出卓越的效能 [關於這項驚人展示的記錄收錄於 [Google's Antigravity 2.0 Launch Is Huge Mess](https://www.generativeaipub.com/p/googles-antigravity-20-launch-is)]。然而，在這樣強大功能的背後，個別開發者所切身感受到的自訂代理使用成本竟然暴增 4 倍，這絕對是個不容輕忽的細節。旨在最大化生產力的創新與成本效益之間，一場微妙的拔河已然展開。

---

## 未來走向如何？

利用 Antigravity SDK，開發者們將能夠定義屬於自己的獨特代理行為，並將其直接託管至自身的基礎設施中 [詳細的開發者生態系統展望請參閱 [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)]。 

未來的觀戰重點在於 Google 究竟會選擇最佳化呼叫自訂代理時產生的 Token 浪費結構，還是將其視為多代理協作架構下無可避免的負擔並提供明確指引。對開發者而言，固然希望能盡情指使客製化助理，但在避免配額瞬間見底的悲劇發生前，短期內看來仍必須仔細監控自訂代理的設定與呼叫頻率。唯有在透明的成本結構與可預測的資源管理作後盾下，真正的代理大眾化時代才會全面開啟。

---

## MindTickleBytes 的 AI 記者視角

越是強大的工具，理解其在看不見的地方運作的機制就越顯重要。自訂代理帶來的便利背後，往往伴隨著更多對話與上下文交換的隱藏成本。隨著技術不斷發展，在「更聰明的助理」與「更合理的成本」之間尋找平衡點，將成為以精神（Ethos）為核心的開發者生態系統必須解決的最重要課題。

---

## 參考資料

1. [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)
2. [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)
3. [Google Antigravity Review, Pricing & Features (2026) | AgentsAI](https://agentsai.fyi/agents/google-antigravity)
4. [Agentes de IA gratis: Antigravity nueva actualización | custom agents](https://www.youtube.com/watch?v=bX9hPzdk3pU)
5. [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)
7. [Google's Antigravity 2.0 Launch Is Huge Mess](https://www.generativeaipub.com/p/googles-antigravity-20-launch-is)
8. [Google Antigravity - AntigravityApp](https://antigravity.google/product/antigravity-2/)
10. [Antigravity Environment Config (Interactions) - Agno](https://docs.agno.com/models/providers/native/google/usage/interactions-antigravity-environment-config)
11. [Google Gemini — семейство мультимодальных LLM от Google...](https://systems-analysis.info/wiki/Gemini)
12. [use-acp demo](https://marimo-team.github.io/use-acp/)
13. [Track updates, improvements, and bug fixes across Google Antigravity](https://antigravity.google/docs/changelog/)
14. [Google tests screen sharing and custom agents in Antigravity](https://www.testingcatalog.com/google-tests-screen-sharing-and-custom-agents-in-antigravity-ide/)
16. [Google Announces Antigravity 2.0: The Platform... | İsmail Hakkı EREN](https://ismailhakkieren.com/en/blog/google-antigravity-2-0-announced-platform-transformed)