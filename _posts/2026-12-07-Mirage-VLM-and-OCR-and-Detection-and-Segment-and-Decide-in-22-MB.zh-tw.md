---
layout: post
title: "AI在智慧型手機中睜眼：以22MB大小觀察並閱讀一切的超微型視覺模型『Mirage』"
description: "深入探討僅有22MB大小與5100萬個參數、能在智慧型手機上直接進行影像分析、字元識別與物體偵測的超微型視覺模型Mirage。"
summary: "了解僅22MB大小與5100萬個參數、在智慧型手機上直接進行觀察、閱讀與偵測的創新裝置端視覺模型的技術與價值。"
tags: [AI, Mirage, VLM, 裝置端AI, 機械學習]
image: 2026-12-07-Mirage-VLM-and-OCR-and-Detection-and-Segment-and-Decide-in-22-MB.jpg
image_alt: "表現出在智慧型手機畫面之上即時進行影像分析與文字識別的簡約插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "過去依賴雲端巨大伺服器的視覺AI，如今已進入口袋中的智慧型手機。22MB這壓倒性的輕量化，是打破日常AI應用門檻的訊號彈。"
quiz:
  - question: "Mirage模型的檔案容量是多少？"
    choices: ["約 22 MB", "約 500 MB", "約 2 GB"]
    answer: 0
    explanation: "Mirage以僅 22 MB的超微型檔案容量，在智慧型手機和筆記型電腦等一般消費性裝置上直接運行。"
  - question: "Mirage為了有效率地處理複雜的視覺推理，所使用的核心框架名稱是什麼？"
    choices: ["Machine Mental Imagery（機器心智意象）", "Cloud Pixel Streamer", "Deep Neural Vision Matrix"]
    answer: 0
    explanation: "Mirage使用了交叉配置隱藏視覺標記與文字的『Machine Mental Imagery』框架。"
  - question: "Mirage所公開的開源授權條款是什麼？"
    choices: ["MIT License", "Apache 2.0", "GPLv3"]
    answer: 1
    explanation: "Mirage以開放且可自由利用的Apache 2.0授權條款公開。"
lang: zh-tw
ref: 2026-12-07-Mirage-VLM-and-OCR-and-Detection-and-Segment-and-Decide-in-22-MB
---

想像一下。在網路完全收不到的地鐵中，只要用智慧型手機相機照一下收據或外語告示牌，人工智慧（AI）就能立刻讀出文字、將所需的資訊整理成表格，甚至精確指出畫面中物體的位置。不需要將資料傳輸到巨大伺服器，也無需擔心寶貴的個人資訊外洩。

