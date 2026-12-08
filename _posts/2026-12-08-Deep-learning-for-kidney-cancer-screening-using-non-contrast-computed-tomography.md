---
layout: post
title: "AI가 조용한 암을 찾아낸다? 조영제 없는 CT로 신장암 100% 잡아낸 케임브리지의 RADAR"
description: "영국 케임브리지 연구팀이 개발한 딥러닝 AI 시스템 'RADAR'가 조영제 없는 저선량 및 일반 CT 스캔에서 신장암을 100% 정확도로 발견했습니다. 비용과 방사선 피폭을 획기적으로 줄이는 의료 AI의 최신 동향을 살펴봅니다."
summary: "케임브리지 대학 연구팀이 개발한 2단계 딥러닝 AI 프레임워크 'RADAR'는 조영제 없는 CT 스캔을 분석하여 3,999명의 참가자 대상 임상 시험에서 100%의 신장암 검출률과 93.4%의 특이도를 기록하며 의료 검진의 새로운 지평을 열었습니다."
tags: [AI, 의료AI, 신장암, 딥러닝, 케임브리지대학교, 헬스케어]
image: 2026-12-08-Deep-learning-for-kidney-cancer-screening-using-non-contrast-computed-tomography.jpg
image_alt: "의료진이 컴퓨터 화면으로 신장암 검진 데이터를 분석하는 모습"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "조영제 투여의 부담과 방사선 위험을 줄이면서도 암을 100% 잡아내는 AI 기술은 예방 의학의 패러다임을 바꿀 것입니다. 기술이 우리의 건강을 지키는 든든한 동반자가 되는 순간입니다."
quiz:
  - question: "케임브리지 연구팀이 개발한 신장암 검진 AI 시스템의 이름은 무엇인가요?"
    choices: ["RADAR", "SONAR", "PULSE"]
    answer: 0
    explanation: "연구팀은 방사선 도메인 적응 인식 패러다임을 기반으로 한 'RADAR' 시스템을 개발했습니다."
  - question: "RADAR AI 시스템이 분석하는 주요 CT 스캔 방식은 무엇인가요?"
    choices: ["조영제 강화 CT", "조영제 없는 비조영(NCCT) CT", "초음파 연계 CT"]
    answer: 1
    explanation: "RADAR는 저선량 및 full-dose non-contrast computed tomography(NCCT, 비조영 컴퓨터단층촬영) 스캔을 평가하도록 설계되었습니다."
  - question: "시뮬레이션 결과, AI 트리아지(선별) 도입 시 예상되는 검사 비용 절감률은 얼마인가요?"
    choices: ["29%", "44%", "100%"]
    answer: 1
    explanation: "미시뮬레이션 결과 AI 트리아지를 도입하면 검사 비용을 44%, 방사선 피폭을 29%까지 줄일 수 있는 것으로 나타났습니다."
lang: ko
ref: 2026-12-08-Deep-learning-for-kidney-cancer-screening-using-non-contrast-computed-tomography
audio: 2026-12-08-Deep-learning-for-kidney-cancer-screening-using-non-contrast-computed-tomography.mp3
permalink: /2026/12/08/Deep-learning-for-kidney-cancer-screening-using-non-contrast-computed-tomography/
---

상상해보세요. 건강검진을 받으러 병원에 갔습니다. 의사 선생님이 "조영제(혈관이나 조직을 선명하게 보이려고 투여하는 약물)를 맞지 않고, 일반적인 저선량 CT 사진만으로도 몸속의 작은 암세포를 완벽하게 찾아낼 수 있습니다"라고 말합니다. 바쁜 일상 속에서 검사 시간도 줄고 부작용 걱정까지 사라진다면, 암 검진에 대한 우리의 두려움은 얼마나 줄어들까요?

오늘 살펴볼 소식은 바로 이 상상을 현실로 만든 영국의 최신 연구 결과입니다. 영국 케임브리지대학교(University of Cambridge) 연구팀이 개발한 인공지능(AI) 시스템이 조영제 없는 일반 CT 스캔만으로 신장암(kidney cancer)을 100% 찾아내는 데 성공했습니다 [출처 3, 출처 15]. 의료 현장의 판도를 바꿀 이 기술의 세계로 여러분을 초대합니다.

