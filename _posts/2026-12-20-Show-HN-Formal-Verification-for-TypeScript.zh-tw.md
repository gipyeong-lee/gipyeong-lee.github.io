---
layout: post
title: "AI 直接證明程式碼？TypeScript 的「形式驗證」時代"
description: "深入探討 TLA-ts 與最新形式驗證趨勢，透過數學上完美驗證 TypeScript 程式碼，大幅減少錯誤。"
summary: "由 Aiden Bai 公開的 TLA-ts 是一項創新工具，可將 TypeScript 程式碼轉換為 TLA+ 並執行模型檢查（Model Checking），無需額外的規格說明檔案即可找出深層錯誤。"
tags: [TypeScript, FormalVerification, TLA-ts, AI, 軟體測試]
image: 2026-12-20-Show-HN-Formal-Verification-for-TypeScript.jpg
image_alt: "在宇宙背景上，數學符號與 TypeScript 程式碼交相輝映的數位插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "超越撰寫測試程式碼的繁瑣，程式碼本身即為完美規格的時代正在開啟。數學證明將如何改變開發者的日常引人關注，特別是與 AI 代理結合時產生的協同效應，具有徹底改變軟體穩定性典範的潛力。"
quiz:
  - question: "TLA-ts 是將哪種語言的程式碼轉換為 TLA+ 模組來執行模型檢查的？"
    choices: ["Python", "TypeScript", "Rust"]
    answer: 1
    explanation: "TLA-ts 將 TypeScript 及 JavaScript 程式碼轉換為 TLA+ 以執行形式驗證。"
  - question: "開發 TLA-ts 的人是誰？"
    choices: ["Aiden Bai", "Linus Torvalds", "Guido van Rossum"]
    answer: 0
    explanation: "由 Aiden Bai 開發並向開源社群公開。"
  - question: "透過形式驗證（Formal Verification）預期可達到的效果被提及的是什麼？"
    choices: ["編譯速度提升 10 倍", "將寫得很好的程式碼錯誤數減少到百分之一", "節省伺服器成本"]
    answer: 1
    explanation: "預期透過形式驗證，即使是已經良好定型與測試的程式碼，也能將錯誤數量大幅減少到百分之一的水平。"
lang: zh-tw
ref: 2026-12-20-Show-HN-Formal-Verification-for-TypeScript
---

