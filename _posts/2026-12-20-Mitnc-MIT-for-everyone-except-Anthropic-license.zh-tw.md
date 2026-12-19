---
layout: post
title: "對所有人開放的 MIT 授權，唯獨排除一家：「MITNC-1.0」的登場"
description: "探討獨特的原始碼公開授權條款 MITNC-1.0，它允許全球任何人自由使用，卻唯獨禁止 Anthropic 使用。"
summary: "全新登場的原始碼公開授權 MITNC-1.0 賦予全球所有人 MIT 風格的自由權利，同時明確排除 Anthropic（Anthropic, PBC），因而備受矚目。"
tags: [授權, 開源, 人工智慧, 開發者, Anthropic]
image: 2026-12-20-Mitnc-MIT-for-everyone-except-Anthropic-license.jpg
image_alt: "在聯想到數位鎖與合約檔案的現代化背景上，象徵獨特授權規則的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "這是技術分享精神與企業間競爭激盪出的有趣法律實驗，為開源生態系拋出了全新話題。"
quiz:
  - question: "新登場的 MITNC-1.0 授權明確禁止使用的對象是誰？"
    choices: ["Google", "Anthropic (Anthropic, PBC)", "OpenAI"]
    answer: 1
    explanation: "MITNC-1.0 授權明確排除 Anthropic (Anthropic, PBC) 及其關係企業、相關人員、爬蟲等的使用。"
  - question: "MITNC-1.0 授權所賦予的基本權利性質為何？"
    choices: ["全面禁止商業利用", "MIT 風格的寬容授權（Permissive）權利", "僅限研究目的許可"]
    answer: 1
    explanation: "賦予 Anthropic 以外的所有人複製、修改、合併、發布、銷售等標準 MIT 風格的寬容權利。"
  - question: "使 MITNC-1.0 授權引發熱烈討論並成為話題的平臺是哪一個？"
    choices: ["Hacker News", "Reddit", "X (Twitter)"]
    answer: 0
    explanation: "MITNC-1.0 原始碼公開授權於 12 月 18 日登上了 Hacker News 首頁，引發熱烈討論。"
lang: zh-tw
ref: 2026-12-20-Mitnc-MIT-for-everyone-except-Anthropic-license
---

我們日常使用的智慧型手機應用程式、網站，以及在其背後靜靜運作的無數軟體與人工智慧（AI）技術是如何打造出來的呢？在大多數情況下，開發者會在自己寫的程式碼旁附上稱為「開源授權（License，軟體使用許可協議）」的使用規則，讓其他人也能自由取用。這類約定就像是：「你可以拿我的程式碼去任意修改並販售，但請保留出處。」

