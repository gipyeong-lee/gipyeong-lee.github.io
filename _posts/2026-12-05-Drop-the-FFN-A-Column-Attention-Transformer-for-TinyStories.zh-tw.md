---
layout: post
title: "移除 AI 大腦中的巨大零件？『Drop the FFN』與超小型語言模型的祕密"
description: "消除或簡化大型語言模型核心零件 FFN 的實驗，以及僅憑不到 1,000 萬個參數就能寫出如童話般流暢文章的 TinyStories 研究之全面解析。"
summary: "探討在 Transformer 架構中移除或取代獨立轉換單字的 FFN 零件之最新研究，以及受到孩童語言習得過程啟發、以 5,000 萬個以下參數打造出語法完美故事的超小型 AI 實驗。"
tags: [AI, Transformer, TinyStories, FFN, MachineLearning]
image: 2026-12-05-Drop-the-FFN-A-Column-Attention-Transformer-for-TinyStories.jpg
image_alt: "象徵超小型 AI 模型與 Transformer 架構的簡約且直觀的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "在盲目追求巨大化的 AI 世界中，大膽捨棄核心零件並探討根本原理的嘗試，對於技術的可持續性至關重要。"
quiz:
  - question: "在 Transformer 架構中，掌握單字之間相互依賴關係的核心非嵌入（Non-embedding）零件是什麼？"
    choices: ["前饋網路 (FFN)", "注意力機制 (Attention)", "位元對分詞器 (BPE Tokenizer)"]
    answer: 1
    explanation: "注意力機制（Attention）負責在不拘泥位置的情況下，捕捉句子中單字之間的關係與相互依賴性。"
  - question: "TinyStories 框架所展示的研究結果中，正確的說明是什麼？"
    choices: ["擁有不到 5,000 萬個參數的小型語言模型也能生成流暢且符合語法的短篇故事。", "AI 模型必須具備 1 兆個以上的參數才能生成句子。", "沒有 FFN 零件，Transformer 模型就完全無法運作。"]
    answer: 0
    explanation: "TinyStories 研究證明了即使參數少於 5,000 萬個、甚至少於 1,000 萬個且結構簡單，也能生成幾近完美語法及多段落的故事。"
  - question: "「Drop the FFN」專案中想要測試的核心概念是什麼？"
    choices: ["驗證通道是否能利用自我注意力（Self-attention）評分概念來決定要讀取的通道，並取代 FFN 的角色", "將模型規模擴大 10 倍以上以極大化效能", "將文字資料完美轉換為語音資料"]
    answer: 0
    explanation: "「Drop the FFN」專案測試了將注意力機制的評分方式應用於通道層級，是否能取代 FFN 的工作。"
lang: zh-tw
ref: 2026-12-05-Drop-the-FFN-A-Column-Attention-Transformer-for-TinyStories
---

試想一下。早晨打開智慧型手機，請 AI 為孩子寫一篇短短的童話故事：「請幫我編一個住在森林裡善良小兔子的小故事。」接著，AI 僅花費幾秒鐘，就迅速完成了一篇毫無語法錯誤、由細緻段落組成的溫馨故事。我們往往認為，這種自然的句子生成必須擁有數千億個參數（引數）與龐大的超級電腦才有可能實現。 

然而，科學家們提出了疑問：「真的非得要這麼龐大嗎？還是說，在 AI 的大腦結構中大膽移除不必要的零件，也能夠維持一樣的聰明呢？」近期在人工智慧研究界中，一項旨在完全移除或以其他方式取代 Transformer 架構核心零件之一——前饋網路（Feed Forward Network，簡稱 FFN）的獨創實驗正在進行中 [出處 1, 出處 8]。讓我們一同走入所謂的 **「Drop the FFN」** 專案與 **TinyStories** 探索的世界吧 [出處 1, 出處 11]。

---

## 為什麼這很重要？

現今我們所使用的大型語言模型（LLM）正日益龐大。搭載數千億甚至數兆個可調節數值（參數）的 AI 會消耗龐大的電力與極高的成本。在智慧型手機或小型穿戴式裝置等電力不足、效能受限的環境中運行大型 AI，仍然是一大難題。

