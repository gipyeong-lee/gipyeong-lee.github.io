---
layout: post
title: "AI 竟然解開了超過 160 年未解的數學難題？「黎曼猜想」驗證的祕密"
description: "輕鬆了解 Anthropic 的 AI 模型 Claude 與數學家萊文特·阿爾佩傑證明黎曼猜想，並獲得全球數學界驗證的歷史性事件。"
summary: "數學界的最大難題「黎曼猜想」透過 AI（Claude）與數學家的合作成功證明，並透過 Lean 語言進行了完整驗證。"
tags: [AI, 數學, 黎曼猜想, Claude, Anthropic]
image: 2026-12-15-Verification-of-the-AlpgeAnonymousClaude-Lean-Proofs.jpg
image_alt: "具現化數學公式與電腦程式碼在螢幕上展開樣貌的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI 不僅僅是簡單的對話對象，更開啟了與人類最深層智力挑戰並肩解決的時代。可驗證的數學證明為 AI 的可靠性提出了全新的標準。"
quiz:
  - question: "這次與 AI 一同參與黎曼猜想證明的數學家叫什麼名字？"
    choices: ["萊文特·阿爾佩傑", "安德魯·薩瑟蘭", "盧克·瑟諾"]
    answer: 0
    explanation: "Anthropic 旗下的數學家萊文特·阿爾佩傑（Levent Alpöge）與 Claude 一同發表了黎曼猜想的形式化證明。"
  - question: "為了逐階段嚴格驗證數學推理而使用的程式語言名稱是什麼？"
    choices: ["Python", "Lean", "JavaScript"]
    answer: 1
    explanation: "使用了能夠讓電腦逐階段嚴密驗證數學邏輯的「Lean」程式語言。"
  - question: "包含早期阿爾佩傑與 Claude 證明程式碼的原始 Lean 程式庫規模大約是多少？"
    choices: ["約 1 萬 7 千行", "約 17 萬行", "約 1,700 萬行"]
    answer: 2
    explanation: "早期原始的 Lean 開發程式碼規模龐大，達到約 1,700 萬（1,740 萬）行。"
lang: zh-tw
ref: 2026-12-15-Verification-of-the-AlpgeAnonymousClaude-Lean-Proofs
---

# AI 竟然解開了超過 160 年未解的數學難題？「黎曼猜想」驗證的祕密

