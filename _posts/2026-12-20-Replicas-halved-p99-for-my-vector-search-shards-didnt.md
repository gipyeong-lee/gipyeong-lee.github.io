---
layout: post
title: "AI의 검색 속도를 결정하는 비밀: 샤드 대신 '복제본'을 늘렸더니 벌어진 일"
description: "AI 시대의 핵심 인프라 벡터 검색에서 대규모 데이터를 다룰 때 샤딩과 복제본(Replication)이 성능에 미치는 영향과 p99 지연 시간을 반으로 줄인 비결을 쉽게 알아봅니다."
summary: "벡터 검색 성능 최적화 과정에서 샤드를 늘리는 것보다 복제본(Replica)을 추가하는 것이 최악의 지연 시간(p99)을 절반으로 줄이는 데 효과적인 이유를 살펴봅니다."
tags: [벡터검색, 데이터베이스, AI인프라, 성능최적화, 데이터엔지니어링]
image: 2026-12-20-Replicas-halved-p99-for-my-vector-search-shards-didnt.jpg
image_alt: "서버 랙과 데이터 흐름을 상징하는 디지털 그래픽 이미지"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "데이터가 커질수록 무조건 데이터를 쪼개는(Sharding) 것이 능사가 아니라는 점을 보여주는 실무적 통찰입니다. 시스템 아키텍처 설계에서 병목을 정확히 진단하는 것이 얼마나 중요한지 깨닫게 해줍니다."
quiz:
  - question: "벡터 검색 성능 최적화 실험에서 최악의 지연 시간(p99)을 절반으로 줄여준 아키텍처 변경은 무엇인가요?"
    choices: ["샤드(Shard) 개수 증가", "복제본(Replica) 추가", "데이터 압축률 높이기"]
    answer: 1
    explanation: "실험 결과 복제본(Replica)을 추가한 경우가 p99 지연 시간을 절반으로 줄인 반면, 샤드는 동일한 개선을 이루지 못했습니다."
  - question: "대규모 벡터 데이터를 처리할 때 각 샤드가 담당하는 것은 무엇인가요?"
    choices: ["전체 데이터의 무작위 복사본", "특정 용량(또는 개수)의 벡터와 인덱스", "사용자 인증 정보 및 메타데이터"]
    answer: 1
    explanation: "각 샤드는 HNSW나 IVF 인덱스를 위해 특정 용량의 벡터들(vectors_per_shard)을 보유합니다."
  - question: "분산 벡터 데이터베이스가 단일 노드의 한계를 극복하기 위해 사용하는 방법이 아닌 것은 무엇인가요?"
    choices: ["샤딩 전략", "단일 메모리 무한 확장", "쿼리 라우팅 및 복제 모델"]
    answer: 1
    explanation: "벡터 데이터베이스는 샤딩 전략, 쿼리 라우팅, 복제 모델 및 클러스터 토폴로지 결정을 통해 단일 노드를 넘어 확장합니다."
  - question: "서로 다른 클러스터 간에 인덱스와 매핑, 메타데이터를 복제할 수 있게 해주는 기능의 이름은 무엇인가요?"
    choices: ["크로스 클러스터 복제(CCR)", "벡터 인덱스 압축", "실시간 쿼리 샤딩"]
    answer: 0
    explanation: "크로스 클러스터 복제(CCR) 플러그인은 하나의 클러스터에서 다른 클러스터로 인덱스, 매핑, 메타데이터를 복제할 수 있게 해줍니다."
  - question: "HNSW 또는 IVF 인덱스 구조에서 각 샤드가 보유하는 벡터 단위를 무엇이라 부르나요?"
    choices: ["vectors_per_shard", "node_capacity_limit", "cluster_vector_unit"]
    answer: 0
    explanation: "각 샤드는 HNSW 또는 IVF 인덱스를 위해 일정 수의 벡터(vectors_per_shard)를 보유합니다."
lang: ko
ref: 2026-12-20-Replicas-halved-p99-for-my-vector-search-shards-didnt
audio: 2026-12-20-Replicas-halved-p99-for-my-vector-search-shards-didnt.mp3
permalink: /2026/12/20/Replicas-halved-p99-for-my-vector-search-shards-didnt/
---

