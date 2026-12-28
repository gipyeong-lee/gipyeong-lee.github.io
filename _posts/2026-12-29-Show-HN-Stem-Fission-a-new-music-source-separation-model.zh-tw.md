---
layout: post
title: "從喜愛的歌曲中完美提取人聲？Meta 發布次世代音樂分離 AI「Stem Fission」"
description: "帶您深入了解 Meta 研究團隊發布的開源音樂音源分離 AI 模型「Stem Fission」的原理、特點，以及人聲分離效能背後的祕密。"
summary: "Meta 開發的 Stem Fission 是能將音樂完美分離成人聲、爵士鼓、貝斯與其他樂器的次世代 AI 模型，其在人類盲測中展現出幾乎無法與原曲區分的強悍效能。"
tags: [AI, 音樂分離, Meta, 開源, 技術趨勢]
image: 2026-12-29-Show-HN-Stem-Fission-a-new-music-source-separation-model.jpg
image_alt: "戴著耳機的人正看著筆記型電腦螢幕上的音樂波形圖形並編輯聲音"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Stem Fission 不僅是一項單純切割聲音的技術，更成功地將「從無標註的海量資料中自主學習」的範式移植到音樂領域，具有重大意義。"
quiz:
  - question: "「Stem Fission」模型會將一首混合歌曲分離為幾個音軌？"
    choices: ["2個（人聲、伴奏）", "4個（人聲、爵士鼓、貝斯、其他剩餘樂器）", "12個獨立樂器音軌"]
    answer: 1
    explanation: "Stem Fission 會將一首錄製歌曲分離為 4 個音軌，包含人聲、爵士鼓、貝斯以及包含所有其他樂器的音軌。"
  - question: "作為 Stem Fission 基礎的自我監督學習音樂基礎模型名稱是什麼？"
    choices: ["PupuM2D", "Demucs", "DeFormer"]
    answer: 0
    explanation: "Stem Fission 是透過將高解析度 Mel-Band RoFormer 分離器條件化（condition）在預先訓練好的音樂基礎模型 PupuM2D 的特徵上來運作的。"
  - question: "關於 Stem Fission 模型，Meta 採用的授權方式為何？"
    choices: ["禁止商業用途的研究授權", "MIT 授權（開源權重與推論程式碼）", "已申請專利的付費訂閱模型"]
    answer: 1
    explanation: "Meta 以 MIT 授權開源發布了 Stem Fission 的權重與推論程式碼。"
lang: zh-tw
ref: 2026-12-29-Show-HN-Stem-Fission-a-new-music-source-separation-model
---

想像一下。是否曾有過這樣的經驗：想從長年喜愛的經典名曲中清晰地抽離出歌手的聲音來製作專屬的 KTV 伴奏，或是單獨萃取爵士鼓聲音來進行混音創作？過去，要從多種樂器與人聲混合而成的完整音樂音源中完美分離出個別樂器，在技術上是一項非常棘手的挑戰。這就像看著一杯調好的綜合水果冰沙，要在不破壞草莓和香蕉原形的情況下把它們各自過濾出來一樣。

然而，最近技術生態系迎來了一股新風潮。由 Meta 研究團隊主導開發、近期在世界各地開發者社群中受到高度關注的全新音樂音源分離 AI 模型——**Stem Fission** 正是其中的主角 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission), [Meta’s Stem Fission models split a mix into four tracks](https://guthlabs.ai/news/story/meta-stem-fission-models-surface-for-audio-separation-2026-12-28)].

## 為什麼這很重要？

對於音樂愛好者、創作者與影片剪輯師而言，音源分離（Source Separation）技術一直是個讓人渴望突破的領域。想要從 YouTube 影片的背景音樂中乾淨地分離出人聲，或是僅萃取人聲音軌來製作翻唱歌曲，過去的技術總受限於殘餘雜音或音質下降的問題。

Stem Fission 備受矚目的原因，不僅在於它能切割聲音，更在於它從根本上解決了以往 AI 模型面臨的資料不足問題。要取得個別樂器音軌（Stem）完整標註（Labeled）的資料集非常困難。Stem Fission 藉由藉助透過大規模無標註音樂資料預先訓練的基礎模型的力量，成功克服了這項限制 [[[2612.27694] Stem Fission: Source Separation Using Pre ...](https://arxiv.org/abs/2612.27694)]. 此外，所有核心權重與推論程式碼都以 MIT 授權開源公開，為任何人開啟了自由利用的大門 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)].

## 輕鬆理解

那麼, Stem Fission 究竟是如何在混合的聲音中精準地分離出各種樂器的呢？我們不用複雜的數學公式，而是用日常生活中常見的兩種比喻來解釋。

### 比喻 1：美術館的底稿與調色盤
我們可以將音樂音源分離比喻為將混和顏料分開的過程。當紅色、藍色與黃色顏料混合變成泥濘般的褐色時，要精準還原各個顏色的原始成分並不容易。但是，如果一位畫家一生看過數百萬張畫作，對色彩的模式與明暗早已了然於胸呢？他就能直覺地看出：「啊，這個褐色中隱藏著微弱的藍色與紅色紋理。」

作為 Stem Fission 基礎的核心技術正是這個原理。該模型利用名為 **PupuM2D** 的自我監督學習（Self-Supervised）音樂基礎模型 [[[2612.27694] Stem Fission: Source Separation Using Pre ...](https://arxiv.org/abs/2612.27694)]. PupuM2D 在不必查看個別樂器音軌分開的正解答案的情況下，透過自主聆聽世界上數百萬首龐大歌曲，深刻理解了音樂的結構與聲音的紋理 [[[2612.27694] Stem Fission: Source Separation Using Pre ...](https://arxiv.org/abs/2612.27694)].

### 比喻 2：資深音樂調音師
簡單來說，Stem Fission 是將高解析度 Mel-Band RoFormer 這個專業音訊分離裝置，植入了先前透過大量聆聽整首音樂而「耳目一新」的 PupuM2D 的「聲音嵌入（音樂特徵表示）」知識 [[StemFission:SourceSeparationUsing Pre-learned Embeddings](https://arxiv.org/html/2612.27694], [[[2612.27694] Stem Fission: Source Separation Using Pre ...](https://arxiv.org/abs/2612.27694)]. 因為在分析聲音時，它是基於預先學習的背景知識來抓出樂器的特徵，所以精確度得以達到與以往模型截然不同的境界。

## 目前現況

由 Meta 團隊的 Reuben 帶領的研究人員所開發的 Stem Fission 目前正展現出顯著的成果 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)].

首先，該模型接收一個音樂錄音檔案作為輸入，並能乾淨地將其分離為 **4 個核心音軌：人聲（Vocals）、爵士鼓（Drums）、貝斯（Bass）以及所有其他樂器（Other）** [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission), [Meta’s Stem Fission models split a mix into four tracks](https://guthlabs.ai/news/story/meta-stem-fission-models-surface-for-audio-separation-2026-12-28)].

其次，在客觀效能指標上也表現亮眼。在音訊音源分離領域公認的基準 **MUSDB18-HQ** 中，它達成了超越以往模型的全新最高效能（SOTA, State-of-the-Art）紀錄 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission), [Stem Fission: Source Separation Using Pre-learned Embeddings ...](https://radar.devorganico.com.br/articles/10003/stem-fission-source-separation-using-pre-learned-embeddings)]. 在 cSDR（源對失真比）等指標上也展現出色的表現 [[Stem Fission: Source Separation Using Pre-learned Embeddings ...](https://radar.devorganico.com.br/articles/10003/stem-fission-source-separation-using-pre-learned-embeddings)].

第三，研究團隊最引以為傲的部分是收集了數百筆回饋的**人類盲聽測試（Blind Listening Test）**結果 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)]. 當真實人類聆聽 Stem Fission 分離出來的人聲音軌時，其評價高到無法分辨這究竟是 AI 分離出來的音訊還是真實的原版（Ground Truth）音軌，並且獲得了壓倒性的偏好度 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)]. 與 Meta 過去公開的知名分離模型 Demucs 相比，這也是一項能切身體會到技術進步有多麼飛躍的證明 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)].

