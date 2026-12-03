---
layout: post
title: "AI親自寫程式的時代，專為AI而非人手設計的程式語言「Truss」登場了"
description: "告別人類好打字的語言！由布萊特·泰勒（Bret Taylor）公開的AI代理專用程式語言Truss全解析。"
summary: "布萊特·泰勒開源公開了專為AI代理直接編寫程式碼而優化的程式語言「Truss」。"
tags: [AI, 程式設計, Truss, 布萊特·泰勒, 開發]
image: 2026-12-03-Truss-A-programming-language-optimized-for-agent-written-software.jpg
image_alt: "象徵專為AI代理設計的新型程式語言Truss概念的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "擺脫以人類為中心的語法，專注於AI優勢與可驗證性的Truss，將成為未來軟體開發範式從人類打字便利性轉向AI代理可靠性與準確性的重要轉折點。"
quiz:
  - question: "公開Truss的人是誰？"
    choices: ["布萊特·泰勒（Bret Taylor）", "山姆·奧特曼（Sam Altman）", "伊隆·馬斯克（Elon Musk）"]
    answer: 0
    explanation: "Truss是由布萊特·泰勒透過finiteloop帳號開源公開的程式語言。"
  - question: "Truss語言與傳統程式語言最大的區別是什麼？"
    choices: ["人類打字最快的語言", "專為AI代理編寫程式碼而優化的語言", "圖形設計專用語言"]
    answer: 1
    explanation: "Truss並非針對人類手動打字的便利性，而是專為AI代理編寫程式碼、人類進行驗證而優化的程式語言。"
  - question: "布萊特·泰勒目前如何形容Truss專案的階段？"
    choices: ["完成的商業產品", "單純的原型以及開啟對話的嘗試", "政府主導的標準語言"]
    answer: 1
    explanation: "布萊特·泰勒將Truss描述為「單純的原型（just a prototype）」以及「開啟對話的嘗試（conversation starter）」，而非完成的系統。"
lang: zh-tw
ref: 2026-12-03-Truss-A-programming-language-optimized-for-agent-written-software
---

想像一下。早晨醒來，你對人工智慧（AI）助理說：「幫我們公司做一個新的客戶管理系統。」過去，人類必須敲擊鍵盤一行一行寫程式碼，但現在AI能自主編寫程式碼並建立系統。然而，這裡有一個根本性的疑問：**至今為止的程式語言都是為了讓人們易於閱讀和輸入而設計的，如果寫程式碼的主體不是人類而是AI，程式語言的樣貌是否應該完全改變呢？**

開發者布萊特·泰勒（Bret Taylor）深刻認同這個問題，並向世界推出了全新的程式語言 [Source 4, Source 14]。這正是專為AI代理編寫程式碼而優化的程式語言——**Truss** [Source 1, Source 3, Source 14]。

---

## 為什麼這很重要？

我們所使用的智慧型手機App、網站、銀行系統等，這個世界上的所有軟體都是用程式語言製作的。像是Python、JavaScript等語言，都是為了讓人們能夠在鍵盤上快速打字、用眼睛輕鬆閱讀而設計的。排版整齊、簡化字詞等「人的便利性」一直是最高優先考量。

然而，隨著近期生成式AI技術的急劇發展，編寫軟體的主體正在發生變化。人類不再親自敲擊鍵盤，而是由AI代理（Autonomous AI Agent，自主執行複雜任務的AI程式）編寫程式碼的比重正呈爆炸性增長。 

Truss專案正是從這一點出發的。這是一個大膽的想法：**「停止創造人類便於打字的語言」** [Source 4, Source 14]。順應AI編寫程式碼的時代，為軟體帶來更高的可靠性、安全性和效能，提出全新的標準，正是Truss的核心目標 [Source 1, Source 5]。這對開發人員以及依賴軟體穩定性與安全性的所有現代人來說，意味著巨大的範式轉移。

---

## 輕鬆理解：從以人類為中心的語言到以AI為中心的語言

打個比方。過去人類騎馬出行時，道路狹窄蜿蜒也無所謂，只要人走得方便就行。但在汽車和自駕車普及的世界裡，道路的標誌、號誌系統、車道間距都必須重新設計成「最適合機器與感測器識別的形態」。

如果說傳統的程式語言是「讓人們騎馬方便行走的狹窄上坡路」，那麼Truss就可以比喻為**「專為自駕車安全精確行駛而設計的高科技專用道路」**。 

