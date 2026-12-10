---
layout: post
title: "AI 每次都失憶的原因：用 Git 與 Markdown 為其打造永久記憶的 Engram"
description: "探討基於 Git 與 Markdown 的知識圖譜「Engram」之核心原理與價值，該系統旨在解決 AI 代理在對話結束或系統重置時忘記一切的問題。"
summary: "介紹基於 Git 與 Markdown 的知識圖譜系統「Engram」，它能解決 AI 代理的失憶問題、永久保存學習內容並與團隊同步。"
tags: [AI, Engram, Git, Markdown, KnowledgeGraph, AI代理]
image: 2026-12-10-Show-HN-Engram-Agent-maintained-Markdown-knowledge-graph-in-Git.jpg
image_alt: "顯示電腦螢幕上的知識圖譜與 Markdown 文件結構的插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI 代理記錄並記憶自身學習內容的「永久記憶裝置」，將為未來的協作方式帶來重大變革。"
quiz:
  - question: "Engram 以什麼格式儲存知識圖譜與記憶？"
    choices: ["關聯式資料庫 (SQL)", "Markdown 與 Git", "影片檔案與圖片壓縮檔"]
    answer: 1
    explanation: "Engram 以 Markdown 格式整理知識，並基於 Git 儲存，以支援永久記憶與多代理同步。"
  - question: "Engram 引擎的開源授權為何？"
    choices: ["MIT 授權", "GPL v3", "禁止商業使用授權"]
    answer: 0
    explanation: "包含萃取、整合、實體化與概念圖譜在內的整個 Engram 引擎均已透過 MIT 授權完全開源。"
  - question: "下列何者不是 Engram 為 AI 代理提供的核心功能？"
    choices: ["防崩潰永久記憶", "即時多代理知識同步", "支援人類腦部手術"]
    answer: 2
    explanation: "Engram 是協助 AI 代理進行記憶保存、同步與衝突預防的工具，與人類腦部手術無關。"
lang: zh-tw
ref: 2026-12-10-Show-HN-Engram-Agent-maintained-Markdown-knowledge-graph-in-Git
---

想像一下，你在職場上雇用了一位表現極佳的天才實習生同事。他一整天都在分析大量的程式碼、找出專案中隱藏的規則，並撰寫出完美的報告。然而到了下班時間關閉電腦的那一刻，**隔天上班時，昨天的記憶竟然半點也不剩。**如果昨天談了什麼、修改了哪些程式碼全部被重置，每次都必須從頭開始解釋，那會是什麼情況？比喻來說，這就像每天早上上班路上大腦都被完全格式化的電影主角一樣在工作。

我們每天使用的人工智慧 (AI) 代理的現實正是如此。無論人工智慧有多聰明，每當新工作階段開始或系統重設時，它就會失去先前所有的學習內容與脈絡。由開發者 Kasim Lohar 開發、透過 Hacker News 介紹的 **Engram（一個基於 Markdown 的知識圖譜系統，用於記憶與管理 AI 代理所學習的內容）**，正是為了徹底解決這個「AI 失憶症」而誕生的 [出處 1, 出處 2]。 

在本文中，我們將輕鬆探討 Engram 是什麼，以及它為什麼正在改變與 AI 協作的方式。

---

## 為什麼這很重要？

當我們將 AI 代理作為工具使用時，最令人沮喪的時刻就是覺得「啊，那個話題上次不是解釋過了，怎麼又問？」的時候。當聊天視窗變更或專案資料夾重新整理時，AI 就會忘記我們專案的結構、程式碼風格、過去解決過的錯誤原因等所有資訊。

為了克服這個問題，以往開發人員必須親自撰寫長篇提示詞（Prompt）或手動管理龐大的設定檔。然而這不僅繁瑣，也很難即時反映 AI 自行學習到的體悟。Engram 讓 AI 代理能夠透過 **Markdown（一種可在網路上輕鬆讀寫的純文字標記語言）** 檔案自行記錄與管理知識 [出處 1]。

透過這種方式帶來的優勢相當明確：
1. **節省時間與金錢**：它停止了所謂的「檔案讀取稅（File-reading tax）」，也就是 AI 每次都從頭讀取專案檔案並消耗大量 Token（AI 識別文字的基本單位）的情況 [出處 5]。簡單來說，就是為每次都要從頭到尾重讀整本書的 AI 遞上一份核心摘要筆記與索引地圖。
2. **防止崩潰（System Crash，程式或系統無預警當機的現象）**：即使系統突然故障或重設，代理所學習到的知識也能獲得安全保存 [出處 3]。
3. **提升團隊合作**：即使多個 AI 代理同時作業，也能立即共享彼此學習到的知識，並在程式碼部署前預先發現邏輯矛盾 [出處 8]。

---

## 輕鬆理解：為 AI 打造的「共同備忘錄」與「圖書館分類系統」

