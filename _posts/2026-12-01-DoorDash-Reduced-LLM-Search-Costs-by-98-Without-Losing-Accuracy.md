---
layout: post
title: "AI 검색 비용 98%를 깎아낸 도어다시(DoorDash)의 비밀: '검색'과 '추론'을 떼어놓다"
description: "배달 앱 도어다시가 대형 언어 모델(LLM)의 웹 검색 비용을 98% 이상 절감하면서도 정확도를 유지한 비결인 '디커플드 검색 그라운딩(DSG)' 아키텍처를 쉽게 알아봅니다."
summary: "도어다시는 검색과 추론 과정을 분리하는 디커플드 검색 그라운딩(DSG) 아키텍처를 도입해 대형 언어 모델 검색 비용을 98% 이상 줄이고 지연 시간을 68% 단축했습니다."
tags: [DoorDash, LLM, CostReduction, DSG, AIArchitecture]
image: 2026-12-01-DoorDash-Reduced-LLM-Search-Costs-by-98-Without-Losing-Accuracy.jpg
image_alt: "도어다시의 AI 검색 비용 절감 기술 구조를 상징하는 현대적인 데이터 흐름 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI의 상용화를 가로막던 가장 큰 장벽은 '천문학적인 유지 비용'이었습니다. 도어다시의 분리 아키텍처는 기술이 실생활에 깊숙이 뿌리내리기 위해 비효율을 어떻게 걷어내야 하는지 보여주는 훌륭한 이정표입니다."
quiz:
  - question: "도어다시가 검색 비용을 98% 줄이기 위해 도입한 핵심 아키텍처의 이름은 무엇인가요?"
    choices: ["네이티브 서치 바인딩 (NSB)", "디커플드 검색 그라운딩 (DSG)", "유니버설 쿼리 엔진 (UQE)"]
    answer: 1
    explanation: "도어다시는 검색을 LLM 외부로 분리하는 디커플드 검색 그라운딩(DSG) 아키텍처를 개발하여 비용을 98% 이상 절감했습니다."
  - question: "검색 과정을 LLM 외부로 이동시켰을 때 얻을 수 있는 부수적인 장점으로 올바른 것은 무엇인가요?"
    choices: ["서버 발열 50% 감소", "지연 시간(Latency) 68% 단축", "한국어 번역 속도 3배 향상"]
    answer: 1
    explanation: "도어다시의 연구 결과에 따르면, 검색을 LLM 외부로 분리함으로써 시스템 안정성이 향상되고 지연 시간이 68% 단축되었습니다."
  - question: "컴퓨팅 소비자의 메모리를 통합한 하이브리드 AI 아키텍처 도입 결과로 언급된 내용이 아닌 것은?"
    choices: ["장바구니 평균 금액 17% 증가", "식료품 결제 전환율 24% 향상", "앱 다운로드 수 2배 증가"]
    answer: 2
    explanation: "컴퓨팅 소비자의 메모리 통합은 식료품 결제 전환율 24% 향상과 장바구니 평균 금액 17% 증가를 이끌어냈습니다."
lang: ko
ref: 2026-12-01-DoorDash-Reduced-LLM-Search-Costs-by-98-Without-Losing-Accuracy
audio: 2026-12-01-DoorDash-Reduced-LLM-Search-Costs-by-98-Without-Losing-Accuracy.mp3
permalink: /2026/12/01/DoorDash-Reduced-LLM-Search-Costs-by-98-Without-Losing-Accuracy/
---

상상해보세요. 오늘 저녁 지친 몸을 이끌고 집에 돌아와 스마트폰 배달 앱을 켭니다. 무언가 특별한 음식을 먹고 싶어 검색창에 "오늘 비 오는데 매콤하고 국물이 진한 면 요리 추천해줘"라고 입력합니다. 여러분이 스마트폰 화면을 채 1초도 바라보기 전에, 앱은 전 세계 수천 개의 식당 메뉴와 실시간 리뷰를 싹 훑어 가장 알맞은 메뉴를 척척 화면에 띄워줍니다. 

우리는 이 편리한 세상에 너무 익숙해져 있습니다. 하지만 이 마법 같은 추천 뒤에서 벌어지는 일들을 들여다보면 전혀 다른 풍경이 펼쳐집니다. 사용자가 요청할 때마다 인공지능(AI)이 직접 전 세계 웹사이트를 뒤지고, 방대한 정보를 씹어 삼키며 생각하는 데는 **어마어마한 컴퓨팅 비용**이 듭니다. 하루에 수백만 번, 아니 수천만 번 이런 질문이 들어온다고 생각해보세요. 기업 입장에서는 고객 한 명의 사소한 검색 질문에 응답하는 것조차 엄청난 재정적 부담일 수밖에 없습니다.