## 이게 왜 중요한가요?

신장암은 초기 증상이 거의 없어 '조용한 암'으로 불립니다. 평소에 몸에 이상을 느끼지 못하다가, 다른 질환 때문에 우연히 CT나 초음파 검사를 하다가 발견되는 경우가 부지기수입니다. 암이 어느 정도 진행된 후에야 발견되다 보니 환자들에게는 큰 부담이 아닐 수 없습니다.

기존의 정밀 검진은 대개 조영제를 사용하는 컴퓨터단층촬영(Computed Tomography, CT)을 기반으로 합니다. 하지만 조영제는 일부 환자에게 알레르기 반응을 일으키거나 신장에 추가적인 부담을 줄 수 있으며, 검사 비용과 방사선 피폭량 또한 무시할 수 없는 문제였습니다. 

이번에 케임브리지 연구팀이 개발한 기술은 **조영제를 전혀 쓰지 않는 비조영 컴퓨터단층촬영(Non-Contrast Computed Tomography, 이하 NCCT)**을 활용합니다 [출처 2]. 쉽게 말해, 추가적인 약물 주입이나 복잡한 준비 없이 이미 일상적으로 널리 쓰이는 일반 CT 사진만 가지고도 AI가 고도의 분석을 수행해 암을 잡아내는 것입니다. 이는 비용은 낮추고 안전성은 높여, 더 많은 사람들이 일상적인 건강검진에서 암을 조기 발견할 수 있는 길을 열어줍니다 [출처 17].

## 쉽게 이해하기: RADAR AI는 어떻게 작동할까?

그렇다면 이 AI는 도대체 어떻게 사진 한 장으로 암을 판별해내는 것일까요? 

케임브리지 연구팀은 **RADAR(Radiological Domain-Adaptive Recognition, 방사선 도메인 적응 인식)**라는 이름의 2단계 딥러닝(Deep Learning, 인간의 신경망을 모방하여 컴퓨터가 스스로 학습하게 만드는 AI 기술) 프레임워크를 개발했습니다 [출처 5, 출처 9]. 

이해를 돕기 위해 비유를 해보겠습니다. 초보 미술 학생에게 명화 속 위조품을 찾게 하는 상황을 상상해보세요. 처음에는 학생이 정교한 붓질의 차이를 잘 모릅니다. 하지만 1,300장이 넘는 다양한 엑스레이와 CT 데이터(구체적으로는 1,329장의 스캔 데이터)를 통해 '정상적인 신장의 결 텍스처'와 '미세하게 이상징후를 보이는 조직'의 차이를 혹독하게 연습합니다 [출처 1, 출처 2, 출처 17]. 

- **1단계 학습**: AI는 먼저 대규모의 멀티 인스티튜셔널(다기관) CT 스캔 데이터를 학습하여 신장의 기본적인 해부학적 구조와 정상 조직의 패턴을 익힙니다 [출처 2, 출처 5].
- **2단계 정밀 분석**: 이후 저선량 및 풀도스(full-dose) NCCT 스캔을 통해 아주 미세한 이상 소견이나 초기 암 조직의 형태적 특징을 정밀하게 가려냅니다 [출처 2, 출처 5].

이 과정은 마치 **사진 앱에서 흐릿한 배경 속 숨은 그림을 찾아내는 지능형 필터**와 같습니다. 인간의 눈으로는 단순한 음영 차이로 지나치기 쉬운 미세한 변화를 AI는 수치와 패턴으로 분석해 '여기가 수상하다'고 정확히 짚어내는 것입니다.

---

## 보이지 않는 위험을 허무는 기술의 힘

의학 기술이 발전할수록 역설적으로 환자가 겪어야 하는 검사의 고통과 번거로움도 늘어나는 경우가 많습니다. 매년 수많은 사람들이 정기 검진을 받지만, 복잡한 사전 준비나 약물 부작용에 대한 우려는 여전히 문턱으로 작용합니다. 

