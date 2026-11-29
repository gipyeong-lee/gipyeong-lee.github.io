---
layout: post
title: "在佈滿灰塵的 CD-ROM 中復甦的 1995 年網際網路：由獨立開發者建立的獨立網頁檔案館「Archive95」"
description: "介紹數位考古學專案 Archive95，它從舊 CD-ROM 與瀏覽器快取中挖掘並還原了連自動爬蟲都無法記錄的 1996 年以前早期網頁。"
summary: "獨立檔案館 Archive95 的故事：從 37 張舊 CD-ROM 與備份磁碟中挖掘出自動網頁爬蟲時代之前、1996 年以前消失的網路歷史，並復甦了 26 萬多個頁面。"
tags: [網路歷史, 數位典藏, 網頁歷史, 檔案館95, 開源]
image: 2026-11-29-Show-HN-Archive95-an-independent-archive-of-the-early-web.jpg
image_alt: "象徵性地表現 1990 年代早期網頁在舊電腦螢幕中復甦出現的圖形"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "從一位開發者 5 年的執著中復甦了巨型平台與自動化演算法都曾錯過的 1990 年代早期網路純粹性來看，這不僅是一項技術成就，更是打撈人類被遺忘數位遺產的珍貴數位考古之旅。"
quiz:
  - question: "Archive95 與大型檔案館「Wayback Machine」的核心資料收集方式有何區別？"
    choices:
      - "透過網際網路自動爬蟲程式進行即時頁面收集"
      - "從舊 CD-ROM、網頁瀏覽器快取、備份磁碟中精確還原的資料彙整"
      - "使用者近期撰寫部落格文章的自動備份"
    answer: 1
    explanation: "Wayback Machine 主要依賴自動網頁爬蟲，而 Archive95 則是透過幾近手工的方式還原爬蟲出現前的 CD-ROM、瀏覽器快取、備份磁碟等建構而成的。"
  - question: "Archive95 開發者伊恩·埃德蒙茲（Ian Edmonds）指出保存工作面臨最嚴重空白並專注的時代是哪一個？"
    choices:
      - "2010 年智慧型手機普及之後"
      - "2000 年代網際網路泡沫破裂時期"
      - "自動爬蟲技術全面普及之前的 1996 年以前早期"
    answer: 2
    explanation: "在 Wayback Machine 的自動收集全面展開之前的 1996 年以前時期，歷史上的保存狀況非常脆弱，而 Archive95 正是專注於填補這段時期的空白。"
  - question: "Archive95 支援的獨特相容性功能之一是什麼？"
    choices:
      - "支援 1990 年代初期的復古網頁瀏覽器「Cello」等存取"
      - "支援最新虛擬實境（VR）設備專用 3D 渲染"
      - "利用人工智慧自動生成網站功能"
    answer: 0
    explanation: "Archive95 的設計不僅支援現代瀏覽器，還能容納 1990 年代初期出現的 Cello 等極早期網頁瀏覽器，理論上甚至支援 1991 年最初的 WorldWideWeb 瀏覽器存取。"
lang: zh-tw
ref: 2026-11-29-Show-HN-Archive95-an-independent-archive-of-the-early-web
---

# 連 Google 與 Wayback Machine 都不曾知道的 1995 年網際網路回來了？一位開發者的奇蹟般數位考古

大家是否曾想像過，在大約 30 年前，網際網路這個未知的全新世界首次向大眾展現其面貌時，人們究竟在看著怎樣的網頁呢？那時沒有智慧型手機，也沒有在搜尋框輸入一個單字就能湧現數億筆資訊的 Google。當時有一群人透過點擊電腦螢幕上畫有藍色底線的超連結（Hyperlink，點擊即可跳轉至其他文件的連接通道），探索著撥號數據機發出嗶嗶聲的另一端世界。

然而可惜的是，那個時代的網頁大多已消失得無影無蹤。因為就連我們今天在尋找網路過去面貌時最先想到的巨大數位圖書館 **Wayback Machine（自動收集並保存全球網站過去記錄的非營利數位儲存庫）**，也是在 1996 年前後才開始進行全面收集 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。那麼，在 1996 年之前、網頁剛萌芽的那段純真年代的記憶，是否已經永遠消失在數位黑暗中了呢？

