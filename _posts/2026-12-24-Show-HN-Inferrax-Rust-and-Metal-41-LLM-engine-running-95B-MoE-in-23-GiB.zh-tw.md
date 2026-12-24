---
layout: post
title: "在 MacBook 上運行 950 億參數的巨大 AI？『Inferrax』展現的未來本地 AI"
description: "帶您輕鬆了解開源引擎 Inferrax 的原理與意義，它能在 Apple Silicon MacBook 上以僅 23GiB 記憶體運行 95B MoE 巨大語言模型。"
summary: "以 Rust 與原生 Metal 4.1 構建的 Inferrax，在無需 Python 或沉重執行環境的情況下，僅憑 23GiB 記憶體就能在 Apple Silicon MacBook 上運行 95B MoE 模型，突破了本地 AI 的極限。"
tags: [AI, AppleSilicon, Rust, Metal, LocalLLM, Inferrax, MoE]
image: 2026-12-24-Show-HN-Inferrax-Rust-and-Metal-41-LLM-engine-running-95B-MoE-in-23-GiB.jpg
image_alt: "象徵高效能 AI 引擎 Inferrax 在 Apple Silicon MacBook 畫面上運行的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Inferrax 是本地 AI 的一個重要轉折點，它讓使用者擺脫對沉重雲端基礎設施的依賴，解鎖個人硬體的潛能。"
quiz:
  - question: "Inferrax 運行的目標硬體環境是什麼？"
    choices: ["Windows 及 NVIDIA GPU", "Apple Silicon 及 macOS", "Linux 叢集伺服器"]
    answer: 1
    explanation: "Inferrax 是一款專門針對 Apple Silicon 與 macOS 環境，以原生 Metal 4.1 等技術建構的推論引擎 [出處 9, 出處 12]。"
  - question: "與現有 MLX 執行環境相比，Inferrax 在執行 95B MoE 模型時展現的記憶體使用量特徵為何？"
    choices: ["需要比以往多 2 倍以上的記憶體", "壓縮至標準 MLX 的一半左右，約 23GiB", "記憶體使用量沒有變化"]
    answer: 1
    explanation: "Inferrax 透過 slab 記憶體管理與量化技術，僅需標準 MLX（42.62GiB）一半左右、約 23.19GiB 的統一記憶體即可運行模型 [出處 9, 出處 15]。"
  - question: "Inferrax 在讀取檢查點時所運用的元件為何？"
    choices: ["Python", "記憶體對應 (mmap)", "llama.cpp"]
    answer: 1
    explanation: "Inferrax 不透過 Python、MLX 執行環境、llama.cpp 等，而是透過唯讀的 mmap 直接讀取 SafeTensors 檢查點 [出處 9, 出處 15]。"
lang: zh-tw
ref: 2026-12-24-Show-HN-Inferrax-Rust-and-Metal-41-LLM-engine-running-95B-MoE-in-23-GiB
---

試想一下。你坐在咖啡廳裡，正用筆電處理工作。Wi-Fi 連線斷了，無需每個月向昂貴的雲端 AI 服務支付訂閱費，地表頂級效能的巨大人工智慧就在你的筆電裡即時給出答案。無需將需要高度保密的企業機密文件或個人日記發送到雲端伺服器，一切都在你的 MacBook 內安全處理——這就是這樣的一個世界。

最近，在開發者社群 Hacker News 與技術部落格生態系引起熱烈討論的 **Inferrax（專為 Apple Silicon 設計的高效能 AI 推論引擎）**問世，讓這個想像不再只是電影情節 [出處 9, 出處 12]。這項技術僅使用普通 MacBook 記憶體一半左右、區區 23GiB（Gibibyte）的容量，就成功運行了擁有高達 950 億個參數的巨大人工智慧，徹底撼動了本地 AI（在個人裝置上直接運行的 AI）的版圖 [出處 9, 出處 13]。

究竟 Inferrax 是什麼？它是如何把這麼巨大的 AI 塞進小小的筆電裡的呢？讓我們一步步揭開其中的秘密。

---

## 1. 為什麼這很重要？ (Why It Matters)

長久以來，我們若要使用 AI，必須連線至大型科技公司的雲端伺服器。像 ChatGPT 或 Claude 等服務就是代表。然而，這種雲端模式對我們的生活帶來了三大障礙。首先是**成本與隱私問題**。由於每次都必須將資料傳輸到伺服器，因此很難處理敏感的個人隱私或企業機密文件，且 API 呼叫成本會不斷累積。其次是**速度與依賴性**。一旦網際網路連線不穩或中斷，AI 立刻變成無用武之地。

