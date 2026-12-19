---
layout: post
title: "用個人顯示卡跑 950 億參數 AI？107.9 tok/s 旋風的祕密"
description: "帶您輕鬆了解如何透過「chonk.cpp」修補程式堆疊，僅憑單張一般家用顯示卡 RTX 3090，就能以每秒 107.9 個 Token 的速度驅動 950 億參數規模的 Mistral 5 Nano 模型之原理與意義。"
summary: "歸功於開發者製作的 chonk.cpp 修補程式，現在我們能在單一 RTX 3090 GPU 上，以每秒 107.9 個 Token 的高速執行 950 億參數的巨大 AI 模型。"
tags: [AI, 硬體, LLM, Mistral, RTX3090]
image: 2026-12-19-Show-HN-1079-toks-on-one-RTX-3090-with-Mistral-5-Nano-95B-chonkcpp.jpg
image_alt: "象徵一般家用顯示卡高速運作巨大 AI 模型的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "這為在個人硬體上無需高效能伺服器即可驅動前沿級巨大 AI 開闢了可能性，將成為 AI 民主化與本地 Agent 生態系的重要轉折點。"
quiz:
  - question: "開發者製作的「chonk.cpp」是針對哪種工具的 CUDA 中心修補程式堆疊？"
    choices: ["llama.cpp", "PyTorch", "TensorFlow"]
    answer: 0
    explanation: "「chonk.cpp」是用於 llama.cpp 的 CUDA 中心修補程式堆疊，讓單一 RTX 3090 能夠執行巨大模型。"
  - question: "Mistral 5 Nano 模型總共有大約多少個參數？"
    choices: ["7 億個", "950 億個", "1 兆 5 千億個"]
    answer: 1
    explanation: "Mistral 5 Nano 是一個擁有 952 億個總參數（其中活躍參數約為 6.7B~7B）的混合專家（MoE）模型。"
  - question: "套用 chonk.cpp 修補程式後，在單一 RTX 3090 上測得基於生成 128 個 Token 的中位數速度是多少？"
    choices: ["每秒 57.6 個 Token", "每秒 107.9 個 Token", "每秒 576 個 Token"]
    answer: 1
    explanation: "輸入 4,096 個 Token 的提示詞後，生成 128 個 Token 的中位數速度為每秒 107.9 個 Token。"
lang: zh-tw
ref: 2026-12-19-Show-HN-1079-toks-on-one-RTX-3090-with-Mistral-5-Nano-95B-chonkcpp
---

想像一下。本該在動輒數千萬韓元（或數萬美元）的企業級超級電腦機房中運作的巨大人工智慧模型，如今正流暢地從放在你房間書桌上、裝著幾年前二手顯示卡的 PC 中不斷吐出答案。只需短短幾秒就能讀完長篇文章，並即時處理複雜的編碼與推論工作，這幅驚人的景象最近在開發者社群中引起了熱烈討論 [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp)。

究竟這一切是如何在我們周遭常見的平凡 PC 環境中實現的呢？我們將帶您深入淺出地剖析這項技術突破的實質面貌：它遠遠突破了個人硬體的極限，僅用單一顯示卡就成功驅動了高達 950 億參數（Parameter，相當於人工智慧腦細胞的可調節數值）的巨大模型。

---

## 這為什麼重要？

長久以來，人工智慧產業中的大型語言模型（LLM, Large Language Model）規模越大，所需的運算資源就越龐大。若要執行擁有數百億到數千億參數的尖端模型，必須具備由好幾張動輒數萬美元的企業級高效能 GPU（圖形處理器）所組成的專用伺服器。正因如此，一般使用者或小型開發者若想使用高效能 AI，只能依賴雲端 API，這也造成了每個月沉重的成本負擔以及對敏感資料外洩的隱私擔憂這兩大高牆。

