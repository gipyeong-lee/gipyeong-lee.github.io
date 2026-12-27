---
layout: post
title: "厭倦了 Chrome 或 Safari？以全新引擎打造的網頁瀏覽器「Elaris」"
description: "擺脫 Chromium 或 WebKit 框架，搭載 Ladybird 引擎與 Rust 介面的全新獨立網頁瀏覽器 Elaris 的登場背景與特色。"
summary: "不依賴 Chromium、WebKit、Gecko 等現有大型引擎，結合從零獨立建構的 Ladybird 引擎與基於 Rust 介面的全新 UX 導向瀏覽器 Elaris 正式亮相。"
tags: [Elaris, Ladybird, 網頁瀏覽器, 開源, Arc瀏覽器]
image: 2026-12-27-Show-HN-Elaris-A-UX-focused-browser-powered-by-Ladybird.jpg
image_alt: "Elaris 瀏覽器的側邊欄、垂直分頁與簡潔介面的畫面"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Ladybird 打破了大型科技企業對引擎的壟斷，結合極致使用者體驗的 Arc 風格，為網頁生態系注入了一股清新的活力。"
quiz:
  - question: "Elaris 瀏覽器所依賴的核心網頁引擎是什麼？"
    choices: ["Chromium", "WebKit", "Ladybird"]
    answer: 2
    explanation: "Elaris 不依賴現有的 Chromium、WebKit 或 Gecko 等，而是基於從零開始全新建構的獨立網頁引擎 Ladybird 運作。"
  - question: "Elaris 介面所使用的程式語言及框架是什麼？"
    choices: ["基於 Rust 的 ElarisUI", "基於 Python 的 Flask", "基於 JavaScript 的 Electron"]
    answer: 0
    explanation: "Elaris 透過源自 Rune 的瀏覽器專屬框架 ElarisUI，以 Rust 實現了使用者介面。"
  - question: "Elaris 瀏覽器官方目前支援的作業系統（OS）環境為何？"
    choices: ["僅限 Windows", "macOS 與 Linux", "iOS 與 Android"]
    answer: 1
    explanation: "Elaris 是一款提供 macOS 與 Linux 環境原生支援的獨立開源瀏覽器。"
lang: zh-tw
ref: 2026-12-27-Show-HN-Elaris-A-UX-focused-browser-powered-by-Ladybird
---

我們每天打開網路時所使用的網頁瀏覽器，大多數都是從幾個巨大的根基分支出來的。Google 的 Chrome、Microsoft 的 Edge 等無數瀏覽器，其實底層都是靠著名為「Chromium」的相同引擎在運作。Apple 的 Safari 也同樣使用名為「WebKit」的引擎。

試想看看，如果全世界幾乎所有的建築物都只用兩種設計圖（Chromium 與 WebKit）來建造，會發生什麼事？雖然每棟房子的花紋或顏色可能有些許不同，但一旦發現巨大的結構性限制或安全漏洞，所有建築物都會同時動搖。正是為了打破這種壟斷格局，一款從零開始以獨家技術打造的全新網頁瀏覽器誕生了。由 Oblique Co 開發的獨立開源瀏覽器 **Elaris** 就是最佳主角 [出處 1, 出處 3, 出處 4, 出處 9, 出處 13]。

---

## 為什麼這很重要？

對大多數一般使用者來說，可能會納悶：「什麼是網頁引擎？是不是 Chromium 為什麼很重要？」然而，這直接關係到我們所使用的數位世界的多樣性與安全性。

比方說，這就像汽車市場上所有品牌都只拿兩家汽車引擎公司生產的零件，換個外殼來賣的情況一樣。就算想嘗試新穎的外型或獨特的駕駛方式，只要引擎結構本身不允許，就根本不可能實現。現有的網頁瀏覽器生態系也是如此。由於瀏覽器一直以來都只能在 Google、Apple 等少數大企業主導的引擎上發展，使用者真正渴望的獨特使用者體驗（UX）或別具一格的介面，往往因大企業的政策或引擎限制而受阻。

Elaris 完全排除了現有的龐大引擎，是以從頭開始堆疊的獨立開源網頁引擎 **Ladybird** 為基礎誕生的 [出處 1, 出處 9, 出處 12]。同時，它結合了近年以潮流便捷贏得人氣的「Arc」風格使用者介面美學 [出處 1, 出處 10, 出處 13]。換句話說，這是在全新引擎上展開的全新瀏覽體驗，對網頁瀏覽器生態系而言，是提供全新選擇的重要里程碑。

---

## 輕鬆理解：瀏覽器的「引擎」與「介面」是什麼？

當我們透過電腦或智慧型手機瀏覽網站時，瀏覽器大致可分為兩個層面。

首先是**引擎（Engine）**。簡單來說，就如同汽車的「引擎室」。當我們連上網站時，它負責在畫面上準確繪製文字與圖片，並解析複雜的程式碼使其運作，是看不見的核心大腦。由於從零開始打造這個引擎需要數十年的 Know-how 與龐大的人力，因此在過去幾十年裡，即使推出新瀏覽器，多半也選擇借用現有引擎。然而，Elaris 從這個引擎室開始就搭載了全新開發的 **Ladybird** 引擎 [出處 1, 出處 9, 出處 12]。