令人驚嘆的是，一位開發者堅持不懈的執著將這段被遺忘的歷史從墳墓中挖掘並復甦了。開發者伊恩·埃德蒙茲（Ian Edmonds）從 2021 年起花費約 5 年時間，徹底翻找了被拋棄的舊電腦零件、骨董 CD-ROM 與被遺忘的備份磁碟，並向大眾公開了還原 26 萬 8,205 個早期網際網路網頁與媒體檔案的獨立網頁檔案館 **「Archive95」** [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/), [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]。這項令人驚嘆的獨立網頁檔案館專案並非由巨型企業或政府機構所建立，而是由單一獨立個人所完成，在此為您淺顯易懂地介紹其全貌。

---

## 這為什麼重要？ (Why It Matters)

我們常習慣相信「一旦上傳到網路上的東西就絕對不會被刪除」。但從技術角度來看，這只說對了一半。相反地，網際網路其實是人類發明的所有記錄媒介中最容易被刪除與破壞的脆弱空間。伺服器費用付不出而導致電源關閉、網域合約到期，或是營運者格式化硬碟的瞬間，其中包含的文章與照片便會飛灰煙滅。學界將此稱為**「數位消滅」**，或是過去資料全面流失導致日後無法回顧歷史的**「數位黑暗時代」**。

