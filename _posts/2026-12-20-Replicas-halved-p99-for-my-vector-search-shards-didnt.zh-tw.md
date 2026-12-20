---
layout: post
title: "決定 AI 搜尋速度的秘密：增加「複本」而非分片帶來的轉變"
description: "探討在 AI 時代的核心基礎設施——向量搜尋中，處理海量資料時分片與複本（Replication）對效能的影響，以及將 p99 延遲減半的祕訣。"
summary: "探討在向量搜尋效能優化過程中，為什麼新增複本（Replica）比增加分片更能有效將最壞情況延遲（p99）減半。"
tags: [向量搜尋, 資料庫, AI基礎設施, 效能優化, 資料工程]
image: 2026-12-20-Replicas-halved-p99-for-my-vector-search-shards-didnt.jpg
image_alt: "象徵伺服器機架與資料流動的數位圖形影像"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "這是一個具實務洞察力的案例，顯示當資料量增長時，盲目進行資料切割（Sharding）並非萬靈丹。它讓我們體認到在系統架構設計中，精準診斷瓶頸是多麼重要。"
quiz:
  - question: "在向量搜尋效能優化實驗中，哪一項架構變更將最壞情況延遲（p99）減半？"
    choices: ["增加分片（Shard）數量", "新增複本（Replica）", "提高資料壓縮率"]
    answer: 1
    explanation: "實驗結果顯示，新增複本（Replica）能將 p99 延遲減半，而分片並未達成相同的改善效果。"
  - question: "當處理大規模向量資料時，每個分片負責的是什麼？"
    choices: ["完整資料的隨機複本", "特定容量（或數量）的向量與索引", "使用者驗證資訊與詮釋資料"]
    answer: 1
    explanation: "為了 HNSW 或 IVF 索引，每個分片會保留特定容量的向量（vectors_per_shard）。"
  - question: "分散式向量資料庫為了克服單一節點的極限，不包含下列哪一項方法？"
    choices: ["分片策略", "單一記憶體無限擴充", "查詢路由與複本模型"]
    answer: 1
    explanation: "向量資料庫透過分片策略、查詢路由、複本模型與叢集拓撲決定來超越單一節點進行擴展。"
  - question: "允許在不同叢集之間複製索引、映射與詮釋資料的功能名稱是什麼？"
    choices: ["跨叢集複製（CCR）", "向量索引壓縮", "即時查詢分片"]
    answer: 0
    explanation: "跨叢集複製（CCR）外掛程式允許將一個叢集中的索引、映射與詮釋資料複製到另一個叢集。"
  - question: "在 HNSW 或 IVF 索引結構中，每個分片所持有的向量單位稱為什麼？"
    choices: ["vectors_per_shard", "node_capacity_limit", "cluster_vector_unit"]
    answer: 0
    explanation: "為了 HNSW 或 IVF 索引，每個分片都會保留一定數量的向量（vectors_per_shard）。"
lang: zh-tw
ref: 2026-12-20-Replicas-halved-p99-for-my-vector-search-shards-didnt
---

想像一下，你必須在一個巨大的圖書館裡，在眨眼之間找出具有特定含義的書籍或句子。在人工智慧（AI）服務日常化的今天，我們所使用的聊天機器人與推薦系統必須在數十億筆資料中，於 0.1 秒內找出與使用者提問最相似的資訊。在這項耀眼技術的背後，運作著核心引擎——「向量搜尋」（Vector Search，透過計算高維度數字資料的相似度來快速尋找相關資訊的技術）。