실제로 미국의 대형 배달 플랫폼인 도어다시(DoorDash)는 매일 수백만 번에 달하는 대형 언어 모델(LLM, Large Language Model, 인간의 언어를 이해하고 생성하는 대규모 인공지능) 호출 비용이 감당하기 힘들 정도로 커지는 문제를 마주했습니다 [Source 6]. 무턱대고 AI를 쓰기에는 비용이 너무 비싸서 전략적인 고민이 필요했던 것이죠 [Source 6]. 그러던 중 도어다시는 AI 검색 비용을 무려 **98% 이상 깎아내리면서도** 정확도는 오히려 유지하거나 뛰어넘는 놀라운 방안을 찾아냈습니다 [Source 3, Source 8, Source 9]. 그들이 어떻게 이 엄청난 일을 해냈는지 차근차근 살펴보겠습니다.

---

## 이게 왜 중요한가요?

인공지능 기술이 아무리 뛰어나도, 이를 유지하는 비용이 수익보다 크다면 기업은 서비스를 지속할 수 없습니다. 특히 대형 언어 모델(LLM) 기반의 쿼리 이해 시스템(QIU, Query Understanding, 고객이 검색창에 입력한 문장의 의도를 정확히 파악하는 시스템)은 정확성을 높이기 위해 매번 웹 검색 결과를 AI에게 먹여야 합니다 [Source 8, Source 11]. 

비유하면, 마치 매번 손님이 올 때마다 온 동네 도서관을 뒤져가며 자료를 복사해오는 비싼 조수 고용비를 매번 지불하는 것과 같습니다. 이 과정에서 발생하는 검색 제공업체 비용은 기업의 재정을 갉아먹는 주범이었습니다. 만약 AI 기술을 유지하는 비용이 너무 비싸다면, 기업은 결국 서비스 이용 가격을 올리거나 AI 기능을 축소할 수밖에 없습니다. 즉, 비용 절감은 단순히 기업의 지갑을 채우는 문제를 넘어, **더 많은 사람들이 저렴하고 강력한 AI 혜택을 일상적으로 누릴 수 있게 만드는 핵심 열쇠**인 셈입니다. 

도어다시가 달성한 98% 비용 절감은 단순히 푼돈을 아낀 것이 아닙니다 [Source 3, Source 8, Source 9]. AI 대중화의 가장 큰 걸림돌이었던 '유지 비용의 벽'을 허물 수 있는 구체적인 이정표를 제시했다는 점에서 전 세계 기술 업계의 뜨거운 주목을 받고 있습니다.

---

## 쉽게 이해하기: '도서관 사서'와 '작가'의 역할을 분리하다

도어다시 엔지니어들이 이 문제를 해결하기 위해 도입한 기술의 이름은 **DSG(Decoupled Search Grounding, 디커플드 검색 그라운딩)**입니다 [Source 10]. 이름이 조금 어렵지요? 쉽게 말해서 **'정보를 찾아오는 일(검색)'과 '생각하고 글을 쓰는 일(추론)'을 완전히 분리한 것**입니다 [Source 11].

이렇게 비유해보면 이해가 쏙쏙 됩니다. 

상상해보세요. 아주 유명한 소설가(LLM)가 방 안에 앉아 독자가 보낸 질문에 답하는 글을 쓰고 있습니다. 기존의 방식은 독자가 질문할 때마다 소설가가 직접 자리에서 일어나 거대한 도서관으로 뛰어어가 책을 뒤지고, 필요한 정보를 찾은 뒤 다시 책상으로 돌아와 글을 쓰는 방식이었습니다. 소설가는 글을 쓰는 비싼 몸인데, 도서관에서 책을 찾는 단순 심부름까지 직접 하느라 시간도 오래 걸리고 비용(토큰 사용량과 API 호출 비용)도 눈덩이처럼 불어났습니다.

반면, 도어다시의 DSG 아키텍처는 그 방식을 완전히 바꿨습니다. 방 안에는 **전문 사서(검색 시스템)**를 따로 둡니다. 독자의 질문이 들어오면 사서가 즉시 도서관으로 달려가 가장 정확하고 핵심적인 문서 조각들을 빠르고 저렴하게 찾아옵니다. 그리고 그 알짜배기 자료들만 깔끔하게 정리해서 소설가(LLM)에게 건네줍니다. 소설가는 복잡한 도서관 탐색을 할 필요 없이, 사서가 가져다준 자료를 바탕으로 멋진 답변만 뚝딱 만들어내면 됩니다.

또 다른 비유로, 마치 최고급 레스토랑의 헤드 셰프가 직접 식재료 시장에 매일 뛰어가는 대신, 전문 식재료 유통팀이 가장 신선하고 저렴한 재료만 엄선해 주방 앞에 가져다주는 것과 같습니다. 셰프는 오직 요리(추론)에만 집중할 수 있어 효율성이 극대화되는 것이죠.

이렇게 검색 과정을 LLM 외부로 밀어내자 마법 같은 일들이 벌어졌습니다.
1. **비용 폭락**: 비싼 LLM이 직접 웹을 헤메며 검색할 일이 줄어들면서, 검색 제공업체에 지불하던 비용이 98% 이상 급감했습니다 [Source 3, Source 8, Source 9].
2. **속도 향상**: 불필요한 복잡한 연산이 사라지면서 시스템 지연 시간(Latency, 명령을 내리고 결과를 받을 때까지 걸리는 시간)이 **68%나 단축**되었습니다 [Source 12].
3. **안정성 강화**: 검색과 추론이 각자 독립된 역할에 집중하면서 전체적인 시스템의 안정성이 눈에 띄게 좋아졌습니다 [Source 12].