當然，由網際網路檔案館（Internet Archive）營運的 Wayback Machine 等優秀專案確實存在 [[InternetArchive: Digital Library of Free & Borrowable Texts, Movies...](https://archive.org/)]。然而，Wayback Machine 的運作原理基本上根植於**自動爬蟲（Automated Crawler，自主讀取網頁文件並沿著連結自動複製儲存的機器人程式）** [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。也就是說，機器人在網路世界中忙碌穿梭，像拍照記錄當前開啟的門扉一樣的方式。

問題在於自動爬蟲全面普及之前的 **1996 年以前網頁** [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。在那個時期，幾乎沒有自動抓取網頁文件的機器人系統，使用網路的人數也寥寥無幾。因此，從 1991 年最初的網頁登場到 1995 年為止的網站，要麼未被 Wayback Machine 的雷達網捕捉到，要麼即便捕捉到了，其資料也僅僅是極小的一部分 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。 

Archive95 之所以能帶給我們深刻的共鳴，原因正在於此。主流檔案館未能觸及或技術上無法記錄的那段時期空白，是透過非自動化程式、純粹的**「手工資料挖掘」**來填補的 [[About Archive95](https://archive95.net/about), [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。這等於是終於填滿了那本證明網際網路這棵巨樹之根如何延伸的失落歷史書的第一頁。

---

## 簡單易懂的解釋 (The Explainer)

究竟那些早已消失的網址，如何在 30 年後的今天被復甦呢？為了不熟悉技術的朋友們，我們將透過兩個親切的比喻來解釋。

### 1. 街景拍攝車輛 vs 挖掘閣樓相簿

比喻來說，Wayback Machine 與 Archive95 的區別可以比擬為**「街景拍攝車輛」**與**「挖掘閣樓相簿」**。

Wayback Machine 就像是最新的街景車，車頂架著相機，定期在整個城市的街道上巡邏並拍攝街景。自車輛開始行駛的 1996 年之後，街區的面貌相對密集地以照片形式保留了下來。然而，在該車輛問世之前、1995 年以前的巷弄風景，無論怎麼翻找都不可能被拍在那台相機裡 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

相反地，打造 Archive95 的伊恩·埃德蒙茲沒有拿著相機去街上巡邏，而是翻找了面臨拆遷的舊房屋閣樓與跳蚤市場。在 1990 年代中期，由於網際網路速度太慢，人們會將網頁內容、有用的軟體或網路型錄整張燒錄到 **CD-ROM** 中，作為電腦雜誌的附錄發放或販售 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/), [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]。此外，當時人們使用的電腦硬碟角落裡，也靜靜地沉睡著為了再次快速顯示使用者造訪過的頁面而儲存的 **瀏覽器快取（Browser Cache，網頁瀏覽時下載的臨時檔案儲存庫）** 與備份磁碟 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/), [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]。

開發者取得了這些被拋棄的 CD-ROM 與佈滿灰塵的備份磁碟共 37 個來源，將其中如冷凍人般凝結的網頁檔案與圖片一一取出並進行還原 [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]。雖然街景相機錯過了，但卻找回了鮮明地印在某人舊相簿中的 1990 年代初期真實風景。

### 2. 像拼湊破碎陶器般還原的 26 萬個數位碎片

這樣挖掘出來的資料不只是單純收集舊檔案的壓縮檔。網頁不僅包含文字，還結合了背景圖片、圖標、通往其他頁面的超連結等複雜結構。30 年前的快取檔案或 CD-ROM 中的資料，經常發生連結網址損壞或檔案名稱混淆的情況。

伊恩·埃德蒙茲就像博物館研究員拼湊破碎白瓷碎片一樣，精確地還原了這些破碎的檔案 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。藉此復活的檔案高達 **26 萬 8,205 個** [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine), [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

---

## 想像一下：如果搭乘時光機進入 1995 年的網際網路？

讓我們在腦海中勾勒出具體的情境。

> **想像一下。**  
> 那是 1995 年某個深秋的傍晚。坐在灰色的厚重螢幕前，聽著 Windows 95 的開機聲音。拆開從電腦店買來的雜誌背後塑膠包裝，將閃爍著銀光的附錄 CD-ROM 放入光碟機中。光碟機發出「嗡嗡」聲開始運轉，螢幕畫面上打開了原色粗糙按鈕與灰色背景的網頁瀏覽器。  
> 
> 當時的人們會發布什麼樣的文章呢？那是一個還沒有華麗影片、沒有閃爍 Flash 動畫的時代。大學研究人員上傳樸實的研究介紹文章、剛踏入網路世界的同好們純粹的自我介紹、用粗糙的表格（Table）標籤整理自己喜愛的音樂樂團專輯發行消息的頁面，填滿了整個螢幕。

只要造訪 Archive95 網站，就能體驗到彷彿搭乘時光機回到 30 年前那一刻的感受 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

---

## Archive95 網站包含了哪些特別的功能？

如果只是單純把檔案堆在倉庫裡，這項專案絕對不會獲得全球開發者社群的熱烈讚賞。開發者親自開發了精密的 기능，讓使用者無論是在現代網頁上，甚至是透過 30 年前的舊方式，都能夠探索這筆龐大的紀錄 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

1. **全文檢索（Full-text Search 工具）**  
   這不是那種若不知道過去網站網址就無法查詢的簡單清單。它具備搜尋功能，只要在搜尋框中輸入文件內文包含的特定單字、人名或事件等，就能立即找出包含該文字的 1990 年代初期網頁 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

2. **依網域分類的目錄瀏覽器（Directory Browser）**  
   這是一個有條理的瀏覽器，可以像打開資料夾一樣，按當時存在的網站網域網址依序探索內容 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

3. **這個頁面是誰連結的？反向連結檢視器（Backlink Viewer）**  
   當存在某個特定網頁 URL 時，這項功能可以追溯當時其他哪些網站曾推薦並建立該網址的連結 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。藉此，我們可以直觀地理解 1990 年代初期的網民是以什麼路徑在網路上航行、網站之間的互聯網生態系。

4. **連 30 年前的元祖瀏覽器也能存取！（復古瀏覽器相容性）**  
   這是本專案在技術上最令人驚嘆的亮點之一。由於現代網頁伺服器需要安全標準（HTTPS 等）與最新技術規格，因此使用 1990 年代初期所使用的古代瀏覽器程式根本無法進行存取。  
   然而，Archive95 的設計不僅支援 1990 年代初期出現的傳奇圖形瀏覽器 **「Cello（切洛）」**，理論上甚至能直接連線至提姆·柏內茲-李（Tim Berners-Lee）於 1991 年製作的第一款瀏覽器 **「WorldWideWeb」** 來存取伺服器 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。根據開發者的說明，全球除了歷史檔案網站之一的 `floodgap.com` 之外，幾乎找不到第二個支援此類極早期復古瀏覽器存取的網站 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

此外，為了讓其他研究人員與開發者也能自由研究並利用這套系統，開發者將網頁伺服器程式碼以**開源（Open Source，將作為程式設計圖的原始碼免費且透明地公開給大眾的方式）**的形式公開在 GitHub 上 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

---

## 當前狀況 (Where We Stand)

Archive95 自 2021 年啟動以來，經過了不斷的試錯與改進過程，開發者伊恩·埃德蒙茲表示，過去這一年終於完成了堅固且穩定的技術基礎 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

目前 Archive95 所保存的規模如下：
- **保存的總頁面與媒體檔案數**：26 萬 8,205 個 [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine), [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]
- **挖掘所利用的資料來源**：37 個獨立的舊 CD-ROM、快取儲存庫與備份媒體 [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)]
- **遠端備份資料保存**：本專案的資料亦同時備份並連結至全球最大數位圖書館 Internet Archive 的資料儲存庫目錄中，獲得妥善安全地保存 [[archive95-web-data directory listing](https://archive.org/download/archive95-web-data/)]。

然而，客觀上的限制也確實存在。這個專案並未涵蓋 1990 年代初期存在的「所有」網頁。由於它是精確還原了從 37 個特定來源中物理倖存下來的資料，因此未被包含在這些來源中的當時無數其他網站，仍舊是未知的領域 [[Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine), [Data Sources - archive95.net](https://archive95.net/sources/)]。開發者也坦言，這個專案並非旨在完全取代現有的巨大 Wayback Machine，而是期盼成為一個值得信賴的**「輔助備份與夥伴（Companion/Backup）」**，用以填補 Wayback Machine 觸及不到的領域 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

---

## 未來發展如何？ (What's Next)

隨著 Archive95 廣為人知，數位保存領域正吹起一股清新的清風。本專案的最終目標非常明確。

第一，**擴大人類對 1996 年以前、歷史上記錄保存展現最大脆弱性的早期網際網路之集體理解** [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。在網際網路商業化之前，對於研究充滿學術目的與純粹好奇心的早期網頁社群溝通方式與文化形態的歷史學家與研究人員來說，這座檔案館將成為極為珍貴的一手史料。

第二，**建立降低對巨型單一儲存庫依賴的獨立檔案館生態系**。無論多麼巨大的公共圖書館，也無法完全免於技術故障、駭客攻擊或火災等威脅。像 Archive95 這樣透過不同來源與方式保存資料的獨立專案越多，人類的數位遺產就能受到更安全、更穩固的保護 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

第三，持續擴展古代瀏覽器模擬與資料挖掘。開發者正持續進行研究，以成功實現尚未完全實作的 1991 年最初 WorldWideWeb 瀏覽器模擬，並計劃持續增添藏匿於全球各地的其他復古資料來源 [[Show HN: Archive95, an independent archive of the early web](https://archive95.net/)]。

---

## AI 的視角 (MindTickleBytes AI 記者視角)

雖然我們今天所面對的網際網路是由華麗的演算法與龐大的平台企業所支配，但 30 年前網頁的第一頁，卻充滿了個人想要分享知識並彼此連結的純樸熱情。

一位開發者花費 5 年時間，像用鑷子夾起般復甦了被遺棄的 CD-ROM 與佈滿灰塵的快取碎片的 Archive95，溫暖地照亮了被便利自動化技術陰影所掩蓋的數位歷史盲區。這項專案默默地證明了：無論技術多麼耀眼地發展，最終守護過去珍貴記憶並傳遞至未來的力量，並非來自機器的演算法，而是源自某個人的執著與愛。

---

## 參考資料

1. [Show HN: Archive95, an independent archive of the early web](https://archive95.net/)
2. [Archive95 preserves 268,205 early web pages and media from 37 ...](https://runtimewire.com/article/one-developer-rebuilt-268-205-early-web-pages-from-cd-roms-the-wayback-machine)
3. [About Archive95](https://archive95.net/about)
4. [Data Sources - archive95.net](https://archive95.net/sources/)
5. [InternetArchive: Digital Library of Free & Borrowable Texts, Movies...](https://archive.org/)
6. [archive95-web-data directory listing](https://archive.org/download/archive95-web-data/)