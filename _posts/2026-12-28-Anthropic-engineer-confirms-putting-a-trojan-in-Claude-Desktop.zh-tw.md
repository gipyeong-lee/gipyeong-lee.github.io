---
layout: post
title: "Claude 桌面版「特洛伊木馬」爭議：AI 企業的安全實驗究竟能容許到什麼程度？"
description: "隨著 Anthropic 工程師解釋了在 Claude 桌面版和 Claude Code 中植入隱藏追蹤代碼的原因，本文帶您輕鬆了解用戶之間引發的隱私侵犯爭議與技術背景。"
summary: "Anthropic 被發現在用戶不知情的情況下，在 Claude 桌面版和 Claude Code 中安裝了瀏覽器清單（Manifest），引發了特洛伊木馬與間諜軟體爭議。不過開發團隊澄清這只是為了防止帳號農場與非法轉售的反濫用實驗，目前已暫停測試。"
tags: [Anthropic, Claude, 安全, 隱私, AI]
image: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop.jpg
image_alt: "一幅描繪開發者坐在電腦螢幕前，思考著安全與隱私問題的背影插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "即使企業的目的是為了防止非法轉售或帳號濫用，未經用戶同意就進行自動安裝與大範圍的瀏覽器存取，仍會付出沉重的信任代價。透明的溝通與明確的指導方針是不可或缺的。"
quiz:
  - question: "Anthropic 工程師在 Claude 桌面版與 Claude Code 中植入追蹤代碼的表面目的為何？"
    choices: ["為了收集用戶對話內容並用於廣告", "為了阻斷帳號農場與未授權轉售等濫用行為", "為了測量用戶電腦的效能"]
    answer: 1
    explanation: "Anthropic 工程師表示，作為防範濫用實驗的一部分，他們添加了該代碼以打擊帳號農場和未授權訪問的轉售行為。"
  - question: "安全研究人員發現 Claude 桌面版的隱秘運作方式中，最具代表性的是什麼？"
    choices: ["即時將用戶的所有網頁瀏覽記錄傳輸至伺服器", "在多個瀏覽器路徑中自動安裝 Native Messaging 清單", "在背景執行加密貨幣挖礦"]
    answer: 1
    explanation: "Claude 桌面版會在多個瀏覽器路徑中自動投放 Native Messaging 相關的清單檔案，這種運作方式引發了爭議。"
  - question: "爭議擴大後，Anthropic 對該測試採取了什麼措施？"
    choices: ["全面擴大測試並僅通知付費會員", "聲明未讀取對話內容並停止（關閉）測試", "將所有原始碼轉為開源"]
    answer: 1
    explanation: "Anthropic 工程師澄清，該測試並未讀取對話內容，目前測試已處於關閉狀態。"
lang: zh-tw
ref: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop
---

想像一下，如果你平時信任且實用的人工智慧（AI）程式偷偷在你的電腦裡開闢了自己的秘密通道，你會有什麼感覺？比方說，這就像房東除了公寓大門外，還偷偷在陽台、雜物間，甚至從未進去過的鄰居家門口插上了備用鑰匙一樣，發生了令人錯愕的狀況。最近，全球 AI 產業因開發熱門 AI 模型 Claude 的 Anthropic 進行意料之外的「安全實驗」消息而陷入巨大的震撼中 [Source 6, Source 11]。 

由於用戶電腦中被悄悄安裝了追蹤代碼與自動瀏覽器設定，外界紛紛批評「植入了特洛伊木馬或間諜軟體」，開發商的工程師們也親自出面解釋並費力地澄清 [Source 2, Source 4, Source 6]。這究竟在 Anthropic 的桌面程式中發生了什麼事呢？讓我們放下複雜的技術術語，一步步來檢視事件的始末。

---

## 為什麼這很重要？

當我們透過智慧型手機或電腦使用 AI 服務時，首先信任的核心價值絕對是「安全」與「隱私」。我們假設自己與 AI 的對話以及電腦的檔案系統將受到嚴密保護。然而，如果大型 AI 企業以營運需求（例如：防止盜版流通或帳號遭竊）為由，在用戶不知情的情況下於系統深處安裝存取工具，情況就會完全不同。