近期在AI業界中，出現了一個能將這種想像化為現實的小巧且聰明的模型。這就是由 Cactus 等研究團隊所推出的視覺模型 **Mirage** [[出處 1](https://cactuscompute.com/blog/mirage), [出處 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]。今天我們要來輕鬆了解這個 22MB 大小的超微型 AI 如何成為智慧型手機的眼睛與耳朵。

---

## 這為什麼重要？

一直以來我們所使用的高效能視覺-語言模型（VLM，Vision-Language Model，同時理解影像與文字的 AI）其規模都極為龐大。分析一張照片需要數十 GB 的模型容量，因此要在智慧型手機內部直接處理幾乎是不可能的任務。以往的智慧型手機必須將照片拍攝後傳送到雲端伺服器，由伺服器處理後再回傳結果。

這種方式有幾個明顯的限制。首先，網路連線是必不可少的，在網路不穩定的環境下形同虛設。其次，維持與呼叫大規模伺服器需要龐大的成本。再者，家庭照片、機密文件、信用卡資訊等敏感個人資訊會傳輸到外部伺服器，因而總是伴隨著資安疑慮。

然而，**Mirage** 的檔案大小僅有 **22MB** [[出處 1](https://cactuscompute.com/blog/mirage), [出處 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)]。22MB 比智慧型手機拍攝的高畫質照片一張還要小。由於這極小的容量，它可以在智慧型手機或筆記型電腦等一般消費性裝置上無需連接雲端而獨立運行，這為行動 AI 生態系開啟了完全嶄新的境界 [[出處 1](https://cactuscompute.com/blog/mirage), [出處 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)]。比喻來說，就像是手中握著一本隨時隨地都能翻閱的輕量摘要筆記本，而不是帶著整座巨大的圖書館。

---

## 輕鬆理解：Mirage 是如何運作的？

### 1. 百貨公司導覽員與速記員的合作
簡單來說，如果以往的大型視覺 AI 是「將所有百貨公司的平面圖與商品位置都背在腦海中的大型導覽機器人」，那麼 Mirage 就可以比擬為「拿著重點摘要筆記本、俐落地解決顧客需求的萬能導覽員」。

Mirage 擁有約 5,100 萬個（51.3M）可調整的數值，即 **參數（Parameter，AI 學習並累積知識的連結樞紐）** [[出處 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/), [出處 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]。與大型語言模型使用數千億個參數相比，這是輕如羽毛的數值。儘管如此，這個模型仍能**單次傳遞（Single Pass，AI 將資料一口氣掃描過一次的過程）**同時完成描述影像、尋找物體、讀取文字以及分割區域等多項任務 [[出處 1](https://cactuscompute.com/blog/mirage), [出處 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]。

### 2. 在腦海中繪製圖像的技術：「機器心智意象（Machine Mental Imagery）」
Mirage 如此小巧卻又聰明的祕訣在於其獨特的結構。研究團隊在此模型中應用了名為 **Machine Mental Imagery（機器心智意象）** 的框架 [[出處 2](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main), [出處 7](https://vlm-mirage.github.io/)]。

正如我們在解決複雜的視覺問題時，不會在眼前詳細繪製圖畫，而是在腦海中一邊想像一邊推理一樣，Mirage 不會持續整張產生龐大的像素單位影像，而是將**壓縮的潛在視覺標記（Latent Visual Tokens，壓縮影像核心視覺特徵的資料片段）**與一般文字標記交錯配置來進行處理 [[出處 2](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main), [出處 7](https://vlm-mirage.github.io/)]。透過這種方式，既能省去直接生成高畫質影像所浪費的龐大運算量，又能將複雜的多模態（結合視覺與語言）推理效能發揮到極致 [[出處 2](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main)]。

---

## 目前狀況：能做什麼？

Mirage 雖然小巧，卻展現出多才多藝的能力。在智慧型手機內部進行本地運作的同時，也能完美執行以下核心功能：

* **影像描述（Describing Images）**：以自然語言清楚描述照片中包含的內容 [[出處 1](https://cactuscompute.com/blog/mirage), [出處 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]。
* **物體偵測（Detection）**：精確找出影像中特定物體或人物的位置 [[出處 1](https://cactuscompute.com/blog/mirage), [出處 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]。
* **文字識別（OCR，Optical Character Recognition）**：快速且準確地讀取影像中的文字 [[出處 1](https://cactuscompute.com/blog/mirage), [出處 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]。
* **分割（Segmentation）**：沿著影像中物件的邊界精緻地描繪出遮罩（區域） [[出處 1](https://cactuscompute.com/blog/mirage), [出處 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]。
* **結構化表單填寫（Filling Structured Forms）**：將收據或文件的非結構化資料轉換為整齊的格式 [[出處 1](https://cactuscompute.com/blog/mirage)]。

所有這些功能都在僅 22MB 的容量內，僅靠智慧型手機與筆記型電腦的本地硬體環境運作，這對開發者與一般用戶而言都極具吸引力 [[出處 1](https://cactuscompute.com/blog/mirage), [出處 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)]。不僅如此，該模型以 **Apache 2.0 授權條款**公開，任何人都可以自由運用與研究 [[出處 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]。

---

## 未來會如何發展？

像 Mirage 這種超微型端側（On-Device，裝置本身搭載）AI 的出現，根本性地改變了我們使用技術的方式。未來，智慧型手機中的個人助理即使在完全沒有行動數據或 Wi-Fi 的飛機上或偏遠地區，也能即時翻譯並摘要照片中的文件。

由於完全擺脫了雲端伺服器成本與資安問題的束縛，視覺 AI 功能預期將會如行雲流水般自然地融入日常的行動應用程式中。我們口袋中的小巧裝置，如今正大步邁向能夠完整「看見」、「閱讀」並「思考」世界的時代。

---

## MindTickleBytes AI 記者視角

過去依賴雲端巨大伺服器的視覺AI，如今已進入口袋中的智慧型手機。22MB這壓倒性的輕量化，是打破日常AI應用門檻的訊號彈。

---

## 參考資料

1. [Mirage: VLM and OCR and Detection and Segment and Decide in 22 MB](https://cactuscompute.com/blog/mirage)
2. [GitHub - vadimadze/Mirage-VLM-OCR: [CVPR 2026] Machine Mental Imagery](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main)
3. [Mirage: Running Complex Vision Tasks Locally with Only 22 MB](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)
4. [Mirage, a 22 MB vision model by Cactus | Nic's notes](https://notes.nicolasdeville.com/ai/cactus-mirage/)
5. [Mirage vision model: 22MB VLM on your phone - elsolitario.org](https://elsolitario.org/en/2026/12/06/mirage-cactus-22mb-vision-model-phone/)
6. [Engineering Blog | Cactus](https://cactuscompute.com/blog)
7. [Machine Mental Imagery](https://vlm-mirage.github.io/)