比喻來說，在智慧型手機上運行大型語言模型，就像是開著大型貨車闖進狹窄巷弄內行駛一樣。引擎雖大且有力，但對於我們日常中面臨的輕量日常工作或簡單對話來說，卻浪費了過多的資源。 

如果能夠從 AI 模型的核心骨架中，卸下或簡化不必要的複雜零件，結果會如何呢？我們將能在智慧型手機、家用物聯網（IoT）裝置，甚至是極為廉價晶片上，隨心所欲地執行像人類小孩般流暢且具創造力寫作的超小型 AI（SLM, Small Language Model）[出處 11]。這將成為徹底保障隱私的終端 AI（On-device AI）普及化的關鍵鑰匙。換句話說，這將開啟 AI 技術超越少數巨大資料中心、滲透到我們手中每一部裝置的永續未來。

---

## 輕鬆理解：AI 大腦零件替換專案

現代人工智慧的標準骨架——Transformer 架構主要由兩個核心非嵌入（Non-embedding）零件組成 [出處 8]。也就是 **注意力機制（Attention）** 與 **前饋網路（FFN）** [出處 8]。

簡單比喻的話，Transformer 結構就像是一座巨大的圖書館營運系統。 
- **注意力機制（Attention）**是坐在自習室書桌前的學生在讀書時，掌握句子中單字彼此之間有何關聯的「視線與網絡」脈絡。它會自行找出必須關注的單字並將其連結 [出處 1, 出處 8]。
- 相反地，**FFN（Feed Forward Network）**則扮演著讓每個單字個別經歷獨立的非線性轉換，藉此加工與消化知識的「個人工作台」角色 [出處 8]。

> **簡單來說：** 如果說注意力機制是觀察「這個單字和那個單字有關聯呢！」的眼睛，那麼 FFN 就是深入個別琢磨並消化每個單字含意的碾米廠 [出處 8]。

然而，**「Drop the FFN」** 研究團隊抱持著大膽的疑問：「就像注意力機制讓 Token（AI 所識別的單字片段單位）利用自身的激活值來決定要讀取的對象一樣，通道（Channel）是否也能使用相同的評分方式來決定要讀取的通道，並取代 FFN 的角色呢？」換句話說，這是一項試圖大膽移除複雜且沉重的 FFN 零件，或以其他輕量結構取代之的嘗試 [出處 1, 出處 9]。

除此之外，**TinyStories** 專案將 AI 學習語言的過程與人類孩童的語言習得進行了比較。研究顯示，人類小孩在 13 歲之前接觸到的語言接觸量甚至不到 1 億個單字 [出處 11, 出處 14]。這證明了即便不學習龐大而複雜的整個網際網路，只要利用極其簡單且經過精煉的童話故事資料集，AI 就能變得多麼微小 [出處 11, 出處 14]。孩子們讀的童話書雖然語法結構簡單且重複，但完整包含了故事的因果關係與敘事結構。當 AI 也遵循這項原理時，它就能在沒有巨大知識百科全書的情況下，運用出色的語句。

---

## 當前狀況：以不到 1,000 萬個參數撰寫童話

目前開源社群與研究人員正透過各種超小型語言模型實驗來驗證這項構想。 

- **超小型模型的驚人流暢度：** 由微軟的 Ronen Eldan 等人主導的 TinyStories 框架顯示，即使是參數少於 5,000 萬個、甚至總參數少於 1,000 萬個且僅有一個 Transformer 區塊的模型，也能以幾乎完美的語法生成由多個段落組成、豐富多彩的故事 [出處 11, 出處 12, 出處 14]。
- **各種規模的實驗：** 開發人員與研究者們正在測試各種超小型架構，從 656K（65.6 萬個）參數的極小實驗模型，到 20M（2,000 萬個）、22.7M、110M 規模的 Llama 衍生模型 [出處 3, 出處 5, 出處 16, 出處 17]。
- **零件替換嘗試：** 例如像 `GriffithLLM-TinyStories` 這類的模型，在保留 Transformer 的注意力機制、嵌入、層正規化（LayerNorm）等的同時，僅將 FFN 部分替換為邏輯閘（LUTs）來測試效能 [出處 2]。此外，`Drop the FFN` 專案正在透過 PyTorch 模組進行實驗，以基於激活的通道混合（Channel mixing）來取代靜態 FFN [出處 9]。

