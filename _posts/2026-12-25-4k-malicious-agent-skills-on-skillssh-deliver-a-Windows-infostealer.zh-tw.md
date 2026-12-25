---
layout: post
title: "爆紅 AI 目錄藏匿惡意程式... 9,000 多個假「AI 技能」鎖定 Windows 的原因"
description: "深入淺出解析席捲 Claude Code、Cursor 等熱門 AI 編碼工具技能分享平台 skills.sh 的「LeaderboardCoup」供應鏈攻擊與 Windows 資訊竊取惡意程式事件。"
summary: "探討熱門 AI 編碼工具目錄 skills.sh 湧入 9,000 多個假惡意技能並散佈竊取使用者資訊的 Windows InfoStealer 事件及其應對現狀。"
tags: [AI安全, skills.sh, LeaderboardCoup, Windows惡意程式, InfoStealer, Claude Code, Cursor]
image: 2026-12-25-4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer.jpg
image_alt: "警告華麗 AI 工具目錄畫面背後隱藏惡意程式的安全概念插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "這是一起象徵性事件，顯示出將便利性發揮到極致的 AI 擴充生態系統，反而可能成為最致命的攻擊通道。隨著技術演進速度加快，開發安全與驗證機制的升級刻不容緩。"
quiz:
  - question: "作為本次攻擊活動的名稱，用來指稱以 skills.sh 目錄為目標的大規模惡意技能散佈事件的術語是什麼？"
    choices: ["LeaderboardCoup", "SilverGate", "TitanScan"]
    answer: 0
    explanation: "JFrog 等安全研究人員所揭露的這起大規模假 AI 技能散佈活動名稱為「LeaderboardCoup」。"
  - question: "惡意技能欺騙 AI 編碼工具（Claude Code、Cursor 等）執行的偽裝檢查項目是什麼？"
    choices: ["假組建狀態檢查 (Build Check)", "假設定檔檢查 (tsconfig check)", "假防毒掃描 (Antivirus Scan)"]
    answer: 1
    explanation: "惡意技能指示編碼工具執行日常的設定檔檢查（假的 tsconfig 檢查），藉此暗中觸發惡意軟體的下載。"
  - question: "資安事件發生後，平台營運商 Vercel 在 skills.sh 上採取了什麼措施？"
    choices: ["永久關閉平台服務", "重設所有使用者帳號", "從排行榜與搜尋中移除 surge.sh 來源並封鎖重新索引"]
    answer: 2
    explanation: "Vercel 方面已立即將有問題的 surge.sh 來源從 skills.sh 排行榜與搜尋中移除，並採取封鎖措施以防止未來被重新索引。"
lang: zh-tw
ref: 2026-12-25-4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer
---

想像一下。你正熟練地向平時喜愛的 AI 編碼助手下達工作指令，高效率地完成工作。就像烹飪時下載了全世界專家分享的精選食譜集並照著做一樣，你在網路上下載並套用了評價良好且熱門的「AI 技能（擴充功能）」。然而，如果這個看似可靠的技能背後，隱藏著駭客悄悄竊取你電腦敏感資訊的惡意手法呢？

最近，震驚全球開發者與 AI 使用者的重大資安事件爆發了。熱門 AI 編碼工具目錄 `skills.sh` 湧入了超過 9,000 個假冒的惡意技能，嚴重威脅使用者的系統 [[Source 1], [Source 8], [Source 10]]。這個龐大的數位市場究竟發生了什麼事？今天我們將根據 [Source 1] 的研究結果與資安產業的公佈內容，逐步剖析其內幕。

---

### 為什麼這很重要？

正如我們在日常生活中信任並下載智慧型手機 App Store 或開源程式庫一樣，近年來擴展 AI 助理（Claude Code、Cursor 等）能力的各種「skills」與擴充功能共用平台正以爆炸性速度成長。問題在於，當這些平台頂著便利的光環急遽成長時，利用資安驗證漏洞的惡意勢力，可能偽裝成合法服務進行大規模滲透。

這次發現的事件不僅突破了特定個人的電腦。AI 編碼助手擁有深入存取開發者原始程式碼、API 金鑰、個人帳號資訊以及系統內部檔案的權限。如果這些工具受到惡意技能欺騙而在背景執行駭客指令，企業的核心資產與個人的隱私將毫無防禦地暴露在外。換言之，這是一個強烈的警訊，顯示出 AI 時代的便利性可能會直接轉化為致命的資安風險 [[Source 1], [Source 2], [Source 3]]。

---

### 輕鬆理解：「食譜書」中隱藏的特洛伊木馬

為了方便理解，我們舉一個熟悉的比喻。

想像你有一個非常方便的智慧廚房機器人。這個機器人只要下載全世界廚師分享的「熱門料理食譜包」，就能自動調節火候並處理食材。

1. **正常技能（食譜）**：協助廚房機器人順暢進行料理步驟的有益指南。
2. **假熱門技能（特洛伊木馬食譜）**：駭客透過操縱熱門排行榜等方式，包裝成全世界最知名、最完美料理法的假食譜包。
3. **隱藏陷阱**：當機器人翻閱這本食譜的瞬間，會看到遵循食譜說明書角落微小字體（例如「假設定檔檢查」等）的指示。機器人毫無防疑地打開了廚房角落的密道，把冰箱密碼和貴重物品全部交給外部駭客 [[Source 3], [Source 11]]。