然而，當服務規模擴大、使用者湧入時，開發者們便得經歷激烈的效能戰役。特別是 100 位使用者中有 99 位能極快獲得結果，但偶爾運氣不好的幾位使用者卻會遇到極慢的回應，也就是如何降低「p99 延遲」（第 99 百分位數延遲，全體請求中最慢 1% 使用者所經歷的等待時間），這是工程師們最頭痛的課題 [[出處 1](https://philipychen.com/writing/replicate-vs-shard/)]。最近在優化向量搜尋系統的過程中，揭露了一個有趣的現象：比起增加將資料分割成多個片段的「分片（Shard）」，增加完整複製所有資料的「複本（Replica）」，竟能將最壞情況延遲（p99）精準減半 [[出處 1](https://philipychen.com/writing/replicate-vs-shard/), [出處 20](https://hackernews.betacat.io/)]。這究竟是怎麼一回事？

---

## 為什麼這很重要？

現代的所有生成式 AI、語意搜尋（Semantic Search，理解上下文與語意而非僅僅比對單字），以及大型語言模型（LLM）的記憶體輔助裝置，都依賴著龐大的向量資料庫。當使用者提出問題時，AI 會在這個巨大的向量空間中尋找語意最接近的資料。

如果在搜尋過程中發生瓶頸、導致 p99 延遲拉長，會發生什麼事？這會讓使用者覺得聊天機器人在產生回答時畫面當機般令人氣餒，甚至在即時回應生死攸關的自動駕駛、金融詐欺偵測等任務關鍵（Mission-Critical）系統中導致致命的故障。

因此，當擴展系統基礎設施時，了解該做出何種架構選擇才能在節省成本的同時大幅提升速度，是企業與服務營運商直接面對的關鍵問題。單純提升伺服器規格或盲目切割資料的方式終究會碰到瓶頸。這項發現為分散式系統設計提供了出其不意的深刻見解 [[出處 1](https://philipychen.com/writing/replicate-vs-shard/), [出處 18](https://aakashsharan.com/distributed-vector-database-architecture-sharding-routing/)]。

---

## 輕鬆理解：用圖書館比喻看分片與複本

為了讓人們容易理解這複雜的資料庫架構，我們可以用兩個比喻來解釋。

### 1. 分片（Sharding）：將書籍拆分到多個房間
簡單來說，因為數百萬本書籍太多而無法全部容納在同一棟建築裡，所以將圖書館分為第一室、第二室、第三室，分別存放不同種類的書。在向量資料庫中，為了應對大規模資料，也會將索引分成多個分片 [[出處 18](https://aakashsharan.com/distributed-vector-database-architecture-sharding-routing/)]。為了維護 HNSW（階層可導航小世界圖索引，Hierarchical Navigable Small World）或 IVF（反向檔案索引，Inverted File）等索引結構，每個分片都持有固定容量的向量（`vectors_per_shard`） [[出處 5](https://shortml.com/practice/design-vector-search-shards)]。

但是，將書籍拆分到多個房間（分片）會產生什麼問題呢？當使用者前來尋找特定書籍時，必須準確路由（Routing，將請求引導至適當路徑的工作）到該書籍所在的房間，有時甚至必須同時詢問所有房間（Scatter-Gather）。如果特定房間的館員很忙或負載過重，整個搜尋請求的完成時間就必須遷就那個緩慢的房間直到其完成，因此最壞情況延遲（p99）很難獲得改善。

### 2. 複本（Replication）：建立多個完全相同的完美圖書館分館
相對地，複本（Replica）則是將整個圖書館完整複製，並在市中心各處建立多個完美的圖書館分館。每個分館都完整收藏了完全相同的書籍。

這樣會發生什麼事呢？當顧客湧入時，中央服務台可以將顧客分流（Load Balancing，負載平衡）到 1 號分館、2 號分館與 3 號分館。即使某個分館因暫時負載而產生延遲，也可以將請求導向其他較空閒的複本分館來處理或快速取得回應，因此排隊人潮得以縮短。比喻來說，這就像開設多個陳列相同書籍的收銀台來分散人龍一樣。這正是當新增複本時，最壞情況延遲（p99）能戲劇性地減半的核心原因 [[出處 1](https://philipychen.com/writing/replicate-vs-shard/), [出處 20](https://hackernews.betacat.io/)]。

---

## 現狀：分散式向量資料庫的拓撲設計

當今的企業級 AI 系統必須突破單一節點（Single Node，獨立的單一伺服器電腦）的記憶體容量與運算極限。為此，分散式向量資料庫協調了以下核心元件 [[出處 18](https://aakashsharan.com/distributed-vector-database-architecture-sharding-routing/), [出處 22](https://www.vertexcybertech.com/blog/scaling-vector-databases)]：

* **分片策略與路由**：關於如何分割資料，以及將傳入的查詢發送到哪個節點的規則 [[出處 18](https://aakashsharan.com/distributed-vector-database-architecture-sharding-routing/)]。每個分片透過 HNSW 或 IVF 索引演算法來處理一定規模的向量（`vectors_per_shard`） [[出處 5](https://shortml.com/practice/design-vector-search-shards)]。
* **複本模型**：為了確保資料的高可用性（High Availability，系統不中斷持續提供服務的特性）與讀取效能擴展（Throughput Scaling），在節點之間同步資料 [[出處 21](https://inferensys.com/differences/enterprise-vector-database-architectures/vector-database-performance-benchmarking/sharding-vs-replication-scaling-strategies-for-vector-databases)]。
* **跨叢集複製（CCR）**：在開源生態系統中，利用跨叢集複製（CCR）外掛程式，可以安全地將一個叢集中的索引、映射與詮釋資料複製到另一個叢集 [[出處 3](https://docs.opensearch.org/latest/tuning-your-cluster/replication-plugin/index/)]。在 Elasticsearch 與 OpenSearch 陣營中，分片與複本的角色分工也被視為叢集效能優化的核心主軸 [[出處 2](https://www.elastic.co/search-labs/blog/elasticsearch-shards-and-replicas-guide)]。

然而在實務上，許多人常陷入「資料變多了，理所當然要分割分片」的刻板印象。當然，在資料總量完全超越單一節點記憶體的十億級規模（Billion-scale）下，分片是不可或缺的 [[出處 5](https://shortml.com/practice/design-vector-search-shards), [出處 22](https://www.vertexcybertech.com/blog/scaling-vector-databases)]。但若在記憶體容量仍有餘裕的情況下，為了改善延遲而一味增加分片，反而會增加網路躍點（Hop，資料在節點間移動的次數）與同步成本，產生無法改善 p99 的反效果。

---

## 未來走向何方？

未來，基礎設施架構將擺脫無條件的資料切割（分片），演進為聚焦於流量分發與回應穩定性的複本導向優化策略。隨著 AI 服務對即時性的要求日益提高，工程師的核心競爭力將不再只是單純以資料容量為基準來劃分伺服器，而是能精準診斷使用者實際體驗到的速度瓶頸發生在哪裡，並據此靈活配置複本的能力。

---

## AI 的視角

> **MindTickleBytes AI 記者視角**
> 在技術世界中，很容易陷入「規模大就一定要複雜拆分」的刻板印象。但這個案例顯示，只要稍微改變看待問題的角度（以複本取代分片），就能獲得巨大的效能提升。在 AI 基礎設施時代，比起複雜度，掌握本質瓶頸所在智慧變得更加重要。

---

## 參考資料

1. [Replicas halved p99 for my vector search; shards didn't](https://philipychen.com/writing/replicate-vs-shard/)
2. [Elasticsearch shards & replicas | Elasticsearch Labs](https://www.elastic.co/search-labs/blog/elasticsearch-shards-and-replicas-guide)
3. [Cross-cluster replication | OpenSearch Documentation](https://docs.opensearch.org/latest/tuning-your-cluster/replication-plugin/index/)
4. [Vector search — shards for billion-scale ANN — ShortML practice...](https://shortml.com/practice/design-vector-search-shards)
5. [How Vector Databases Scale: Sharding, Routing, and Replication](https://aakashsharan.com/distributed-vector-database-architecture-sharding-routing/)
6. [Hacker News Summary](https://hackernews.betacat.io/)
7. [Sharding vs Replication: Scaling Vector Databases](https://inferensys.com/differences/enterprise-vector-database-architectures/vector-database-performance-benchmarking/sharding-vs-replication-scaling-strategies-for-vector-databases)
8. [Scaling Vector Databases: Sharding, Replicas and Cost](https://www.vertexcybertech.com/blog/scaling-vector-databases)