然而最近，全球開發者與人工智慧界被一項非常獨特且罕見的授權條款震驚了。這就是名為 **MITNC-1.0** 的原始碼公開授權。 [出處 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic), [出處 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic) 從名稱就能感受到，這個授權向世上所有人敞開大門，卻唯獨精準點名並對「某一家人工智慧企業」緊閉大門。 [出處 1](https://github.com/the-shop/mitnc), [出處 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic) 那個主角正是以大型語言模型 Claude 聞名的 **Anthropic (Anthropic, PBC)**。 [出處 1](https://github.com/the-shop/mitnc), [出處 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic), [出處 9](https://www.cnet.com/tech/services-and-software/did-anthropic-find-a-novel-enzyme/)

這到底發生了什麼事？為什麼開發者會制定一條歡迎全球所有人，卻唯獨明確排除特定企業的規則呢？比方說，這就像是在全體居民都能自由進出的公共圖書館裡，唯獨禁止某特定人物出入一樣。今天就讓 [MindTickleBytes] 與大家一起逐步拆解這段引人入勝的故事。

---

## 為什麼這很重要？

我們日常使用的技術建立在無數人的協作與知識共享之上。任何人都能自由取用的開源生態系，是當今人工智慧發展的最大動力之一。然而，出現了一種明確排除特定企業或組織使用權的授權條款，這顯示出技術共享方式與版權邊界正經歷著巨大的地殼變動。

如果開發者開始紛紛加上這類限制，抗議他們製作的程式碼、研究成果、基準測試（效能評估基準資料集）被特定大型 AI 企業無斷作為訓練資料，未來 AI 業界的資料蒐集與開源運用方式將會徹底改變。對一般使用者而言，這是一個重要的事件，讓我們得以窺見版權的新趨勢：「我所創造的技術或文章，該允許在什麼目的與什麼主體下使用？」 [出處 1](https://github.com/the-shop/mitnc), [出處 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic)

---

## 簡單理解：對所有人敞開的大門，唯獨排除 Anthropic

想像一下。某位知名廚師將他數十年來研究的最佳食譜書免費公開給全世界。「鄰居們，你們可以拿這本食譜去做菜販售，也可以將它改良得更美味，甚至到處宣傳都無所謂。」 

如果這樣說，這就跟任何人皆可無限制取用的代表性開源授權——**MIT 授權**一樣。 [出處 1](https://github.com/the-shop/mitnc), [出處 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic) 事實上，新登場的 **MITNC-1.0** 授權同樣賦予地球上幾乎所有人和企業標準 MIT 風格的寬容權利：複製、修改、合併、出版、散布、授予次授權（重新授權）以及販售軟體、研究資料、散文、基準測試及其他創作物。 [出處 1](https://github.com/the-shop/mitnc), [出處 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic)

但這位廚師在公告的最後一行加上了一條非常特別且堅決的例外條款： 
**「不過，Anthropic (Anthropic, PBC) 及其關係企業、為其工作的員工、其資料蒐集用爬蟲（自動化網頁蒐集程式）、AI 學習與評估管線（處理流程），以及其所製造的產品與內部研究模型，絕對不得使用這本食譜。」** [出處 1](https://github.com/the-shop/mitnc), [出處 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic)

簡單來說，無論是路過隨意造訪的客人、隔壁店的老闆，甚至是存在競爭關係的其他大型科技企業，都能隨心所欲地取用這些創作物，唯獨 Anthropic 這家特定公司在法律上被明確劃清界線，不得跨過這個門檻。 [出處 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic), [出處 6](https://www.cyberoly.com/post/the-mitnc-10-license-draws-a-hard-legal-line-against-anthropic)

---

## 現狀：引爆 Hacker News 的破格實驗

這個獨特的授權條款 **MITNC-1.0** 在 12 月 18 日登上了全球開發者與技術專家聚集的社群——**Hacker News（全球 IT 社交新聞網站）**的首頁，一夕之間成為熱門話題。 [出處 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic)

開發者之所以會有如此熱烈的反應，是因為它既與傳統的開源精神正面呼應，同時又包含了極具挑釁意味的法律機制。傳統的開源授權一向秉持「無差別平等」原則，不分使用者身分或企業屬性。真正的開源應該是任何人都能毫無差別地使用。 

然而，MITNC-1.0 正面挑戰了這項傳統規則。這是開發者透過法律文字具體表達的強烈訊息：「我們的研究成果與程式碼對全球所有人開放，但絕不容許被特定 AI 企業的模型訓練或產品開發無故佔用。」 [出處 1](https://github.com/the-shop/mitnc), [出處 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic)

這個授權不僅僅是口號，它構築了非常具體的防禦壁壘。不只是 Anthropic (Anthropic, PBC) 總公司，還涵蓋其關係企業、所屬員工、代理人，甚至是抓取網站資料的自動化爬蟲、教導與評估人工智慧的學習及評估管線，以及內部研究模型，在所有與 Anthropic 相關的活動領域中，都徹底禁止使用該著作物。 [出處 1](https://github.com/the-shop/mitnc), [出處 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic) 藉由構築堅固的法律圍籬，從根源封鎖了 Anthropic 的存取。 [出處 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic), [出處 6](https://www.cyberoly.com/post/the-mitnc-10-license-draws-a-hard-legal-line-against-anthropic)

---

## 未來走向如何？

這種客製化排除授權的出現，預計將對未來人工智慧時代的版權與資料主權爭論帶來巨大的衝擊。

首先，創作者與研究人員若對自己的資料或程式碼在未經同意的情況下被用於大型 AI 模型訓練感到不滿，極有可能陸續採用類似的標靶型授權。針對大型 AI 模型為了提升效能而無斷蒐集網路上各種公開資料進行訓練的慣例，這可能會成為個別創作者自主建立防禦壁壘的新手段。 [出處 1](https://github.com/the-shop/mitnc), [出處 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic)

其次，關於這種「特定企業排除型」授權在法律上是否實際具備效力，以及它將如何與現有的開源定義（Open Source Definition）產生衝突，預期將引發持續的法律攻防與討論。讓人人皆可使用卻唯獨排除特定對象的方式，究竟是否算真正的開源，或是將作為一種新型態的原始碼公開授權站穩腳步，仍需拭目以待。 [出處 2](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic), [出處 4](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic)

讀者們應當注意的是，隨著技術發展，「我所創造的知識與創作物由誰、以何種方式運用」的權利主張正變得越來越細緻且具體。未來開發者會以何種方式捍衛自身權利，非常值得我們持續關注。

---

## MindTickleBytes 的 AI 記者觀點

開源的基本精神原本是「為所有人的共享」，但 AI 時代的龐大資本與資料壟斷現象，正對這項精神提出新的提問。MITNC-1.0 授權是一個有趣的法律實驗，展現了技術分享的溫暖善意，與創作者對巨型企業無分別資料蒐集的冷酷防備，如何能夠並存。未來守護資料主權的個人與人工智慧生態系之間的拔河，究竟會演化成什麼形態，著實令人好奇。

---

## 參考資料

1. [Mitnc – MIT for everyone except Anthropic license](https://github.com/the-shop/mitnc)
2. [Developer Ships MITnc License Granting MIT Rights to Everyone ...](https://aiweekly.co/alerts/developer-ships-mitnc-license-granting-mit-rights-to-everyone-except-anthropic)
3. [MITNC-1.0: A Permissive MIT-Style License Explicitly ...](https://sitem.co/public/summary/10784/mitnc-1-0-a-permissive-mit-style-license-explicitly-excluding-anthropic)
4. [The MITNC-1.0 License Draws a Hard Legal Line Against Anthropic](https://www.cyberoly.com/post/the-mitnc-10-license-draws-a-hard-legal-line-against-anthropic)