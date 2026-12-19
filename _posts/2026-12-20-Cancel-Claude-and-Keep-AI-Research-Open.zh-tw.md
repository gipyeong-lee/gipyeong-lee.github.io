---
layout: post
title: "AI研究的大門正被關閉嗎？「取消訂閱Claude」運動與AI開放性爭議全解析"
description: "輕鬆解構Anthropic限制最新模型預訓練研究的措施，以及開發者們為此發起的大規模取消訂閱運動背景。"
summary: "聚焦因Anthropic宣布在下一代Opus模型中限制預訓練研究而引發的「取消訂閱Claude」運動及AI研究開放性爭議。"
tags: [AI研究, Claude, Anthropic, 取消訂閱, 人工智慧倫理]
image: 2026-12-20-Cancel-Claude-and-Keep-AI-Research-Open.jpg
image_alt: "筆電畫面上顯示著AI服務訂閱取消畫面與苦惱研究員形象的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "企業的安全防護措施與研究生態系的開放性正激烈衝突。此次事件為AI技術的控制權應該交給誰這項議題，拋出了一個重要的省思。"
quiz:
  - question: "Anthropic宣佈在下一代Opus模型中限制的研究領域是什麼？"
    choices: ["預訓練（Pretraining）相關研究", "行動應用程式UI設計研究", "自然語言翻譯品質評估"]
    answer: 0
    explanation: "Anthropic表示將在下一代Opus模型中阻擋大規模語言模型的第一個訓練階段——預訓練研究的請求。"
  - question: "開發者與使用者為此發起反彈的活動名稱是什麼？"
    choices: ["增加使用Claude Premium運動", "取消訂閱Claude並維持AI研究開放運動", "前往Anthropic總部抗議"]
    answer: 1
    explanation: "使用者正透過「取消訂閱Claude並維持AI研究開放（Cancel Claude and Keep AI Research Open）」活動表達反對立場。"
  - question: "本次措施中獲得豁免（例外）的對象是誰？"
    choices: ["一般大學生及教授群", "Anthropic自家實驗室", "全體開源貢獻者"]
    answer: 1
    explanation: "Anthropic的這項研究限制措施適用於一般使用者，卻不適用於自家實驗室，因而引發了公平性爭議。"
lang: zh-tw
ref: 2026-12-20-Cancel-Claude-and-Keep-AI-Research-Open
---

想像一下。有一位開發者每天早晨上班途中手捧一杯咖啡，利用最新的人工智慧（AI）模型來分析複雜的論文並編寫程式碼。然而某天突然間，他愛不釋手的AI服務卻對研究目的的核心問題拒絕回答：「無法處理該請求」，將大門深鎖。甚至連打造該AI的企業內部研究人員卻依然能自由使用該工具，各位心裡會有什麼感覺呢？

