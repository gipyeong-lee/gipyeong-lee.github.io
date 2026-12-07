---
layout: post
title: "AI가 스마트폰 안에서 눈을 뜨다: 22MB 크기로 모든 것을 보고 읽는 초소형 비전 모델 ‘Mirage’"
description: "클라우드 연결 없이 스마트폰이나 노트북에서 직접 이미지 분석, 글자 인식, 물체 탐지를 단 한 번에 수행하는 22MB 초소형 비전 모델 Mirage를 파헤칩니다."
summary: "단 22MB 크기와 5,100만 개의 파라미터로 스마트폰에서 직접 보고, 읽고, 탐지하는 혁신적인 온디바이스 비전 모델 Mirage의 기술과 가치를 알아봅니다."
tags: [AI, Mirage, VLM, 온디바이스AI, 머신러닝]
image: 2026-12-07-Mirage-VLM-and-OCR-and-Detection-and-Segment-and-Decide-in-22-MB.jpg
image_alt: "스마트폰 화면 위로 이미지 분석과 텍스트 인식이 실시간으로 이루어지는 모습을 표현한 미니멀한 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "클라우드 거대 서버에 의존하던 비전 AI가 이제 주머니 속 스마트폰 안으로 들어왔습니다. 22MB라는 압도적인 경량화는 일상 속 AI 활용의 문턱을 파괴하는 신호탄입니다."
quiz:
  - question: "Mirage 모델의 파일 용량은 얼마인가요?"
    choices: ["약 22 MB", "약 500 MB", "약 2 GB"]
    answer: 0
    explanation: "Mirage는 단 22 MB의 초소형 파일 용량으로 스마트폰과 노트북 같은 일반 소비자 기기에서 직접 구동됩니다."
  - question: "Mirage가 복잡한 시각적 추론을 효율적으로 처리하기 위해 사용하는 핵심 프레임워크 이름은 무엇인가요?"
    choices: ["Machine Mental Imagery (기계적 정신 이미지)", "Cloud Pixel Streamer", "Deep Neural Vision Matrix"]
    answer: 0
    explanation: "Mirage는 숨겨진 시각 토큰과 텍스트를 교차 배치하는 'Machine Mental Imagery' 프레임워크를 사용합니다."
  - question: "Mirage가 공개된 오픈소스 라이선스는 무엇인가요?"
    choices: ["MIT License", "Apache 2.0", "GPLv3"]
    answer: 1
    explanation: "Mirage는 개방적이고 자유로운 활용이 가능한 Apache 2.0 라이선스로 공개되었습니다."
lang: ko
ref: 2026-12-07-Mirage-VLM-and-OCR-and-Detection-and-Segment-and-Decide-in-22-MB
audio: 2026-12-07-Mirage-VLM-and-OCR-and-Detection-and-Segment-and-Decide-in-22-MB.mp3
permalink: /2026/12/07/Mirage-VLM-and-OCR-and-Detection-and-Segment-and-Decide-in-22-MB/
---

상상해보세요. 인터넷이 전혀 터지지 않는 지하철 안에서, 스마트폰 카메라로 영수증이나 외국어 표지판을 비추기만 해도 인공지능(AI)이 즉시 글자를 읽어내고, 필요한 정보를 표 형태로 정리해주며, 화면 속 물체의 위치까지 정확하게 짚어냅니다. 거대한 서버로 데이터를 전송할 필요도 없고, 소중한 개인 정보가 외부로 유출될 염려도 없습니다. 

