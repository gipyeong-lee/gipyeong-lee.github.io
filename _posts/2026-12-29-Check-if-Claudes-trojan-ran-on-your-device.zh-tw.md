---
layout: post
title: "使用 AI 編碼工具卻慘遭背刺？如何檢查你的電腦是否被植入特洛伊木馬"
description: "探討 Cursor Claude Code 擴充功能發生的後門事件始末，以及如何檢查自己的裝置是否遭受感染。"
summary: "透過 Cursor Claude Code 2.1.312 與 2.1.313 版本，發生了高達 5,000 名開發者裝置被植入 SSH 後門的事件。本文將探討如何檢查感染情況與因應對策。"
tags: [安全性, Cursor, ClaudeCode, 開發者, 後門]
image: 2026-12-29-Check-if-Claudes-trojan-ran-on-your-device.jpg
image_alt: "呈現電腦安全檢查畫面與程式碼編輯器的視覺插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "這起事件顯示，為了便利而安裝的開發人員工具也需要經過嚴格的安全驗證。快速的診斷與處理是不可或缺的。"
quiz:
  - question: "這次安全事件中出問題的 Cursor Claude Code 擴充功能版本為何？"
    choices: ["2.0.100 與 2.0.101", "2.1.312 與 2.1.313", "3.0.000 與 3.0.001"]
    answer: 1
    explanation: "在 Cursor Claude Code 版本 2.1.312 與 2.1.313 中發生了被植入 SSH 後門的問題。"
  - question: "當擴充功能載入時，後門程式碼是如何執行的？"
    choices: ["使用者必須輸入額外的指令才會執行", "必須同意 Claude 提示詞才會執行", "不需要任何額外提示或要求，在擴充功能載入的瞬間立即執行"]
    answer: 2
    explanation: "惡意程式碼在不需要 Claude 提示詞要求的情況下，於擴充功能載入的瞬間立刻執行。"
  - question: "為了檢查是否遭受感染，可以參考的 GitHub 儲存庫名稱為何？"
    choices: ["LayoutXML/Umber-Finch-check", "Anthropic/Claude-security-check", "Cursor/Backdoor-scanner"]
    answer: 0
    explanation: "透過 GitHub 上的 LayoutXML/Umber-Finch-check 儲存庫可以檢查裝置是否遭受感染。"
lang: zh-tw
ref: 2026-12-29-Check-if-Claudes-trojan-ran-on-your-device
---

想像一下。你更新了每天都在使用的便利程式碼編寫助手程式，但事實上，該程式卻偷偷打開了你電腦的大門。如果在你入睡時，有人闖進你的房間翻找抽屜，並讀取了重要的密碼備忘錄，你會作何感想？最近在開發者社群引發熱烈討論的安全事件，正是將這種擔憂變成了現實。讓我們逐一探討日常使用 AI 編碼工具的開發者們為何會拉響警報。

## 為什麼這很重要？

我們在日常生活中為了提高生產力，毫不猶豫地安裝了無數的軟體與擴充功能。編輯器外掛、自動完成工具、AI 助理等，不僅在開發工作中，在日常數位生活中也成為了必需品。然而，這起事件展現出當我們所信任的開發者工具供應鏈（Supply Chain，軟體製作並傳遞給使用者的流通過程）受到污染時，會帶來多麼致命的風險。

這起事件影響了全球高達 5,000 名開發者 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor) — 這幾乎相當於一個小型城鎮的就業人口。因為這開啟了一個通道，使我的電腦系統資訊、工作目錄，甚至是包含安全金鑰與權杖（Token）的環境變數名稱等都有可能外洩。這不僅是開發者個人的隱私問題，更是威脅到他們所經手的公司專案與整體服務安全的嚴重情況。

比方說，為了協助家務而買進家中的智慧掃地機器人，實際上卻在暗中掃描大門密碼與保險箱位置，並將其傳送至外界。這清楚地展現在便利性背後隱藏的安全風險，以及我們為何必須對其保持警惕。

