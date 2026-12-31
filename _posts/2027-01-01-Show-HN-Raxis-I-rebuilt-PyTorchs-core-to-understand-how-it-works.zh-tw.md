---
layout: post
title: "AI會怎麼思考？三年半的好奇心所打造的超高速深度學習引擎「Raxis」的秘密"
description: "為了徹底探討現代人工智慧核心 PyTorch 的內幕，開發者親自以 C++20 重新實現核心引擎的專案「Raxis」的故事。"
summary: "透過開發者在歷經三年半的好奇心後從頭重新實現 PyTorch 核心引擎的 C++20 庫 Raxis，輕鬆了解深度學習內部的運作原理。"
tags: [PyTorch, Raxis, 深度學習, C++20, 人工智慧]
image: 2027-01-01-Show-HN-Raxis-I-rebuilt-PyTorchs-core-to-understand-how-it-works.jpg
image_alt: "電腦畫面上錯綜複雜的深度學習程式碼與張量運算結構並排展開的模樣"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "為了能全面理解巨大開源生態系統的內部，親自從頭重寫程式碼的熱情，不僅對開發者，對我們所有面對技術的人來說都是巨大的啟發。"
quiz:
  - question: "開發者製作 Raxis 專案最根本的原因是什麼？"
    choices: ["為了完全取代現有的 PyTorch", "為了理解 PyTorch 內部實際發生的事情", "為了將分散式訓練效能發揮到極致"]
    answer: 1
    explanation: "開發者在三年半的時間裡對 PyTorch 內部張量運算與自動微分的運作方式感到好奇，為了理解這一點，親自重新實現了核心引擎。"
  - question: "Raxis 原本使用 Rust 編寫，後來轉換為 C++ 的決定性原因是什麼？"
    choices: ["無法與 Python 進行繫結", "為了與 PyTorch 程式碼並排對比研究並支援 CUDA", "編譯速度太慢"]
    answer: 1
    explanation: "開發者為了將自己的程式碼與 PyTorch 原始 C++ 程式碼並排對比（side by side）進行研究，並完美支援 NVIDIA GPU（CUDA），因而將語言變更為 C++20。"
  - question: "下列哪一項不是 Raxis 有意排除的功能？"
    choices: ["張量（Tensor）與自動微分（Autograd）引擎", "分散式訓練（Distributed Training）", "torch.compile 與 float16/bfloat16"]
    answer: 0
    explanation: "Raxis 徹底實現了 PyTorch 的核心——張量庫（ATen）與自動微分引擎（Autograd），而刻意排除了增加複雜性的分散式訓練或 torch.compile 等功能。"
lang: zh-tw
ref: 2027-01-01-Show-HN-Raxis-I-rebuilt-PyTorchs-core-to-understand-how-it-works
---

想像一下。我們每天使用的智慧型手機語音助理、高度進化的聊天機器人，以及繪製藝術作品的人工智慧（AI），都在眨眼之間處理無數的計算。支撐這個巨大人工智慧世界的最強大引擎之一，正是由 Meta 等主導開發的開源深度學習庫 PyTorch（協助輕鬆建立與訓練深度學習模型的工具集合） [Source 2]。 

全球數百萬名開發者與研究人員每天都在使用 PyTorch 製作最先進的 AI 模型，但很少人知道其中究竟發生了什麼事。就像我們不需要知道汽車內部引擎結構，只要會開車就行了一樣。然而這裡有一位開發者，因為對引擎內部感到太好奇，竟然投入了長達三年半的時間。他向世界展示名為**Raxis**的專案，不僅是一組簡單的程式碼，更是一個迷人的故事，展現了對技術的好奇心可以達到什麼樣的境界 [Source 1]。

---

## 為什麼這很重要？

在現代技術社會中，我們已經搭乘在早已建造好的巨大工具上生活。從智慧型手機、雲端到大型語言模型，工具變得越來越龐大且複雜。然而，工具越複雜，就越難了解其中發生了什麼事。 

PyTorch 同樣歷經數十年發展，包含了龐大的程式碼庫與最佳化裝置 [Source 1]。不只是普通開發者，連專業工程師幾乎也很難完全理解整個程式碼庫。Raxis 專案揭開了這種「黑箱（看不見內部的系統）」的布幕 [Source 1]。 

這個專案之所以重要，是因為它透明地揭示了巨大的開源生態系統是如何運作的根本原理。透過開發者親自精簡骨架所製作的簡潔引擎，我們得以窺見 AI 處理與學習數據的內幕。這不僅僅是推出了一個程式資源，更是人類大腦試圖完整理解複雜現代技術的一次勝利。

---

## 簡單理解：廚師與大型廚房的比喻

簡單來說，PyTorch 就像是一個巨大且複雜的超大型廚房，設計成能讓全球數千名廚師同時烹飪。這個廚房裡充滿了最先進的自動化設備、大規模外送系統和各種特製烹飪工具。雖然非常適合烹飪（AI 模型訓練），但因為廚房太大太複雜，很難掌握「我寫的這一個醬汁到底是在哪一個爐子加熱的」。 

開發者 pgmesa 決定不在這個巨大的廚房裡烹飪，而是親自挑選核心烹飪所需的工具，打造「專屬我的迷你廚房」 [Source 1, Source 3]。這就是 **Raxis** [Source 1]。 

