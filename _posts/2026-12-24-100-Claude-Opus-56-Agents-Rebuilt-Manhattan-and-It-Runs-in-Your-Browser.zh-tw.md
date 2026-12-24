---
layout: post
title: "超過 100 個 AI 代理重建整個曼哈頓：如何在網頁瀏覽器中騎腳踏車"
description: "帶您了解 Anthropic 工程師安莫爾·圖克雷爾 (Anmol Tukrel) 如何透過 100 多個 Claude Opus 5.6 代理協作，將曼哈頓打造成 3D 網頁遊戲的經過與技術意義。"
summary: "超過 100 個 AI 代理協作，在瀏覽器中完美實現了可執行的曼哈頓 3D 腳踏車模擬器。"
tags: [AI, Claude, 3D, Manhattan, MultiAgent, Anthropic]
image: 2026-12-24-100-Claude-Opus-56-Agents-Rebuilt-Manhattan-and-It-Runs-in-Your-Browser.jpg
image_alt: "在電腦畫面的 3D 曼哈頓街道上騎腳踏車的虛擬模擬畫面"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "超越單純聊天機器人的時代，由數百個 AI 組成團隊自主構建實物大小複雜數位空間的代理經濟序幕已經拉開。"
quiz:
- question: 統籌曼哈頓 3D 專案的工程師與所使用的核心 AI 模型是什麼？
  choices: [山姆·奧特曼與 GPT-5, 安莫爾·圖克雷爾與 Claude Opus 5.6, 伊隆·馬斯克與 Grok 3]
  answer: 1
  explanation: Anthropic 工程師安莫爾·圖克雷爾 (Anmol Tukrel) 利用 100 多個 Claude Opus 5.6 代理完成了此專案。
- question: 完成的曼哈頓 3D 模擬器可以在哪裡體驗？
  choices: [專用 VR 設備商店, 網頁瀏覽器 (bikearoundnyc.com), 智慧型手機 App Store]
  answer: 1
  explanation: 完成的專案任何人都可以透過網頁瀏覽器 (bikearoundnyc.com) 連結並騎腳踏車探索。
- question: Claude Opus 5.6 的程式碼能力評估指標 (FrontierCode 2.0) 分數是多少？
  choices: [34.0%, 57.6%, 89.2%]
  answer: 1
  explanation: Claude Opus 5.6 在 FrontierCode 2.0 中記錄了 57.6%，證明了其卓越的程式碼與代理自動化能力。
lang: zh-tw
ref: 2026-12-24-100-Claude-Opus-56-Agents-Rebuilt-Manhattan-and-It-Runs-in-Your-Browser
---

想像一下。早晨醒來打開電腦瀏覽器，不需要繁雜的安裝或程式下載，紐約曼哈頓的街景便展現在眼前。如果在摩天大樓之間的天空中漫遊，再降落地面踩著腳踏車踏板在實際道路上奔馳，您會相信嗎？況且這座巨大的虛擬城市並非由人類一張張親手繪製，而是由 100 多個人工智慧 (AI) 代理自主合作，僅花短短幾天就用程式碼完成了。

2026 年 12 月 21 日，一項驚豔全球 AI 社群與開發者的神奇專案公開了 [出處 9, 出處 11]。由 Anthropic 工程師安莫爾·圖克雷爾 (Anmol Tukrel) 公開的這個專案迅速吸引了全球無數人的目光，並創下了爆炸性的瀏覽量 [出處 2, 出處 9, 出處 11]。超越了單純的文字回答，AI 自行組成團隊建造了整座城市甚至完成了驗證，這起事件顯示出軟體開發與虛擬世界製作的典範正在徹底改變。

---

## 這為什麼重要？

過去我們接觸到的 AI 大多停留在提問時給予回答，或是寫幾行短程式碼的水準。然而，建構大規模且複雜的系統——例如數千棟建築、道路、行道樹、腳踏車租借站等交織運作的虛擬城市，對於人類專家團隊來說也是一項耗時數月的極為艱巨的工作。

如果 AI 在沒有人類具體監督的情況下，能像數百名虛擬同事一樣各自負責並迅速打造出巨大的系統，那會怎麼樣呢？這次的曼哈頓專案證明了 AI 已經超越單純的「助手」，進化為「自主協作勞動力」的強大里程碑。這意味著，過去對非專家而言十分繁複的巨大軟體、遊戲或模擬空間，將迎來只要打開一個瀏覽器視窗就能立即享用的日常服務時代。

