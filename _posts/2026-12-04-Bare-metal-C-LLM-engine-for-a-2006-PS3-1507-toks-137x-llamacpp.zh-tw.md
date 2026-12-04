---
layout: post
title: "2006年型 PlayStation 3 竟然能跑最新 AI？137 倍加速的極微型裸機 AI 引擎秘密"
description: "帶您輕鬆了解 2006 年上市的老舊主機 PS3 與完全沒有作業系統的裸機環境中，大型語言模型（LLM）如何以比傳統框架快 137 倍的速度運行。"
summary: "探討 2006 年型 PlayStation 3 如何透過裸機 C 語言引擎，達成比傳統 llama.cpp 快 137 倍、每秒 150.7 個 Token 的 AI 推論速度之技術創新與意義。"
tags: [AI, 硬體, 裸機, PS3, 最佳化]
image: 2026-12-04-Bare-metal-C-LLM-engine-for-a-2006-PS3-1507-toks-137x-llamacpp.jpg
image_alt: "2006年型 PlayStation 3 主機與最先進 AI 神經網路結構交織的未來感數位插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "拋開作業系統與沉重中介軟體的裸機方法，不僅延長了老舊硬體的壽命，更為未來超高效率的邊緣 AI 架構指明了重要的二十一世紀轉折點。"
quiz:
  - question: "在 2006 年型 PlayStation 3 (PS3) 上運作的裸機 C 語言 LLM 引擎，其速度比起傳統 llama.cpp 提升了多少倍？"
    choices: ["13倍", "54倍", "137倍"]
    answer: 2
    explanation: "根據 [Bare-metal C LLM engine for a 2006 PS3 (150.7 tok/s, 137x llama.cpp)](https://github.com/veniallc/cell-llm) 與 [hckrnews - Hacker News sorted by time](https://hckrnews.com/) 指出，PS3 專用裸機引擎創下了比傳統 llama.cpp 快 137 倍、每秒 150.7 個 Token 的速度。"
  - question: "透過 llm.asm 專案執行 Qwen3-0.6B 模型時，所需的裸機環境二進位檔大小大約是多少？"
    choices: ["12 KB", "1.2 MB", "54 MB"]
    answer: 0
    explanation: "根據 [alesha-pro/llm.asm: Qwen3-0.6B inference (12 KB),bare-metal...](https://github.com/alesha-pro/llm.asm) 指出，llm.asm 僅以 12 KB 的極微型裸機佔用空間支援 Qwen3-0.6B 推論。"
  - question: "移除 Linux 或傳統 llama.cpp 層，並在自訂作業系統主控台上執行 Qwen3-0.6B 時，所獲得的效能提升幅度是多少？"
    choices: ["15%", "54%", "137%"]
    answer: 1
    explanation: "根據 [54% быстрее без Linux и llama.cpp: самодельная ОС на... | AI-Stat](https://www.ai-stat.ru/news/2026-11-30-bare-metal-inference-no-linux-llamacpp) 指出，移除 Linux 與 llama.cpp 層後，達成了快 54% 的效能表現。"
lang: zh-tw
ref: 2026-12-04-Bare-metal-C-LLM-engine-for-a-2006-PS3-1507-toks-137x-llamacpp
---

想像一下，如果您把一台在抽屜角落積滿灰塵、將近 20 年前的舊遊戲機拿出來通電，而它竟然能流暢地回答各種最新人工智慧（AI）模型的問題，甚至比智慧型手機還要快，您會相信嗎？

近期在開發者社群中，一項極具吸引力的實驗正打破復古硬體的極限：將我們日常使用的龐大作業系統（OS）與複雜的標準函式庫全部拋開，改以直接將程式碼植入硬體裸機上的 **裸機（Bare-metal，指在沒有作業系統的情況下直接存取硬體並執行程式的方式）** 方式 [Source 1, Source 2]。其中，索尼於 2006 年推出的 PlayStation 3 (PS3) 成功以超高速執行大型語言模型（LLM）的案例，讓全球工程師驚嘆不已 [Source 1, Source 14]。

今天，就讓我們像喝杯咖啡閒聊一樣，一步步探討這項驚人的技術成就究竟是什麼，以及它對我們有何意義。

---

## 這為什麼重要？

我們經常認為：「要使用好的 AI，就必須具備最新款顯示卡（GPU）、昂貴的 Mac 筆電，或是雲端伺服器 [Source 4, Source 9]。」確實，當今的人工智慧模型需要數十 GB 的記憶體，並在 Windows 或 Linux 等龐大作業系統之上，透過無數的軟體層來執行。

然而，這種方式會造成不必要的資源浪費。比方說，這就像是穿著好幾層厚重冬衣跑步而很快筋疲力竭一樣。正如我們在知名美食街品嚐料理時，比起華麗的廚房裝潢，其實只要瓦斯爐和平底鍋就夠了一樣，AI 運算如果能直接與硬體對話，也能獲得驚人的速度與效率。

這次登場的超最佳化裸機引擎，打破了作業系統這個「中介人」，開啟了 100% 發揮硬體效能的道路 [Source 2, Source 15]。這為未來在低功耗邊緣裝置、老舊家電，或是極端環境下的嵌入式系統中，輕量且快速地執行強大 AI 提供了無限可能。

---

## 輕鬆理解：「露營用迷你爐具」與「大型廚房」的比喻

這樣想就很容易懂了。

現代的 AI 框架（例如 `llama.cpp` 等）就像是一個聚集了全世界廚師的巨大現代化廚房。裡頭配備了烤箱、洗碗機與數十種烹飪工具，雖然能做出各種料理，但光是維持該廚房運作就要消耗龐大的電力與時間 [Source 1, Source 15]。

