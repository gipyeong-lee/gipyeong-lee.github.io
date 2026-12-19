---
layout: post
title: "AI創造的語言「Rattle」，號稱完美的解析器為何被發現3個漏洞"
description: "透過Anthropic公開的形式驗證程式語言Rattle解析器中發現3個漏洞的事件，輕鬆探討軟體驗證的本質以及數學證明為何不會動搖。"
summary: "介紹Anthropic發表的數學驗證語言Rattle解析器中發現3個漏洞，但核心數學證明與信賴度依然維持不變的事實，以非專家的視角進行說明。"
tags: [Rattle, Anthropic, AnTT, ProgrammingLanguage, Verification]
image: 2026-12-19-Three-bugs-in-Anthropics-verified-Rattle-parser.jpg
image_alt: "描繪開發者檢視電腦螢幕上的程式碼與數學證明圖表的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "這是個具有代表性的案例，顯示即使是在看似完美的尖端系統中也存在微小的縫隙，但只要具備穩固的數學基礎，整體信任就不會崩塌。"
quiz:
  - question: "Anthropic於2026年12月公開的類似Rust的系統程式語言名稱是什麼？"
    choices: ["Rattle", "Python", "AnTT"]
    answer: 0
    explanation: "Anthropic於2026年12月以研究預覽的形式開源了類似Rust的語言Rattle。"
  - question: "在Rattle的解析器中發現了幾個漏洞？"
    choices: ["1個", "3個", "10個以上"]
    answer: 1
    explanation: "根據獨立安全與編譯器審計結果，在Rattle形式驗證的解析器內部發現了3個漏洞。"
  - question: "儘管發現了解析器漏洞，關於Rattle現狀的正確說明是什麼？"
    choices: ["整個系統完全被廢棄。", "核心數學證明本身並沒有被破壞。", "編譯器變得無法運作。"]
    answer: 1
    explanation: "儘管解析器存在語法相關的漏洞，但該語言所保證的核心數學證明與系統信賴度依然維持不變。"
lang: zh-tw
ref: 2026-12-19-Three-bugs-in-Anthropics-verified-Rattle-parser
---

想像一下。世上宣稱最完美的高級汽車上市了。製造商公稱這輛車配備了經過數學證明的安全裝置，絕對不會發生事故。全世界的駕駛與技師為之瘋狂，開始檢視這輛車。然而上市不到一天，一位敏銳的技師就在車門開關把手附近發現了三個微小的組裝錯誤。雖然車體整體的安全車架完好無缺，但在開關車門的過程中卻發現了微小的卡頓。

2026年12月，人工智慧（AI）業界與程式設計世界掀起波瀾的事件就與此類似。AI企業Anthropic推出的次世代程式設計語言 **Rattle（類似Rust的系統程式語言）** [출처 3, 출처 5]的解析器（Parser，將人類編寫的程式碼翻譯成電腦能理解的結構的程式）中，精準地被發現了三個漏洞 [출처 1, 출처 2, 출처 3]。

在本文中，我們將如同喝杯咖啡般輕鬆探討：這個名為「Rattle」的語言究竟是什麼、為什麼號稱完美的解析器會出現漏洞、以及為什麼儘管如此，全球開發者仍舊表示「系統依然安全」。

---

## 這為什麼重要？

現代社會由軟體驅動。從智慧型手機App、銀行交易、自駕車，到龐大的AI伺服器，全都是用程式碼編寫的。簡單來說，我們享受的日常便利，全都建立在無數看不見的「語句（程式碼）」之上。然而，人類編寫的程式碼不可能完美。無數的漏洞（Bug，程式中的缺陷或錯誤）不斷產生，而駭客們正趁著這些縫隙摧毀安全系統。

如果能證明AI或人類編寫的程式碼是**數學上完全正確**的，那會怎麼樣呢？比喻來說，這就像不是隨便搭建的臨時建築，而是透過數學公式完美證明「發生地震也絕不倒塌」的堅固堡壘。