想像一下。某天早晨新聞報導著，人類數百年來未解的最大數學謎題，竟然由人工智慧（AI）與人類數學家聯手解開了。這如電影情節般的事情真實上演了。困擾全球無數天才數學家超過 160 年之久的數學界最大難題——「黎曼猜想」（Riemann hypothesis，解釋質數規律的數學假設），在人工智慧的協助下獲得證明，且最近傳出經由獨立數學社群完成完整驗證的消息 [[出處 1](https://math.mit.edu/~drew/alpoge-anon-claude/index.html), [出處 15](https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html), [出處 18](https://livemint.com/ai/artificial-intelligence/two-separate-maths-groups-confirm-anthropic-s-levent-alp-ge-solved-the-riemann-hypothesis-here-s-what-they-said-11795318253608.html)].

這次事件不僅展現 AI 在寫作或繪圖上的優異表現，更立下了具有劃時代意義的里程碑，證明其已成為解決人類智慧最前沿難題的實質夥伴。究竟發生了什麼事？讓我們循序漸進地剖析這項超越日常所見技術的巨大數學成就其背後的意義。

---

## 這為什麼重要？

人工智慧寫詩、輔助寫程式如今已是常見的景象。但「數學」則截然不同。數學是容不下半點虛假與漏洞的嚴謹世界。只要有一個邏輯飛躍或錯誤，整個架構就會崩塌，這就是數學。

在這樣的數學世界中，長達 167 年未解的難題——黎曼猜想（以及擴展至狄利克雷 L 函數的廣义黎曼猜想，Generalized Riemann Hypothesis）踏出了解決的第一步，這意味著人工智慧的能力已經超越單純的模式記憶，達到了「深度邏輯推理」的領域 [[出處 2](https://en.wikipedia.org/wiki/Alpöge's_proof_of_the_Riemann_hypothesis), [出處 4](https://arxiv.org/abs/2612.09198), [出處 15](https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html)]. 

它對一般大眾生活的影響也相當深遠。現代數位加密體系的大部分都高度依賴質數的性質。比方說，這就像是能夠更深入理解世上所有數位密鎖的基礎設計圖。這種深入探索數學最深層本質的基礎科學創新，長遠來看將對次世代資安、密碼學以及整體複雜系統科學帶來巨大的衝擊。最重要的是，它明確回答了「AI 是否能自行建構並驗證複雜邏輯？」這個根本性的問題，在科技史上具有獨特的意義。

---

## 輕鬆理解：AI 與數學家是如何合作的？

那麼，這項巨大的證明是如何誕生的呢？簡單來說，這次的工作可以比喻為：**「人類天才數學家繪製龐大建築的設計圖，而超高速萬能機器人（AI）則在設計圖中毫無誤差地疊起數百萬塊磚頭的過程」**。就像建造一座巨大的城堡一樣。

自 2024 年起在人工智慧企業 Anthropic 工作的數學家萊文特·阿爾佩傑（Levent Alpöge），利用 AI 模型 Claude 的內部版本，推導出了針對黎曼猜想的形式化證明（formal proof，電腦能夠理解的嚴謹數學證明） [[出處 2](https://en.wikipedia.org/wiki/Alpöge's_proof_of_the_Riemann_hypothesis)]. 黎曼猜想是 19 世紀德國數學家波恩哈德·黎曼（Bernhard Riemann）提出的猜想，它就像是解開質數（大於 1 且因數只有 1 和自身的自然數，例：2、3、5、7……）如何在數字世界中分佈的祕密鑰匙。

然而，在數學上光是堅持「我證明了」是不夠的。為了讓全球數學家都能信服，必須從最基礎的公理（被公認為真的基本命題）開始，毫無破綻地展開邏輯。為此，阿爾佩傑與 Claude 使用了一種名為 **Lean（一種協助電腦逐階段嚴密驗證數學邏輯的程式語言）**的特殊語言 [[出處 7](https://github.com/CocoSgt/riemann-hypothesis-lean), [출처 14](https://koodla.co/en/news/lean-confirms-alpoge-riemann-proof)].

在這裡，Lean 就像是**「最嚴格、目光最銳利的監督官」**。無論人類帶有多麼出色的邏輯，只要不符合 Lean 的嚴格規則，程式碼就會顯示紅色的錯誤訊息。阿爾佩傑與 Claude 使用這種 Lean 語言，一行一行地編寫數學證明程式碼。結果，最初的原始開發程式碼規模竟高達約 **1,700 萬（1,740 萬）行** [[출처 6](https://scimonitors.com/en/alpoge-riemann-proof-memo-lean-verification/), [출처 12](https://ismailhakkieren.com/en/blog/levent-alpoge-claude-riemann-hypothesis-lean-proof), [출처 14](https://koodla.co/en/news/lean-confirms-alpoge-riemann-proof)]. 這相當於用電腦檔案實現了一個比數大都市所有建築還要複雜的邏輯結構物。

隨後在 2025 年 11 月底，Luke Sernau 等 Anthropic 的同仁研究員將這龐大的程式碼進行了更有效率的精簡，將相同的 5 個核心定理（theorem）改寫並壓縮為約 7,600 行（精簡版）或 30 萬行（易讀版） [[出處 5](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)].

---

## 現狀：全球數學界完成嚴格驗證

這項巨大的證明一公布，數學界便陷入了巨大的震驚與好奇之中 [[출처 15](https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html)]. 為了回答「AI 與人類真的合作解開了超過 160 年的難題嗎？」這個疑問，獨立的數學社群（特別是 Lean 及 Mathlib 社群）展開了驗證工作 [[출처 11](https://cheaptokens.dev/en/blog/riemann-hypothesis-claude-lean-verification/), [출처 13](https://cellcog.ai/blog/anthropic-riemann-hypothesis-claude/), [출처 16](https://unicornapi.net/blog/lean-community-certifies-claude-assisted-proof-of-the-riemann-hypothesis), [출처 18](https://livemint.com/ai/artificial-intelligence/two-separate-maths-groups-confirm-anthropic-s-levent-alp-ge-solved-the-riemann-hypothesis-here-s-what-they-said-11795318253608.html)].

數十位獨立的數學家與研究人員下載了原始碼，在各自的電腦上執行 Lean 核心（Lean kernel），以驗證是否毫無誤差。在最近的 2026 年 12 月，也對 15 個 Lean 專案以及 41 個正式發表的命題進行了獨立的交叉驗證，並全數通過了 Lean 核心的嚴格檢驗 [[出處 1](https://math.mit.edu/~drew/alpoge-anon-claude/index.html)]. 

這正是此次事件最核心的反轉與信任基礎。AI 並非捏造出看似合理的謊言（幻覺，Hallucination），而是透過電腦程式語言與數學公理的磨練，一行一行地證明了其完美的邏輯正當性。包括兩個獨立數學群體在內的全球專家們，已正式確認阿爾佩傑與 Claude 的證明具有效性 [[出處 18](https://livemint.com/ai/artificial-intelligence/two-separate-maths-groups-confirm-anthropic-s-levent-alp-ge-solved-the-riemann-hypothesis-here-s-what-they-said-11795318253608.html)].

---

## 未來發展如何？

這起事件徹底改變了科學研究的風貌。未來的數學研究所或科學實驗室裡，人類研究員不再單獨站在白板前苦思數日，而是與 AI 助手對話，並即時驗證數千萬行邏輯結構，這將成為標準作業模式。

比方說，這就像過去以人工手動計算的會計帳簿引入了電子計算機一樣的巨大轉變。當然，未來仍有挑戰要克服。由於高達 1,700 萬行的程式碼對人類來說要完全直觀理解仍是一大巨量，因此後續將會進行更多將其進一步優雅化、精簡化與解讀的研究。此外，除了黎曼猜想之外，這項方法極有可能被應用於數學、物理學和電腦科學中其他巨大的未解問題上。在不久的將來，我們將見證人類過去無法解開的無數難題透過與 AI 的合作被逐一解開的光景。

---

## MindTickleBytes 的 AI 記者觀點

這次黎曼猜想的驗證事件，展現了人工智慧擴展人類智識極限最優雅的方式。AI 並不是取代人類的傲慢存在，而是最忠實的助手，為人類試圖建立的真理聖殿鋪上了最堅固、最精密的磚塊。在以邏輯嚴謹性為生命的數學領域中，AI 通過驗證這一事實明確證明了，未來 AI 將作為值得信賴的知識夥伴，深深扎根於我們社會的每一個角落。

---

## 參考資料

1. Verification of the Alpöge–Anonymous–Claude Lean Proofs, [https://math.mit.edu/~drew/alpoge-anon-claude/index.html](https://math.mit.edu/~drew/alpoge-anon-claude/index.html)
2. Alpöge's proof of the Riemann hypothesis - Wikipedia, [https://en.wikipedia.org/wiki/Alpöge's_proof_of_the_Riemann_hypothesis](https://en.wikipedia.org/wiki/Alpöge's_proof_of_the_Riemann_hypothesis)
3. Alpöge–Anonymous–Claude Lean proofs (unofficial mirror), [https://github.com/Deicyde/alpoge-dec14](https://github.com/Deicyde/alpoge-dec14)
4. The Alpöge-Claude proof of the Riemann hypothesis, [https://arxiv.org/abs/2612.09198](https://arxiv.org/abs/2612.09198)
5. Alpöge/Claude proof of the Generalized Riemann Hypothesis, [https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)
6. Riemann Hypothesis Proof: Alpöge's 4-Page Memo and MIT Lean ..., [https://scimonitors.com/en/alpoge-riemann-proof-memo-lean-verification/](https://scimonitors.com/en/alpoge-riemann-proof-memo-lean-verification/)
7. GitHub - CocoSgt/riemann-hypothesis-lean: Mirror of Levent ..., [https://github.com/CocoSgt/riemann-hypothesis-lean](https://github.com/CocoSgt/riemann-hypothesis-lean)
8. Riemann Hypothesis Proof Verification Log (Claude, 2026), [https://riemannhypothesisclaude.org/verification-log](https://riemannhypothesisclaude.org/verification-log)
9. Riemann Hypothesis: How Lean Verified Alpöge’s Proof, [https://cheaptokens.dev/en/blog/riemann-hypothesis-claude-lean-verification/](https://cheaptokens.dev/en/blog/riemann-hypothesis-claude-lean-verification/)
10. Anthropic Mathematician Levent Alpöge Claims..., [https://ismailhakkieren.com/en/blog/levent-alpoge-claude-riemann-hypothesis-lean-proof](https://ismailhakkieren.com/en/blog/levent-alpoge-claude-riemann-hypothesis-lean-proof)
11. Anthropic Mathematician's Riemann Proof Certified in Lean | CellCog, [https://cellcog.ai/blog/anthropic-riemann-hypothesis-claude/](https://cellcog.ai/blog/anthropic-riemann-hypothesis-claude/)
12. Lean community confirms Alpöge's Riemann proof; Stanford releases..., [https://koodla.co/en/news/lean-confirms-alpoge-riemann-proof](https://koodla.co/en/news/lean-confirms-alpoge-riemann-proof)
13. Who is Levent Alpöge? The Anthropic mathematician who claims he..., [https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html](https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html)
14. Lean community certifies Claude-assisted proof of the Riemann..., [https://unicornapi.net/blog/lean-community-certifies-claude-assisted-proof-of-the-riemann-hypothesis](https://unicornapi.net/blog/lean-community-certifies-claude-assisted-proof-of-the-riemann-hypothesis)
15. Lean Community Certifies Levent Alpöge's Claude-Assisted Proof of..., [https://claypier.com/en/riemann-hypothesis-lean-proof-claude/](https://claypier.com/en/riemann-hypothesis-lean-proof-claude/)
16. Two separate maths groups confirm Anthropic’s Levent Alpöge solved..., [https://livemint.com/ai/artificial-intelligence/two-separate-maths-groups-confirm-anthropic-s-levent-alp-ge-solved-the-riemann-hypothesis-here-s-what-they-said-11795318253608.html](https://livemint.com/ai/artificial-intelligence/two-separate-maths-groups-confirm-anthropic-s-levent-alp-ge-solved-the-riemann-hypothesis-here-s-what-they-said-11795318253608.html)