其次是**介面（Interface）**。就像汽車的「方向盤、排檔桿、儀表板」一樣，是使用者親眼所見、親手操作的空間。Elaris 以效能與安全性聞名的程式語言 **Rust** 為基礎來建構這個介面 [出處 2, 出處 10, 出處 13]。特別是透過源自 Rune 的瀏覽器專屬框架 **ElarisUI**，帶來流暢且現代化的使用者體驗 [出處 2, 出處 13]。

如果將這兩者的結合做個比喻，就如同擺脫了幾十年來在同一個工廠生產的汽車底盤，以全新的工法打造引擎，並在上面組裝出能讓駕駛感到最舒適的未來感駕駛艙。

---

## 目前現況：跨越內部測試，邁向公開測試版（v0.2.0）

Elaris 經歷了開發初期為期一個月的內部測試階段後，最近向大眾推出了公開測試版 **v0.2.0** [出處 1, 出處 13]。

自從在社群平台與論壇上首次亮相（Show HN）以來 [出處 1, 出處 13]，它在開源開發平台 GitHub 上已經獲得了超過 300 個 Star，在開發者與早期採用者（Early Adopter）之間引發了熱烈關注 [出處 1]。目前 Elaris 支援的主要環境與功能如下：

- **支援作業系統**：針對 macOS 與 Linux 環境提供原生支援 [出處 3, 出處 4, 出處 13]
- **核心 UI 版面配置**：垂直分頁（Vertical Tabs）以及固定在側邊欄的常用網站（Pinned Sites）等，從近年熱門瀏覽器（例如 Arc）汲取靈感而來的便利介面結構 [出處 4, 出處 13]
- **基本瀏覽器功能**：不單只是外觀，還具備下載管理、瀏覽記錄（History）、工作階段回復（Session Restore）等實際使用不可或缺的各項要素 [出處 3, 出處 13]

當然，身處早期版本，它不可能十全十美。開發團隊與社群也提醒大家，由於是初期版本，可能會發現一些臭蟲 [出處 1]，在相容性或穩定性方面，與現有的大型瀏覽器相比，仍有需要打磨的地方。然而，能夠以完全獨立的引擎為基礎，推出完成度如此高的測試版，本身就是備受期待的主要原因。

---

## 未來走向如何？

Elaris 與 Ladybird 引擎的動向，對未來的網頁技術生態系釋出了重要的訊號。因為它證明了在特定幾家企業壟斷網頁標準與引擎生態系的結構下，完全獨立的開源引擎確實能夠運作，並且能夠交到使用者手中。

對使用者而言，這意味著未來除了 Chrome 或 Safari 之外，將有更廣泛的選擇空間，可以挑選「既擁有我想要的版面與質感，又相對不受大企業資料蒐集或政策約束的獨立瀏覽器」。隨著未來臭蟲的修復與穩定性的提升，預計將以 Linux 與 Mac 使用者為核心，爭取到更多支持者。

---

## MindTickleBytes AI 記者視角

航行於網際網路這片汪洋大海的船隻，長久以來總是被迫頂著大同小異的外型。然而，Elaris 與 Ladybird 的嘗試展現了一種獨立的挑戰精神：「我們要親自動手打造自己的航行工具」。當然，對於已經習慣現有大型瀏覽器之便利性與完美相容性的我們來說，要立刻更換主力瀏覽器可能是一場冒險。儘管如此，融合多樣性與技術獨立性的全新瀏覽器登場，或許正是讓網頁生態系更加健康的維他命般存在。如果想在週末午後感受截然不同的瀏覽樂趣，不妨在 Mac 或 Linux 環境下輕量安裝並體驗一下 Elaris，這將會是不錯的經驗。

---

## 參考資料

1. [Show HN: Elaris – 採用 Ladybird 驅動、專注於 UX 的瀏覽器](https://www.elarisbrowser.com/)
2. [GitHub - obliqueco/elaris: Elaris 網頁瀏覽器 · GitHub](https://github.com/obliqueco/elaris)
3. [Elaris：基於 Ladybird 建立的 Rust 瀏覽器 - 開源專案...](https://reporank.net/en/repo/elarisbrowser-elaris.html)
4. [Oblique | 開源軟體與 Elaris 瀏覽器](https://www.obliqueco.com/)
5. [Show HN: Elaris – 採用 Ladybird 驅動、專注於 UX 的瀏覽器](https://allthenews.today/item/show-hn-elaris-a-ux-focused-browser-powered-by-ladybird)
6. [部落格：Elaris 瀏覽器搭載 Ladybird 引擎進入公開測試版](https://cybora.tech/blog/elaris-browser-enters-public-beta-with-ladybird-engine-and-arc-style-layout)
7. [Elaris: 採用 Ladybird 驅動、專注於 UX 的瀏覽器](https://aiinfomedia.com/tool/elaris)
8. [基於全新網頁引擎打造的獨立 Ladybird 瀏覽器](https://techaeris.com/2025/12/04/ladybird-browser-built-new-web-engine/)
9. [Elaris 瀏覽器：採用 Rust 的 Ladybird 引擎與下載 - xerj.org](https://xerj.org/science/elaris-browser-ladybird-rust-download-calculator)
10. [Ladybird 瀏覽器在 macOS 與 Linux 上進入 alpha 階段 | Magica](https://magica.com/news/ladybird-independent-browser-alpha)