---
layout: post
title: "Claude Code 竟然在燒你的 Token 寫 Bug 報告？—— Token 成本與自動化的明暗"
description: "帶領非專業人士輕鬆深入了解 Claude Code 的最新自動 Bug 報告功能與 Token 消耗爭議。"
summary: "探討 Claude Code 在發生錯誤時自動編寫 Bug 報告的功能，以及 Token 消耗與快取 Bug 問題對使用者帶來的意義。"
tags: [Claude, AI Token, 開發工具, 人工智慧, 科技議題]
image: 2026-12-07-Claude-now-burns-your-own-tokens-preparing-bug-reports-for-Anthropic.jpg
image_alt: "在電腦螢幕前檢視 AI 編碼工具 Token 使用量的開發者"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "便利的自動化功能終究是靠身為使用者資產的 Token 來運作，因此透明的成本管理與明確的控制權，正成為 AI 時代的核心 UX。"
quiz:
  - question: "自 Claude Code v2.1.238 版本起導入的自動 Bug 報告功能，最重要的安全機制是什麼？"
    choices: ["在使用者未批准的情況下立即傳輸至 Anthropic 伺服器", "任何資料在傳送至外部之前，必須經過使用者的明確批准", "編寫 Bug 報告時完全不消耗 Token"]
    answer: 1
    explanation: "Claude Code 在發生錯誤時會自動起草 Bug 報告，但在使用者明確批准之前，任何資料都不會離開使用者的裝置。"
  - question: "根據 Anthropic 的官方文件，快取輸入 Token（cached input tokens）的價格大約是新鮮輸入 Token（fresh input tokens）價格的多少？"
    choices: ["約 10%", "約 50%", "相同價格"]
    answer: 0
    explanation: "根據 Anthropic 文件，快取輸入 Token 的價格約為新鮮輸入 Token 價格的 10%。"
  - question: "Anthropic 將人工智慧（AI）作為其研發（R&D）工作主要動力的比例已經增加到多少？"
    choices: ["5%", "26%", "80%"]
    answer: 1
    explanation: "Anthropic 表示，AI 已經主導了其 26% 的研發工作。"
lang: zh-tw
ref: 2026-12-07-Claude-now-burns-your-own-tokens-preparing-bug-reports-for-Anthropic
---

想像一下，早晨醒來打開電腦，發現平常用的 AI 編碼工具自己默默在那裡思考、處理各種事情，把帳戶裡寶貴的 Token（與 AI 對話時使用的數位燃料）燒得精光。「如果我根本沒下達指令，資源卻被消耗了？」這絕對會讓人感到錯愕不已。最近在 AI 業界，正是圍繞著這項 Token 消耗與自動化功能展開了一場引人入勝且厚重的論爭 [出處 1, 9]。 

開發 AI 服務 Claude 的 Anthropic 是一家強調 AI 安全性與信賴度的研究導向企業 [出處 4, 16]。從免費方案到 Pro、Max、Ultra、Team、Enterprise，提供各種訂閱方案，全球無數使用者正將其應用於工作與開發中 [出處 2, 16]。然而，最近在 AI 自行演化並執行任務的過程中，使用者預料之外的費用支出與系統運作方式也成為了輿論焦點。

---

## 這為什麼重要？

我們所使用的 AI 服務並非免費且無限供應的魔法之井。使用者輸入的每一個字、AI 回答的每一句話，都會換算成「Token」單位來計費或扣除配額。 

如果 AI 工具以診斷錯誤為名，在未徵得使用者同意或明確知情的情況下，在背景過度消耗 Token，這將直接衝擊使用者的荷包。特別是在開發者使用的 AI 編碼工具 Claude Code 這類程式中，這種 Token 的消耗往往在瞬間發生，因此這成為一個敏感的議題 [出處 1, 9, 12]。技術變得聰明來協助我們固然值得歡迎，但在這個過程中，「誰來承擔費用，我的資料與資源是否安全」始終與我們的生活息息相關。

---

## 輕鬆理解：AI 的「自主診斷」與「Token 熔爐」

簡單來說，這次的爭議可以比喻為**「過度熱心的智慧助理」**。 

想像一下，你讓助理幫忙撰寫文件，結果文件裡一出現小錯字或小錯誤，助理就自作主張四處打電話、複印幾十張資料，然後興沖沖地拿著報告說：「老闆，問題分析報告初稿做好了！」站在助理的立場，這是為了幫主人忙的貼心舉動，但那些複印費和電話費卻會原封不動地記在你的帳單上。

在 Claude Code 最新版本（v2.1.238 及以上）中，導入了一項功能：當程式出現問題時，AI 會自行診斷狀況並起草 Bug 報告 [出處 10]。當開發者遇到不明原因的錯誤時，這項功能可以成為強力的幫手。然而，在此過程中，Token 的消耗量遠超預期；部分人士更通報指出，快取系統的 Bug 導致 Token 瞬間蒸發（也就是所謂的「Token 熔爐」現象），因而引發了爭議 [出處 9, 12]。