然而，這次登場的技術徹底顛覆了這種 AI 應用生態。因為只要透過一般家庭或實驗室常見、配備 24GB VRAM（顯示卡專用記憶體）的 NVIDIA RTX 3090 顯示卡單獨一台，就能以每秒超過 100 個 Token 的即時速度來運行高達 952 億參數的大型模型 [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp), [Mistral 5 Nano at 95B Runs on a Single RTX 3090 at 107.9 ...](https://news.hamidun.com/en/news/19841/mistral-5-nano-at-95b-runs-on-a-single-rtx-3090-at-107-9-tok), [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano)。這意味著「AI 民主化」的大門已經敞開，個人終於能夠在自己的硬體上毫無外部限制地自由驅動超高效能的前沿級 AI。

---

## 輕鬆理解：巨大圖書館與超高速館員的比喻

將如此巨大的模型塞進小小的顯示卡中，還能以眨眼般的速度高速運作，究竟祕訣何在？為了方便大家理解，我們用個比喻來解釋。

擁有 952 億參數的 Mistral 5 Nano 模型採用了一種名為「混合專家（MoE, Mixture-of-Experts）」的獨特架構 [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano)。簡單來說，這個模型的結構就像是一座藏有 952 億本專業書籍的巨大圖書館，但當收到問題時，它並不會把所有書同時翻開，而是只挑選出最符合問題主題的少數「專家」書籍來翻閱。以這個模型為例，在全體 952 億個參數中，實際上同時被啟動的參數大約只有 67 億到 70 億個左右 [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano)。

然而問題依然存在。全部書籍的容量（以 Q8_0 模型為基準約 49.72 GiB，其中僅 MXFP4 專家資料就達 44.6 GiB）對顯示卡來說實在太大，無法一口氣容納 [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)。此時登場的解決方案正是開發者所製作名為「chonk.cpp」的特殊修補程式堆疊 [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)。

打個比方來說，`chonk.cpp` 將大型圖書館的大多數書籍（專家權重）整齊地固定在電腦的一般系統記憶體（RAM, pinned system RAM）中，而在顯示卡（GPU）上僅分配剛好足夠空間大小的「專家快取」 [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)。接著，它將「在提出問題時預先從系統記憶體將需要的書頁搬運至顯示卡的通道（PCIe 預取）」與「實際的運算過程」像齒輪般完美契合（重疊處理），從而大幅縮短了延遲時間 [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)。這就好像與其把所有百科全書全堆在狹窄的書桌上，不如讓一位能幹的祕書在眨眼間從旁邊的書架把需要的頁數拿過來一樣完美。

---

## 現狀：展現了怎樣的效能？

套用這個修補程式堆疊後的實際實驗結果簡直令人震撼：

* **壓倒性的生成速度**：在率先讀取 4,096 個長提示詞後生成 128 個 Token 時，單一 RTX 3090 測得的中位數速度達到了 **每秒 107.9 個 Token** [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp)。這是一個遠遠超越人類閱讀速度的流暢水準。
* **超高速提示詞讀取**：讀取提示詞本身的速率高達每秒 576 個 Token [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://github.com/V3sr/chonk.cpp)，而在最新版本 v1.1 更新中，以 32K 上下文為基準的預填充（prefill）處理速度更是從原本的每秒 412.51 個 Token 暴增至 **1,625.37 個 Token** [chonk.cpp v1.1 runs Mistral 5 Nano (95B) at 107.9 tok/s on ...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)。
* **高效能多模態能力**：Mistral 5 Nano 模型本身不僅具備處理文字，還能處理圖像輸入的多模態能力，並專精於編碼、推論與 Agent 任務 [Mistral 5 Nano - API Pricing & Benchmarks | OpenRouter](https://openrouter.ai/mistralai/mistral-5-nano)。此外，它還支援高達 100 萬個 Token 的巨大上下文視窗 [Mistral5Nano](https://lmstudio.ai/models/mistral-5-nano)。
* **客觀評估指標**：在評估人工智慧模型效能的人工智慧分析指數（Artificial Analysis Intelligence Index）中，Mistral 5 Nano 獲得了 36 分的高分，遠遠超越同級開放權重模型的中位數（9 分），證明其具備卓越的智慧水準 [Mistral 5 Nano - Intelligence, Performance & Price... | Artificial Analysis](https://artificialanalysis.ai/models/mistral-5-0-nano)。

---

## 未來走向如何？

這次的開發案例清楚地表明，驅動高效能 AI 模型的典範正迅速從以大型雲端為中心，轉移到以個人化本地硬體為中心。

未來，不僅是專業開發者或研究人員，一般使用者也能無需擔憂高昂的伺服器費用，直接在自己的高效能 PC 或工作站中安裝並使用前沿級 AI。特別是預期市場將會爆發性地成長，使用者將不再需要將敏感的個人隱私或企業機密傳輸到外部伺服器，而是能在本地環境中安全地驅動大型 Agent 系統。這項以軟體智慧突破硬體物理極限的創新，將為個人 AI 生態系帶來怎樣巨大的版圖變化，值得我們拭目以待。

---

## AI 的視角

> MindTickleBytes AI 記者視角：唯有昂貴基礎設施才能展現能力的時代正在消逝。僅憑聰明的記憶體管理與一個最佳化修補程式就填補了硬體量級差距的這起事件，是軟體工程的創造力究竟能達到何種境界的明證。真正的 AI 大眾化並不是從宏偉的機房開始，而是從我們的房間裡萌芽。

---

## 參考資料

1. [Show HN: 在單一 RTX 3090 上以 Mistral 5 Nano (95B) 達到 107.9 tok/s (chonk.cpp)](https://github.com/V3sr/chonk.cpp)
2. [Show HN: 在單一 RTX 3090 上以 Mistral 5 Nano...](https://daily.dev/posts/show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b-chonk-cpp--ly4dej435)
3. [95B 的 Mistral 5 Nano 在單一 RTX 3090 上以 107.9 運行...](https://news.hamidun.com/en/news/19841/mistral-5-nano-at-95b-runs-on-a-single-rtx-3090-at-107-9-tok)
4. [Show HN: 在單一 RTX 3090 上以 Mistral 5 Nano (95B) 達到 107.9 tok/s ...](https://news.ycombinator.com/item?id=50956530)
5. [chonk.cpp v1.1 在單一 RTX 3090 上以 107.9 tok/s 運行 Mistral 5 Nano (95B)...](https://news.lavx.hu/article/chonk-cpp-v1-1-runs-mistral-5-nano-95b-at-107-9-tok-s-on-one-rtx-3090)
6. [Show HN 開發者回報 Mistral 5 Nano 在...上達到 107.9 tok/s](https://readmex.ai/story/show-hn-107-9-tok-s-on-one-rtx-3090-with-mistral-5-nano-95b-chonk-cpp-2aef58b8)
7. [Mistral 5.Nano 與 Flash](https://mistral.ai/news/mistral-5/)
8. [Mistral 5 Nano - API 定價與基準測試 | OpenRouter](https://openrouter.ai/mistralai/mistral-5-nano)
9. [Mistral 5 Nano - 智慧、效能與價格... | Artificial Analysis](https://artificialanalysis.ai/models/mistral-5-0-nano)
10. [Mistral 5 Nano](https://lmstudio.ai/models/mistral-5-nano)