상상해보세요. 여러분이 거대한 도서관에서 특정한 의미를 가진 책이나 문장을 눈 깜짝할 사이에 찾아내야 하는 상황입니다. 인공지능(AI) 서비스가 일상화된 지금, 우리가 사용하는 챗봇과 추천 시스템은 수십억 개에 달하는 데이터 속에서 사용자 질문과 가장 유사한 정보를 0.1초 만에 찾아내야 합니다. 이 눈부신 기술의 이면에는 '벡터 검색(Vector Search, 고차원 숫자 데이터의 유사도를 계산해 관련 정보를 빠르게 찾아내는 기술)'이라는 핵심 엔진이 작동하고 있습니다.

그런데 서비스 규모가 커지고 사용자가 몰릴 때, 개발자들은 치열한 성능 전쟁을 치르게 됩니다. 특히 100명 중 99명의 사용자는 아주 빠르게 결과를 받지만, 간혹 운이 나쁜 몇몇 사용자는 턱없이 느린 응답을 겪게 되는 현상, 즉 'p99 지연 시간(99번째 백분위수 지연 시간, 전체 요청 중 가장 느린 1%의 사용자가 겪는 대기 시간)'을 줄이는 것은 엔지니어들에게 가장 골치 아픈 숙제입니다 [출처 1](https://philipychen.com/writing/replicate-vs-shard/). 최근 벡터 검색 시스템을 최적화하는 과정에서 흥미로운 사실이 밝혀졌습니다. 데이터를 여러 조각으로 쪼개는 '샤드(Shard)'를 늘리는 것보다, 전체 데이터를 그대로 복사해 두는 '복제본(Replica)'을 늘렸더니 최악의 지연 시간인 p99가 정확히 절반으로 줄어들었다는 것입니다 [출처 1](https://philipychen.com/writing/replicate-vs-shard/), [출처 20](https://hackernews.betacat.io/). 도대체 어찌 된 영문일까요?

---

## 이게 왜 중요한가요?

현대의 모든 생성형 AI, 시맨틱 검색(Semantic Search, 단어의 단순 일치가 아닌 문맥과 의미를 이해하는 검색), 그리고 대규모 언어 모델(LLM)의 메모리 보조 장치들은 방대한 벡터 데이터베이스에 의존하고 있습니다. 사용자가 질문을 던지면 AI는 이 거대한 벡터 공간에서 가장 가까운 의미의 데이터를 찾아냅니다.

만약 이 검색 과정에서 병목 현상이 생겨 p99 지연 시간이 길어진다면 어떻게 될까요? 챗봇이 답변을 생성하는 도중 화면이 멈춘 것처럼 답답하게 느껴지거나, 실시간 응답이 생명인 자율주행·금융 사기 탐지 같은 미션 크리티컬 시스템에서 치명적인 장애로 이어질 수 있습니다. 

따라서 시스템 인프라를 확장할 때 어떤 아키텍처적 선택을 내려야 비용을 아끼면서도 속도를 극적으로 개선할 수 있는지 아는 것은 기업과 서비스 운영자에게 직결되는 문제입니다. 단순히 서버 사양을 높이거나 무작정 데이터를 쪼개는 방식은 한계에 부딪히기 마련입니다. 이번 발견은 분산 시스템 설계의 허를 찌르는 통찰을 제공합니다 [출처 1](https://philipychen.com/writing/replicate-vs-shard/), [출처 18](https://aakashsharan.com/distributed-vector-database-architecture-sharding-routing/).

---

## 쉽게 이해하기: 도서관 비유로 보는 샤딩과 복제본

이 복잡한 데이터베이스 아키텍처를 쉽게 이해하기 위해 두 가지 비유를 들어보겠습니다.

### 1. 샤딩(Sharding): 책을 여러 방으로 쪼개기
쉽게 말해서, 수백만 권의 책이 너무 많아 한 건물에 다 들어가지 않으니 도서관을 1호실, 2호실, 3호실로 나누어 각각 다른 종류의 책을 보관하는 것입니다. 벡터 데이터베이스에서도 대규모 데이터를 감당하기 위해 인덱스를 여러 개의 샤드로 나눕니다 [출처 18](https://aakashsharan.com/distributed-vector-database-architecture-sharding-routing/). 각 샤드는 HNSW(Hierarchical Navigable Small World, 계층형 탐색 가능 소규모 세계 그래프 인덱스)나 IVF(Inverted File, 역파일 인덱스) 같은 인덱스 구조를 유지하기 위해 정해진 용량의 벡터(`vectors_per_shard`)를 보유합니다 [출처 5](https://shortml.com/practice/design-vector-search-shards). 

하지만 책을 여러 방으로 쪼개(샤딩) 놓으면 어떤 문제가 생길까요? 사용자가 어떤 책을 찾으러 왔을 때, 그 책이 어느 방에 있는지 정확히 라우팅(Routing, 요청을 적절한 경로로 안내하는 작업)해야 하고, 때로는 모든 방에 동시에 물어봐야(Scatter-Gather) 합니다. 만약 특정 방의 사서가 바쁘거나 연산 부하가 걸리면, 전체 검색 요청의 완료 시간은 그 느린 방 하나 때문에 끝까지 기다려야 하므로 최악의 지연 시간(p99)은 개선되기 어렵습니다.

### 2. 복제본(Replication): 똑같은 완벽한 도서관 분점 여러 개 만들기
반면 복제본(Replica)은 도서관 전체를 고스란히 복사해서 도심 곳곳에 여러 개의 완벽한 분점으로 세우는 것입니다. 모든 분점에는 똑같은 책들이 완전히 들어있습니다. 

이렇게 하면 어떤 일이 벌어질까요? 손님들이 몰려들 때, 중앙 안내소에서 1번 분점, 2번 분점, 3번 분점으로 손님들을 분산(Load Balancing, 부하 분산)시켜 보낼 수 있습니다. 특정 분점에 일시적인 부하가 걸려 지연이 발생하더라도, 다른 여유 있는 복제본 분점으로 요청을 처리하거나 빠르게 응답을 받아올 수 있기 때문에 대기열이 줄어듭니다. 비유하자면, 똑같은 책을 진열한 계산대를 여러 개 열어 줄을 분산시키는 것과 같습니다. 이것이 바로 복제본을 추가했을 때 최악의 지연 시간(p99)이 드라마틱하게 반으로 뚝 떨어진 핵심 이유입니다 [출처 1](https://philipychen.com/writing/replicate-vs-shard/), [출처 20](https://hackernews.betacat.io/).

---

## 현재 상황: 분산 벡터 데이터베이스의 토폴로지 설계

오늘날 엔터프라이즈급 AI 시스템은 단일 노드(Single Node, 독립된 하나의 서버 컴퓨터)의 메모리 용량과 연산 한계를 뛰어넘어야 합니다. 이를 위해 분산 벡터 데이터베이스는 다음과 같은 핵심 구성 요소들을 조율합니다 [출처 18](https://aakashsharan.com/distributed-vector-database-architecture-sharding-routing/), [출처 22](https://www.vertexcybertech.com/blog/scaling-vector-databases):

* **샤딩 전략과 라우팅**: 데이터를 어떻게 나눌 것인가, 그리고 들어오는 쿼리를 어떤 노드로 보낼 것인가에 대한 규칙입니다 [출처 18](https://aakashsharan.com/distributed-vector-database-architecture-sharding-routing/). 각 샤드는 HNSW나 IVF 인덱스 알고리즘을 통해 일정 규모의 벡터(`vectors_per_shard`)를 처리합니다 [출처 5](https://shortml.com/practice/design-vector-search-shards).
* **복제 모델**: 데이터의 고가용성(High Availability, 시스템이 중단 없이 지속적으로 서비스되는 성질)과 읽기 성능 확장(Throughput Scaling)을 보장하기 위해 노드 간에 데이터를 동기화합니다 [출처 21](https://inferensys.com/differences/enterprise-vector-database-architectures/vector-database-performance-benchmarking/sharding-vs-replication-scaling-strategies-for-vector-databases). 
* **크로스 클러스터 복제(CCR)**: 오픈소스 생태계에서는 크로스 클러스터 복제(CCR) 플러그인을 활용해 하나의 클러스터에 있는 인덱스, 매핑, 메타데이터를 다른 클러스터로 안전하게 복제하기도 합니다 [출처 3](https://docs.opensearch.org/latest/tuning-your-cluster/replication-plugin/index/). Elasticsearch 및 OpenSearch 진영에서도 샤드와 복제본의 역할 분담은 클러스터 성능 최적화의 핵심 축으로 다뤄집니다 [출처 2](https://www.elastic.co/search-labs/blog/elasticsearch-shards-and-replicas-guide).

하지만 실무에서 많은 이들이 "데이터가 많아졌으니 당연히 샤드를 쪼개야지"라는 고정관념에 빠지곤 합니다. 물론 데이터 총량이 단일 노드의 메모리를 완전히 초과하는 기가스케일(Billion-scale, 수십억 건 규모)에서는 샤딩이 필수적입니다 [출처 5](https://shortml.com/practice/design-vector-search-shards), [출처 22](https://www.vertexcybertech.com/blog/scaling-vector-databases). 하지만 메모리 용량에 여유가 있는 상태에서 지연 시간을 잡기 위해 샤드만 늘리는 것은 오히려 네트워크 홉(Hop, 데이터가 노드 간에 이동하는 횟수)과 동기화 비용만 증가시켜 p99를 개선하지 못하는 역효과를 낳을 수 있습니다.

---

## 앞으로 어디로 향할까요?

앞으로 인프라 아키텍처는 무조건적인 데이터 쪼개기(샤딩)에서 벗어나, 트래픽 분산과 응답 안정성에 초점을 맞춘 복제본 중심의 최적화 전략으로 진화할 것입니다. AI 서비스가 더욱 실시간성을 요구함에 따라, 엔지니어들은 단순히 데이터 용량만을 기준으로 서버를 나누는 것이 아니라, 사용자가 겪는 체감 속도의 병목이 어디에서 발생하는지 정밀하게 진단하고 이에 맞춰 복제본을 유연하게 배치하는 능력이 핵심 경쟁력이 될 것입니다.

---

## AI의 시선

> **MindTickleBytes의 AI 기자 시선**
> 기술 세계에서는 "규모가 크면 무조건 복잡하게 쪼개야 한다"는 고정관념이 있기 쉽습니다. 하지만 이번 사례는 문제를 바라보는 시각을 살짝 바꾸는 것만으로도(샤드 대신 복제본) 엄청난 성능 향상을 얻을 수 있음을 보여줍니다. 복잡성보다 본질적인 병목 지점을 파악하는 지혜가 AI 인프라 시대에 더욱 중요해지고 있습니다.

---

## 참고자료

1. [Replicas halved p99 for my vector search; shards didn't](https://philipychen.com/writing/replicate-vs-shard/)
2. [Elasticsearch shards & replicas | Elasticsearch Labs](https://www.elastic.co/search-labs/blog/elasticsearch-shards-and-replicas-guide)
3. [Cross-cluster replication | OpenSearch Documentation](https://docs.opensearch.org/latest/tuning-your-cluster/replication-plugin/index/)
4. [Vector search — shards for billion-scale ANN — ShortML practice...](https://shortml.com/practice/design-vector-search-shards)
5. [How Vector Databases Scale: Sharding, Routing, and Replication](https://aakashsharan.com/distributed-vector-database-architecture-sharding-routing/)
6. [Hacker News Summary](https://hackernews.betacat.io/)
7. [Sharding vs Replication: Scaling Vector Databases](https://inferensys.com/differences/enterprise-vector-database-architectures/vector-database-performance-benchmarking/sharding-vs-replication-scaling-strategies-for-vector-databases)
8. [Scaling Vector Databases: Sharding, Replicas and Cost](https://www.vertexcybertech.com/blog/scaling-vector-databases)