這些研究不僅停留在理論階段，更在開源陣營中積極轉化為程式碼實作與模型分享，累積了實質的資料與基準測試（Benchmark）結果。這可說是實證地證明了：即使模型規模很小，只要有精煉的資料與高效的結構設計作為後盾，就能展現出相當出色的語句生成能力 [出處 11]。

---

## 未來發展如何？

未來的人工智慧發展，極有可能從單純大喊「更大、更多」的盲目擴展（Scale-up）時代，轉移到追求「更小、更聰明」的精密設計（Precision design）時代。

我們不久後將會在智慧型手機，以及智慧家電、穿戴式眼鏡、玩具機器人等日常生活中所有的小型裝置上，見到不需連接網際網路也能進行流暢自然對話的 AI。隨著簡化或移除 FFN 的技術日益成熟，AI 將能在顯著降低電力消耗的同時，展現出如同人類童年閱讀體驗般純真且具創造力的語言能力。 

在這個技術發展從龐大轉向效率與本質探索的轉捩點上，超小型 AI 模型蘊含著徹底重新定義我們與人工智慧共存方式的潛力。

---

## AI 的視線

MindTickleBytes AI 記者視線：在大型語言模型發展過程中沉醉於「更多參數」魔法的業界中，TinyStories 與 FFN 輕量化研究帶來了清新的震撼。正如孩童僅憑少數單字就能理解世界並編造故事一樣，AI 也正證明了透過專注於本質的結構創新，可以變得輕量而強大。這將成為在資源受限環境中也能享受到 AI 福祉的包容性技術發展之引信。

---

## 參考資料

1. [Drop the FFN – 針對 TinyStories 的欄注意力 Transformer 模型](https://github.com/jiaminres/drop-the-ffn)
2. [Monruho/GriffithLLM-TinyStories · Hugging Face](https://huggingface.co/Monruho/GriffithLLM-TinyStories)
3. [GitHub - PavDrg/TinyStories-Transformer-Small-Language-Model-20M-parameters](https://github.com/PavDrg/TinyStories-Transformer-Small-Language-Model-20M-parameters)
4. [sbartlett97/sot-phase1-tinystories-dense_half_ffn-seed123 · Pirate Face](https://pirateface.co/sbartlett97/sot-phase1-tinystories-dense_half_ffn-seed123)
5. [TinyStories 上的 110M Llama | llamac – Weights & Biases](https://wandb.ai/capecape/llamac/reports/110M-Llama-on-TinyStories--Vmlldzo1MDUxOTE1)
6. [Ronen Eldan 主講的 TinyStories - YouTube](https://www.youtube.com/watch?v=iNhrW0Nt7zs)
7. [One Wide Feedforward is All You Need](https://arxiv.org/html/2309.01826)
8. [GitHub - jiaminres/drop-the-ffn: 一個 PyTorch Transformer，能夠……](https://github.com/jiaminres/drop-the-ffn/tree/main)
9. [讀書筆記：史丹佛 CS336 從頭建構語言模型……](https://bearbearyu1223.github.io/posts/cs336-the-complete-experiment-for-tinystories-transformer/)
10. [[2305.07759] TinyStories: 語言模型可以多小卻依然能說出通順的英語？](https://arxiv.org/abs/2305.07759)
11. [TinyStories: 語言模型可以多小卻依然能說出通順的英語？ - 微軟研究院](https://www.microsoft.com/en-us/research/publication/tinystories-how-small-can-language-models-be-and-still-speak-coherent-english/)
12. [語言建模，第 6 部分：Transformers - Connor Davis](https://www.connorjdavis.com/p/language-modeling-part-6-transformers)
13. [TinyStories 小型語言模型框架 (ACL Anthology PDF)](https://aclanthology.org/2025.findings-ijcnlp.142.pdf)
14. [Aashw1n/tinystories-22M · Pirate Face](https://pirateface.co/Aashw1n/tinystories-22M)
15. [duckyblender/tinystories-656k:latest/model](https://ollama.com/duckyblender/tinystories-656k:latest/blobs/e06e68395e91)