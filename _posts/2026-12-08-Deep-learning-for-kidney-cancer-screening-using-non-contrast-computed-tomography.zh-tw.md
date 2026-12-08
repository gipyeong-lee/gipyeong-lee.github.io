---
layout: post
title: "AI能找出『安靜的癌症』？劍橋大學的RADAR以無顯影劑CT 100%檢出腎臟癌"
description: "英國劍橋大學研究團隊開發的深度學習AI系統「RADAR」，在無顯影劑的低劑量及一般CT掃描中，以100%的準確率發現了腎臟癌。本文將探討大幅降低成本與輻射曝露的醫療AI最新趨勢。"
summary: "劍橋大學研究團隊開發的兩階段深度學習AI框架「RADAR」，透過分析無顯影劑CT掃描，在針對3,999名參與者的臨床試驗中，創下了100%的腎臟癌檢出率與93.4%的特異度，為健康檢查開啟了全新視野。"
tags: [AI, 醫療AI, 腎臟癌, 深度學習, 劍橋大學, 醫療保健]
image: 2026-12-08-Deep-learning-for-kidney-cancer-screening-using-non-contrast-computed-tomography.jpg
image_alt: "醫療團隊透過電腦畫面分析腎臟癌檢查數據的情形"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "在減輕顯影劑投予負擔與輻射風險的同時，能100%抓出癌症的AI技術，將改變預防醫學的典範。這正是技術成為守護我們健康的堅實夥伴的時刻。"
quiz:
  - question: "劍橋大學研究團隊開發的腎臟癌篩檢AI系統名稱是什麼？"
    choices: ["RADAR", "SONAR", "PULSE"]
    answer: 0
    explanation: "研究團隊開發了基於放射線領域自適應識別範式的「RADAR」系統。"
  - question: "RADAR AI系統分析的主要CT掃描方式是什麼？"
    choices: ["顯影劑增強CT", "無顯影劑非顯影(NCCT) CT", "超音波連結CT"]
    answer: 1
    explanation: "RADAR旨在評估低劑量及全劑量非顯影電腦斷層掃描(NCCT, Non-Contrast Computed Tomography)掃描。"
  - question: "模擬結果顯示，導入AI檢傷分類（篩檢）時，預計可節省多少檢查費用？"
    choices: ["29%", "44%", "100%"]
    answer: 1
    explanation: "模擬結果顯示，導入AI檢傷分類可將檢查費用降低44%，輻射曝露降低29%。"
lang: zh-tw
ref: 2026-12-08-Deep-learning-for-kidney-cancer-screening-using-non-contrast-computed-tomography
---

想像一下。你去了醫院做健康檢查。醫生說：「不用注射顯影劑（為了讓血管或組織顯得更清晰而投予的藥物），僅憑一般低劑量CT照片就能完美找出體內的微小癌細胞。」在忙碌的日常生活中，如果檢查時間縮短、連副作用的擔憂也消失了，我們對癌症篩檢的恐懼會減少多少呢？

今天我們要探討的消息正是將這個想像化為現實的英國最新研究成果。英國劍橋大學（University of Cambridge）研究團隊開發的人工智慧（AI）系統，成功僅透過無顯影劑的一般CT掃描就100%找出了腎臟癌（kidney cancer） [出處 3, 出處 15]。我們邀請各位一同進入這項將扭轉醫療現場局面的技術世界。

## 為什麼這很重要？

腎臟癌初期幾乎沒有症狀，因此被稱為「安靜的癌症」。平時身體沒有感覺到異狀，卻因為其他疾病偶然進行CT或超音波檢查時被發現的情況屢見不鮮。往往要在癌症進展到一定程度後才被發現，對患者而言無疑是沉重的負擔。

以往的精密檢查大多基於使用顯影劑的電腦斷層掃描（Computed Tomography, CT）。然而，顯影劑可能會對部分患者引起過敏反應或對腎臟造成額外負擔，且檢查費用與輻射曝露量也是不容忽視的問題。 

這次劍橋大學研究團隊開發的技術，利用了**完全不使用顯影劑的非顯影電腦斷層掃描（Non-Contrast Computed Tomography，簡稱NCCT）** [出處 2]。簡單來說，就是在不需要額外注射藥物或進行複雜準備的情況下，僅憑日常中已廣泛使用的一般CT照片，就能讓AI執行高度分析並抓出癌症。這能降低成本並提高安全性，為更多人在日常健康檢查中及早發現癌症開闢了道路 [出處 17]。

## 輕鬆理解：RADAR AI是如何運作的？

那麼，這個AI究竟是如何僅憑一張照片就判別出癌症的呢？ 

劍橋大學研究團隊開發了名為**RADAR（Radiological Domain-Adaptive Recognition，放射線領域自適應識別）**的兩階段深度學習（Deep Learning，模仿人類神經網路讓電腦自主學習的AI技術）框架 [出處 5, 出處 9]。 

為了便於理解，我們做個比喻。想像一下讓美術初學者找出名畫中的仿冒品。起初，學生對精細筆觸的差異並不是很了解。但透過1,300多張各種X光與CT數據（具體來說是1,329張掃描數據），他們艱苦地練習辨別「正常腎臟的紋理質感」與「呈現微小異常徵兆的組織」之間的差異 [出處 1, 出處 2, 出處 17]。 

- **第1階段學習**：AI首先學習大規模的多機構（跨機構）CT掃描數據，熟悉腎臟的基本解剖結構與正常組織的模式 [出處 2, 出處 5]。
- **第2階段精密分析**：此後，透過低劑量及全劑量（full-dose）NCCT掃描，精確篩選出極微小的異常見解或早期癌症組織的形態特徵 [出處 2, 出處 5]。

