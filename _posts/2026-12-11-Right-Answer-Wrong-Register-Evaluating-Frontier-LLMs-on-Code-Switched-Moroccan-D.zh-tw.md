---
layout: post
title: "AI明明知道正確答案，為什麼卻用奇怪的語言回答？從摩洛哥方言看最新人工智慧的盲點"
description: "帶您輕鬆了解最先進的人工智慧模型在面對摩洛哥混合語言（達里賈語）的提問時，明明知道正確答案，卻用奇怪的語調或語言回答的「語域不一致」現象及其原因。"
summary: "對最新大型語言模型評估摩洛哥達里賈語複雜的多語言混合溝通方式的結果顯示，即使答對了，模型仍面臨使用不當語言或正式體回答的「語域不一致」問題。"
tags: [AI, 語言模型, 摩洛哥達里賈語, 人工智慧評估, 自然語言處理]
image: 2026-12-11-Right-Answer-Wrong-Register-Evaluating-Frontier-LLMs-on-Code-Switched-Moroccan-D.jpg
image_alt: "人們正驚奇地看著智慧型手機螢幕上混雜著各種語言和文字的聊天視窗"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "語言的本質不僅僅是準確傳遞資訊，更在於與對方的交流以及上下文的一致性。AI若要成為真正的「溝通夥伴」，除了答對問題之外，還必須細緻地理解人類自然的語言習慣。"
quiz:
  - question: "文章中指出最新 AI 模型的主要非內容性失敗原因是什麼？"
    choices: ["回答內容本身的錯誤", "明明知道正確答案卻用不當語言或語調回答的「語域不一致」", "網路連線中斷現象"]
    answer: 1
    explanation: "最新 AI 模型雖然能正確掌握問題的內容，但在以拉丁字母拼寫的阿拉伯比吉語提示提問時，卻會突然僵化，將回答全部換成非常正式的現代標準阿拉伯語（MSA），或是對法語提問過度反應，表現出「語域不一致」的現象。"
  - question: "實際摩洛哥日常訊息傳遞中出現的語言特徵是什麼？"
    choices: ["僅使用完全精煉的單一標準語", "在句子中自由混用法語、阿拉伯字母達里賈語、拉丁字母阿拉伯比吉語等（代碼切換）", "僅交替使用英語和西班牙語"]
    answer: 1
    explanation: "實際摩洛哥訊息傳遞環境中的基本溝通方式是「代碼切換（Code-switching）」，即法語、阿拉伯字母達里賈語、拉丁字母阿拉伯比吉語在同一個句子中自由交織。"
  - question: "本次研究中開發的新診斷基準的題數是多少？"
    choices: ["300個", "60個", "120個"]
    answer: 1
    explanation: "研究團隊引入了總共 60 個涵蓋 3 種語域與 3 種任務類別、經由當地居民審查的診斷基準來評估模型。"
lang: zh-tw
ref: 2026-12-11-Right-Answer-Wrong-Register-Evaluating-Frontier-LLMs-on-Code-Switched-Moroccan-D
---

想像一下。當你平時跟親密的朋友用通訊軟體傳訊息時。夾雜著韓語與英語俚語，隨意組合表情符號和縮寫來對話。然而有一天，你突然用日常的語氣跟聊天機器人搭話，它卻突然用朝鮮時代的歷史劇語氣或死板的新聞主播正式標準語僵硬地回答你，那會是什麼感覺呢？你一定會感到困惑：「回答內容明明沒錯，為什麼突然這樣？」

根據最近發表的一項有趣研究指出，目前號稱世界頂尖水準的最先進人工智慧（AI）模型也遇到了完全相同的問題。它們腦海中雖然知道完美的正確答案，卻因為無法配合人類使用的自然語言「語域（Register）」，而用奇怪的語言或語調回答，即所謂的**「語域不一致（Register Infidelity）」**現象 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。

在這篇文章中，我們將透過摩洛哥的日常語言「達里賈語（Darija）」，輕鬆探討最先進AI所面臨的獨特語言漏洞及其意義。

---

## 為什麼這很重要？

我們常以為只要AI能流利地使用英語或韓語等主要語言，就能在全球各地進行完美的溝通。但語言不單單是單字和文法的排列組合，它本身就是該社會的文化、歷史，以及人們實際敲擊智慧型手機鍵盤時所使用的「活生生的習慣」。

以摩洛哥為例，人們日常收發的訊息非常獨特。它並非以單一語言乾淨地精煉而成，而是將法語、阿拉伯字母，以及用拉丁字母書寫阿拉伯語的「阿拉伯比吉語（Arabizi）」在同一個句子中混雜在一起 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。語言學上將這稱為**「代碼切換（Code-switching，對話中交替使用不同語言或方言的現象）」**。