想像一下。假設你是一位經營 YouTube 頻道的創作者或進行音樂創作的獨立音樂人。當你有一首喜歡的歌曲，想要提取特定樂器獨奏（Solo）片段來進行分析，或是想從現場表演影片中清晰地抽離出人聲來製作混音音訊時，過去必須經過數十次的手動編輯與沉悶的雜音去除工作。現在，只要利用 Stem Fission 的推論程式碼或相關開源訓練儲存庫，只需輸入幾個指令，就能獲得媲美專家花費數日工作的乾淨成果 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission), [GitHub - ZFTurbo/Music-Source-Separation-Training](https://github.com/ZFTurbo/Music-Source-Separation-Training)].

## 未來發展如何？

Stem Fission 目前已透過 GitHub 與 Hugging Face 全面公開給開源研究社群 [[Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)]. 在開發者社群中，已經出現了各種利用此技術的訓練儲存庫與 GUI 介面，生態系正快速擴展中 [[GitHub - ZFTurbo/Music-Source-Separation-Training](https://github.com/ZFTurbo/Music-Source-Separation-Training)].

未來，預期這類高效能分離 AI 技術將被預設搭載於各種音訊編輯軟體、KTV 平台、音樂製作程式等多元領域。打破了 AI 音聲研究中「資料不足」這道長久障壁的 Stem Fission，未來還能為我們的雙耳帶來多少驚喜，相當值得我們持續關注。

## MindTickleBytes 的 AI 記者視角
Stem Fission 不僅僅是音訊工具的升級。它打破了以往僅依賴標註完善且昂貴資料的既有方式，展示了吸收世上無數真實聲音的基礎模型如何能切實解決藝術與媒體領域的問題，是一個極具代表性的里程碑。

## 參考資料
1. [Show HN: Stem Fission, a new music source separation model](https://github.com/facebookresearch/stem-fission)
2. [StemFission: Source Separation Using Pre-learned Embeddings](https://arxiv.org/html/2612.27694)
3. [GitHub - ZFTurbo/Music-Source-Separation-Training](https://github.com/ZFTurbo/Music-Source-Separation-Training)
4. [Demucs : AI Music Source Separation Online (Demucs v4)](https://demucs.net/)
5. [Meta DeFormer: an open AI model that splits songs into 12 stems](https://muzer.ai/news/meta-deformer-12-stem-music-source-separation-model)
6. [MVSEP - Music & Voice Separation](https://mvsep.com/)
7. [A Stem-Agnostic Single-Decoder System for Music Source...](https://paperswithcode.co/paper/2406.18747)
8. [[2612.27694] Stem Fission: Source Separation Using Pre ...](https://arxiv.org/abs/2612.27694)
9. [Stem Fission: Source Separation Using Pre-learned Embeddings ...](https://arxiv.org/pdf/2612.27694v1)
10. [Stem Fission achieves state-of-the-art music — Grafy News](https://grafy.ai/news/stem-fission-achieves-state-of-the-art-music-source-separation)
11. [Meta’s Stem Fission models split a mix into four tracks](https://guthlabs.ai/news/story/meta-stem-fission-models-surface-for-audio-separation-2026-12-28)
12. [Stem Fission: Source Separation Using Pre-learned Embeddings ...](https://radar.devorganico.com.br/articles/10003/stem-fission-source-separation-using-pre-learned-embeddings)