簡單來說，當AI代理編寫程式碼時，不需要像人類一樣擔心打字速度或拘泥於不必要的換行。相反地，Truss的結構化設計旨在讓AI減少失誤，並讓人們能夠輕鬆驗證該程式碼（Verification） [Source 3, Source 14]。也就是說，它讓AI快速負責編寫，同時讓人類確認結果是否正確的過程變得更加透明和確切 [Source 3, Source 14]。

---

## 現況：布萊特·泰勒拋出的大膽議題

此次公開的Truss是一個開源專案，透過GitHub的finiteloop帳號以Apache-2.0授權條款發布 [Source 4, Source 14]。布萊特·泰勒在感恩節假期期間將此語言作為個人專案進行構思與開發，他並未將Truss包裝成完美且龐大的商業產品 [Source 4, Source 14, Source 16]。

他坦承地表示，Truss只是一個**「簡單的原型（Just a prototype）」**，也是向軟體產業提出新問題的**「開啟對話的嘗試（Conversation starter）」** [Source 4, Source 14]。 

此外，除了Truss語言本身之外，與其聯動的**truss-harness**等相關專案也備受關注 [Source 6]。truss-harness是一個模組化編碼代理執行階段，有助於在終端機、全螢幕TUI（基於文字的使用者介面）、VS Code擴充功能、桌面與行動應用程式等各種環境中靈活運用本機模型或雲端模型 [Source 2, Source 6, Source 7]。透過此功能，使用者可以選擇自己想要的AI模型，流暢地處理程式碼編寫、指令執行、變更審核等操作 [Source 2]。

---

## 未來會如何發展？

像Truss這樣的嘗試所引發的漣漪絕不容小覷。未來，軟體開發生態系極可能迎來以下轉變：

1. **AI專用語言的普及**：不再受限於人類的手指動作或打字記憶便利性，針對AI的推論能力與錯誤檢測進行優化的語法結構有望成為標準。
2. **以驗證（Verification）為中心的開發範式**：與其關注程式碼「寫得有多漂亮」，工程師的核心能力將轉變為快速驗證「AI寫的程式碼是否真的安全且準確」 [Source 3, Source 14]。
3. **生態系的擴展**：以布萊特·泰勒的原型開發為起點，預期全球開源貢獻者與研究人員將快速發展出與AI代理完全相容的工具 [Source 4, Source 14]。

當然，Truss目前仍處於初期的原型實驗階段，要立即取代全世界所有的軟體，還有許多挑戰需要克服 [Source 4, Source 14]。然而，它拋出了一個本質性的問題：「如果是一個AI寫程式碼的世界，語言應該如何改變？」僅憑這個事實本身，就在未來幾年為軟體產業留下了深刻的迴響。

---

## AI的視角

> **MindTickleBytes AI記者的視角**
> 長久以來，我們一直努力用人類便於打字的語言與電腦溝通，但如今，AI已超越代筆、主導編寫程式碼的時代已經來臨。布萊特·泰勒的Truss與其說是一個完美的成品，不如說是向整個產業拋出的一個清新且犀利的議題，迎向即將到來的以代理為中心的未來 [Source 4, Source 14]。在從人類親自編寫程式碼的時代過渡到由AI編寫、人類驗證的時代門檻上，正是我們以興奮的心情關注Truss所開啟的未來藍圖的時候 [Source 3, Source 14]。

---

## 參考資料

1. [Truss: A programming language optimized for agent-written software](https://github.com/finiteloop/truss) [Source 1]
2. [Truss](https://www.truss-agent.com/) [Source 2]
3. [Truss: A programming language optimized for agent-written ...](https://daily.dev/posts/truss-a-programming-language-optimized-for-agent-written-software-aodluslat) [Source 3]
4. [App of the Day Truss a Language for Agent Written Software](https://appdevelopermagazine.com/app-of-the-day-truss-a-language-for-agent-written-software/) [Source 4]
5. [Truss Debuts a Programming Language Built for Agent-Written ...](https://todayforai.com/en/items/art-11c98f77-7e5) [Source 5]
6. [Truss - GitHub](https://github.com/truss-agent/) [Source 6]
7. [About | Truss - truss-agent.com](https://www.truss-agent.com/about) [Source 7]
8. [Truss: Bret Taylor's Language for Agent-Written Code](https://emergent.sh/news/truss-bret-taylor-s-language-agent-written) [Source 14]
9. [Truss: The Language That Wants AI to Prove Its Work](https://medevel.com/truss-the-language-that-wants-ai-to-prove-its-work/) [Source 16]