這樣的轉變不僅僅是滿足技術好奇心。因為這象徵著超越編寫個別程式碼片段的階段，無數獨立代理有機協作構建宏大架構的「代理群體 (Agent Swarm)」時代已經開啟 [出處 9]。這標誌著由人類指揮整體方向、AI 群體完美分工處理實務工作的新協作模式正式啟動。

---

## 輕鬆理解：100 位建築師與機器人驗證團隊的工作方式

為了理解這個複雜的過程，我們做個簡單的比喻。建造大型公寓大區時，如果一個人包辦畫設計圖、砌磚到水電工程，那將永遠無法完工。但是，如果在現場投入 100 多名專業技術人員會怎麼樣呢？建築師、土木工程師、景觀設計師、電機工程師，甚至是安全檢驗員，各自劃分專業領域，同時有條不紊地行動。

這次專案中應用的 **Claude Opus 5.6 (Anthropic 最新且最智慧的 AI 模型)** 代理，正是那 100 位專家 [出處 2, 出處 9, 出處 13]。

- **分工的魔法**：超過 100 個 AI 代理分析公開的地圖數據，有的代理設定道路位置，有的代理編寫建築物的高低與外觀程式碼，還有其他代理精準配置分佈在紐約各處的 670 多個腳踏車租借站位置 [出處 11]。
- **自我修復的機器人腳踏車**：最有趣的是，AI 們並非寫完程式碼就結束。它們親自編寫了「機器人腳踏車」模擬程式碼，並進行了虛擬腳踏車行駛測試 [出處 11]。行駛中若遇到道路中斷或障礙物，代理們會自行尋找錯誤並修改程式碼 (臭蟲修復)，經歷了一系列自我校正 (Gauntlet Loop) 的過程 [出處 11, 出處 12]。

簡單來說，AI 們彼此對話、交換程式碼，將虛擬的曼哈頓「建造、拆除、再次修改」，打磨成完美的狀態。在此過程中，人類不需要為了修改細節程式碼而熬夜，而是能夠專注於協調整體完成度的總導演角色。

---

## 現狀：走入瀏覽器的曼哈頓

安莫爾·圖克雷爾展示的這個專案目前透過網站 (bikearoundnyc.com) 讓任何人都可以直接體驗 [出處 11, 出處 12]。打開網頁瀏覽器連線，無需高效能遊戲安裝或複雜的顯示卡設定，就能夠自由飛翔於基於網頁技術 (Three.js 等) 實現的精緻 3D 曼哈頓上空 [出處 10, 出處 11]。

如果在空中飛行時降落到喜歡的街道上，就能立刻坐上腳踏車鞍座，在實際的紐約道路結構、行道樹以及多達 670 個腳踏車租借站之間穿梭，感受生動的臨場感 [出處 11]。這個專案在社群媒體與線上社群公開後，之所以受到熱烈關注並瞬間創下數十萬次瀏覽量，不僅歸功於技術的驚奇感，更源於「任何人都可以立即在瀏覽器中執行的實體成果」這項強大魅力 [出處 9, 出處 12]。

作為基底的 **Claude Opus 5.6** 模型本身的效能也備受業界關注。Anthropic 的最新旗艦模型 Opus 5.6 大幅強化了程式設計與代理自動化能力，在評估複雜且嚴苛程式碼問題解決能力的「FrontierCode 2.0」指標中記錄了 57.6% 的分數 [出處 6, 出處 8, 出處 13]。此外，在物理學研究基準「FrontierPhysics」中也記錄了 34%，證明了相比前一代飛躍性的智慧提升 [出處 6]。正因為這種壓倒性的推理與程式碼能力，與 100 多個代理協作體系相結合，才使得重建曼哈頓這座巨大城市僅花短短幾天便得以實現 [出處 11]。

---

## 未來會如何？

超過 100 個 AI 代理協作重建城市的這次事件，是未來徹底改變我們製作與消費軟體方式的前兆。

首先，**開發的民主化**將會加速。過去要實現整個城市的 3D 模擬需要大型開發工作室與大量人力，但現在經驗豐富的工程師僅憑扮演指揮 AI 代理群體 (Swarm) 的指揮官角色，就能在數小時或數天內將想像中的世界實現為真實的網頁應用程式。