第三是**硬體的低效率**。像是擁有數百億、數千億個參數（Parameter，AI 用於學習和判斷的可調整數值）的大型模型（例如「70B」或「95B」），以往只能在 NVIDIA 的高效能伺服器顯示卡或配備大量記憶體的專業設備上運行，簡直是「望梅止渴」[出處 19, 出處 20]。即使是擁有 Apple Silicon（蘋果自行設計的 Mac 處理器晶片）MacBook Pro 的使用者，在經過繁重的傳統軟體層級（Python 直譯器、複雜的執行環境等）時，也經常因記憶體不足而導致應用程式崩潰 [出處 9, 出處 15]。

Inferrax 打破了這一切格局。它以 Rust（以記憶體安全與壓倒性執行速度著稱的程式語言）與蘋果的圖形 API「原生 Metal 4.1」（Native Metal 4.1，直接控制蘋果裝置內部圖形運算單元以極大化效能的技術）為基礎，從底層重新設計 [출처 9, 出處 14]。它徹底切除了 Python 或充當複雜中間橋樑的軟體，使其能夠與裝置系統直接溝通 [出處 9]。 

簡單來說，就像在駕駛賽車時卸下所有不必要的裝置與行李，只留下引擎與輪胎，藉此榨出極致的油耗與速度。歸功於這項創新，一般 MacBook 使用者也能將巨大模型掌握在手中。

---

## 2. 輕鬆理解 (The Explainer)

要深入理解 Inferrax 的技術成就，必須掌握兩個核心概念。首先是 **MoE（Mixture of Experts，混合專家模型）**架構，其次是**記憶體最佳化與直接存取方式**。

### 用比喻理解 MoE：圖書館的專業館員團隊

我們所熟知的巨大 AI 模型，每當收到提問時，都會 100% 啟動整個模型（所有腦細胞）。這就像是詢問一個簡單的烹調問題，卻把全世界 100 名廚師全部找來開會一樣。理所當然地，這會消耗巨大的電力與時間。

相反地，**MoE（混合專家模型）**將 AI 內部拆分成多個「專家群組」[出處 21]。例如，當遇到烹飪問題時，只有幾位烹飪專家出動；當遇到程式碼問題時，只有程式設計專家被啟動。這次 Inferrax 運行的 Mistral 5（95B-A7B MoE）模型，雖然總參數高達 950 億個，但實際上在處理單一 Token 時所啟動的規模要小得多，因此能高效運作 [出處 9, 出處 15]。

### 記憶體直銷與壓縮技術：整本書一眼讀透

那麼，它是如何將這個巨大的 95B MoE 模型運行在僅 23GiB 的記憶體上的呢？平時在標準 MLX（專為 Apple Silicon 設計的機器學習框架）環境中要運行此模型，大約需要 42.62GiB 的記憶體 [출처 15]。 

Inferrax 在此拿出了兩個強大武器：
1. 使用**唯讀 mmap（Memory-Mapped Files，將檔案直接對應至記憶體以消除複製過程的技術）**，無需透過 Python 或沉重的執行環境，就能將儲存裝置中的模型檢查點（Checkpoint）直接透明地連接到記憶體中 [出處 9, 出處 15]。從根本上杜絕了因在中間來回複製資料而浪費的記憶體。
2. 結合 **SLRU slabs（SLRU slab）**與 **MXFP4（4位元微量化技術）**，大幅縮減了資料的體積 [出處 10]。 

舉個比喻：如果原始書籍是一本 1,000 頁的大型百科全書，一般程式會用影印機把這本書複印好幾本疊在桌上閱讀，空間絕對會嚴重不足。相對地，Inferrax 不會複印書籍，而是透過透明玻璃窗（mmap）直接隔著書架一眼讀取頁面上的內容，並將文字本身以壓縮密碼（MXFP4 量化）極為緊密地記錄下來，讓它只佔用最小的空間。

其結果是，在搭載最新 M5 Pro 晶片的 Apple Silicon 環境下，當標準 MLX 方式需要消耗 42.62GiB 時，Inferrax 僅消耗了 **23.19GiB**，並在溫快取（warm cache）狀態下記錄下每秒 160.1 個 Token（160.1 tok/s）的驚人處理速度 [出處 15]。

---

## 3. 目前狀況 (Where We Stand)

Inferrax 目前作為開源專案發布了初始版本（v0.1.0），並採用 MIT 授權條款 [출처 14]。但它已經獲得全球開發者的爆炸性關注，正在急遽成長。就目前而言，Inferrax 具備以下明確的特點與限制：

