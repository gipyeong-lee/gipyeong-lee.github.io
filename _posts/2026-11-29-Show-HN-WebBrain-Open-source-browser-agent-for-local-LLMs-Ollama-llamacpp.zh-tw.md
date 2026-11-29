---
layout: post
title: "AI 走入你的瀏覽器：開源瀏覽器代理程式「WebBrain」的故事"
description: "帶您了解 WebBrain 這款免費開源的 AI 瀏覽器代理程式的核心功能與應用方法，它在 Chrome 和 Firefox 中同時支援本機 LLM 與雲端 API。"
summary: "WebBrain 是一項免費且開源的瀏覽器擴充功能，能夠結合 Ollama、llama.cpp 等本機人工智慧與雲端模型，讓您與網頁進行對話並自動化執行工作。"
tags: [WebBrain, AI Agent, Local LLM, Ollama, Open Source]
image: 2026-11-29-Show-HN-WebBrain-Open-source-browser-agent-for-local-LLMs-Ollama-llamacpp.jpg
image_alt: "描繪在 Chrome 瀏覽器側邊欄中與 AI 對話並瀏覽網頁的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "一個能在個人電腦中運作、如秘書般協助您處理整個瀏覽器的微型 AI 時代已經來臨。由於它能在無需擔憂隱私的情況下使用本機模型，未來將成為真正意義上的個人化 AI 代理程式。"
quiz:
  - question: "下列哪一項不是 WebBrain 所支援的瀏覽器？"
    choices: ["Chrome", "Safari", "Firefox"]
    answer: 1
    explanation: "WebBrain 支援 Chrome、Firefox 以及基於 Chromium 的瀏覽器。"
  - question: "在 WebBrain 中，無法用來執行本機人工智慧的工具為何？"
    choices: ["Ollama", "llama.cpp", "Photoshop"]
    answer: 2
    explanation: "WebBrain 支援透過 Ollama、LM Studio、llama.cpp 等工具進行本機推論。"
  - question: "下列關於 WebBrain 最大特點之一的敘述，何者正確？"
    choices: ["這是一項僅限付費訂閱的服務", "它是開源的，且同時支援本機模型與雲端 API", "完全不需要任何網路連線"]
    answer: 1
    explanation: "WebBrain 是免費且開源的，不僅支援本機 LLM，也支援連接使用者自有的雲端 API 金鑰。"
lang: zh-tw
ref: 2026-11-29-Show-HN-WebBrain-Open-source-browser-agent-for-local-LLMs-Ollama-llamacpp
---