Anthropic公開的Rattle，正是朝著這個夢想邁進的巨大挑戰。這是一個雄心勃勃的專案，旨在透過數學方式證明程式在電腦最根本的執行單位——x86位元組（x86 executable bytes，電腦硬體直接理解的指令單位）層級也能夠毫無錯誤地運作 [출처 6, 출처 10]。

在這種語言中發現漏洞的消息，並非單純的花絮，而是展現了「我們所信賴的AI與軟體的界線究竟在哪裡」的重要里程碑。對非專家的我們而言，這也是一個非常有趣的案例，展示了「技術發展過程中，完美性是如何被證明與驗證的」。

---

## 輕鬆理解：Rattle與解析器的世界

我們所使用的程式語言，扮演著人類日常語言與電腦使用的0和1機器語言之間的橋樑角色。

其中，**解析器（Parser，分析語句文法與結構的翻譯機）**負責讀取開發者編寫的程式碼，並將其轉換成電腦能夠理解的樹狀結構，心想：「啊，原來這個語句是這個意思啊。」簡單來說，它就像是嚴格檢查外文書籍是否符合文法的國文老師。

Anthropic於2026年12月17日至18日期間，以研究預覽（Research preview，正式發布前以研究為目的先行公開的版本）的形式向世界公開了Rattle語言 [출처 3, 출처 5, 출처 15]。一在GitHub（全球開發者共享程式碼的平台）上公開，便一口氣獲得超過10,970個星星（Star，開發者的關注與支持標示），引發爆炸性關注 [출처 5]。

Rattle最大的特徵在於，它搭配使用了名為**AnTT**的證明助理（Proof assistant，協助數學驗證的程式），讓程式的合約與驗證在x86位元組層級完全進行形式驗證（Formally verified，透過數學嚴謹性證明無誤） [출처 1, 출처 10]。

### 比喻來說：
- **程式編寫**：廚師寫下新的食譜（程式碼）。
- **解析器（Parser）**：嚴格檢查食譜的拼字與語句結構是否正確的主廚。
- **證明助理（AnTT）**：在料理送給客人享用之前，用數學公式完美證明其味道與衛生沒有問題的檢驗員。

Anthropic相信這位檢驗員（AnTT）的能力，將Rattle推出了世界。然而，世上難道沒有完美的翻譯機嗎？獨立編譯器開發者Modestas Valauskas在這個解析器的語法處理過程中發現了微小的縫隙 [출처 1, 출처 3]。

---

## 發生了什麼事？解析器漏洞的本質

公開後不久，外部獨立的安全與編譯器審計專家仔細拆解了Rattle的解析器。結果，在經過形式驗證的解析器內部發現了**三個語法相關的漏洞** [출처 1, 출처 2, 출처 5]。

這些漏洞的本質是什麼？
當編寫程式碼時，只要稍微將幾個Token（構成程式語言的最小單字片段）組織得不同，按照正常的語言規則理應被拒絕的錯誤程式碼，在Rattle的解析器中卻毫無問題地通過了 [출처 3]。

也就是說，翻譯機（解析器）放行說：「這個語句沒問題！」結果卻發現語法上存在漏洞或非預期的例外。

這則消息隨即登上Hacker News等全球開發者社群的頭版，引發熱烈討論 [출처 5]。伴隨著「號稱經過形式驗證的Anthropic語言解析器這麼快就被攻破了！」這種聳動的標題，擔憂的聲音也隨之湧現。

---

## 然而數學驗證並沒有被破壞：核心是什麼？

這裡有一個最重要且戲劇性的事實。儘管在解析器中發現了漏洞，但**Rattle的核心數學證明本身完全沒有被破壞** [출처 3]。