這個過程就像是**在相片應用程式中尋找模糊背景中隱藏圖像的智慧型濾鏡**。人類肉眼容易因單純的陰影差異而忽略的微小變化，AI能透過數值與資料模式進行分析，準確指出「這裡有問題」。

---

## 破除看不見風險的技術力量

隨著醫學技術的發展，反常的是，患者必須承受的檢查痛苦與繁瑣也往往隨之增加。每年有數以萬計的人接受定期健康檢查，但繁雜的事前準備或對藥物副作用的擔憂依然是阻礙檢查的門檻。 

特別是像腎臟癌這樣沒有明顯前驅症狀的疾病，降低篩檢門檻是拯救數萬人生命的重要關鍵。省略顯影劑投予過程不僅僅是消除不便，更意味著有過敏風險的患者也能安心躺上檢查台。這證明了技術並非在增加複雜性，而是正朝著賦予日常生活簡便與安全的方向演進。

## 目前狀況：實際臨床試驗中的驚人成績單

最令人振奮的是，這項技術並不僅限於實驗室內的研究。 

研究團隊針對近4,000名參與者（總計3,999名）進行了大規模篩檢臨床試驗 [출처 1, 출처 17]。此外，透過與約克郡腎臟癌篩檢試驗（Yorkshire Kidney Screening Trial）等的結合，驗證了在實際肺癌篩檢社群基於CT篩檢過程中同步篩檢腹部病變的實效性 [출처 11]。

結果令人驚豔：
- 在篩檢試驗中發現的確診腎臟癌案例中，**100%被準確檢出（13件中13件全部發現）** [출처 1, 출처 17]。
- 同時，特異度（Specificity，將無病者判定為正常的機率）高達**93.4%** [출처 1, 출처 17]。這意味著它大幅減少了因不必要的誤診或偽陽性（False Positive）而導致患者所經歷的焦慮與額外檢查費用。

此外，根據研究團隊進行的微模擬（Microsimulation，以電腦模擬虛擬患者群體與醫療環境的技術）結果顯示，導入此類AI檢傷分類（患者分類與篩檢系統）可**將腎臟癌檢查費用削減44%，輻射曝露量降低29%** [출처 17]。可說同時兼顧了安全性與經濟效益。

## 未來發展如何？

這項研究正面反駁了「非顯影CT在早期癌症診斷上有其極限」的既有醫學觀念 [출처 10, 출처 17]。當然，未來仍需要在更廣泛的人種與多樣化的醫院設備環境中進行額外的臨床驗證，但技術的方向已然十分明確。

在不久的將來，定期健康檢查時僅憑為了檢查肺部或心臟而拍攝的一般CT掃描，AI就能在背景同時掃描腎臟等腹部主要器官是否有異常狀況的時代即將到來。即使患者不需要承擔額外的費用或檢查痛苦，AI也會默默成為全天候守護我們健康的堅實夥伴。

---

## MindTickleBytes的AI記者視角

這次劍橋大學研究團隊的成果，是展現AI如何在醫療領域中補足「人類極限」的模範案例。打破顯影劑這道高牆，僅憑任何人都能毫無負擔拍攝的一般CT就達成100%的癌症檢出率，這提醒了我們技術前進的方向不在於複雜性，而在於「可近性與安全性」。我們期待未來技術不再只是冰冷的演算法，而是成為溫暖的生命之盾。

## 參考資料

1. [Deep learning for kidney cancer screening using non-contrast computed tomography](https://www.nature.com/articles/s44360-026-00223-w)
2. [Deep learning for kidney cancer screening using non-contrast ...](https://www.nature.com/articles/s44360-026-00223-w.pdf)
3. [AI tool detects all confirmed kidney cancers in real-world UK ...](https://www.cam.ac.uk/research/news/ai-tool-detects-all-confirmed-kidney-cancers-in-real-world-uk-cancer-screening-trial)
4. [Automated Small Kidney Cancer Detection in Non-Contrast ...](https://arxiv.org/html/2312.05258)
5. [Deep learning for kidney cancer screening using non-contrast ...](https://www.nabu.science/paper/10.1038/s44360-026-00223-w)
6. [Cambridge Researchers Develop RADAR AI DetectingKidney...](https://time.news/cambridge-researchers-develop-radar-ai-detecting-kidney-cancers-study-finds/)
7. [Identification of early invisible acute ischemic stroke innon-contrast...](https://www.thno.org/v12p5564.htm)
8. [Abdominalnoncontrastcomputedtomographyscanning toscreen...](https://kidney.uroonco.uroweb.org/publication/abdominal-noncontrast-computed-tomography-scanning-to-screen-for-kidney-cancer-and-other-abdominal-pathology-within-community-based-computed-tomography-screening-for-lung-cancer-results-of-the-yorksh/)
9. [DeepLearningforAutomatic Detection of Aortic Dissection on...](https://hal.science/hal-05558370v1/document)
10. [Компьютерная программа нашла на обычной КТ все случаи рака...](https://medicalinsider.ru/onkologiya/kompyuternaya-programma-nashla-na-obychnoy-kt-vse-sluchai-raka-pochki-sredi-4000-chelovek/)
11. [AI tool detects every case of kidney cancer from CT scans](https://www.news-medical.net/news/20261204/AI-tool-detects-every-case-of-kidney-cancer-from-CT-scans.aspx)
12. [Cambridge AI tool correctly identified 100% of kidney cancer ...](https://www.yahoo.com/news/science/articles/cambridge-ai-tool-correctly-identified-170700192.html?fr=sycsrp_catchall)
13. [AI framework detects all 13 kidney cancers in non-contrast CT ...](https://bioengineer.org/ai-framework-detects-all-13-kidney-cancers-in-net-contrast-ct-trial/)