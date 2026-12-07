---
layout: post
title: "告別逐字吐出文字的時代... Black Forest Labs 新型態語言模型『FLUNG 8B』的祕密"
description: "輕鬆了解由開發知名圖像生成 AI 的 Black Forest Labs 所發布的 FLUNG 8B 語言模型原理與流動匹配（Flow Matching）技術。"
summary: "開發出知名圖像生成 AI 的 Black Forest Labs 發布了從零開始以 1 兆個 Token 訓練的 80 億參數語言流動模型 FLUNG 8B。與過去逐字吐出文字的傳統 AI 不同，本文將帶您探討其以 128 個 Token 區塊單位精煉文字的創新方式。"
tags: [FLUNG 8B, Black Forest Labs, AI, Flow Matching, 語言模型]
image: 2026-12-08-Black-forest-labsflung-8B-language-flow-transformer.jpg
image_alt: "直觀表現 Black Forest Labs 的 FLUNG 8B 語言流動模型結構的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "跳脫以往逐字吐出文字的聊天機器人模式，以區塊單位潤飾整體文章的流動匹配方法，將為未來 AI 的處理速度與效率帶來巨大的轉折點。"
quiz:
  - question: "FLUNG 8B 模型的名稱源自哪兩個單字的結合？"
    choices: ["FLOW + LANGUAGE", "FLUX + LANGUAGE", "FOREST + LANGUAGE"]
    answer: 1
    explanation: "據悉，FLUNG 這個名稱是 FLUX 與 laNGuage（語言）的合成詞 [Source 14]。"
  - question: "FLUNG 8B 模型在精煉文字時使用的基本區塊大小是多少個 Token？"
    choices: ["64 個 Token", "128 個 Token", "256 個 Token"]
    answer: 1
    explanation: "FLUNG 8B 具有以 128 個 Token 區塊單位來精煉文字的特徵 [Source 10]。"
  - question: "經過蒸餾（Distillation）過程後，FLUNG 8B 模型最高可記錄多少倍的速度提升？"
    choices: ["3 倍", "7 倍", "13 倍"]
    answer: 2
    explanation: "根據相關資料，8B 模型在蒸餾後最高可達到 13 倍的速度提升（speed-up） [Source 3]。"
lang: zh-tw
ref: 2026-12-08-Black-forest-labsflung-8B-language-flow-transformer
---

想像一下。早晨醒來，打開智慧型手機螢幕，請 AI 撰寫一份長篇報告草稿。傳統的大型語言模型就像老舊的打字機一樣，打出第一個單字後，彷彿在思考下個單字似地斷斷續續，一個字一個字地把文字推上螢幕。句子越長，您或許曾感到畫面中的 AI 吐出文字的速度令人感到緩慢。

然而，在圖像生成 AI 領域備受矚目的核心人物，這次推出了一款完全顛覆文字處理方式的新模型。這正是德國 AI 研究企業 Black Forest Labs 推出的語言模型 **FLUNG 8B** [出處: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]. 他們展現了以全新方式處理文字的模型結構之可能性 [出處: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)].

---

## 為什麼這很重要？

我們每天使用的 AI 聊天機器人大多採用自迴歸（Autoregressive，根據先前的結果依序預測下一個順序的方式）方法，依次生成 Token（Token，單字片段或文字單位）。由於此方法的結構一次主要生成一個單字，因此在生成長句時需要花費時間。 

相對地，FLUNG 8B 採取了完全不同的方法。該模型是一個擁有 80 億（8B）參數（Parameter，AI 用於學習並建立判斷標準的參數）的語言流動模型，基於約 1 兆個開源 Token 資料進行訓練 [出處: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)]. 這款結合了開發商名稱 FLUX 與代表語言的 laNGuage 而命名的 **FLUNG** 模型 [出處: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]，不採用逐字吐出文字的方式，而是選擇以 **128 個 Token 區塊單位**來潤飾整體的機制 [出處: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)].

這種方法從 AI 研究與應用的角度來看具有重大意義。首先，它拓寬了文字生成處理方式的多樣性，並展現了提升效率的可能性。其次，隨著開源生態系統中加入了新的高效能架構替代方案，研究人員審查和利用最新模型結構的範圍也大幅擴展。

---

## 輕鬆理解：流動匹配（Flow Matching）的概念

那麼，什麼是流動匹配（Flow Matching，從隨機噪聲狀態沿著一定流動與軌跡潤飾成所需成果的生成技術）呢？為了便於理解，我們舉個比喻。

> **可以這樣比喻嗎？**
> 這就像美術家不是一開始就一次畫出完美的筆觸，而是在粗糙的草圖上逐漸平衡明暗與形狀，雕琢出完成的畫作一樣。FLUNG 8B 採取從初始狀態開始，沿著一定的流動整理文字結構的方式。

