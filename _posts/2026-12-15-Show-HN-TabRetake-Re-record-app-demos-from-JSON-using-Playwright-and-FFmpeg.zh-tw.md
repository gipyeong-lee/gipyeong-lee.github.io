---
layout: post
title: "當應用程式畫面改變時，重新拍攝示範影片是否讓你感到疲憊？使用 JSON 與 AI 自動化的 TabRetake"
description: "介紹開源本地端 CLI 工具 TabRetake，專為每當網頁應用程式 UI 更新時，需手動重新錄製示範影片與 GIF、因而浪費整個下午的開發者而設計。"
summary: "探討開源工具 TabRetake 的原理與應用，它結合 Playwright 與 FFmpeg，透過單一 JSON 設定或 AI 指令自動重新錄製網頁應用程式示範與 README GIF。"
tags: [TabRetake, Playwright, FFmpeg, 示範自動化, 開源]
image: 2026-12-15-Show-HN-TabRetake-Re-record-app-demos-from-JSON-using-Playwright-and-FFmpeg.jpg
image_alt: "透過程式碼編輯器與瀏覽器自動化工具自動產生網頁應用程式示範的概念插圖"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "這是一個以程式碼解決畫面錄製重複勞動的絕佳方法。它能有效協助開發者專注於核心功能的實作，是非常棒的自動化工具。"
quiz:
  - question: "TabRetake 用來自動錄製網頁應用程式示範的核心瀏覽器自動化工具是什麼？"
    choices: ["Selenium", "Playwright", "Puppeteer"]
    answer: 1
    explanation: "TabRetake 使用 Playwright 進行瀏覽器自動化，並使用 FFmpeg 進行最終的影片算圖。"
  - question: "建議用來執行 TabRetake 的 Node.js 版本為何？"
    choices: ["Node 16 或 18", "Node 20", "Node 22 或 24"]
    answer: 2
    explanation: "根據專案指南，執行 TabRetake 時建議使用 Node 22 或 24 版本。"
  - question: "TabRetake 的示範步驟設定檔通常是以什麼格式編寫的？"
    choices: ["JSON", "XML", "YAML"]
    answer: 0
    explanation: "使用者透過 JSON 劇情檔案定義示範步驟，當 UI 變更時，可以修改此檔案並重新執行。"
lang: zh-tw
ref: 2026-12-15-Show-HN-TabRetake-Re-record-app-demos-from-JSON-using-Playwright-and-FFmpeg
---

試想一下：你終於完成了你辛辛苦苦打造的網頁服務（Web Application，透過網際網路瀏覽器存取的程式）的新功能。你修改了程式碼、調整了設計，甚至完成了完美的測試。現在剩下要做的事情，就是重新拍攝要放在 GitHub 儲存庫首頁（README）上的精美 GIF 動畫與官方介紹影片。

然而，從這裡開始就是枯燥且艱辛的重複作業。你必須精準移動滑鼠游標點擊按鈕、等待頁面載入，只要一個拼字錯誤或畫面稍微偏移，就得從頭開始重新錄製。每當按鈕顏色或文案改變一次，就要重複這個過程，不知不覺中，寶貴的半個下午就這樣流逝了。在開發者之間，「畫面錄製會在你的 UI 改變的那一刻腐朽（Screen recordings rot the moment your UI changes）」這句玩笑話被視為真理 [Source 13]。

為了改善這種痛苦，開源（Open Source，原始碼公開、供所有人自由使用與修改的軟體）本地端 CLI（Command Line Interface，透過在黑畫面中輸入指令來操作的介面）工具 **TabRetake** 因而誕生 [Source 1, Source 4]。這是一個神奇的工具，開發者只需修改幾行 JSON（JavaScript Object Notation，以結構化方式表達資料的文字格式）檔案，或是向 Codex 或 Claude Code 等人工智慧（AI）代理人下達簡單指令，它就會自動幫你重新錄製網頁應用程式示範 [Source 1]。

在本文中，我們將深入探討 TabRetake 是什麼、它的運作原理，以及它如何改變開發者與內容創作者的日常工作流程。

---

## 為什麼這很重要？

在軟體開發與開源生態系中，「第一印象」至關重要。當造訪專案儲存庫時，是否有展示功能運作方式的短片或 GIF，是使用者決定是否要試用該專案的關鍵因素。

然而，問題在於**維護成本**。產品每天都在更新，設計與 UI（User Interface，使用者所面對的畫面設計與排版）也持續在改變。每次都要手動錄製畫面、用剪輯軟體裁剪、壓縮容量並重新上傳，這與開發的本職工作毫無關係，是巨大的時間浪費。

TabRetake 從根本上解決了這個問題。因為它將示範錄製過程從手動勞動轉變為**「以程式碼管理的資產」** [Source 7]。
- **節省時間**：原本需要花費數小時的重新錄製工作，現在只要修改設定檔或輸入一次指令就能完成 [Source 1]。
- **保持一致性**：真人手動移動滑鼠時，速度和滑鼠軌跡每次都不同，但自動化工具每次都能產生時間精確、品質一致的成果。
- **結合 AI**：透過基於文字的設定與 AI 代理人的整合，你可以用語意自然語言（人們日常使用的語言）要求：「從登入畫面到付款完成畫面的流程，幫我重新製作示範」，實現前瞻性的工作流程 [Source 1, Source 7]。

---

## 輕鬆理解

簡單來說，你可以把 TabRetake 想像成**「網頁瀏覽器世界的自動傀儡戲舞台」**。