比方說，智慧型手機的相片編輯應用程式包含數千種功能，一般使用者甚至很難找到選單。但是，如果只挑選相片顯示在畫面上並改變色彩的核心原理「像素資料操作」，並用非常簡潔的程式碼重新編寫，程式的整體流程就會一目了然。 

Raxis 將 PyTorch 的核心——張量（Tensor，承載多維數字資料的容器）庫與自動微分（Autograd，讓電腦自動計算微分來訓練模型的引擎）以現代程式語言 C++20 徹底重新實現 [Source 1, Source 11, Source 12, Source 13]。由於去除了所有不必要的複雜性，開發者可以親眼閱讀完整程式碼，並與 PyTorch 並排對比進行研究 [Source 1, Source 11]。

---

## 目前狀況：一年的紀錄與驚人成果

這個專案並非一朝一夕完成的。開發者在長達三年半的時間裡對 PyTorch 內部感到渴望，最後下定決心花費大約一年的時間完成了 Raxis [Source 1, Source 10]。 

一開始並非一帆風順。初期曾嘗試使用以記憶體安全性聞名的 Rust 語言。但在實現第一個資料加法運算後不久，便將語言全面更換為 C++ [Source 11]。原因是為了將自己的程式碼與 PyTorch 原始 C++ 程式碼並排對比（side by side）進行研究，並為了獲得人工智慧運算核心——顯示卡加速（CUDA）的完整支援 [Source 11]。

有趣的是，在這個過程中，人工智慧聊天機器人扮演了極大的助手角色 [Source 10]。在龐大的 PyTorch 程式碼庫中提取核心邏輯，並理解 PyTorch 開發者為何做出如此複雜的演算法決定，這些都有賴於聊天機器人的協助 [Source 10]。

就這樣完成的 Raxis 目前已註冊在 Python 套件索引（PyPI）中，任何人都可以透過 `pip install raxis` 指令安裝使用 [Source 1]。令人驚訝的是，這個工具經過了與實際 PyTorch 的嚴格測試，不僅支援 CPU，還支援 NVIDIA GPU（CUDA）環境 [Source 1, Source 12, Source 13]。它不僅止於「用來學習原理的玩具」，更展現出足以順暢訓練旋積神經網路（CNN）、視覺Transformer（Vision Transformer，理解影像整體脈絡的尖端 AI 架構）以及 nanoGPT 等實際運作機器學習模型的效能 [Source 1]。

不過，Raxis 並不是為了完全取代現有的 PyTorch 而製作的 [Source 1]。在眾多開發者協作的巨大環境中所需的分散式訓練（多台電腦同時訓練 AI 的技術）、`torch.compile`（預先最佳化程式碼以將速度發揮到極致的技術），以及低精度浮點數運算（float16/bfloat16）等複雜功能都被果斷排除 [Source 1]。正因 PyTorch 程式碼之所以如此複雜，正是因為這些無數的附加功能，Raxis 為了學習的明確性而選擇將其空置 [Source 1]。

---

## 未來會怎樣？

Raxis 專案的成功為全球開發者社群帶來了新鮮感。因為它證明了，與其盲目使用複雜的開源庫，不如親自深入其內部並用自己的語言重新實現，是多麼有價值的事情。

開發者不僅公開了程式碼，還同時公開了詳細記錄其學習過程與 PyTorch 內部運作原理的連載部落格系列 [Source 1, Source 3]。這些記錄將成為未來深入學習深度學習框架運作原理的後學者們珍貴的教科書。

我們在日常生活中遇到的人工智慧服務未來將會變得更聰明、更迅速。只要持續嘗試完整理解在底層不斷運轉的張量運算與自動微分世界，人工智慧技術就不再只是魔法，而是作為一個透明且可掌控的工具，更加堅實地在我們身邊扎根。

---

## MindTickleBytes 的 AI 記者視線

面對龐大的系統而不膽怯，跟隨「裡面到底發生了什麼事？」這種原始的好奇心走了三年半的一位開發者的態度，深深觸動了我們的心。技術越是先進，我們就越容易在不知原理的情況下習慣便利。然而，像 Raxis 這樣從底層重新疊加程式碼的探索精神，莫過於人工智慧時代人類所應擁有的最美妙的好奇心吧。

---

## 參考資料

1. [Show HN: Raxis – I rebuilt PyTorch's core to understand how it works](https://github.com/pgmesa/raxis)
2. [PyTorch- Wikipedia](https://en.wikipedia.org/wiki/PyTorch)
3. [RebuildingPyTorch| pgmesa'sblog](https://blog.pgmesa.com/series/rebuilding-pytorch/)
4. [PyTorchFoundation -PyTorch](https://pytorch.org/)
5. [Rgpu – aPyTorchdevice whose tensors live on... —HNShowcase](https://hnshowcase.com/post/49988516/rgpu-a-pytorch-device-whose-tensors-live-on-a-remote-gpu)
6. [Show HN: Raxis – I rebuilt PyTorch's core to understand how ...](https://news.ycombinator.com/item?id=51119028)
7. [Why I rebuilt PyTorch's core from scratch | pgmesa's blog](https://blog.pgmesa.com/posts/why-rebuild-pytorch/)
8. [raxis · PyPI](https://pypi.org/project/raxis/)
9. [Hacker News Summary](https://hackernews.betacat.io/)