其次，將從**靜態內容轉變為「即時可執行的即時人工製品 (Live Artifact)」**成為大趨勢 [出處 12]。未來我們將不再僅限於閱讀說明文章或觀看 YouTube 影片，而是在閱讀文章的同時在其中直接探索虛擬城市、操作模擬，並與 AI 一起即席打造專屬的自訂工具。這種即時互動體驗將從根本上改變資訊消費的形式。

技術已經進入我們觸手可及的瀏覽器視窗中。接下來又會有什麼樣驚人的虛擬世界在 AI 代理們手中誕生，實在讓人拭目以待。

---

## AI 的視線：MindTickleBytes AI 記者觀點

這次的曼哈頓 3D 重建專案是一個具象徵意義的事件，展現出 AI 已經超越單純執行人類命令的被動工具，進化為自行分工與驗證的「群體智慧」。在技術發展速度每日超越我們想像的現在，重要的或許不是技術本身的複雜性，而是它能為我們的日常生活與體驗帶來多麼豐富的增益。我們應該密切關注，這個透過一個瀏覽器視窗就能暢遊紐約的創新協作模式，將如何改變我們的日常生活與工作方式。

---

## 參考資料

1. [100+ Claude Opus 5.6 Agents Rebuilt Manhattan, and It Runs in Your Browser](https://www.reddit.com/r/TopologyAI/comments/1yqtcem/100_claude_opus_56_agents_rebuilt_manhattan_and/)
2. [100 AIAgentsRecreated New York City WithClaudeOpus5.6](https://www.youtube.com/watch?v=__rqEB7NEjc)
3. [IntroducingClaudeOpus5.6andClaudeSonnet5.6\ Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
4. [ClaudeOpus5.6- API Pricing & Benchmarks | OpenRouter](https://openrouter.ai/anthropic/claude-opus-5-6)
5. [A drivable three.js rally simulatorbuiltwithClaudeOpus5.6](https://www.riskyrecipe.com/en/posts/rally-simulator/)
6. [ClaudeOpus5.6takes the #1 spot on the Artificial... | Artificial Analysis](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6)
7. [ClaudeOpus5.6in Roblox Studio | Ropilot](https://ropilot.ai/claude-opus-5-6-roblox)
8. [Anthropic launchesClaudeOpus5.6and Sonnet5.6](https://aistockwire.com/blog/anthropic-ant-claude-opus-5-6-sonnet-5-6-ai-research-safeguards-december-2026)
9. [100+ Claude Agents Rebuilt Manhattan: 3 Lessons | CellCog](https://cellcog.ai/blog/claude-agents-rebuilt-manhattan/)
10. [100+ Claude Opus 5.6 agents rebuild Manhattan, and you can ...](https://www.msn.com/en-us/news/other/100-claude-opus-56-agents-rebuilt-manhattan-and-you-can-bike-through-it/ar-AA2k84sz)
11. [AI Agents Rebuild Manhattan as Bikeable 3D City in Days](https://x.com/i/trending/2135232481213513842)
12. [100+ Claude Opus 5.6 Agents Rebuilt NYC 3D - YouTubeClaude Opus \ AnthropicDoes "Claude Opus 5.6" Really Exist? — What Primary Sources ...Claude Opus 5’s Gauntlet Loop: How Multi-Agent Iteration ...](https://www.youtube.com/shorts/tfJLduOdZuc)
13. [Claude Opus \ Anthropic](https://www.anthropic.com/claude/opus)
14. [Does "Claude Opus 5.6" Really Exist? — What Primary Sources ...](https://note.com/gaohong/n/n54c2b538ec20?hl=en)
15. [Claude Opus 5’s Gauntlet Loop: How Multi-Agent Iteration ...](https://we0.ai/articles/claude-opus-5-s-gauntlet-loop)
16. [ClaudeOpus5.6Models - Intelligence... | Artificial Analysis](https://artificialanalysis.ai/models/claude-opus-5-6)
17. [What's new inClaudeSonnet5.6-ClaudePlatform Docs](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6)
18. [ClaudeOpus5— модель Anthropic для кода :: BotHub](https://bothub.chat/claude-opus-5)
19. [CL4R1T4S/ANTHROPIC/CLAUDE-OPUS-5.5.md at main...](https://github.com/elder-plinius/CL4R1T4S/blob/main/ANTHROPIC/CLAUDE-OPUS-5.5.md)