---

## 현재 상황: 실제 쇼핑 환경에서의 검증과 놀라운 성과

이론적으로 훌륭하다고 해서 실제 현업에서 제대로 작동할까요? 도어다시는 이 DSG 시스템을 대규모 에이전트 작업(Agentic Workloads)과 e커머스 쿼리 이해(QIU) 워크로드에 실전 배치했습니다 [Source 11]. 

결과는 놀라웠습니다. 기존에 LLM이 직접 웹 검색을 수행하던 방식(네이티브 검색)과 비교했을 때, DSG 시스템은 정확도 측면에서 밀리기는커녕 오히려 **동등하거나 약간 더 뛰어난 정확도(Comparable or slightly exceeding native-search accuracy)**를 보여주었습니다 [Source 8, Source 11]. 비용은 98% 이상 아켰는데, 정확도는 오히려 더 좋아졌거나 유지된 것입니다 [Source 3, Source 8, Source 9].

여기에 그치지 않고, 도어다시는 다양한 모델을 상호 교체해서 사용할 수 있는 **MCP(Model Context Protocol) 호환 공유 프로덕션 그라운딩 레이어**로 이 시스템을 구축했습니다 [Source 10, Source 11]. 특정 AI 모델 하나에 종속되지 않고, 필요에 따라 더 저렴하고 성능 좋은 모델로 언제든 갈아 끼울 수 있는 유연성을 확보한 것입니다 [Source 11].

또한, 도어다시는 이러한 검색 및 추론 최적화뿐만 아니라 사용자의 컴퓨팅 메모리를 통합하는 하이브리드 AI 아키텍처를 함께 도입했습니다 [Source 15]. 그 결과, 식료품 결제 전환율이 무려 **24% 향상**되었고, 장바구니 평균 금액(Basket Size)이 **17% 증가**하는 실질적인 비즈니스 성과까지 거두었습니다 [Source 15]. 비용은 아끼고, 성능은 높이고, 비즈니스 지표까지 끌어올린 삼박자가 맞아떨어진 셈입니다.

---

## 앞으로 어떻게 될까?

도어다시의 이번 성과는 전 세계 인공지능 업계에 강력한 메시지를 던지고 있습니다. 그동안 기업들은 AI 성능을 높이려면 무조건 더 크고 비싼 모델을 써야 한다고 믿어왔습니다. 하지만 '아키텍처의 혁신'을 통해 불필요한 낭비를 제거하면, 훨씬 적은 비용으로도 최고 수준의 성능을 낼 수 있다는 것을 증명해 보였습니다.

앞으로 많은 빅테크 기업과 서비스 플랫폼들은 LLM 자체의 지능을 쥐어짜는 것에서 벗어나, 도어다시처럼 **추론과 검색을 분리하고 효율적인 파이프라인을 구축하는 방향**으로 시스템을 재설계할 것입니다 [Source 11, Source 12]. 

소비자인 우리에게 이는 무슨 의미일까요? 앞으로 우리가 사용하는 온갖 앱과 서비스에 탑재된 AI 비서들이 더 빠르고, 더 정확하며, 비용 부담 없이 더 다양한 기능으로 우리 곁에 다가올 수 있게 된다는 뜻입니다. AI가 일부 부유한 기업들의 전유물이 아니라, 일상적인 서비스 인프라로 완전히 스며드는 시계추가 한 걸음 더 빠르게 움직이기 시작했습니다.

---

## 참고자료

1. [DoorDashудешевила поиск на98% без потери точности... | Дзен](https://dzen.ru/b/aw3lAr8fOVbz93ER) [Source 3]
2. [DoorDash Cuts LLM Search Costs by 98% by Decoupling ... - InfoQ](https://www.infoq.com/news/2026/11/doordash-decoupled-search/) [Source 8]
3. [DoorDash DSG: Cut LLM Web Search Costs 98% Without Losing ...](https://explainx.ai/blog/doordash-dsg-decoupled-search-grounding-98-percent-llm-cost-2026) [Source 9]
4. [DoorDash Slashes LLM Search Costs by 98% · Hacker News | Zeli](https://zeli.app/story/50703563) [Source 10]
5. [Decoupling Search from Reasoning: A Vendor-Agnostic Grounding ...](https://arxiv.org/pdf/2606.18947) [Source 11]
6. [How DoorDash Cut AI Search Costs by 98% — The Value Engineering](https://www.thevalue.engineering/news/doordash-ai-search-cost-reduction-98-percent.html) [Source 12]
7. [How to Cut LLM Search Costs 98% Without Losing Accuracy](https://www.kindchill.com/article/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy-doordash-dde90522-16fa-40c3-a120-0faafd66dba3) [Source 13]
8. [DoorDash's Hybrid AI Architecture: Balancing... — MeshCodeNews](https://news.meshcode.ai/news/doordash-hybrid-ai-architecture-llm-reliability-2026-07-23) [Source 15]