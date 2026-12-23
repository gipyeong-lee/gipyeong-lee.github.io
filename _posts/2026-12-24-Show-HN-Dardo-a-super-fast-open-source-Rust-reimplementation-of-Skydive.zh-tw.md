---
layout: post
title: "AI竟能直接操控我的電腦？開源畫面控制代理「達爾多（Dardo）」登場"
description: "輕鬆了解基於超高速 Rust 的開源 Mac 代理「達爾多（Dardo）」，它已成為 OpenAI Skydive 的強大替代方案。"
summary: "面對僅憑一句話就能操作電腦畫面的 OpenAI Skydive，超輕量開源 Rust 代理「達爾多（Dardo）」應運而生，讓用戶能自由選擇並使用喜愛的模型。"
tags: [AI Agent, Rust, Skydive, Dardo, OpenSource, MacOS]
image: 2026-12-24-Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive.jpg
image_alt: "描繪開發人員看著 MacBook 螢幕，透過語音操作 AI 代理的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "面對大型科技公司的封閉式訂閱經濟與使用限制（Cap），開發人員與用戶開始向開源生態系發起反擊。像達爾多這樣輕量代理的出現，是加速 AI 工具普及的強大信號。"
quiz:
  - question: "「達爾多（Dardo）」主要是用哪種程式語言重新實現（reimplementation）的？"
    choices: ["Python", "Rust", "JavaScript"]
    answer: 1
    explanation: "達爾多是為了極大化效能與輕量化而以 Rust 語言編寫的開源 Mac 代理。"
  - question: "為執行達爾多（Dardo），語音識別處理是如何進行的？"
    choices: ["總是將語音檔案傳輸至雲端伺服器", "透過搭載於本機（我的設備）的模型進行語音識別", "在沒有網路連線的情況下只能輸入文字"]
    answer: 1
    explanation: "達爾多透過約 481MB 大小的本機語音模型在設備內部處理語音識別。"
  - question: "像達爾多這樣的開源 Skydive 複製品受到關注的主要原因是什麼？"
    choices: ["擺脫特定企業昂貴的訂閱費限制（Cap）或生態系依賴，能自由使用所需的模型與 API", "因為可以在沒有網路的情況下更換電腦本身", "因為除了 MacBook 之外只支援智慧型手機"]
    answer: 0
    explanation: "開源複製品讓人們擺脫特定企業的專有技術堆疊或昂貴的每月訂閱費限制，能夠自由連結並使用用戶想要的 Claude、ChatGPT 或自架模型等。"
lang: zh-tw
ref: 2026-12-24-Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive
---

想像一下。早晨上班時，手裡拿著一杯溫熱的咖啡，輕鬆地對著 MacBook 螢幕說道：

「把昨天收到的電子郵件附件下載下來分享到 Slack 頻道，並將相關行程登錄到日曆中。」

還沒碰到鍵盤或滑鼠，畫面中的滑鼠游標便流暢地移動起來，打開郵件、下載並傳送檔案，甚至瞬間完成行程登錄。這項神奇的技術就像身邊隨時有個動作敏捷的祕書在一旁看著並幫忙處理工作一般，正是近期人工智慧產業中最熱門的話題——畫面控制人工智慧（AI）代理的模樣 [出處 17]。 

長久以來，這類功能一直是 OpenAI 的 Skydive 等大型科技公司的獨家高階服務領域 [出處 1]。然而最近，開發者社群與開源陣營正湧現出大量與之對抗的超輕量替代方案 [出處 20]。其中有一個格外引人注目的專案，那就是以 Rust（以記憶體安全與極致效能著稱的程式語言）完全重生的開源 Mac 代理 **「達爾多（Dardo）」** [出處 1, 出處 19]。

---

## 為什麼這很重要？

人工智慧透過文字回答並編寫程式碼的時代已經讓人習以為常。然而，真正的生產力革新來自於「AI 直接觀察我的電腦螢幕並像人類一樣行動的階段」 [출처 17]。 

然而，直到現在要使用這類畫面控制 AI 仍存在幾大巨大障礙。首先是成本。像 OpenAI Skydive 這樣的代表性商業工具，經常伴隨著昂貴的每月訂閱費以及嚴格的使用量限制（例如每月 100 至 500 美元水準的專業上限） [출처 15]。其次是隱私與依賴性。我珍貴的螢幕資訊與工作紀錄必須綁定在特定企業的伺服器上，且很難隨心所欲地選擇並使用自己想要的最新 AI 模型（例如 Anthropic 的 Claude 或開源本機模型） [출처 1]。

以達爾多為首的開源陣營的反擊，徹底顛覆了這種格局。用戶無需支付昂貴的訂閱費並被困在特定企業的生態系中，而是可以連接自己擁有的應用程式介面（API）金鑰，甚至是自行託管的本機模型，毫無成本負擔地使用畫面控制 AI [출처 1, 出處 15, 出處 19]。在自家或辦公室的個人電腦環境中，在自己掌控下呼叫 AI 助理的時代已經大步邁進。

---

## 輕鬆理解：達爾多是如何運作的？

簡單來說，達爾多是一個將**「擷取並顯示我電腦畫面的眼睛」**、**「將語音轉為文字的耳朵」**以及**「負責思考的大腦」**組裝在一個輕量化套件中的程式 [출처 1]。

打個比方，大型餐廳（像 OpenAI 這樣的大型科技公司）從烹飪、服務到結帳都只在他們既有的系統內提供服務，並強迫推銷昂貴的套餐。相對地，達爾多則是一輛廚房骨架堅固的超小型餐車（基於 Rust 的 32MB 超輕量 App） [출처 1]。餐車本身非常輕巧快速，但要在裡面放入什麼食材（Claude、ChatGPT 或自架 AI 模型）來烹調，完全可以由車主隨心所欲地選擇 [출처 1, 出處 19]。

