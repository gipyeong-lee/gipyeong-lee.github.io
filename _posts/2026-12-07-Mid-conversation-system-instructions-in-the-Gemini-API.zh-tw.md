---
layout: post
title: "如果在與 AI 對話時可以改變規則？Gemini API 的全新變革"
description: "深入了解 Gemini API 的全新功能，在不丟失對話上下文的情況下，即時更改系統指令與工具。"
summary: "隨著 Gemini API 導入互動 API (Interactions API)，開發者現在可以在對話中途自由新增與修改系統指令和工具。"
tags: [Gemini API, AI 開發, 互動 API, 提示詞快取, 人工智慧]
image: 2026-12-07-Mid-conversation-system-instructions-in-the-Gemini-API.jpg
image_alt: "數位插圖，表現在 Gemini API 介面中於對話期間即時更改系統指令與工具的畫面"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "在對話過程中靈活更改規則的功能，是提升 AI 代理效率與降低成本的重要躍進。"
quiz:
  - question: "在 Gemini API 中，允許在對話中途更改系統指令與工具的全新 API 名稱是什麼？"
    choices: ["互動 API (Interactions API)", "快取管理器 API", "串流控制 API"]
    answer: 0
    explanation: "透過互動 API (Interactions API)，可以在對話過程中靈活更改系統指令或工具。"
  - question: "在對話中途更改系統指令時，最大的優點是什麼？"
    choices: ["不需要從頭重新讀取整個對話，從而節省成本與時間", "網際網路連線變快", "螢幕解析度提高"]
    answer: 0
    explanation: "能夠在不丟失提示詞快取並維持對話上下文的情況下套用新規則，在成本與效能方面極具優勢。"
  - question: "與對話訊息相比，系統指令 (System Instructions) 具有什麼特點？"
    choices: ["以與使用者訊息相同的權重處理", "被隔離開成為高階系統欄位，以比使用者對話內容更強的權重套用于模型中", "只有開發人員看得到，AI 會忽略它"]
    answer: 1
    explanation: "系統指令被結構化為與對話訊息分離的高階系統欄位，相比使用者對話內容，會以更強的權重反映在模型中。"
lang: zh-tw
ref: 2026-12-07-Mid-conversation-system-instructions-in-the-Gemini-API
---

想像一下，你正與人工智慧 (AI) 助理進行長時間的對話以處理複雜的工作。在對話進行了一段時間後，突然需要對 AI 套用新規則或賦予新工具。在過去的技術中，每當遇到這種情況，AI 都必須從頭重新讀取至今為止的所有對話，或者乾脆重設對話並從頭開始。 

但現在，不再需要這麼做了。Google 針對人工智慧開發者推出了 Gemini API（Gemini API，一種能利用 Google 人工智慧模型來建構應用程式的程式介面），新增了能在對話期間即時更改規則與工具的功能 [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)]. 本文將深入淺出地探討這項變革對 AI 與我們的日常生活具有什麼樣的意義。

---

## 為什麼這很重要？

對我們一般使用者來說，這聽起來可能只是「AI 在對話中能聰明地改變行為方式」，但對開發人員與服務營運商而言，這是成本與效率上的巨大革新。 

在以往的 AI 系統中，對話越長，AI 需要記住的資訊就越多。如果在中途稍微修改系統指令（System Instructions，定義 AI 應遵循的基本行為原則或角色的指引）或新增功能，AI 就必須從頭開始重新分析整個對話。這就像在舞台劇演到一半時，每當劇本更改，演員們就得從第一幕的所有台詞重新背起一樣。這自然需要花費很長的時間，也會消耗大量的電腦資源（成本）。

透過這項新導入的功能，開發人員現在可以在對話中途發送新指令，並自由新增或移除工具。由於不需要從頭重新讀取整個對話，因此可以防止成本急劇攀升 [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)]. 換句話說，使用者能夠享有流暢、自然且靈活的 AI 體驗，而服務提供者也能大幅減輕成本負擔。

---

## 輕鬆理解：透過極端的戲劇與烹飪比喻來看

讓我們用兩個比喻來輕鬆拆解這個複雜的技術概念。

### 第一個比喻：舞台劇的總導演與演員
想像一場長時間進行的馬拉松舞台劇。演員（AI）記住了至今為止與觀眾進行了什麼對話、經歷了哪些情境。然而，如果在中途觀眾的喜好改變了，需要稍微修改戲劇類型，或者必須遞給演員新的道具（工具）。 
在過去的系統中，如果要修改劇本，必須完全中止戲劇並從頭重新升起布幕。但這次推出的新功能就像是**「在不停止戲劇的情況下，導演在舞台上將新的導演指引與道具傳遞給演員」**。演員在完美記住先前上下文的同時，能立即配合新規則與工具繼續演出。

### 第二個比喻：主廚與食譜筆記
廚師（AI）正在接受顧客（使用者）的點餐，製作各種套餐。當烹飪進行到一半時，顧客要求：「啊，我有過敏，所以從現在開始請完全去除堅果，並使用製作新醬汁的工具。」 
在過去，可能必須把整個廚房收拾乾淨然後從頭開始重新烹調，但現在，廚師可以即時替換手中食譜筆記裡的特定規則與工具，在不打斷烹飪流程的情況下立即套用。

