---
layout: post
title: "말을 한 글자씩 뱉던 시대는 가고... 블랙 포레스트 Labs의 신개념 언어 모델 'FLUNG 8B'의 비밀"
description: "유명 이미지 생성 AI를 만든 블랙 포레스트 Labs가 공개한 FLUNG 8B 언어 모델의 원리와 플로우 매칭(Flow Matching) 기술을 쉽게 알아봅니다."
summary: "유명 이미지 생성 AI를 만든 블랙 포레스트 Labs가 1조 개의 토큰으로 처음부터 학습한 80억 파라미터 언어 플로우 모델 FLUNG 8B를 공개했습니다. 한 글자씩 뱉어내던 기존 AI와 달리 128개 토큰 블록 단위로 텍스트를 정제하는 혁신적인 방식을 살펴봅니다."
tags: [FLUNG 8B, Black Forest Labs, AI, Flow Matching, 언어 모델]
image: 2026-12-08-Black-forest-labsflung-8B-language-flow-transformer.jpg
image_alt: "블랙 포레스트 Labs의 FLUNG 8B 언어 플로우 모델 구조를 직관적으로 표현한 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "기존의 한 글자씩 뱉어내던 챗봇 방식에서 벗어나, 블록 단위로 전체 글을 다듬어 나가는 플로우 매칭 접근법은 향후 AI의 처리 속도와 효율성에 거대한 전환점을 마련할 것입니다."
quiz:
  - question: "FLUNG 8B 모델의 이름은 어떤 두 단어의 조합에서 유래했나요?"
    choices: ["FLOW + LANGUAGE", "FLUX + LANGUAGE", "FOREST + LANGUAGE"]
    answer: 1
    explanation: "FLUNG이라는 이름은 FLUX와 laNGuage(언어)의 합성어로 알려져 있습니다 [Source 14]."
  - question: "FLUNG 8B 모델이 텍스트를 정제할 때 사용하는 기본 블록 크기는 몇 토큰인가요?"
    choices: ["64 토큰", "128 토큰", "256 토큰"]
    answer: 1
    explanation: "FLUNG 8B는 128개의 토큰 블록 단위로 텍스트를 정제하는 특징을 지닙니다 [Source 10]."
  - question: "증류(Distillation) 과정을 거친 후 FLUNG 8B 모델은 최대 몇 배의 속도 향상을 기록하나요?"
    choices: ["3배", "7배", "13배"]
    answer: 2
    explanation: "관련 자료에 따르면, 8B 모델은 증류 후 최대 13배의 속도 향상(speed-up)에 도달할 수 있습니다 [Source 3]."
lang: ko
ref: 2026-12-08-Black-forest-labsflung-8B-language-flow-transformer
audio: 2026-12-08-Black-forest-labsflung-8B-language-flow-transformer.mp3
permalink: /2026/12/08/Black-forest-labsflung-8B-language-flow-transformer/
---

상상해보세요. 아침에 일어나서 스마트폰 화면을 켜고 AI에게 긴 보고서 초안 작성을 부탁했습니다. 기존의 대형 언어 모델들은 마치 오래된 타자기처럼 첫 번째 단어를 치고, 그다음 단어를 고민하듯 뚝뚝 끊기며 한 글자씩 화면에 글자를 밀어 올렸습니다. 문장이 길어질수록 화면 속 AI가 글을 토해내는 속도가 답답하게 느껴진 적이 한 번쯤 있으실 겁니다.

그런데 이미지 생성 AI 분야에서 주목받았던 주역들이 이번에는 텍스트 처리 방식을 완전히 뒤엎는 새로운 모델을 선보였습니다. 바로 독일의 AI 연구 기업 블랙 포레스트 Labs(Black Forest Labs)가 선보인 언어 모델, **FLUNG 8B**입니다 [출처: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]. 이들은 완전히 새로운 방식으로 글을 다루는 모델 구조의 가능성을 제시하고 있습니다 [출처: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)].

---

## 이게 왜 중요한가요?

우리가 매일 쓰는 인공지능 챗봇들은 대개 토큰(Token, 단어 조각이나 글자의 단위)을 차례대로 생성하는 자기회귀(Autoregressive, 이전의 결과를 바탕으로 다음 순서를 차례대로 예측하는 방식) 방식을 사용합니다. 이 방식은 구조상 한 번에 하나의 단어 위주로 만들어내므로, 긴 문장 생성 시 시간이 소요되는 특징이 있습니다. 

