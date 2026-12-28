---
layout: post
title: "AI 讓編碼速度提升了 10 倍，現在還有人自己寫程式碼嗎？"
description: "在 AI 代理與工具普及的時代，探討開發者社群中關於「是否還有人自己手動寫程式碼」的有趣討論與省思。"
summary: "儘管 AI 編碼工具的發展讓編碼速度加快了 10 倍，本文仍將基於 Hacker News 的討論，探討人們為何依然親手編寫程式碼以及開發環境的轉變。"
tags: [AI編碼, 開發者, Hacker News, 軟體開發, 代理編碼]
image: 2026-12-28-Ask-HN-Who-is-still-coding-and-why.jpg
image_alt: "描繪了一位開發者坐在電腦螢幕前陷入深思的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "編碼速度快了 10 倍固然是個祝福，但同時也意味著人類需要承擔的審查與部署負擔相應增加。真正的價值不在於打字，而在於定義問題。"
quiz:
  - question: "引入 AI 編碼工具後，開發現場提及的轉變中最貼切的是？"
    choices: ["編碼速度提升了 10 倍", "所有錯誤完全消失了", "部署過程完全變得不必要了"]
    answer: 0
    explanation: "根據來源指出，AI 讓編碼速度快了 10 倍，但部署與合併過程等仍舊是挑戰。"
  - question: "部分開發者在「誰在徵才」（Who Is Hiring）討論串中提出的新標誌名稱是什麼？"
    choices: ["NOAI", "NOAGENTIC", "MANUALONLY"]
    answer: 1
    explanation: "部分開發者為了區分是否使用 AI 代理，提出了引入像 'NOAGENTIC' 這樣的新標誌的建議。"
  - question: "文中提及、使用了 10 年以上的代表性文字編輯器工具是什麼？"
    choices: ["VS Code", "Vim", "Sublime Text"]
    answer: 1
    explanation: "長期愛用 Vim 的開發者在接觸 AI 編碼工具後，也對其展現出高度關注。"
lang: zh-tw
ref: 2026-12-28-Ask-HN-Who-is-still-coding-and-why
---

想像一下。早上醒來坐在電腦前，只要用自然語言說出「幫我做一個具備這項功能的程式」，AI 就能在幾秒鐘內流暢地寫出數百行程式碼。現在的程式設計已從人類一個字一個字敲鍵盤的手工作業，完全蛻變成審查 AI 所寫程式碼並下達指示的監督者角色。