所幸 Anthropic 在這項自動 Bug 報告功能中設置了重要的安全防線：**無論 AI 多麼努力地撰寫報告初稿，在使用者明確批准之前，任何資料都不會外洩至外部（Anthropic 伺服器）** [出處 10]。也就是說，雖然會消耗一些費用，但隱私與資安防線依然築得牢固。

---

## 現狀：追求安全的 AI，以及效率爭議

目前 Anthropic 基於「憲法式人工智慧（Constitutional AI）」的獨特哲學，旨在打造安全、精確且值得信賴的 AI [出處 16]。事實上，Anthropic 透露，他們正積極將 AI 本身作為研發（R&D）工作的核心動力，其比例已從過去的不到 1% 激增至最近的 26% [出處 8]。也就是說，在公司內部，由 AI 製造與研究 AI 的時代已經來臨。

然而，在這種急劇的自動化與複雜系統結構中，使用者之間也開始質疑是否會產生意料之外的副作用。由於基礎設施問題或快取 Bug 等原因，導致消耗的 Token 遠超平常的現象（例如在快取輸入 Token 與新鮮輸入 Token 之間的價格與處理結構中所發生的狀況），透過社群與 GitHub Issue 等管道被廣泛分享 [出處 9, 12, 15]。部分使用者甚至吐露了 AI 似乎故障或失控的體驗，對此，Anthropic 透過提升系統穩定性、公開故障檢討報告（postmortem）等方式積極應對 [出處 5, 15, 19]。

---

## 未來走向如何？

隨著人工智慧超越單純的對話機器人（Chatbot），進化為能在電腦內部直接修改程式碼、診斷 Bug 甚至自動編寫報告的「Agent（代理）」形式，未來的核心議題將會是**「可預測的掌控力」**。

使用者在乎 AI 有多萬能的同時，也同樣重視**「能否在不浪費半點 Token 的情況下進行精確控制」**。未來，開發商在提供自動化便利性的同時，也必須將背景消耗的資源透明化視覺化，並提供讓使用者隨時能開關的精細開關。正如 Claude Code 雖然會自動起草 Bug 報告，但資料傳輸仍交由使用者審核一樣 [出處 10]，在成本與資源消耗方面，以使用者主權為核心的設計預計將成為標準。

---

## MindTickleBytes AI 記者視角

> 便利的自動化功能終究是靠身為使用者資產的 Token 來運作，因此透明的成本管理與明確的控制權，正成為 AI 時代的核心 UX。無論技術多麼聰明，都不能忘記錢包的主人是誰。

---

## 參考資料

1. [Claude now burns your own tokens preparing bug reports for Anthropic](https://twitter.com/game00dev/status/2129709935953076495)
2. [Plans & pricing | ClaudebyAnthropic](https://claude.com/pricing)
3. [Home \Anthropic](https://www.anthropic.com/)
4. [Claude users claim the AI chatbot is sabotaging their work | Mashable](https://mashable.com/tech/claude-users-claim-ai-chatbot-sabotaging-their-work-anthropic-denies)
5. [ClaudeCode Max: аккаунт заблокирован после... | LaoZhang AI Blog](https://blog.laozhang.ai/ru/posts/claude-code-max-recharge-account-banned)
6. [Anthropic says Claude now leads a quarter of its own... - BD WEB TEK](https://bdwebtek.com/news/anthropic-claude-ai-research-automation-share/)
7. [Anthropic's Caching Bug Turned Claude Code Into a Token Furnace — Here's What Actually Happened](https://dev.to/gabrielanhaia/anthropics-caching-bug-turned-claude-code-into-a-token-furnace-heres-what-actually-happened-4a1o)
8. [Claude Code Now Drafts Your Bug Reports — Here's What It Sends](https://www.explainx.ai/blog/claude-code-drafts-bug-reports-feedback-august-2026)
9. [[BUG] Burning through more tokens, while doing nothing ...](https://github.com/anthropics/claude-code/issues/74803)
10. [Does Claude get desperate when it’s running out of tokens?](https://wonderingaboutai.substack.com/p/does-claude-get-desperate-when-its)
11. [A postmortem of three recent issues \ Anthropic](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues)
12. [Claude by Anthropic | The AI for problem solvers](https://claude.com/)
13. [Anthropic Trust Center: Brave Search added as a subprocessor](https://simonwillison.net/2025/Mar/21/anthropic-use-brave/)
14. ["Skynet With A Press Office": Backlash Erupts After Anthropic Halts...](https://www.zerohedge.com/ai/singularity-watch-anthropic-halts-next-model-until-january-wants-everyone-leashed-ai-builds)
15. [Anthropic Responds to Claims That Claude Sabotages ML Research](https://www.gptunnel.ru/en/blog/anthropic-claude-sabotage-response)