최근 AI 업계에서 이러한 상상을 현실로 만들어줄 아주 작고 영리한 모델이 등장했습니다. 바로 칵투스(Cactus) 등 연구진이 선보인 비전 모델 **Mirage**입니다 [[출처 1](https://cactuscompute.com/blog/mirage), [출처 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]. 오늘은 이 22MB짜리 초소형 AI가 어떻게 스마트폰의 눈과 귀가 되어줄 수 있는지 쉽게 알아보겠습니다.

---

## 이게 왜 중요한가요?

지금까지 우리가 사용해 온 고성능 시각-언어 모델(VLM, Vision-Language Model, 이미지와 텍스트를 동시에 이해하는 AI)은 엄청나게 거대했습니다. 사진 한 장을 분석하기 위해 수십 기가바이트(GB)의 모델 용량이 필요했고, 이 때문에 스마트폰 내부에서 직접 처리하기란 불가능에 가까웠습니다. 기존 스마트폰은 사진을 찍어 클라우드 서버로 보내고, 서버가 이를 처리한 뒤 결과를 돌려주는 방식을 써야만 했습니다.

이 방식은 몇 가지 명백한 한계가 있습니다. 첫째, 인터넷 연결이 필수적이어서 네트워크가 불안정한 환경에서는 무용지물이 됩니다. 둘째, 대규모 서버를 유지하고 호출하는 데 막대한 비용이 듭니다. 셋째, 가족 사진이나 비밀 문서, 신용카드 정보 같은 민감한 개인 정보가 외부 서버로 전송되므로 보안 우려가 늘 따라붙습니다.

하지만 **Mirage**는 파일 크기가 단 **22MB**에 불과합니다 [[출처 1](https://cactuscompute.com/blog/mirage), [출처 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)]. 22MB는 스마트폰으로 찍은 고화질 사진 한 장 크기보다도 작습니다. 이 작은 용량 덕분에 스마트폰이나 노트북 같은 일반 소비자 기기에서 클라우드 연결 없이 독립적으로 실행될 수 있으며, 이는 모바일 AI 생태계에 완전히 새로운 지평을 엽니다 [[출처 1](https://cactuscompute.com/blog/mirage), [출처 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)]. 비유하자면, 거대한 도서관 전체를 들고 다니는 대신 언제 어디서나 펼쳐볼 수 있는 가벼운 요약 수첩을 손에 쥔 것과 같습니다.

---

## 쉽게 이해하기: Mirage는 어떻게 동작할까요?

### 1. 백화점 안내원과 속기사의 협업
쉽게 말해서, 기존의 대형 비전 AI가 '모든 백화점의 도면과 상품 위치를 머릿속에 다 외우고 있는 대형 안내 로봇'이었다면, Mirage는 '핵심만 요약된 메모장을 들고 고객의 요구를 척척 해결해 주는 만능 안내원'에 비유할 수 있습니다. 

Mirage는 약 5,100만 개(51.3M)의 조절 가능한 숫자값인 **파라미터(Parameter, AI가 학습하며 지식을 쌓는 연결 고리)**를 가지고 있습니다 [[출처 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/), [출처 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]. 거대 언어 모델들이 수천억 개의 파라미터를 쓰는 것과 비교하면 깃털처럼 가벼운 수치입니다. 그럼에도 불구하고 이 모델은 이미지를 설명하고, 물체를 찾고, 글자를 읽고, 영역을 구분하는 여러 작업을 **단 한 번의 패스(Single Pass, AI가 데이터를 한 번 쭉 훑는 과정)**로 동시에 해냅니다 [[출처 1](https://cactuscompute.com/blog/mirage), [출처 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].

### 2. 머릿속으로 그림을 그리는 기술: '머신 멘탈 이메이저리(Machine Mental Imagery)'
Mirage가 이렇게 작으면서도 똑똑한 비결은 독특한 구조에 있습니다. 연구진은 이 모델에 **Machine Mental Imagery(기계적 정신 이미지)**라는 프레임워크를 적용했습니다 [[출처 2](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main), [출처 7](https://vlm-mirage.github.io/)].

우리가 복잡한 시각 문제를 풀 때 직접 눈앞에 그림을 세밀하게 그리지 않고 머릿속으로 상상하며 추론하는 것처럼, Mirage는 이미지를 통째로 커다란 픽셀 단위로 계속 만들어내는 대신 **압축된 잠재 시각 토큰(Latent Visual Tokens, 이미지의 핵심 시각적 특징을 압축한 데이터 조각)**을 일반 텍스트 토큰과 교차 배치하여 처리합니다 [[출처 2](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main), [출처 7](https://vlm-mirage.github.io/)]. 이렇게 하면 고화질 이미지를 직접 생성하느라 낭비되는 엄청난 연산량을 아끼면서도, 복잡한 멀티모달(시각과 언어 결합) 추론 성능을 극대화할 수 있습니다 [[출처 2](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main)].

---

## 현재 상황: 무엇을 할 수 있나?

Mirage는 작지만 다재다능한 능력을 뽐냅니다. 스마트폰 내부에서 로컬로 구동되면서도 다음과 같은 핵심 기능들을 완벽히 수행합니다.

* **이미지 설명 (Describing Images)**: 사진에 무엇이 담겨 있는지 자연어로 명확하게 설명합니다 [[출처 1](https://cactuscompute.com/blog/mirage), [출처 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].
* **물체 탐지 (Detection)**: 이미지 속에서 특정 물체나 사람의 위치를 정확히 찾아냅니다 [[출처 1](https://cactuscompute.com/blog/mirage), [출처 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].
* **문자 인식 (OCR, Optical Character Recognition)**: 이미지 속 텍스트를 빠르고 정확하게 읽어냅니다 [[출처 1](https://cactuscompute.com/blog/mirage), [출처 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].
* **세분화 (Segmentation)**: 이미지 속 객체의 경계를 따라 정교하게 마스크(영역)를 그려냅니다 [[출처 1](https://cactuscompute.com/blog/mirage), [출처 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].
* **구조화된 양식 채우기 (Filling Structured Forms)**: 영수증이나 문서의 비정형 데이터를 정돈된 형태로 변환합니다 [[출처 1](https://cactuscompute.com/blog/mirage)].

이 모든 기능이 단 22MB 용량 속에서, 스마트폰과 노트북의 로컬 하드웨어 환경만으로 작동한다는 것은 개발자와 일반 사용자 모두에게 큰 매력입니다 [[출처 1](https://cactuscompute.com/blog/mirage), [출처 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)]. 더욱이 이 모델은 **Apache 2.0 라이선스**로 공개되어 누구나 자유롭게 활용하고 연구할 수 있습니다 [[출처 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].

---

## 앞으로 어떻게 될까?

Mirage와 같은 초소형 온디바이스(On-Device, 기기 자체 탑재) AI의 등장은 우리가 기술을 사용하는 방식을 근본적으로 바꿉니다. 앞으로는 스마트폰 속 개인 비서가 셀룰러 데이터나 와이파이가 전혀 터지지 않는 비행기 안이나 오지에서도 사진 속 문서를 실시간으로 번역하고 요약해 줄 수 있게 됩니다. 

클라우드 서버 비용과 보안 문제에서 완전히 자유로워지기 때문에, 일상적인 모바일 앱들에 시각 AI 기능이 물 흐르듯 자연스럽게 녹아들 전망입니다. 우리의 주머니 속 작은 기기들이 이제는 세상을 온전히 '보고', '읽고', '생각하는' 시대로 성큼 다가섰습니다.

---

## MindTickleBytes AI 기자 시선

클라우드 거대 서버에 의존하던 비전 AI가 이제 주머니 속 스마트폰 안으로 들어왔습니다. 22MB라는 압도적인 경량화는 일상 속 AI 활용의 문턱을 파괴하는 신호탄입니다.

---

## 참고자료

1. [Mirage: VLM and OCR and Detection and Segment and Decide in 22 MB](https://cactuscompute.com/blog/mirage)
2. [GitHub - vadimadze/Mirage-VLM-OCR: [CVPR 2026] Machine Mental Imagery](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main)
3. [Mirage: Running Complex Vision Tasks Locally with Only 22 MB](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)
4. [Mirage, a 22 MB vision model by Cactus | Nic's notes](https://notes.nicolasdeville.com/ai/cactus-mirage/)
5. [Mirage vision model: 22MB VLM on your phone - elsolitario.org](https://elsolitario.org/en/2026/12/06/mirage-cactus-22mb-vision-model-phone/)
6. [Engineering Blog | Cactus](https://cactuscompute.com/blog)
7. [Machine Mental Imagery](https://vlm-mirage.github.io/)