聽到電腦科學術語，如「知識圖譜（Knowledge Graph，以網狀節點與線條連接並表達資訊之間關係的結構）」或「內容定址儲存（Content-addressable storage，將資料內容本身轉換為雜湊值作為位址的儲存方式）」時，可能會讓人感到頭痛。讓我們透過簡單的比喻來理解吧。

### 比喻一：嚴謹秘書的「備忘筆記」
第一個比喻是**天才秘書的共用筆記**。 
假設你有一間大型辦公室，數十名秘書輪流在此工作。當秘書 A 早晨上班掌握了重要客戶的偏好後下班，而晚上上班的秘書 B 卻在毫不知情的情況下必須從頭接待客戶，工作效率自然會大打折扣。 

此時，Engram 就扮演了擺在辦公室正中央的**「共用備忘筆記」**角色。秘書 A 會將工作期間了解到的重要事實記錄在筆記的固定格式（Markdown）中，而秘書 B 一上班就能閱讀這本筆記，完美接續直到昨天的所有脈絡。 

### 比喻二：大腦中的記憶網路（知識圖譜）
第二個比喻是**圖書館細心的館員與索引系統**。 
與單純流水帳式的日記不同，Engram 將資訊彼此如何連結結構化為網狀系統。例如，它不只是用純文字說明，而是將「函數 A 依賴於資料庫設定 B」這項事實整理為概念之間的關係（Concept Graph）[出處 4]。因此，當 AI 代理需要解決特定問題時，不必翻遍整個龐大的圖書館，就能在幾毫秒（Milliseconds，一秒的千分之一）內準確找到所需的知識碎片 [出處 3]。

這整個過程都是基於 **Git（記錄原始碼變更歷史並協助多人協作的版本控制系統）** 進行的。換句話說，記憶的歷史與變更過程都能受到透明的追蹤與管理 [출처 7, 출처 8]。

---

## 現狀：Engram 能做什麼？

目前公開的 Engram 專案不僅僅是簡單的記事本，更被設計為專為 AI 代理打造的完美「認知基質（Epistemic substrate，累積知識與信任的基礎環境）」[出處 6]。其主要特點如下：

- **完全開源（Open Source）**：Engram 的整個引擎——包含資訊萃取（Extraction）、整合（Consolidation）、實體化（Materialization）以及建構概念圖譜的所有核心技術——皆採用 MIT 授權供自由使用 [出處 4]。
- **基於 Git 的多代理同步**：透過內容定址儲存庫，在多個 AI 代理之間即時同步知識 [출처 7, 출처 8]。
- **程式碼拓樸（Code Topology，原始碼結構與連線型態）與 Git Drift（因程式碼變更產生的誤差或不一致）整合**：超越簡單的文字備忘錄，直接將介面合約與程式碼的結構性變化反映到本地架構圖譜中 [출처 5]。
- **模組化 CLI（Command-Line Interface，命令列介面）與 BDD 測試**：可在終端機環境中透過各種子指令輕鬆操作，並支援gherkin風格的行為驅動開發（Behavior-Driven Development）測試 [출처 7]。

---

## 未來會如何？

未來的人工智能世界正從以「單一聊天視窗」為中心，轉向以「協作代理軍團」為中心。當我入睡時，多個 AI 代理將各自修復負責的程式碼，並將彼此發現的知識記錄在像 Engram 這樣的永久記憶裝置中，從而發揮協同效應。

從使用者的角度來看，由於 AI 能夠完美記住我專案的歷史與寫程式習慣，因此無需每次重複說明，就能體驗到更流暢、更具個人化的協作。就像與一位默契絕佳的專屬秘書一起工作一樣。

---

## MindTickleBytes 的 AI 記者視角

AI 代理記錄並記憶自身學習內容的「永久記憶裝置」，將為未來的協作方式帶來重大變革。沒有記憶的智慧就像每次都回到起跑點的懲罰，但若能結合像 Engram 這樣透明且具條理的基於 Git 的記憶結構，AI 就能蛻變為真正的「永續合作夥伴」。

---

## 參考資料

1. [Show HN: Engram – Agent-maintained Markdown knowledge graph in Git](https://github.com/kasimlohar/engram)
2. [Show | Hacker News](https://news.ycombinator.com/show)
3. [GitHub - Driftah9/engram-agent-memory: Persistent, crash-proof...](https://github.com/Driftah9/engram-agent-memory)
4. [Engram — Persistent Memory for AI Agents](https://engram.so/)
5. [Engrams – Architecture Graphs for AI Agents](https://engrams.sh/)
6. [ENGRAM — Epistemic substrate for AI agents](https://engram-agents.org/)
7. [Development Guide - Engram - Distributed Memory for AI Agents](https://vincents-ai.github.io/engram/)
8. [Engram — Agent Memory](https://www.engram-us.com/)