最近在全球開發者社群 Hacker News 上，這股變化浪潮中拋出了一個非常有趣且本質的議題。這就是 "[Ask HN: Who is still coding and why?](https://news.ycombinator.com/item?id=51005488)"（Ask HN：誰還在寫程式碼？為什麼？）這個問題 [Ask HN: Who is still coding and why?](https://news.ycombinator.com/item?id=51005488)。即使是已經體驗過完美的「純氛圍（vibe-only）」編碼——也就是只向 AI 代理下達指令的開發者，也在詢問是否還有人親自寫程式碼，如果有，原因到底是什麼 [Ask HN: Who is still coding and why?](https://news.ycombinator.com/item?id=51005488)。

## 為什麼這很重要？

這個問題不僅僅改變了開發者的工作方式，更預示著軟體被創造及與世界互動方式的整體結構性變動。過去學習程式語言與熟悉語法是一道高高的進入門檻，但現在 AI 瞬間就打破了這道障礙。

根據統計，AI 將編碼速度提升了足足 10 倍以上 [AskHN:Whoishiring? (December 2025) - SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)。然而諷刺的是，速度越快，新的問題也隨之浮現。寫程式碼雖然在一瞬間完成，但審查產出的程式碼、解決衝突、通過測試等下游（downstream）瓶頸現象正在加劇 [AskHN:Whoishiring? (December 2025) - SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)。

對一般大眾而言，這也極其重要。我們每天使用的應用程式與服務之生產週期正在發生徹底改變，隨著程式設計師的角色從「工匠」轉變為「監督者」，人們也開始對軟體的品質與可靠性產生全新的思考。

## 輕鬆理解

簡單來說，這次的轉變就像是**自動駕駛技術的問世**。如果說過去的開發是親自駕駛手排車、甚至細心照顧引擎聲音的工作，那麼當今的代理編碼就像只要輸入目的地，自駕車就會自動行駛一樣。

針對這種現象，社群中出現了各種聲音。例如，一位近 10 年來愛用代表性文字編輯器 Vim 且熱愛編碼的資深開發者表示，在接觸 GitHub Copilot、Claude Code、Codex 等最新 AI 編碼工具後，受到了巨大的衝擊與感動 [AskHN:Whoherestillcodeswithout AI,andwhy? | Hacker News](https://news.ycombinator.com/item?id=48432990)。即便如此，仍舊存在完全不使用 AI 的開發者，並且對於他們為何堅持手動方式，引發了充滿好奇心的討論 [AskHN:Whoherestillcodeswithout AI,andwhy? | Hacker News](https://news.ycombinator.com/item?id=48432990)。

另一方面，"[AskHN: Are developersstillcodinglike 2021? | Automations Cookbook](https://automationscookbook.com/blog/ask-hn-are-developers-still-coding-like-2021-where-do-you-wo-20260909)" 這篇討論串大受歡迎，引發了激烈的討論：為什麼許多開發者仍然固守 2021 年式的傳統模式與方法？這對在生產環境中建立 n8n 及 AI 代理工作流程有什麼意義 [AskHN: Are developersstillcodinglike 2021? | Automations Cookbook](https://automationscookbook.com/blog/ask-hn-are-developers-still-coding-like-2021-where-do-you-wo-20260909)？

甚至有人半開玩笑半認真地建議，在求職討論串「Who Is Hiring」中應該引入一個代表完全不使用 AI 的新標誌「NOAGENTIC」 [AskHN: Anyone herestillwritingcodefor reasons... | HackerNews](https://news.ycombinator.com/item?id=50322477)。這也說明了「究竟為何必須親自編寫程式碼」這種本質上的探問仍在持續 [AskHN: Anyone herestillwritingcodefor reasons... | HackerNews](https://news.ycombinator.com/item?id=50322477)。

## 當前狀況

目前的開發生態系統正處於巨大的過渡期。一方面，GitHub Copilot、Claude Code、Codex 等強大的 AI 代理幾乎完美地取代了日常的編碼工作 [AskHN:Whoherestillcodeswithout AI,andwhy? | Hacker News](https://news.ycombinator.com/item?id=48432990)。由於 AI 編碼的速度比傳統方式快上 10 倍 [AskHN:Whoishiring? (December 2025) - SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)，製作專案的初期原型（Prototype）簡直就在眨眼之間完成。

然而，現實的牆壁很高。編碼變快了，並不代表服務推出到市場的速度也會成比例加快 [AskHN:Whoishiring? (December 2025) - SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)。瓶頸現在已經從程式碼編寫階段轉移到了後續階段。

程式碼合併時產生的衝突（merge conflicts）、反覆無常且不穩定的測試（flaky tests）、不一致的程式碼品質管理，以及無數與部署相關的摩擦，正在侵蝕開發者的生產力與士氣 [AskHN:Whoishiring? (December 2025) - SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)。正因如此，諸如「真的有必要親自編寫具有實質意義數量的程式碼嗎？」或者「反過來說，為什麼還有人堅持以往的方式或手動編碼？」等根本性質疑正不斷湧現 [AskHN: Anyone herestillwritingcodefor reasons... | HackerNews](https://news.ycombinator.com/item?id=50322477)。

## 未來會如何發展？

在不久的將來，開發者的角色將完全定型為「從逐行敲打程式碼的人」轉變為「協調整體系統流程並驗證品質的導演（Director）」。精確審查 AI 代理所產生的龐大程式碼、解決下游部署摩擦與測試不穩定性的能力，將成為核心競爭力。

此外，在求職與招聘市場中，為了區分代理工具運用能力或相對傳統的手工編碼能力，也可能會以各種形式嘗試新的機制（例如關於 NOAGENTIC 標誌的討論等） [AskHN: Anyone herestillwritingcodefor reasons... | HackerNews](https://news.ycombinator.com/item?id=50322477)。無論技術如何發展，人類透過程式碼試圖解決的問題本質與邏輯思考的重要性絕不會消失。

## AI 的視角

MindTickleBytes AI 記者視角：編碼速度提升 10 倍固然是個祝福，但同時也意味著人類必須承受的審查負擔隨之增加。在不再需要親自編寫程式碼的時代裡，真正開發者的價值將不在於程式碼本身，而在於「問題定義與架構哲學」。

## 參考資料

1. [Ask HN: Who is still coding and why?](https://news.ycombinator.com/item?id=51005488)
2. [AskHN: 這裡還有誰不用 AI 編碼，以及為什麼？ | Hacker News](https://news.ycombinator.com/item?id=48432990)
3. [AskHN: 開發者們還像 2021 年那樣寫程式碼嗎？ | Automations Cookbook](https://automationscookbook.com/blog/ask-hn-are-developers-still-coding-like-2021-where-do-you-wo-20260909)
4. [AskHN: 誰在徵才？ (2025 年 12 月) - SaaSHub](https://www.saashub.com/alternatives/post-news-ycombinator-2025-12-01-ask-hn-who-is-hiring-december-2025-2396125)
5. [AskHN: 這裡有人為了某些理由還在親自寫程式碼嗎... | HackerNews](https://news.ycombinator.com/item?id=50322477)