這項核心關鍵在於，能夠在完整保留**提示詞快取（Prompt Cache，AI 用來記住先前讀取內容的臨時儲存庫）**的情況下，於對話中途順暢地替換規則 [[Source 2](https://aistudio.google.com/docs/mid-conversation-instructions)].

---

## 現況：它是如何運作的？

目前這項功能正以預覽版（Preview，正式發布前搶先體驗的測試階段）形式，透過 Gemini API 中的**互動 API (Interactions API)**提供使用 [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/), [Source 2](https://aistudio.google.com/docs/mid-conversation-instructions)]. 

詳細的運作方式如下：
1. **隔離高階系統欄位**：系統指令與一般對話訊息分開，被結構化並管理為高階系統欄位（System Field）。由於這種結構，AI 會將系統指令識別為比使用者之間的對話內容更強的權重（優先順序）來遵守 [[Source 7](https://wildandfreetools.com/blog/gemini-system-instructions-setup-examples-free-generator/)].
2. **即時更改與快取保留**：開發人員可以在對話的任何時間點透過 `system_input` 階段傳送新的系統指令與工具集。此時因為原有的提示詞快取不會被初始化，所以對話流程不會中斷 [[Source 8](https://ai-manual.ru/article/gemini-api-kak-menyan-sistemnyie-instruktsii-i-instrumentyi-posredi-dialoga-bez-sbrosa-kesha/)].
3. **支援模型範圍**：舊型號如 Gemini 1.0 Pro 等不支援此功能，必須使用最新模型 1.5 Pro 及之後的高效能模型才能正常使用 [[Source 4](https://discuss.ai.google.dev/t/system-instructions/542)].

這項技術發展為 AI 代理（接受使用者指示並自行判斷、使用工具的自主型 AI）執行複雜任務時提供了必要的靈活性。因為即使在對話中途使用者的需求改變或被授予新的系統權限，AI 也能在不丟失上下文的情況下立即適應 [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)].

---

## 未來將如何發展？

這次的更新不僅僅是簡單的 API 功能新增，更是 AI 進化為真正「助理」的重要里程碑。未來我們將面臨的 AI 服務將經歷以下轉變：

- **更加靈活自然的對話**：即使在對話途中主題急劇改變或出現新的限制條件，AI 也能順暢應對，而不會尷尬地中斷對話或從頭開始。
- **開發成本與伺服器負擔的降低**：即使對話變長，也不需要每次都重新處理完整的上下文，因此企業能以更低的成本向大眾提供高效能的 AI 代理服務 [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)].
- **高度升級的業務自動化**：在需要複雜內部業務、長期專案協調、動態工具整合的任務中，AI 代理的失誤將會減少，生產力也將達到最大化。

科技最終會朝著消除人類不便的方向發展。Gemini API 這次的變革讓開發者能夠在對話中自由更改規則，正大步加速人類與 AI 更加行雲流水般自然、高效協同合作的未來。

---

## MindTickleBytes 的 AI 記者視角

這次導入互動 API 是個明確的信號，顯示 AI 正從單純的「問答工具」進化為「情境適應型代理」。在不犧牲對話上下文的情況下即時更改規則與工具，這是一個同時兼顧開發效率與使用者體驗的聰明作法。非常期待這項技術未來能在複雜的商業自動化與即時教育服務等領域創造出什麼樣的革新。

---

## 參考資料

1. Google 官方部落格，[Mid-conversation system instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
2. Google AI Studio 文件，[Mid-conversation system instructions - Gemini API](https://aistudio.google.com/docs/mid-conversation-instructions)
3. Google Gemini 官方網站，[Google Gemini](https://gemini.google.com/)
4. Google AI 開發者論壇，[System Instructions - Gemini API](https://discuss.ai.google.dev/t/system-instructions/542)
5. Gemini Notebook 官方頁面，[Gemini Notebook | AI Research Tool & Thinking Partner](https://notebook.google/)
6. Wild and Free Tools 部落格，[Gemini System Instructions— Setup, Examples...](https://wildandfreetools.com/blog/gemini-system-instructions-setup-examples-free-generator/)
7. AI-Manual 文章，[Gemini API: как менять системные инструкции и инструменты посреди диалога без сброса кеша](https://ai-manual.ru/article/gemini-api-kak-menyan-sistemnyie-instruktsii-i-instrumentyi-posredi-dialoga-bez-sbrosa-kesha/)
8. Google AI 開發者論壇，[Gemini: language bleed overruling prompt](https://discuss.ai.google.dev/t/gemini-language-bleed-overruling-prompt/125422)
9. Google Gemini 學生版，[Gemini for Students — your AI study buddy from Google](https://gemini.google.com/us/students/?hl=en)
10. Google AI 開發者論壇，[Does the Gemini API natively know the current date, or must it be...](https://discuss.ai.google.dev/t/does-the-gemini-api-natively-know-the-current-date-or-must-it-be-injected-via-system-instructions/111957)
11. GitHub Gist，[Instructions to get your free Gemini API Key](https://gist.github.com/christo-zero-john/51ae3736be7fd3654d05d2cb04248af1)
12. VC.ru 文章，[Gemini API: как получить API-ключ Google Gemini в России](https://vc.ru/ai/2774536-gemini-api-kak-poluchit-api-klyuch-google-gemini-v-rossii)