반면 FLUNG 8B는 전혀 다른 접근을 취합니다. 이 모델은 80억 개(8B)의 파라미터(Parameter, AI가 학습하며 판단 기준을 잡는 매개변수)를 가진 언어 플로우 모델로, 약 1조 개의 오픈소스 토큰 데이터를 바탕으로 학습되었습니다 [출처: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)]. 개발사 이름인 FLUX와 언어를 뜻하는 laNGuage를 결합해 **FLUNG**이라는 이름이 붙은 이 모델은 [출처: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)], 텍스트를 한 글자씩 뱉어내는 대신 **128개의 토큰 블록 단위**로 전체를 다듬어 나가는 방식을 택했습니다 [출처: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)].

이러한 접근은 AI 연구 및 응용 관점에서 큰 시사점을 줍니다. 첫째, 텍스트 생성 처리 방식의 다양성을 넓히고 효율성 개선 가능성을 보여줍니다. 둘째, 오픈소스 생태계에 새로운 고성능 아키텍처 대안이 추가됨으로써 연구자들이 최신 모델 구조를 검토하고 활용할 수 있는 폭이 몰라보게 넓어집니다.

---

## 쉽게 이해하기: 플로우 매칭(Flow Matching)의 개념

그렇다면 플로우 매칭(Flow Matching, 무작위 노이즈 상태에서 일정한 흐름과 궤적을 따라 원하는 결과물로 다듬어가는 생성 기법)이란 무엇일까요? 이해를 돕기 위해 비유를 들어보겠습니다.

> **이렇게 비유해 볼까요?**
> 미술가가 처음부터 완벽한 획을 한 번에 그어 내려가는 것이 아니라, 거친 스케치 위에 점차 명암과 형태를 균형 있게 다듬어 가며 완성된 그림을 빚어내는 것과 같습니다. FLUNG 8B는 초기 상태에서 시작해 일정한 흐름을 따라가며 텍스트의 구조를 정돈해 나가는 방식을 취합니다.