相反地，**裸機 C 語言引擎**與**組合語言最佳化（例如 `llm.asm`）**，就像是爬險峻山峰時，背包裡只裝一個超迷你爐具一樣 [Source 2, Source 1]。把所有不必要的鍋具和工具全部拿掉，只留下煮泡麵所需的最小限度結構，因此點火後水瞬間就能煮沸。

完全省略作業系統（OS）或 C 標準函式庫（`libc`）等複雜的系統軟體，直接存取硬體指令與記憶體來執行 AI 運算程式碼，正是這種裸機方式的核心所在 [Source 2, Source 15]。

---

## 現狀與驚人的記錄

實際上，這種極端最佳化展現了怎樣的效能呢？檢視最近報導的主要紀錄，讓人不得不睜大眼睛：

1. **2006 年型 PS3 的復活**：為 2006 年問世的 PlayStation 3 量身打造的裸機 C 語言 LLM 引擎，創下了每秒高達 **150.7 個 Token（tok/s，每秒處理的文字片段數）** 的推論速度。與現有的通用基礎設施引擎 `llama.cpp` 相比，足足快了 **137 倍** [Source 1, Source 14]。這簡直上演了一齣近 20 年前的老舊遊戲機吐出不輸最新 AI 聊天機器人之流暢對話的奇蹟。
2. **12 KB 大小的極微型 AI 引擎 (`llm.asm`)**：`llm.asm` 專案將 Qwen3-0.6B 模型的推論功能，封裝在僅僅 **12 KB** 大小的裸機佔用空間中。基於 UEFI 原生架構，在不需要 Linux、Windows 或標準 C 函式庫協助的情況下，完美處理 64 位元記憶體管理與多核心推論 [Source 2, Source 15]。
3. **移除作業系統帶來的 54% 加速**：完全卸除 Linux 環境與傳統推論框架層，並在自訂作業系統主控台環境下執行後，確認在相同模型上獲得了 **54% 更快**的效能提升 [Source 15]。
4. **無顯示卡一般 CPU 環境的挑戰**：不只是特殊遊戲機，像 `openset-llm` 這類的專案，在沒有顯示卡（GPU）、僅配備 8GB RAM 的一般 CPU（中央處理器）環境下，也能以每秒 17 到 20 個 Token 的速度執行擁有 27 億參數的 `Qwen3.8-27B` 模型。這比現有最高速的 CPU 引擎快了大約 4 倍 [Source 9]。
5. **大型模型的躍進**：另一方面在高效能生態系中，DeepSeek 等模型推出了 7B 與 67B 參數版本，在推論、程式編碼與數學領域證明了超越現有主流模型的實力 [Source 6]。然而，在更輕量、更敏捷地執行這些巨大模型的努力盡頭，正是這些裸機最佳化技術。

---

## 未來會如何發展？

這種超低階（Low-level）最佳化趨勢為我們帶來了幾個明確的啟示：

首先是**硬體壽命的延長與重生**。過去因效能不足而被淘汰的舊設備或嵌入式裝置，現在能透過專用裸機引擎搖身一變成為強大的本機 AI 代理樞紐。

其次是**能源效率的極大化**。過去僅依賴巨大雲端資料中心的 AI 運算，如今透過去除不必要的軟體負擔（overhead，系統處理的額外負擔），能夠極端降低電力消耗。在智慧型手機、穿戴式裝置、無人機、物聯網（IoT）裝置等電池受限的環境中，AI 的應用性將呈爆炸性成長。

我們即將迎來一個時代——擺脫「必須購買更好零件」的迷思，轉而將「軟體該如何被雕琢得更輕巧精細」作為引領 AI 大眾化的全新核心軸線。

---

## MindTickleBytes AI 記者視線

拋開作業系統與框架這類巨大的文明利器，直接面對硬體原始氣息的裸機開發，就像現代人放下自行車或汽車，赤腳在大地上奔馳一樣。雖然實現在過程艱辛坎坷，但在那盡頭迎來的 137 倍速度爆發，沉甸甸地提醒著我們技術的本質究竟在何處。最先進的智慧在最古老的鐵板上睜開眼睛的這種諷刺，不正是科技帶來的真正浪漫嗎？

---

## 參考資料

1. [Bare-metal C LLM engine for a 2006 PS3 (150.7 tok/s, 137x llama.cpp)](https://github.com/veniallc/cell-llm)
2. [alesha-pro/llm.asm: Qwen3-0.6B inference (12 KB),bare-metal...](https://github.com/alesha-pro/llm.asm)
3. [Локальная LLM без видеокарты: запуск на CPU в 2026 году](https://www.electrikman.ru/guides/lokalnyy-ii/lokalnaya-llm-bez-videokarty-zapusk-na-cpu-v-2026-godu/)
4. [Lemonade — локальный LLM-сервер при поддержке AMD.... / Хабр](https://habr.com/ru/companies/paybeam/articles/1030508/)
5. [deepseek-llm](https://ollama.com/library/deepseek-llm)
6. [A 27B AI With No GPU (8 GB RAM, 20 tok/s) - YouTube](https://www.youtube.com/watch?v=0i_bGD_A1g8)
7. [hckrnews - Hacker News sorted by time](https://hckrnews.com/)
8. [54% быстрее без Linux и llama.cpp: самодельная ОС на... | AI-Stat](https://www.ai-stat.ru/news/2026-11-30-bare-metal-inference-no-linux-llamacpp)