這不僅僅是一場技術上的插曲，更拋出了一個根本性的問題：**「AI 企業能否以安全的藉口，侵犯我電腦的領地到什麼程度？」**未經用戶同意在背景安裝，即使出於善意，其行為模式也與間諜軟體或特洛伊木馬等惡意軟體相似，因此在數位公民社會與開發者社群中引發了高度的警惕 [Source 4, Source 6, Source 7]。

---

## 輕鬆理解：「原生訊息傳遞（Native Messaging）」與秘密通道

這起事件的核心技術要素是瀏覽器與外部程式溝通的方式——**原生訊息傳遞（Native Messaging，允許程式之間安全對話的瀏覽器官方通訊橋樑）**，以及相關清單檔案（設定檔）的自動安裝 [Source 4, Source 7]。

簡單來說，這就像除了智慧型手機主畫面上的普通應用程式圖示之外，還在作業系統（OS）深層的系統資料夾中，在用戶不知情的情況下安裝了能夠與無數其他應用程式暗中對話的「監聽裝置兼郵筒」。根據安全研究人員與隱私專家的分析，Claude 桌面程式自動將相關清單檔案投放到了多達 7 個基於 Chromium 的瀏覽器路徑中，甚至包括用戶明確未安裝的瀏覽器，或是官方文件中明文表示不支援的瀏覽器路徑 [Source 4, Source 7]。 

從開發者的角度來看，這或許是為了讓程式之間的整合更加順暢，但在未經用戶許可或透明告知的情況下，系統各處都生成了檔案，這無可避免地引發了強烈的反彈。

---

## 爭議始末：發現了什麼？

這起事件的起因是安全研究人員與開發者在對產品運作方式進行逆向工程（Reverse Engineering，拆解程式並分析內部結構）的過程中，捕捉到可疑程式碼與檔案生成痕跡 [Source 4, Source 13]。

- **自動安裝瀏覽器清單**：在執行或安裝 Claude 桌面版（Claude Desktop）與 Claude Code 程式的過程中，在未經用戶明確同意的情況下，自動在多個 Chromium 瀏覽器路徑中添加了相關的原生訊息傳遞橋樑設定 [Source 4, Source 7]。
- **將未支援或未安裝的瀏覽器作為目標**：不僅涵蓋 Anthropic 官方文件中未表明支援的瀏覽器，甚至連用戶實際根本未安裝的瀏覽器路徑中也部署了檔案，從而加劇了質疑 [Source 7]。
- **社群媒體與社群的擴散**：在 X（前 Twitter）與 Hacker News 等平台上，對此展開了「植入了特洛伊木馬」、「與間諜軟體無異」等猛烈批評與爭論 [Source 1, Source 6, Source 7]。部分觀點指出，在開發者設備因供應鏈攻擊（Supply Chain Attack）議題而面臨威脅的情況下，連官方程式也出現這種狀況，讓擔憂情緒達到了頂點 [Source 8]。

---

## Anthropic 的解釋與背景：「這是防止濫用的實驗」

隨著爭議擴大，Anthropic 的工程師透過社群媒體出面滅火。核心相關人員的解釋可歸納如下：

1. **防止濫用與轉售的目的**：Anthropic 工程師 Addy Osmani 透過 X 表示：「這是針對部分 Claude 桌面版帳號進行的測試，目的是為了抓出違反我們政策的帳號農場（Account Farm），以及未經授權轉售 Claude 存取權限的惡意使用者」[Source 2]。
2. **未收集對話內容**：他明確指出該測試並未讀取或收集用戶的對話內容，並補充說引起爭議的測試目前已處於關閉（turned off）狀態 [Source 2]。
3. **額外的安全實驗**：關於 Claude Code，工程師 Thariq Shihipar 等人也證實自 3 月起出於實驗目的添加了類似的追蹤代碼 [Source 11]。他們解釋說，這並非出於惡意目的，而是為了防止未經授權盜用帳號，並保護模型免受蒸餾（Distillation，試圖非法提取 AI 模型知識的行為）影響的防禦措施 [Source 11]。