這項技術與圖像及生成領域中使用的直線流動（Rectified Flow）概念脈絡相通 [出處: [FLUX от Black Forest Labs — генерация картинок быстрее...](https://fichi.ai/home/flux-obzor/)]. Black Forest Labs 將此原理擴展到了語言領域 [出處: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]. 

根據資料顯示，FLUNG 8B 以由 **128 個 Token**組成的區塊單位來處理文字 [出處: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)]. 這裡的 Token 可以是完整的單字、單字的一部分或符號 [出處: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)]. 該模型透過變分流動匹配（Variational Flow Matching）技術精確地潤飾文字 [出處: [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3), [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)].

---

## 當前狀況：源自德國弗賴堡的挑戰與 1 兆個 Token

據悉，Black Forest Labs 位於德國布賴斯gau地區弗賴堡（Freiburg im Breisgau），是由 Stability AI 出身的研究人員所創立的企業 [出處: [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))]. 他們曾開發過圖像生成模型 FLUX 系列 [出處: [GitHub - black-forest-labs/flux2: Official inference repo for...](https://github.com/black-forest-labs/flux2), [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))]. 

這次發布的 FLUNG 8B 是在語言模型領域中測試獨立架構可能性的成果 [出處: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]. 

- **訓練規模**：利用大約 1 兆個開源 Token 進行了大規模訓練 [出處: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)].
- **結構特徵**：遵循符合語言離散（Discrete，非連續且以明確形式區分的）特性的縮放配方，並分析從混有噪聲的嵌入（Embedding，將單字轉換為數字以便電腦理解的形式）狀態轉換至可解碼水準的過程 [出處: [Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003)].
- **開源發布**：透過 Hugging Face（開發者們分享 AI 模型與程式碼的世界級平台）等平台公開了模型權重 [出處: [Black-forest-labs/flung-8B language flow transformer](https://huggingface.co/black-forest-labs/flung-8b), [Black Forest Labs открыла веса языковой модели FLUNG 8B](https://neuro-ai.ru/news/black-forest-labs-otkryla-vesa-jazykovoi-modeli-flung-8b.html)].

根據測試結果，FLUNG 8B 展現出與同規模開源離散擴散（Discrete Diffusion）模型相當的效能，並在並行解碼環境中維持穩定性 [出處: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung)]. 在特定設定下，每 Pass 可表現出最高 6.5 個 Token 的處理效能 [출처: [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)].

---

## 未來展望：蒸餾技術與速度提升的可能性

根據研究團隊的資料，據報 FLUNG 8B 模型在經歷蒸餾（Distillation，將龐大且複雜模型的核心知識高效轉移並植入更小、更輕量模型中的技術）過程後，最高可達到 13 倍的速度提升（speed-up） [出處: [Towards Training Your Language Flow Model from Scratch | Papers with Code](https://paperswithcode.co/paper/2612.06003)].

這項研究結果為未來語言模型的處理速度與效率改善方向提供了全新的視角。各界正熱切期待「流動匹配」這種替代性方法，將對以傳統自迴歸方式為主體的結構帶來什麼樣的影響 [出處: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)].

---

## MindTickleBytes AI 記者觀點

在語言模型領域中探索新架構與生成方式的嘗試，對於擴大技術多樣性有著重大貢獻。Black Forest Labs 將在圖像生成中獲得驗證的流動匹配原理擴展到語言領域的這次嘗試，非常值得我們以溫暖的眼光關注它將成為未來 AI 模型研究的什麼樣有趣起點。

---

## 參考資料

1. [Black-forest-labs/flung-8B language flow transformer](https://huggingface.co/black-forest-labs/flung-8b)
2. [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung)
3. [Towards Training Your Language Flow Model from Scratch | Papers with Code](https://paperswithcode.co/paper/2612.06003)
4. [4 декабря Black Forest Labs представила веса языковой... | Дзен](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)
5. [Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003)
6. [GitHub - black-forest-labs/flux2: Official inference repo for...](https://github.com/black-forest-labs/flux2)
7. [FLUX от Black Forest Labs — генерация картинок быстрее...](https://fichi.ai/home/flux-obzor/)
8. [Black Forest Labs представила FLUNG 8B с генерацией... | Дзен](https://dzen.ru/a/axWykXoZwQQaeQmk)
9. [Black Forest Labs открыла веса языковой модели FLUNG 8B](https://neuro-ai.ru/news/black-forest-labs-otkryla-vesa-jazykovoi-modeli-flung-8b.html)
10. [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))
11. [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)