- **支援的模型範圍**：目前尚未支援世上所有的 AI 模型。現階段僅實作了 **Mistral Large 5、Qwen4 MoE、Qwen3.5/Qwen3-Next** 等三個主要的模型家族 [出處 12]。
- **硬體限制**：完全侷限於 **Apple Silicon 與 macOS 環境** [出處 12]。在最新 M5 晶片上會啟用原生 Metal 4.1（Metal 4.1 NAX）功能，而 M1 至 M4 晶片則以 Metal 3 fallback（替代運作）的形式支援 [출처 12]。開發者本身是以 M5 Max（40 核心 GPU、64GiB 統一記憶體、macOS 27.3）環境為基準進行基準測試（Benchmark），目前正收集其他 M1 至 M4 Pro/Max 裝置的使用者回饋 [出處 9, 出處 12]。
- **內建伺服器功能**：Inferrax 不僅是一個單純的推論引擎，甚至從底層使用 Rust 直接實作了**相容於 OpenAI 與 Anthropic 的 HTTP/SSE 伺服器**功能 [出處 9, 出處 14]。也就是說，如果現有的應用程式或客戶端是根據 OpenAI API 規範編寫的，幾乎不需要修改程式碼，就能直接與在本地運行的 Inferrax 伺服器進行整合。

---

## 4. 未來會如何？ (What's Next)

Inferrax 的出現對本地 AI 生態系具有重大啟示。未來我們應當關注的變化主要有兩點。

首先是**重新定義硬體升級門檻**。過去若要在本地運行巨大模型，必須購買價值數百萬韓元以上的頂級工作站或伺服器級 MacBook。然而，一旦像 Inferrax 這樣將記憶體效率極大化提升的引擎普及開來，即使在相對平價的 24GiB 至 36GiB 頻段 MacBook Pro 上，也能夠容納 95B 級別的巨大模型 [出處 12]。這等於擴大了個人使用者的硬體選擇範圍。

其次是**為以 Python 為中心的生態系提供替代方案**。雖然 AI 研究與原型製作仍由 Python 主導，但在實際的生產環境或端側（On-Device，裝置內建）部署中，基於 Rust 的輕量且快速的原生引擎將逐步擴大其領域。卸下 Python 執行環境沉重外殼的純 Rust 與 Metal 組合未來能擴充支援多少模型，將是關鍵所在 [出處 9]。

對使用者而言，擺脫雲端費用負擔與資料外洩的擔憂，在口袋裡的 MacBook 之中完整擁有巨大智慧的訊號正變得越來越清晰。

---

## AI 的視角 (MindTickleBytes AI 記者視角)

Inferrax 的出現顯示出 AI 產業正在轉移典範：從「要租用多麼巨大的雲端伺服器」轉變為「如何榨乾我手中硬體的每一滴效能」。剝除沉重的抽象層、深入鑽研至裝置硬體底層的工程美學總是令人驚嘆。非常令人期待未來不依賴雲端、真正意義上的「掌中智慧」將以多快的速度普及。

---

## 參考資料

1. [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex) [出處 1]
2. [Inferrax: Native Rust & Metal 4.1 LLM Engine for Apple Silicon](https://github.com/erfanzar/inferrax) [出處 9]
3. [Inferrax in Rust & Metal 4.1: Running 95B MoE Models in 23.19 ...](https://pirouter.ai/blog/inferrax-rust-metal-95b-moe-apple-silicon) [出處 10]
4. [Inferrax Apple Silicon: 95B MoE in 23GB RAM - elsolitario.org](https://elsolitario.org/en/2026/12/23/inferrax-run-95b-moe-23gb-ram/) [出處 11]
5. [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B ...](https://news.ycombinator.com/item?id=51022963) [出處 12]
6. [Inferrax 2026: Rust Metal engine runs 95B MoE in 23 GiB](https://xerj.org/science/inferrax-rust-metal-llm-engine) [出處 13]
7. [Building a Rust + Metal 4.1 LLM Engine That Runs a 95B-A7B ...](https://dev.to/erfan_zarechavoshi/building-a-rust-metal-41-llm-engine-that-runs-a-95b-a7b-moe-in-23-gib-ram-on-apple-silicon-185k) [出處 14]
8. [Inferrax Rust/Metal engine fits 95B Mistral in 23 GiB on M5 ...](https://aiweekly.co/alerts/inferrax-rustmetal-engine-fits-95b-mistral-in-23-gib-on-m5-pro) [出處 15]
9. [Show | HackerNews](https://news.ycombinator.com/show) [出處 16]
10. [hckrnews - HackerNews sorted by time](https://hckrnews.com/) [出處 17]
11. [Ollama · Run AI models locally and in the cloud](https://ollama.com/) [出處 18]
12. [THIS is the REAL DEAL for local LLMs - YouTube](https://www.youtube.com/watch?v=3XCunZqvVDA) [출처 19]
13. [Гайд по выбору размера LLM (30B-230B) под ваше... | AiManual](https://ai-manual.ru/article/kakie-razmeryi-modelej-30b-70b-120b-230b-podhodyat-dlya-kakogo-oborudovaniya-gajd-po-vyiboru-dlya-lokalnого-zapuska/) [출처 20]
14. [Два MoE-монстра на одной машине: запускаем... — AI на vc.ru](https://vc.ru/ai/2883646-sravnenie-lokalnykh-moe-modeley-qwen3-i-gemma) [출처 21]