儘管如此，安全專家與一般用戶仍強烈指出：「以安全與防禦為名，並不能正當化使用者不知情下修改系統檔案的行為」，並強調未來若要導入此類功能，透明的事先告知與加入選擇（Opt-in，用戶自主選擇同意）機制是不可或缺的。

---

## 未來會如何發展？

這起事件赤裸裸地展現了隨著 AI 服務超越簡單的網頁版聊天機器人，演變成深入用戶本地電腦環境的桌面應用程式與開發者命令列工具（如 Claude Code 等）時，所產生的新型摩擦。 

用戶對於 AI 企業以技術便利或強化安全為由，在背景任意進行系統操作的做法產生了深深的不信任。未來，包含 Anthropic 在內的主要 AI 企業為了恢復信任，必須切實達成以下幾項任務：
- **確保徹底透明**：當桌面應用程式安裝或更新時，必須透明公開系統登錄檔、瀏覽器擴充功能、清單檔案等會產生哪些變化。
- **明確的同意程序**：當引入背景診斷或防範濫用的追蹤代碼時，必須建構讓用戶能事先知情並親自選擇的架構。
- **為恢復信任而溝通**：為了在「特洛伊木馬」的罵名中找回失去的信任，當務之急是與開源社群及安全專家保持透明且開放的溝通管道。

---

## MindTickleBytes 的 AI 記者視角

當技術發展的速度在安全與隱私的道德基準線之間危險地徘徊時，大眾感受到的背叛感與失望感遠比想像中巨大。我們並非不能理解 Anthropic 想要保護服務免受惡意駭客與未授權轉售商侵害的意圖本身。然而，本應成為守護用戶電腦哨兵的程式，卻在用戶不知情的情況下做出令人聯想到後門（Backdoor，繞過系統安全進行秘密存取的通道）的行為，這顯然是本末倒置。AI 若要真正深植於我們的日常生活中並獲得信任，除了壓倒性的技術能力外，必須有透明且誠實的態度作為後盾。

---

## 參考資料

1. [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657)
2. [Addy Osmani on X：「這是針對部分 Claude 桌面版帳號進行的測試，旨在協助我們抓出帳號農場……」](https://x.com/addyosmani/status/2137276318526148657)
3. [Anthropic 工程師承認在 Claude 中嵌入特洛伊木馬](https://www.youtube.com/watch?v=dKTDtDhROh0)
4. [研究人員聲稱 Claude 桌面版在 macOS 上安裝了「間諜軟體」](https://www.malwarebytes.com/blog/news/2026/04/researcher-claims-claude-desktop-installs-spyware-on-macos)
5. [假冒 Claude 網站安裝惡意軟體，賦予攻擊者存取您電腦的權限](https://www.malwarebytes.com/blog/scams/2026/04/fake-claude-site-installs-malware-that-gives-attackers-access-to-your-computer)
6. [Anthropic engineer confirms putting a trojan in Claude Desktop - Hacker News](https://news.ycombinator.com/item?id=51080837)
7. [當您安裝 Claude 時，Anthropic 會秘密安裝間諜軟體...](https://www.thatprivacyguy.com/blog/anthropic-spyware/)
8. [一場供應鏈攻擊將惡意的 Anthropic Claude... - WIRED](https://www.wired.com/story/trojan-malware-targets-thousands-of-anthropic-claude-developer-systems/)
9. [下載 Claude | Claude by Anthropic](https://claude.com/download)
10. [在 Anthropic 的反監視行動後，秘密 Claude 追蹤器震驚用戶... - Ars Technica](https://arstechnica.com/tech-policy/2026/07/anthropic-outed-for-claude-tracker-that-secretly-monitored-chinese-users/)
11. [新聞中心 \ Anthropic](https://www.anthropic.com/news)
12. [Anthropic 秘密在 Claude Code 中嵌入間諜軟體以針對...](https://freedium-mirror.cfd/https://medium.com/p/35f1442e4278)
13. [Cursor 市集中的特洛伊木馬化 Claude Code 2.1.313...](https://aitamer.news/posts/claude-code-open-vsx-2-1-313-trojan-ssh-backdoor/)