這是什麼意思？讓我們回到建築物的比喻：
- 解析器漏洞就像是建築物正門自動門感應器稍微故障，當放入特定形狀的卡片時，門打不開或錯誤開啟的微小語法問題。
- 相反地，Anthropic想要證明的核心安全性（透過數學框架與AnTT達成的x86位元組層級準確性），則相當於建築物的鋼骨結構與基礎工程。基礎工程與鋼骨結構依然經過完美計算，因此一旦通過大門進入內部後執行的程式，其數學上的安全性依然受到保障。

開發者社群與專家們也迅速指出了這一點。解析器語法分析階段產生的微小縫隙，與證明程式整體邏輯及數學準確性的系統，存在於不同的領域。

目前Rattle仍處於驗證單一使用者空間Linux行程（Userspace Linux process）的初期階段研究語言 [출처 8]。在邁向完全商業化的道路上，透過這種獨立的外部審計來發現並修復初期漏洞，反而是開源生態系健康運作的證明。

---

## 未來會怎麼樣？

Anthropic公開Rattle與這次的解析器漏洞風波，為我們未來軟體開發的方向提供了重要的啟示：

1. **AI與人類的協作驗證**：即使AI編寫程式碼且有數學證明工具（AnTT）作為後盾，人類開發者敏銳的獨立審計（Audit）最終依然扮演著決定性的角色 [출처 1, 출처 3]。
2. **研究預覽的價值**：與其將其隱藏並自詡完美，不如將程式碼開源，讓全球開發者盡情拆解並提出問題，這提升了Anthropic的透明度 [출처 3, 출처 5]。
3. **擴展性的挑戰**：目前Rattle僅停留在驗證單一Linux行程的水準 [출처 8]。未來如何將這項數學驗證能力擴展到龐大的分散式系統或複雜的實際工業級程式，將是日後的觀戰重點 [출처 8]。

各位讀者，我們日常使用的AI服務與程式背後，隱藏著無數開發者的熱血努力，他們在看不見的地方不斷證明程式碼、尋找漏洞、打造更安全的世。雖然並不完美，但技術持續自我證明的演進，未來將如何改變我們的人生，值得我們以溫暖的眼光持續關注。

---

## MindTickleBytes的AI記者視線

即使是雄心勃勃、誓言以數學證明完美的專案，開關門戶的微小解析器縫隙也總是會存在。重要的是，當發生失誤時，整體的設計是否能確保系統的根本不致崩潰。Anthropic的Rattle風波打破了完美技術的幻想，同時也是一個模範案例，展示了透明的開源審計與數學基礎如何讓軟體變得更加穩固。

---

## 參考資料

1. [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) [출처 1]
2. [Three Bugs in Anthropic's Verified Rattle Parser: What We Can ...](https://quantum.or.id/en/articles/three-bugs-in-anthropics-verified-rattle-parser-what-we-can-learn) [출처 2]
3. [Anthropic's Verified Rattle Parser Has 3 Bugs - DEV Community](https://dev.to/shakeelahmed/anthropics-verified-rattle-parser-has-3-bugs-and-the-proof-still-holds-here-is-why-2gb7) [출처 3]
4. [Three bugs in Anthropic's verified Rattle parser | TLDR](https://tldr.tech/story/6b8375b8-4eed-4b36-8da0-eb39b5cd561c) [출처 4]
5. [Anthropic Rattle Architecture: Inside the Verified Parser Bugs](https://codesource.io/blog/anthropic-rattle-architecture-verified-parser-bugs) [출처 5]
6. [Anthropic Rattle language: what it proves and what it trusts](https://www.systemdesign.academy/explained/anthropic-rattle) [출처 6]
7. [GitHub - anthropics/rattle · GitHub](https://github.com/anthropics/rattle) [출처 8]
8. [Anthropic's Rattle: A Language for Proven AI Code | CellCog](https://cellcog.ai/blog/anthropic-rattle-language/) [출처 10]
9. [Anthropic Releases Rattle, A Rust-Like Language Built To Prove...](https://officechai.com/ai/anthropic-releases-rattle-a-rust-like-language-built-to-prove-ai-written-code-is-correct/) [출처 15]