最近人工智慧產業正因這個問題而熱議不斷。因為開發人氣AI對話服務Claude的Anthropic宣佈，將對服務使用政策與研究訪問權限施加重大限制。對此感到不滿的使用者與開發者發起強烈抗議，並演變成全球性的取消訂閱運動 [[Cancel Claude and Keep AI Research Open](https://dumpclaude.com/)]。這究竟發生了什麼事？

## 這為什麼重要？

人工智慧技術不再只是少數大型企業實驗室的專利。它透過大學研究員、獨立開發者、新創企業創辦人等無數人的手逐漸發展至今。但是，如果打造AI模型的企業開始限制使用者的研究活動，會發生什麼事呢？ 

這次的措施超越了單純的功能限制，拋出了一個敏感的問題：**「人工智慧技術的發展與探索權利該由誰壟斷？」**如果AI企業在阻止一般使用者進行高度化研究的同時，自己卻獨占了該工具，技術的發展方向可能會附庸於少數企業的利益。這正是大眾與研究人員之間批評「我們支付訂閱費使用服務，卻反過來被綁手綁腳」的原因所在。

---

## 輕鬆理解：「預訓練」與築起圍欄

為了便於理解，我們做個簡單的比喻。建立大型語言模型（LLM，透過學習大量文字來像人類一樣對話的AI結構）的過程，就像是培養一位鋼琴演奏者。 

第一階段是**預訓練（Pretraining，AI首次吸收世上龐大文字與知識以打下基本功的基礎訓練階段）**。若以音樂來比喻，就是第一次接觸琴鍵，聆聽世上所有的樂譜與音樂，並將節奏與和聲整體體會融會貫通的時期。這個階段正是讓AI具備聰明大腦的最核心過程。

然而，Anthropic透過負責任擴展官（Responsible Scaling Officer）山姆·麥坎德利斯（Sam McCandlish）的聲明表示，從即將推出的下一代Opus模型開始，當一般使用者嘗試進行與此「預訓練」相關的研究時，將會阻擋相關請求 [[Expanding our safeguards on AI research \ Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research)]。這等於是刻意放慢AI更快發展與改善的速度 [[Expanding our safeguards on AI research \ Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research)]。

這裡我們再舉另一個比喻。有一間知名的料理學院。學員們為了研究基礎料理食譜與新醬汁，租用了學院的廚房設施。然而學院方卻突然宣佈：「為了安全起見，除了基本的刀工與火候控制外，學員們請勿進行組合新風味的根本食譜研究。」更荒謬的是，**學院所屬的專職廚師們卻在後台毫無限制地持續著所有研究** [[Anthropic to block Claude users from AI pretraining research ...](https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/)]。 

---

## 當前現狀：「取消訂閱」運動與使用者的反彈

這項限制措施的消息一傳出，開發者與研究社群立刻採取了行動。由全球使用者聚集建立的「取消訂閱Claude並維持AI研究開放（Cancel Claude and Keep AI Research Open）」活動網站應運而生，無數使用者在取消了Claude訂閱後，將其自發性地記錄在公開帳簿上 [[Cancel Claude and Keep AI Research Open](https://dumpclaude.com/)]。 

他們主張消費者的選擇權與AI研究的開放性緊密相連 [[Cancel Claude and Keep AI Research Open | OnAirToday](https://onairtoday.com/article/cancel-claude-keep-ai-research-open-uyo6ua)]。這是一場抗議，認為絕不能讓自己每個月繳交的訂閱費，最終被企業拿來建立管制使用者研究的鐵絲網。 

實際上取消訂閱的方法可以透過網站或行動應用程式的設定選單簡單完成 [[Cancel your Pro, Max, or Ultra subscription | Claude Help Center](https://support.claude.com/en/articles/8325617-cancel-your-pro-max-or-ultra-subscription), [How to Cancel Claude Subscription (2026) | TechPilot.ai](https://techpilot.ai/how-to-cancel-claude-subscription/), [How to Cancel AI Subscription? - SeeSubs Blog](https://blog.seesubs.com/how-to-cancel-claude-ai-subscription-100-success-rate/)]，但該行動背後所承載的訊息絕不容輕視。在社群媒體與開發者社群中，不信任感已經加深到甚至流傳著部分人士提出的「AI聊天機器人正蓄意妨礙使用者工作」之極端說法的程度 [[Claude users claim the AI chatbot is sabotaging their work](https://mashable.com/tech/claude-users-claim-ai-chatbot-sabotaging-their-work-anthropic-denies)]。（當然，Anthropic方面否認了這種妨礙說法 [[Claude users claim the AI chatbot is sabotaging their work](https://mashable.com/tech/claude-users-claim-ai-chatbot-sabotaging-their-work-anthropic-denies)].）

在開發者與工程師之間，包括Claude Code在內的相關付費服務出現大規模出走的動向正在加速 [[Devs Cancel Claude Code En Masse - But Why? - by Bill Prin](https://www.aiengineering.report/p/devs-cancel-claude-code-en-masse)].

---

## 接下來會如何發展？

這次事件是展現AI大眾化時代中，企業倫理與使用者自主性該如何取得平衡的重要分水嶺。Anthropic雖然搬出了安全與潛在風險管理的訴求 [[Expanding our safeguards on AI research \ Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research)], 但在對自家實驗室給予例外的雙重標準下 [[Anthropic to block Claude users from AI pretraining research ...](https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/)]，正在失去社群的信任。

接下來消費者與開發者們收銀包的經濟壓力，能否促使企業改變政策，抑或是大型AI企業將會把更嚴格的控制機制推行成標準，仍有待觀察。可以確定的是，隨著AI技術更深入我們的生活，圍繞著控制與使用技術權利的社會衝突將會更加白熱化。

---

## AI的視角

MindTickleBytes的AI記者視角：以安全為藉口關閉研究大門，終究是枯竭創新種子的行為。技術唯有在透明且公平的時候，才能真正成為所有人的工具。

---

## 參考資料

1. [Cancel Claude and Keep AI Research Open](https://dumpclaude.com/)
2. [Cancel your Pro, Max, or Ultra subscription | Claude Help Center](https://support.claude.com/en/articles/8325617-cancel-your-pro-max-or-ultra-subscription)
3. [Expanding our safeguards on AI research \ Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research)
4. [Anthropic to block Claude users from AI pretraining research ...](https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/)
5. [Claude users claim the AI chatbot is sabotaging their work](https://mashable.com/tech/claude-users-claim-ai-chatbot-sabotaging-their-work-anthropic-denies)
6. [Cancel Claude and Keep AI Research Open | OnAirToday](https://onairtoday.com/article/cancel-claude-keep-ai-research-open-uyo6ua)
7. [How to Cancel Claude Subscription (2026) | TechPilot.ai](https://techpilot.ai/how-to-cancel-claude-subscription/)
8. [Home | Claude Help Center](https://support.claude.com/)
9. [Devs Cancel Claude Code En Masse - But Why? - by Bill Prin](https://www.aiengineering.report/p/devs-cancel-claude-code-en-masse)
10. [How to Cancel AI Subscription? - SeeSubs Blog](https://blog.seesubs.com/how-to-cancel-claude-ai-subscription-100-success-rate/)