我們每天都在開啟和關閉數十個網頁中度過。為了閱讀新聞報導、摘要長篇報告以及尋找所需資訊，我們無止盡地滑動著滑鼠滾輪。如果在這個過程中，身邊能有一位專屬秘書安靜地陪著我們一同閱讀畫面並回答問題，那會是怎樣的體驗？最近在開發者社群中受到高度關注的 **WebBrain**，就是一項能將這種願望化為現實的有趣工具 [參考美國 Hacker News 介紹文 - [Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)](https://github.com/webbrain-one/webbrain)]。

在本文中，我們將探討隱藏在複雜人工智慧技術用語背後的本質，並以溫暖的角度來解析 WebBrain 是如何改變我們的網頁瀏覽方式。

---

## 為什麼這很重要？

隨著人工智慧（AI）服務普及，我們經常將 ChatGPT 這類對話式模型開在瀏覽器分頁中來使用。然而，每次遇到想知道的問題時，都要把網頁內容複製並貼到聊天機器人視窗中，其實相當麻煩。此外，也有很多人會擔心自己正在閱讀的機密網頁文件或個人資料被傳送到雲端伺服器上。

WebBrain 的出現就是為了解決這些不便，它是一項**免費且開源的 AI 瀏覽器代理程式（Browser Agent，能在使用者瀏覽器上閱讀網頁並自主執行任務的程式）** [[Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)](https://github.com/webbrain-one/webbrain)]。它最顯著的特點在於無需依賴外部雲端伺服器，而是能夠直接連接在您的電腦（本機）上運行的 AI 模型 [Open-source AI browser agent — chat with pages, automate tasks...](https://chromewebstore.google.com/detail/webbrain/ljhijonmfahplgbbacgcfnaihbjljhhb]。

簡單來說，這就像是在網頁視窗的側邊欄中，安裝了一位在您電腦內部安全運行的聰明秘書。對於重視資料隱私（Privacy）的使用者而言，這絕對是個令人振奮的好消息。

---

## 輕鬆理解：WebBrain 是如何運作的？

為了讓大家輕鬆理解 WebBrain 的運作原理，我們舉兩個比喻。

### 1. 圖書館員與個人閱讀燈的比喻
想像一下，您正在閱讀一本非常厚的百科全書。傳統的做法是將書本影印後拿到圖書館中央服務台（雲端 AI）去提問。相對地，WebBrain 就像是一位坐在您書桌旁、每當您翻頁時就能即時掌握內容並回答問題的**個人閱讀燈館員**。只要您的電腦效能允許，所有的對話都在您的書桌上完成，完全不必擔心資訊外洩 [Use Ollama or LM Studio with a Chrome AI agent · Nanobrowser Docs](https://nanobrowser.ai/docs/local-models)。

### 2. 引擎與汽車的關係
打個比方，WebBrain 是以瀏覽器擴充功能（Extension，擴充瀏覽器功能的微型程式）的形式運作 [WebBrain — Free Open-Source AI Browser Agent (Self-Hostable...)](https://dev.to/emre_sokullu_730c775406a4/webbrain-free-open-source-ai-browser-agent-self-hostable-alternative-to-claude-in-chrome-sider-33ka)。這個程式本身扮演著讀取畫面與下達指令的「方向盤」角色。至於 AI 的「引擎」部分，則可以由使用者自行選擇。

在底層配置了 **llama.cpp（能讓使用者在電腦上輕量化運行開源大型語言模型的基礎開放引擎）**，並在此基礎上包裝了更易於使用的 **Ollama（協助使用者在不需複雜設定的情況下，於本機環境輕鬆執行開源 AI 的平台）**，或是像 **LM Studio（透過圖形介面輕鬆執行與管理本機人工智慧模型的程式）** 等工具作為引擎來進行結合 [Локальный ИИ на компьютере: Ollama, LM Studio или llama.cpp...](https://blog.fillikam.com/guides/lokalnyy-ii-lm-studio-ollama-llama-cpp/)。

換句話說，它是以開源引擎 llama.cpp 為基礎，套上了 Ollama 或 LM Studio 這類便利的外包裝，而 WebBrain 則扮演著將這些工具與瀏覽器側邊欄連結起來的橋樑角色 [Локальный ИИ на компьютере: Ollama, LM Studio или llama.cpp...](https://blog.fillikam.com/guides/lokalnyy-ii-lm-studio-ollama-llama-cpp/)。

---

## 目前現狀：它能做什麼？該怎麼使用？

目前 WebBrain 作為一項免費且開源的專案，已可在 Chrome、Firefox 以及基於 Chromium（Chrome 背後的開源瀏覽器引擎）的瀏覽器中自由使用 [[Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)](https://github.com/webbrain-one/webbrain), [WebBrain - Use local llama.cpp or bring a cloud-model key while...](https://ai-toolbase.com/en/tools/webbrain/)]。

其主要功能包含：
- **頁面理解與對話（Page Understanding）**：讀取並理解當前開啟的網頁，在側邊欄視窗中提出問題即可獲得即時解答 [WebBrain — Free Open-Source AI Browser Agent (Self-Hostable...)](https://dev.to/emre_sokullu_730c775406a4/webbrain-free-open-source-ai-browser-agent-self-hostable-alternative-to-claude-in-chrome-sider-33ka)。
- **資訊擷取與工作自動化**：從網頁中篩選出所需資料，或自動化執行包含多個步驟的複雜工作流程（Workflow） [[Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)](https://github.com/webbrain-one/webbrain)]。
- **靈活的模型選擇**：除了本機環境（Ollama、LM Studio、llama.cpp 等）之外，若有需要，也可以輸入 OpenAI、Anthropic Claude、Gemini 或 OpenRouter 等雲端模型的個人 API 金鑰（API Key，程式之間連線所需的密鑰），與雲端高效能模型進行連結 [Open-source AI browser agent — chat with pages, automate tasks...](https://chromewebstore.google.com/detail/webbrain/ljhijonmfahplgbbacgcfnaihbjljhhb, [WebBrain - Use local llama.cpp or bring a cloud-model key while...](https://ai-toolbase.com/en/tools/webbrain/)]。

---

## 未來發展如何？

過去，若要使用人工智慧，我們必須完全依賴大型科技公司所提供的雲端服務。然而，像 WebBrain 這類開源工具的發展顯示出，使用者正朝著根據自身硬體效能與隱私偏好來直接掌握人工智慧主導權的方向前進。

隨著未來電腦效能的進一步提升，不需經過沉重的雲端伺服器、就能在瀏覽器上瞬間處理龐大網頁工作的本機 AI 代理程式將會變得更加普及。這不僅是開發者，就連一般使用者也能在不用擔憂隱私外洩的情況下，免費享有瀏覽器中的聰明秘書。

---

## MindTickleBytes 的 AI 記者觀點

一個能在個人電腦中運作、如秘書般協助您處理整個瀏覽器的微型 AI 時代已經來臨。由於它能在無需擔憂隱私的情況下使用本機模型，未來將成為真正意義上的個人化 AI 代理程式。

---

## 參考資料

1. [Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)](https://github.com/webbrain-one/webbrain)
2. [Open-source AI browser agent — chat with pages, automate tasks...](https://chromewebstore.google.com/detail/webbrain/ljhijonmfahplgbbacgcfnaihbjljhhb)
3. [WebBrain — Free Open-Source AI Browser Agent (Self-Hostable...)](https://dev.to/emre_sokullu_730c775406a4/webbrain-free-open-source-ai-browser-agent-self-hostable-alternative-to-claude-in-chrome-sider-33ka)
4. [WebBrain - Use local llama.cpp or bring a cloud-model key while...](https://ai-toolbase.com/en/tools/webbrain/)
5. [Локальный ИИ на компьютере: Ollama, LM Studio или llama.cpp...](https://blog.fillikam.com/guides/lokalnyy-ii-lm-studio-ollama-llama-cpp/)