특히 신장암처럼 뚜렷한 전조 증상이 없는 질환의 경우, 검진의 문턱을 낮추는 것은 수만 명의 생명을 구할 수 있는 결정적 열쇠가 됩니다. 조영제 투여 과정이 생략된다는 것은 단순히 불편함을 없애는 것을 넘어, 알레르기 위험이 있는 환자들도 안심하고 검진대에 누울 수 있음을 의미합니다. 기술이 복잡함을 더하는 것이 아니라 오히려 일상의 간소함과 안전을 선물하는 방향으로 진화하고 있는 것입니다.

## 현재 상황: 실제 임상 시험에서의 놀라운 성적표

이 기술이 단순한 실험실 속 연구에 그치지 않는다는 점이 가장 고무적입니다. 

연구팀은 약 4,000명에 가까운 참가자(총 3,999명)를 대상으로 대규모 스크리닝 임상 시험을 진행했습니다 [출처 1, 출처 17]. 또한 요크셔 신장암 스크리닝 시험(Yorkshire Kidney Screening Trial) 등과의 연계를 통해 실제 폐암 검진 커뮤니티 기반 CT 스크리닝 과정에서 복부 병리를 함께 스크리닝하는 실효성을 검증했습니다 [출처 11].

그 결과는 놀라웠습니다. 
- 스크리닝 시험에서 발견된 확진된 신장암 사례 **100%를 정확히 검출(13건 중 13건 모두 발견)**해냈습니다 [출처 1, 출처 17].
- 그러면서도 특이도(Specificity, 질병이 없는 사람을 정상으로 판정할 확률)는 **최대 93.4%**에 달했습니다 [출처 1, 출처 17]. 이는 불필요한 오진이나 가짜 양성(False Positive)으로 인해 환자들이 겪는 불안과 추가 검사 비용을 대폭 줄여준다는 것을 의미합니다.

또한 연구팀이 진행한 미시뮬레이션(Microsimulation, 가상의 환자 군집과 의료 환경을 컴퓨터로 모의 실험하는 기법) 결과에 따르면, 이러한 AI 트리아지(환자 분류 및 선별 시스템)를 도입할 경우 **신장암 검진 비용을 44%, 방사선 피폭량을 29%까지 절감**할 수 있는 것으로 나타났습니다 [출처 17]. 안전성과 경제성 두 마리 토기를 모두 잡은 셈입니다.

## 앞으로 어떻게 될까?

이번 연구는 비조영 CT가 초기 암 진단에는 한계가 있다는 기존의 의학적 통념을 정면으로 반박했습니다 [출처 10, 출처 17]. 물론 향후 더 광범위한 인종과 다양한 병원 장비 환경에서의 추가 임상 검증이 필요하겠지만, 기술의 방향성은 명확합니다.

가까운 미래에는 정기 건강검진에서 폐나 심장 검진을 위해 찍은 일반 CT 스캔만으로도, AI가 백그라운드에서 신장 등 복부 주요 장기의 이상 여부를 동시에 스캔해주는 시대가 도래할 것입니다. 환자가 별도의 추가 비용이나 검사 고통을 겪지 않아도, AI가 묵묵히 우리의 건강을 24시간 지켜주는 든든한 동반자가 되는 것입니다.

---

## MindTickleBytes의 AI 기자 시선

이번 케임브리지 연구팀의 성과는 AI가 의료 분야에서 어떻게 '인간의 한계'를 보완하는지 보여주는 모범적인 사례입니다. 조영제라는 장벽을 허물고, 누구나 부담 없이 찍는 일반 CT만으로 100%의 암 검출률을 달성했다는 것은 기술이 나아가야 할 방향이 복잡함이 아니라 '접근성과 안전성'에 있음을 일깨워줍니다. 앞으로도 기술이 차가운 알고리즘이 아닌, 따뜻한 생명의 방패가 되기를 기대해봅니다.

## 참고자료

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