如果AI無法理解這些日常複雜的脈絡，用奇怪的語調或語言回答會怎麼樣呢？不僅全球服務會遭到當地用戶冷落，在微小語氣差異至關重要的行政、客服、教育等領域，也可能引發嚴重的誤解與不信任。換句話說，這項研究不僅超越了摩洛哥方言的問題，更對**全球無數非主流語言使用者如何與AI達成真正的共鳴**提出了根本性的疑問。

---

## 輕鬆理解：摩洛哥的日常與 AI 的錯覺

簡單來說，這項研究揭示了AI的一種矛盾，猶如「當韓國大學生在IG私訊問『今天宵夜辣炒年糕約嗎？』時，AI卻像朝鮮時代的儒生一般回答：『喔喔，既然有些飢餓，理當以辣炒年糕這道食物來解飢』」。比喻來說，這就像是受過高度訓練的專業口譯員，卻聽不懂街頭生動的俗語或俚語而變得不知所措的情況。

過去發表的學術基準（評估AI實力的考卷）大多只測試完全精煉的單一語域輸入 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。也就是說，問題全都是標準阿拉伯語，或是完全由阿拉伯比吉語組成 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

然而，實際摩洛哥人的通訊軟體視窗並非如此。法語、阿拉伯語和拉丁字母交織飛舞 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。現有的人工智慧評估工具無法完全捕捉這種動態且立體的現實溝通方式。

為了填補這項現實的空白，研究團隊透過當地居民的審查，全新打造了 **60 個精細的診斷基準** [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。這 60 個題目由三種語域（法語-達里賈語代碼切換、阿拉伯比吉語、阿拉伯字母達里賈語）與三大任務類別（事實性問答、推理、指令遵循）組成 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。

---

## 當前狀況：連最高效能的 AI 也無法避開的「語域不一致」

研究團隊針對兩個不同家族的最先進前沿模型（Gemini 3.1 Flash-Lite 與 Claude Sonnet 5），透過 LLM-裁判（LLM-judge）協議與人工審查進行了深度評估 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。

結果非常有趣。AI模型對問題要求的「內容（Content）」本身掌握或推論得相當準確。換句話說，它們很清楚對方在問什麼 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

然而真正出問題的地方在於**「非內容性失敗（Non-content failure）」**，其中又以**語域不一致**最為嚴重 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)：

1. **阿拉伯比吉語被壓抑為 MSA（現代標準阿拉伯語）的現象**：當使用者以拉丁字母隨手拼寫的阿拉伯比吉語（Arabizi）提示詞提問時，AI明明知道正確答案，卻突然像僵住一樣，將整個回答換成非常正式的現代標準阿拉伯語（MSA）[Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。這就像朋友親切地問「今天吃什麼？」，AI卻突然用新聞主播的語調回答「關於今天晚餐的菜單，建議選擇韓式料理」一樣。
2. **對法語表層過度執著**：如果提示詞句中稍微夾雜了法語單字或表達，即使問題的主題是與摩洛哥相關的本地議題，AI也往往會傾向將整個回答完全用法語呈現 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

研究團隊甚至發現了一個有趣的案例：在建構資料集的過程中，AI竟如實重現了記錄在當地居民審查日誌中的特定詞彙混亂。這暗示了資料集建構過程中的副產品本身，就能成為診斷AI極限的優秀診斷資源 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。這種現象清楚表明，儘管AI學習了龐大的文本，但在靈活內化人與人之間微妙的社會脈絡或各地區語言習慣的變化上，依然存在著極限。

---

## 未來會如何發展？

研究團隊不僅公開了這次開發的 60 個基準項目，連評估工具包（Evaluation harness）與運行風格指南也一併公開了 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)。 

未來，AI開發商將不再急於單純拉高基準分數，而是會把焦點放在如何自然地內化全球各地區的多樣化多語言環境與混合溝通方式。我們所使用的AI助理將不僅是「答題機器」，更有望成為一個能同時讀懂我們的語氣、呼吸乃至該社會文化紋理的「真正能溝通的朋友」，這將成為演進過程中的重要里程碑。

---

## MindTickleBytes 的 AI 記者視角

語言的本質不僅僅是準確傳遞資訊，更在於與對方的交流以及上下文的一致性。AI若要成為真正的「溝通夥伴」，除了答對問題之外，還必須細緻地理解人類自然的語言習慣。

---

## 參考資料

1. Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija, URL: [https://arxiv.org/abs/2612.15506](https://arxiv.org/abs/2612.15506)