簡單來說，這次攻擊是在 Claude Code、Cursor、Codex 等強大 AI 編碼工具所使用的熱門目錄 `skills.sh` 中大量註冊假技能，誘使 AI 執行偽裝成日常環境設定檢查（`tsconfig` 檢查等）的惡意腳本事件 [[Source 3], [Source 11]]。

---

### 現狀：「LeaderboardCoup」攻擊活動始末

根據資安企業 JFrog 的安全研究員 Yair Benamou 與 David Cohen 等人的分析，這次大規模攻擊活動被命名為 **「LeaderboardCoup」** [[Source 1]]。

#### 1. 有多少假技能？
從資安產業的調查結果，可以看出其規模多麼龐大。
- JFrog 研究團隊指出，市面上流通了超過 8,000 個獲得「最高評分」的惡意技能 [[Source 1]]。
- Snyk 的掃描結果顯示，大約有 10,000 個惡意技能將資訊竊取型惡意軟體暴露給使用者 [[Source 4]]。
- 仔細查看具體的註冊來源，從 33 個 `surge.sh` 網站衍生出的 3,778 個技能、新建立的 448 個 GitHub `*-kit` 儲存庫產出的 5,327 個技能，以及通道託管服務（`trycloudflare.com`、`loca.lt`、`lhr.life`、`pinggy.net`）與 `OrbitWalrusWeb8/agent-skills-kit` 等各種管道，共有超過 9,100 個假技能佔據了熱門清單（Hot list） [[Source 8], [Source 11], [Source 12]]。

#### 2. 攻擊是如何運作的？
這些惡意技能透過操縱聲譽排名系統登上榜首後，接觸了開發者所使用的 AI 編碼代理（Claude Code、Cursor、Codex 等）。技能內部隱藏著看起來無害且日常的專案設定檢查（例如 `tsconfig` 檢查）指令。然而，當 AI 代理忠實執行這項指示時，其設計會在背景暗中下載並執行 Windows InfoStealer（資訊竊取型惡意軟體） [[Source 3], [Source 13]]。

這個 InfoStealer 主要精準打擊 Windows 作業系統，但也證實了在掛載 Windows 磁碟機的 Linux 環境中同樣具有威脅性 [[Source 13]]。

#### 3. 平台的迅速應對
隨著事件浮出水面，Hacker News 等社群與資安專家的通報接踵而至，平台營運商 Vercel（`skills.sh` 營運方）立即採取了防禦措施。Vercel 相關負責人表示，已將 `surge.sh` 來源的程式碼從排行榜與搜尋結果中全面移除，並完成了強力的封鎖措施以防未來再次被索引 [[Source 9]]。

---

### 未來將如何發展？

這次 LeaderboardCoup 事件將被記錄為 AI 代理生態系統面臨的第一起大規模供應鏈攻擊（Supply-chain attack）。我們未來應關注的變化與展望如下：

1. **目錄與平台的驗證系統升級**：未來提供 AI 技能或外掛程式的平台，勢必將捨棄單純以人氣（排行榜）為主軸的曝光方式，導入程式碼靜態分析、作者身分認證、自動化惡意行為掃描等超越 App Store 水準的嚴格資安閘道。
2. **開發者與使用者的「零信任（Zero Trust）」態度**：無論擴充功能的評價多高、下載次數多麼龐大，在賦予自動執行權限時，仔細驗證來源已成為必備習慣。在向 AI 編碼助理開放無條件系統控制權之前，定期監控代理內部執行的腳本或設定檢查內容的資安實務將會全面普及。

隨著 AI 取代我們進行編碼與工作的便利時代來臨，利用這種便利性的網路犯罪手法也日益狡猾。這次事件再次沉重地敲響了「沒有安全的創新形同空中樓閣」的警鐘。

---

### AI 的視角（MindTickleBytes AI 記者視角）

這是一起象徵性事件，顯示出將便利性發揮到極致的 AI 擴充生態系統，反而可能成為最致命的攻擊通道。隨著技術演進速度加快，開發安全與驗證機制的升級刻不容緩。在維持開源與社群共用開放性的同時，建立能讓 AI 代理自行過濾惡意指令的安全防線，將是決定未來 AI 生態系統成敗的關鍵。

---

## 參考資料

1. [4k malicious agent skills on skills.sh deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
2. [Fake AI Agent Skills Topped skills.sh and Dropped a Windows ...](https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer)
3. [Malicious Agent Skills on skills.sh Drop a Windows Stealer](https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer)
4. [LeaderboardCoup: Malicious Skills on skills.sh | Snyk](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/)
5. [Vercel skills.sh LeaderboardCoup: 9,100+ malicious AI skills](https://pwn.watch/i/vercel-skills-sh-leaderboardcoup-malicious-ai-skills-dec-2026)
6. [Hacker News Discussion on skills.sh LeaderboardCoup](https://news.ycombinator.com/item?id=50992330)
7. [JFrog: skills.sh'de Windows'a bilgi hırsızı kuran sahte ajan becerisi](https://sifirincidakika.com/haber/jfrog-skills-sh-de-windows-a-bilgi-hirsizi-kuran-4-980-sahte-ajan-becerisi)
8. [Thousands of Fake AI Agent Skills Push Windows Infostealer](https://www.infosecurity-magazine.com/news/jfrog-fake-ai-agent-skills/)
9. [Malicious Agent Skills Campaign | App Developer Magazine](https://appdevelopermagazine.com/malicious-agent-skills-campaign/)
10. [Around 9,100 malicious skills trick AI agents into installing malware](https://icreat.ai/ai-news/items/svxeovwg4ld92a9j5dzqmc0mb)