在技術上，達爾多具備以下結構：
1. **語音辨識（耳朵）**：語音辨識功能直接由本機模型處理 [출처 1]。無需透過網際網路，在我的設備內就能快速將語音轉為文字。
2. **思考（大腦）**：根據使用者的語音指令與即時畫面狀況來判斷該做什麼的「思考（Thinking）」過程，則由用戶所選擇的 Claude 或 ChatGPT 方案、API 金鑰，或自行建構的自架模型來負責 [출처 1, 出處 19]。
3. **輕量與速度**：多虧了旨在不耗盡系統資源的 Rust 語言特性，App 整體容量僅有 32MB，除了語音辨識模型檔案（約 481MB）外，不會拖慢電腦運行，且能流暢驅動 [출처 1]。

---

## 現狀：開源畫面控制大戰拉開序幕

以 12 月中旬為起點，開源開發者社群變得異常熱絡。在 OpenAI 發表 Skydive 之後的短短一兩天內，GitHub 等平台上就湧現了至少 6 個以上的開源 Skydive 複製專案 [출처 20]。

其中另一個具代表性的專案 **「桌面潛水（DeskDive）」** 將 App 容量進一步極致輕量化至 10~16MB 水準，並展現出小於 6 毫秒（ms）的超高速畫面擷取效能 [출처 14, 출처 15]。此外，它還完美支援 DeepSeek、Gemini Live、Ollama 等用戶想要的各種模型與標準輸入輸出（stdio MCP） [출처 14]。

在效能方面也回報了令人驚豔的數據。例如在 Apple Silicon（M3 Max）環境中，利用本機模型（Qwen3-VL 2B 等）準確找出並指出畫面中 UI 元素的費時中位數僅為 **1.14 秒** [출처 20]。也就是說，無需看雲端伺服器的臉色，在我的本機設備上以接近即時的速度讓 AI 代理在畫面中穿梭工作的技術基礎已經大功告成。

達爾多也身處這股潮流的最前端。它採用 MIT 授權條款，任何人都可以自由取用，目前要求 Apple Silicon 與 macOS 14 或更高版本的環境 [출처 1]。由開發者 Manurueda 發起、並將 Walid Boulanouar 的 Freefall 專案以 Rust 獨立重新實現的達爾多，正為 Mac 用戶開啟全新的個人化 AI 體驗 [출처 1]。

---

## 未來會如何發展？

畫面控制 AI 代理的開源化未來將為我們的生活帶來哪些變化？

1. **平台與模型的自由組合**：「必須訂閱 OpenAI 才能使用此功能」這類的限制將不復存在。我可以將自己訂閱的便宜 API 或完全免費的開源本機 AI 模型，搭載於像達爾多這樣的輕量 Rust 代理上來操控我的電腦 [출처 1, 출처 15]。
2. **強化安全與隱私**：當處理包含企業機密或敏感個人資訊的畫面時，過去不願意所有資料都流向大型科技公司伺服器的用戶，現在可以透過本機語音辨識與自架模型的組合來安全地營運代理 [출처 1]。
3. **超高速、超輕量客戶端大眾化**：取而代之的是由 Rust 等編寫、大小僅數十 MB 的輕量原生 App 成為標準，而非笨重的 Electron 大型應用程式。這將普及一種環境，即使在舊款 MacBook 或筆記型電腦上，也能毫無卡頓地隨時開啟並使用 AI 助理 [출처 1, 출처 15]。

---

## MindTickleBytes 的 AI 記者視角

當大型企業以華麗的付費訂閱模型築起 AI 功能的高牆時，開源社群總是能用最輕巧且銳利的長矛在牆上敲出裂痕。像達爾多和桌面潛水（DeskDive）這類基於 Rust 的開源代理證明了：AI 不應只是少數壟斷企業的專利，而是任何人都能在自己的電腦上自由組裝與改造的工具。在即將到來的 2027 年，沒有沉重的訂閱費，而是由掌握在自己手中的開源代理像祕書一樣在畫面上穿梭的景象，將成為日常生活的一部分 [출처 1, 출처 15]。

---

## 參考資料

1. [Show HN: Dardo, a super fast open source Rust reimplementation of Skydive](https://github.com/manurueda/dardo)
2. [Rustyard: find and install Rust alternatives to the apps you use](https://rustyard.store/)
3. [GitHub - xi-void/arcanum-rs: Open-source Rust reimplementation of...](https://github.com/xi-void/arcanum-rs)
4. [MEITOUCLIENT - Kenshi engine reimplementation](https://meitou.kenshi.wiki/)
5. [gringoestrangeiro/openrad: Open-source Rust reimplementation of...](https://github.com/gringoestrangeiro/openrad)
6. [uutils — cross-platform Rust reimplementations of essential Unix...](https://uutils.org/)
7. [GitHub - lymvista/DeskDive: Open-source ~10-14 MB Rust ...](https://github.com/lymvista/DeskDive)
8. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://news.ycombinator.com/item?id=50905062)
9. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://daiviet.dev/ai-news/show-hn-deskdive-16-mb-rust-open-source-alternative-to-openai-skydive)
10. [Meet Skydive - OpenAI](https://openai.com/index/meet-skydive/)
11. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://hoton.ai/en/news/show-hn-deskdive-16-mb-rs-opena-kzs460)
12. [hn.today - hacker news today](https://hn.today/)
13. [Skydive for free? The open-source clones compared – and where ...](https://tokenstrom.com/posts/skydive-for-free-the-open-source-clones-compared-and-where-local-hits/)