이 기술은 이미지 및 생성 분야에서 쓰이던 흐름 맞춤(Rectified Flow) 개념과 맥락을 같이 합니다 [출처: [FLUX от Black Forest Labs — генерация картинок быстрее...](https://fichi.ai/home/flux-obzor/)]. 블랙 포레스트 Labs는 이러한 원리를 언어 영역으로 확장했습니다 [출처: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]. 

자료에 따르면, FLUNG 8B는 텍스트를 **128개의 토큰**으로 이루어진 블록 단위로 다룹니다 [출처: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)]. 여기서 토큰은 단어 전체, 단어의 일부 또는 기호가 될 수 있습니다 [출처: [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)]. 모델은 변분 플로우 매칭(Variational Flow Matching) 기법을 통해 텍스트를 정교하게 다듬어 나갑니다 [출처: [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3), [Black Forest Labs представила FLUNG 8B с генерацией...](https://dzen.ru/a/axWykXoZwQQaeQmk)].

---

## 현재 상황: 독일 프라이부르크에서 시작된 도전과 1조 개의 토큰

블랙 포레스트 Labs는 독일 프라이부르크임브라이스가우(Freiburg im Breisgau)에 위치하며, 스테빌리티 AI(Stability AI) 출신 연구진들이 설립한 기업으로 알려져 있습니다 [출처: [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))]. 이들은 이미지 생성 모델인 FLUX 시리즈를 개발한 경력이 있습니다 [출처: [GitHub - black-forest-labs/flux2: Official inference repo for...](https://github.com/black-forest-labs/flux2), [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))]. 

이번에 공개된 FLUNG 8B는 언어 모델 영역에서도 독자적인 아키텍처의 가능성을 시험하는 결과물입니다 [출처: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)]. 

- **학습 규모**: 약 1조 개의 오픈소스 토큰을 활용해 방대하게 학습되었습니다 [출처: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung), [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)].
- **구조적 특징**: 언어의 이산적(Discrete, 연속되지 않고 딱 떨어지는 형태로 구분되는) 특성에 맞춘 스케일링 레시피를 따르며, 노이즈가 섞인 임베딩(Embedding, 컴퓨터가 이해할 수 있도록 단어를 숫자로 변환한 형태) 상태에서 디코딩 가능한 수준으로의 변환 과정을 분석합니다 [출처: [Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003)].
- **오픈소스 공개**: 허깅페이스(Hugging Face, 개발자들이 AI 모델과 코드를 공유하는 세계적인 플랫폼) 등을 통해 모델 가중치가 공개되어 있습니다 [출처: [Black-forest-labs/flung-8B language flow transformer](https://huggingface.co/black-forest-labs/flung-8b), [Black Forest Labs открыла веса языковой модели FLUNG 8B](https://neuro-ai.ru/news/black-forest-labs-otkryla-vesa-jazykovoi-modeli-flung-8b.html)].

테스트 결과에 따르면, FLUNG 8B는 유사한 규모의 오픈소스 이산 확산(Discrete Diffusion) 모델들과 비교 가능한 성능을 보이며 병렬 디코딩 환경에서 안정성을 유지합니다 [출처: [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung)]. 특정 설정에서는 패스당 최대 6.5개의 토큰 처리 성능을 나타냅니다 [출처: [4 декабря Black Forest Labs представила веса языковой...](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)].

---

## 향후 전망: 증류 기술과 속도 향상 가능성

연구팀의 자료에 따르면, FLUNG 8B 모델은 증류(Distillation, 거대하고 복잡한 모델의 핵심 지식을 더 작고 가벼운 모델에 효율적으로 옮겨 심는 기술) 과정을 거칠 경우 최대 13배의 속도 향상(speed-up)에 도달할 수 있는 것으로 보고되었습니다 [출처: [Towards Training Your Language Flow Model from Scratch | Papers with Code](https://paperswithcode.co/paper/2612.06003)].

이러한 연구 결과는 향후 언어 모델의 처리 속도와 효율성 개선 방향에 있어 새로운 시각을 제공합니다. 기존의 자기회귀 방식 중심의 구조에 '플로우 매칭'이라는 대안적 접근이 어떤 영향을 미칠지 기대를 모으고 있습니다 [출처: [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)].

---

## MindTickleBytes의 AI 기자 시선

언어 모델 분야에서 새로운 아키텍처와 생성 방식을 탐구하는 시도는 기술적 다양성을 넓히는 데 크게 기여합니다. 블랙 포레스트 Labs가 이미지 생성에서 검증받은 흐름 맞춤의 원리를 언어로 확장한 이번 시도가 향후 AI 모델 연구에 어떤 흥미로운 시발점이 될지 따뜻한 눈으로 지켜볼 만합니다.

---

## 참고자료

1. [Black-forest-labs/flung-8B language flow transformer](https://huggingface.co/black-forest-labs/flung-8b)
2. [FLUNG: Towards Training Your Language Flow Model from Scratch](https://bfl.ai/research/flung)
3. [Towards Training Your Language Flow Model from Scratch | Papers with Code](https://paperswithcode.co/paper/2612.06003)
4. [4 декабря Black Forest Labs представила веса языковой... | Дзен](https://huggingface.co/black-forest-labs/flung-8b/discussions/3)
5. [Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003)
6. [GitHub - black-forest-labs/flux2: Official inference repo for...](https://github.com/black-forest-labs/flux2)
7. [FLUX от Black Forest Labs — генерация картинок быстрее...](https://fichi.ai/home/flux-obzor/)
8. [Black Forest Labs представила FLUNG 8B с генерацией... | Дзен](https://dzen.ru/a/axWykXoZwQQaeQmk)
9. [Black Forest Labs открыла веса языковой модели FLUNG 8B](https://neuro-ai.ru/news/black-forest-labs-otkryla-vesa-jazykovoi-modeli-flung-8b.html)
10. [Flux (нейронная сеть) — Википедия](https://ru.wikipedia.org/wiki/Flux_(нейронная_сеть))
11. [Black Forest Labs выпустили текстовую модель FLUNG 8B: flow...](https://nnets.ru/news/black-forest-labs-vypustili-tekstovuju-model-flung-8b-flow-matching-dobralsja-do-jazyka)