想像一下。當您建造一座堅固的高樓大廈時，與其讓人工親自走進去用鐵鎚敲擊牆壁來確認建築是否安全，如果從一開始就能透過嚴格的數學公式與物理定律，完美證明即使發生地震或颱風也絕不倒塌，那會是怎樣的情景？在軟體世界中，也正在發生與此完全相似的革新性變化。我們每天使用的網站與智慧型手機 App 的核心語言 TypeScript（為 JavaScript 增添型別、提升程式穩定性與可預測性的程式語言），正迎來一項能徹底證明所寫程式碼在數學上毫無錯誤的新技術，引發全球開發者的熱烈關注 [資料來源](https://news.ycombinator.com/item?id=50954111)。

## 為什麼這很重要？

軟體開發人員熬夜編寫的程式碼在問世之前，會經過無數次的測試過程。也就是確認當使用者按下按鈕、收發資料或切換畫面時，是否能如預期般運作。然而，無論制定多麼嚴謹的測試計畫並審查程式碼，人類意料之外的漏洞或未曾預料的角落總會冒出致命的錯誤。

特別是在無數使用者同時連線並即時收發資料的複雜大型系統中，要靠人類的大腦掌握並防範所有可能的狀況幾乎是不可能的任務。這就是為什麼在發布前夕看起來完美的程式，會在正式服務上線的同時當機，上演令人捏一把冷汗的狀況。

此時若導入 **形式驗證（Formal Verification，利用數學邏輯嚴格證明電腦程式是否滿足特定條件的技術）** 技術，情況將徹底改變。業界專家預期，透過形式驗證，即使是已經良好編寫與測試的程式碼，也能將潛在錯誤數量大幅減少到百分之一的水平 [資料來源](https://formal.land/docs/verification/typescript)。換句話說，在開發者發布服務後、使用者發現並回報錯誤之前，電腦會先用數學盾牌擋下所有可能的情況，並事先警告：「這裡有一個結構上的漏洞。」

## 輕鬆理解：程式碼即為完美的數學證明書

打個比方，以往的測試方式就像是「當新製造的汽車以時速 60 公里行駛並撞擊牆壁時，實驗安全帶是否能承受的過程」。相對地，形式驗證則接近「透過求解完美的數學方程式，從原理上證明這輛汽車在宇宙中遭受任何巨大衝擊也絕不會損壞的過程」。

然而長期以來，這種形式驗證存在著非常高且堅固的進入門檻。那就是為了在數學上驗證電腦程式碼，開發人員必須另外編寫單獨且複雜困難的規格說明檔（System specification，定義系統運作規則與狀態變化的獨立文件）[資料來源](https://news.ycombinator.com/item?id=50954111)。程式碼每改動一行，規格說明檔也必須一一修改，這個過程繁瑣且嚴苛，要在實際忙碌的實務專案中應用簡直難如登天。隨著時間推移，實際程式碼與規格說明書走向不同道路的「同步偏移（Drift）」問題也讓開發人員感到疲憊 [資料來源](https://news.ycombinator.com/item?id=50954111)。

為了常年解決這道難題，天才開源開發者 Aiden Bai 向世界推出了名為 **TLA-ts** 的驚人工具 [資料來源](https://news.ycombinator.com/item?id=50954111)。TLA-ts 會自行讀取我們平常編寫的 TypeScript 程式碼，並自動將其轉換為 TLA+（Temporal Logic of Actions，以邏輯描述系統隨時間變化的狀態之數學語言，在系統驗證領域中聞名）程式碼 [資料來源](https://news.ycombinator.com/item?id=50954111)。

簡單比喻的話，TLA-ts 就像是一位非常聰明的首席翻譯官，接收我們用熟悉的日常語言（TypeScript）所寫的建築設計圖，並即席翻譯成電腦能毫無誤差理解的嚴格數學筆記（TLA+）。現在，開發人員無需從頭開始編寫複雜的數學規格，只需像平時一樣編寫程式碼即可。

在 TLA-ts 內部，以下非常有趣的規則流暢地運作著：
- 程式碼中以 `let` 關鍵字宣告的變數會成為系統可能擁有的 **狀態（State）** [資料來源](https://news.ycombinator.com/item?id=50954111)。
- 改變這些狀態的匯出函數（Exported function）會成為系統的 **行為（Action）** [資料來源](https://news.ycombinator.com/item?id=50954111)。
- 用於判斷程式真偽的函數會成為系統無論如何都必須遵守的 **不變量（Invariant）** [資料來源](https://news.ycombinator.com/item?id=50954111)。

例如，在管理網路商城購物車數量的程式碼中，若將「庫存數量絕不能低於 0 個」的規則指定為不變量，TLA-ts 會在電腦中模擬數萬次使用者同時湧入等所有可能的行為順序，隨後追蹤是否會發生庫存變為負數的特殊情況，並向開發人員報告其確切路徑 [資料來源](https://news.ycombinator.com/item?id=50954111)。

## 現況：在開源生態系統中抓出超過 1,000 個隱藏錯誤

目前在 TypeScript 開發生態系統中，為了將形式驗證技術從部分實驗室或特殊產業推廣至一般網頁開發領域，各種嘗試正耀眼地展開。Aiden Bai 開發的 TLA-ts 在內部將 TLC 與 TLAPM（TLA+ 模型驗證與證明工具）以 TypeScript 1:1 重新實現，並最佳化至執行速度比傳統驗證方式快上足足兩倍 [資料來源](https://www.tla-ts.com/)。Aiden Bai 實際將此工具應用於多個開源專案中，取得了令人矚目的成果，找出了人類肉眼難以發現的超過 1,000 個隱藏錯誤 [資料來源](https://x.com/aidenybai/status/2133966772025901418)。

不僅如此。包括將 TypeScript 程式碼翻譯成法國強大數學校正系統 Rocq 以追求極限安全性的 FormalLand `coq-of-ts` 專案在內 [資料來源](https://formal.land/docs/verification/typescript)，還有利用 Z3（自動定理證明器）引擎針對給定所有輸入條件證明程式碼完美性的 `theoremts` 等，世界各地的研究人員與開發者正積極研究這些富有創意且強大的方法 [資料來源](https://www.jsdelivr.com/package/npm/theoremts)。

當然，這並不代表沒有挑戰。TypeScript 的型別系統在天性上比起完美的純數學嚴格性，更重視開發的便利性與實用性，因此本身確實存在著若干寬鬆之處 [資料來源](https://dbggr.dev/articles/formal-verification-typescript/)。此外，這些最先進的形式驗證工具目前仍停留在技術預覽階段，或對於一般開發人員而言仍具有較高的學習門檻，這也是不爭的事實 [資料來源](https://dbggr.dev/articles/formal-verification-typescript/)。

## 未來會如何發展？

儘管如此，專家們一致認為，未來的軟體開發環境將透過 AI 代理與這些形式驗證工具的緊密結合，演進到完全嶄新的次元。

想像一下。在不遠的將來，開發人員可以在專案工作區中部署 AI 代理，並輕鬆請求：「請在數學上完美驗證我的程式碼在並行處理過程中是否存在陷入死結（Deadlock）的風險。」屆時，AI 將在背景熟練地運用 TLA-ts 等工具對程式碼進行深度的數學分析，並向人類親切回報問題發生的確切原因與重現錯誤的路徑，這種夢幻的工作流程將成為日常 [資料來源](https://news.ycombinator.com/item?id=50954111)。

「程式碼本身即為完美規格的世界（Code == Spec）」[資料來源](https://news.ycombinator.com/item?id=50954111)。擺脫人類費心費力逐一建立並同步無數文件的繁瑣工作，我們所編寫乾淨程式碼即為動搖不得之數學真理的未來，正大步向我們走來。

---

## MindTickleBytes AI 記者視角
長期以來，形式驗證被視為學術界實驗室或航空、太空、核能等直接關係到人身安全、需要極端安全性的特異領域之專利。然而，隨著像 TLA-ts 這樣試圖與我們每天使用的日常程式語言自然結合的嘗試日益增加，一條能夠在一般網路服務與軟體開發中兼顧數學嚴謹性的穩固道路正在打開。令人拭目以待的是，未來朝著無 Bug 世界邁進的開發生態系統之大膽挑戰將延續到何種程度，又將如何讓我們的日常更加安全。

## 參考資料
1. [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111)
2. [TypeScript verification | Formal Land](https://formal.land/docs/verification/typescript)
3. [theoremts CDN by jsDelivr](https://www.jsdelivr.com/package/npm/theoremts)
4. [Aiden Bai on X](https://x.com/aidenybai/status/2133966772025901418)
5. [TLA-ts](https://www.tla-ts.com/)
6. [Formal verification in TypeScript: what you can prove in 2026](https://dbggr.dev/articles/formal-verification-typescript/)