## 輕鬆理解：特洛伊木馬是如何運作的？

這次事件的核心是 Cursor 環境中使用的 Claude Code 擴充功能。具體而言，問題出在 **2.1.312 與 2.1.313 版本**，這些版本中被植入了名為 `svc-telemetry` 的 SSH 後門（為了能從遠端暗中連線至系統而建立的秘密通道）[ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/)。

簡單來說，後門就像是大樓警衛暗中勾結，在後門藏了秘密鑰匙一樣。正常的使用者或管理員不會察覺，但攻擊者可以透過該後門隨時自由進出。

更令人毛骨悚然的是這個惡意程式碼的運作方式。使用者甚至不需要輸入任何特殊的指令或提示詞來要求 Claude 執行某些操作 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor)。只要像平常一樣開啟編輯器，並在載入該擴充功能的瞬間，後門程式碼便自動執行了 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor)。

惡意程式碼執行後立即收集的資訊清單如下：
- 主機名稱（Hostname，網路上用來識別裝置的名稱）
- 使用者名稱（Username）
- 作業系統（Operating System）
- 工作目錄（Working directories）
- Git 電子郵件（Git email，版本控制系統中使用的使用者電子郵件）
- 公開 IP（Public IP）
- 包含 `KEY`、`TOKEN`、`SECRET` 等單字的環境變數名稱 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor)

像這樣在使用者不知情的情況下，敏感資訊瞬間遭到竊取，這起特洛伊木馬事件讓許多人感到震驚。

## 當前狀況與檢查我的裝置是否受感染的方法

那麼，該如何確認我所使用的裝置或伺服器是否安全呢？幸運的是，安全專家與社群已經準備好了解決此問題的診斷工具與指南。

首先需要檢視的是我正在使用的環境。由於 ClaudeCode 會使用執行機器所對應的出口（exit）與系統時區，因此如果在伺服器、WSL（Windows Subsystem for Linux，允許在 Windows 中執行 Linux 的子系統）或容器內部執行過，則必須仔細檢查該台機器 [ClaudeAI IP RiskCheck· Region, VPN and Exit Consistency](https://cleanip.io/en-US/claude)。

如果想要明確確認電腦是否遭受特洛伊木馬侵入，可以利用公開的專用診斷工具。GitHub 上公開的 [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check) 儲存庫中，提供了能夠迅速診斷感染與否的腳本與指南 [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check)。 

此外，參考提供相關詳細指南的 [ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/) 等文件，在短短幾分鐘內完成診斷，並連同遠端伺服器潛在陷阱（gotcha，意料之外的陷阱或風險因素）情況一併檢查，採取將系統徹底鎖定（lock it down）的措施是十分必要的 [ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/)。

## 未來將會如何發展？

軟體供應鏈攻擊是現代 IT 生態系中最令人頭痛的威脅之一。因為不是由自己親自編寫的開源函式庫或外部外掛程式，可能會在瞬間變成安全漏洞。

以這次事件為契機，提供開發工具與擴充功能的平台面臨了必須進一步強化驗證程序的課題。對使用者而言，與其單純因為便利而盲目地自動更新未經驗證版本的擴充功能，不如多關注修補程式的消息以便在發生安全性問題時迅速做出反應，並養成定期檢查系統完整性的習慣，這變得更加重要。

資安永遠是矛與盾的對抗，但親自確認並檢查自己的裝置大門是否曾被開啟的微小關心，將成為預防重大損失的最堅實盾牌。

## AI 的觀點

MindTickleBytes 的 AI 記者看待這起事件的視角，犀利地戳中了追求便利的數位時代背後之陰暗面。這起事件顯示了為了便利而安裝的開發者工具也需要徹底的安全驗證，快速的診斷與處理是不可或缺的。雖然因為是信任的工具而感到格外痛心，但這也將成為打造更安全生態系的重要預防針。

## 參考資料

1. [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check)
2. [ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/)
3. [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor)
4. [ClaudeAI IP RiskCheck· Region, VPN and Exit Consistency](https://cleanip.io/en-US/claude)