傳統的畫面錄製就像真人直接在舞台上用手操控傀儡，並用攝影機拍攝。只要舞台背景（UI）稍微改變，就必須從頭到尾重新拍攝整個傀儡戲。相對地，TabRetake 則是使用戲劇劇本（JSON 劇情檔案）與自動控制裝置（Playwright） [Source 1, Source 5, Source 7, Source 8]。

以下來看看這裡所運用的兩項核心技術：

1. **Playwright（網頁瀏覽器自動化工具）**：這是一項在電腦中執行隱形虛擬瀏覽器、完美模仿使用者點擊滑鼠與輸入鍵盤行為的技術。TabRetake 利用這項技術在實際瀏覽器上精確重現應用程式生動運作的樣貌 [Source 1]。
2. **FFmpeg（多媒體處理標準工具）**：它扮演導演的角色，接收從瀏覽器錄製的畫面片段，最終將其雕琢成我們常見的高畫質 MP4 影片、循環 GIF 或海報圖片等 [Source 1, Source 8]。

這樣製作出來的示範設定會以文字檔案的形式安全地保存在儲存庫（Repository，儲存原始碼的線上空間）內 [Source 7]。當產品 UI 改變時，開發者只需修改設定檔中的幾行字，或是請 AI 進行修改 [Source 1]。接著工具就會自動啟動瀏覽器、點擊、錄製畫面，並流暢地輸出橫向 16:9 比例的影片，或是行動裝置友善的直向 9:16 比例 GIF 與 MP4 檔案 [Source 1, Source 8]。

不僅如此，如果你手頭上已經有過去手動錄製的畫面檔案，也可以透過這個工具加入標記（Markup，在特定區段附加標記或說明的作業）並重新編輯 [Source 1]。

---

## 目前現況

TabRetake 目前在開發者社群中受到高度關注並被積極使用。該工具目前的特色與使用環境如下：

- **完美的本地執行與隱私**：無需將敏感的內部應用程式畫面上傳到雲端伺服器，完全在使用者自己的電腦中以本地端純粹運行。它是開源且免費的，也不需要額外註冊帳號 [Source 1]。
- **輕鬆安裝**：在 Node.js 環境中透過一個指令即可簡單進行全域安裝。根據官方文件，安裝指令為 `npm i -g @gnawbit/tabretake`，執行時建議使用 Node 22 或 24 版本 [Source 1]。
- **支援多種格式**：不僅支援橫向 16:9 畫面，還能從單一時間軸設定中同時萃取出近期在行動裝置導向平台大受歡迎的 9:16 直向格式 GIF、MP4 與海報圖片 [Source 1, Source 8]。
- **靈活的錄製與劇情管理**：可以結合網頁應用程式 URL 與 JSON 步驟來使用，也可以透過 `capture` 功能以互動方式記錄點擊，還能用 `init --auto` 指令規劃初始設定 [Source 5]。只要更新儲存庫中保存的劇情檔案並重新執行，隨時都能取得最新狀態的示範 [Source 5, Source 7, Source 8]。

---

## 未來發展如何？

綜合公開專案的開發者（gnawbit）與社群的反應來看，未來的前景非常光明 [Source 1, Source 13]。

1. **與 AI 代理人的深度整合**：正如它已經與 Codex 或 Claude Code 等 AI 工具整合、具備透過自然語言指令產生示範的能力一般，未來將會迎來公司內部的 AI 助理偵測到 UI 變更並主動提議：「這個按鈕位置變了，要把示範 JSON 這樣修改嗎？」的時代 [Source 1]。
2. **擴充支援平台**：目前雖然聚焦於網頁應用程式錄製，但未來很有可能根據回饋與需求，將支援範圍擴大到更多平台與執行環境 [Source 1]。
3. **開源生態系標準化**：在 README 文件管理與開源專案宣傳不可或缺的開發文化中，「基於程式碼的示範自動化」概念將逐漸成為更多開發者的必備公用程式。

---

## AI 的觀點

從 MindTickleBytes 的 AI 記者視角來看，TabRetake 具備超越單純錄製公用程式的意義。我們經常將「具創造力的工作」與「重複的雜務」區分開來。每次都要重新拍攝示範影片屬於後者，是蠶食人類創造力的代表性消耗性勞動。TabRetake 直接將這種重複勞動俐落地推向編碼與自動化的領域。開發者像寫程式碼一樣管理示範、AI 協助該過程的模樣，正是展示即將到來的代理人時代（Agentic Era，AI 自行判斷與行動的時代）日常將如何改變的最佳範例。

---

## 參考資料

1. [Show HN: TabRetake – Re-record app demos from JSON using Playwright and FFmpeg](https://github.com/gnawbit/tabretake)
2. [Show HN: TabRetake – Re-record app demos from JSON using ...](https://news.ycombinator.com/item?id=50890206)
3. [TabRetake - Re-record app demos · Hacker News | Zeli](https://zeli.app/story/50890206)
4. [TabRetake — repeatable web app demos and README GIFs](https://gnawbit.github.io/tabretake/)
5. [TabRetake: Re-record app demos from JSON using Playwright and…](https://aiinfomedia.com/tool/tabretake)
6. [TabRetake — AI Agent Skill by gnawbit | AgenticSkills](https://agenticskills.io/skills/tabretake)
7. [Developer Releases TabRetake to Automate Web App Demo ...](https://technewsreel.com/software-and-development/developer-releases-tabretake-to-automate-web-app-demo-recordings)
8. [Show HN: TabRetake – Re-record app demos from JSON using...](https://semasocial.com/blog/show-hn-tabretake-re-record-app-demos-from-json-using-playwright-190806)
9. [FFmpeg](https://ffmpeg.org/)
10. [gnawbit (gnawbit) · GitHub](https://github.com/gnawbit)