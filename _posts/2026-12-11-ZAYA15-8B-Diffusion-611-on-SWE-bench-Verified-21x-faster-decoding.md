---
layout: post
title: "AI가 스스로 코드를 고치고 2배 빠르게 달린다: ZAYA1.5-8B-Diffusion의 비밀"
description: "지고라(Zyphra)가 공개한 새로운 오픈소스 AI 모델 ZAYA1.5-8B-Diffusion이 코딩 테스트 SWE-bench에서 61.1%를 기록하며 속도와 성능을 모두 잡은 비결을 알아봅니다."
summary: "지고라가 공개한 ZAYA1.5-8B-Diffusion은 확산 기법과 자기 추측 디코딩을 결합해, 전체 88억 개의 매개변수 중 13억 개만 활성화하면서도 기존 모델 대비 최대 2.1배 빠른 속도와 SWE-bench Verified 61.1%의 뛰어난 성능을 보여줍니다."
tags: [AI, 오픈소스, 코딩AI, 디퓨전, 지고라]
image: 2026-12-11-ZAYA15-8B-Diffusion-611-on-SWE-bench-Verified-21x-faster-decoding.jpg
image_alt: "화려한 디지털 코드 화면 속에서 빛나는 AI 모델의 구조를 시각화한 그래픽"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "속도와 추론 능력을 동시에 잡은 이번 모델은 AI 에이전트가 실무 개발 현장에 깊숙이 파고드는 전환점이 될 것입니다."
quiz:
  - question: "ZAYA1.5-8B-Diffusion이 전체 매개변수 중 실시간으로 작동하는 활성 매개변수의 크기는 얼마인가요?"
    choices: ["88억 개", "13억 개", "13만 개"]
    answer: 1
    explanation: "이 모델은 전체 8.8B(88억) 개의 매개변수를 가졌지만, 토큰당 약 1.3B(13억) 개만 활성화되어 효율성을 높입니다."
  - question: "ZAYA1.5-8B-Diffusion이 채택한 핵심 생성 기법은 무엇인가요?"
    choices: ["자가 추측 확산(Self-speculative diffusion) 디코딩", "단순 순차적 텍스트 생성", "이미지 기반 프롬프트 렌더링"]
    answer: 0
    explanation: "한 번의 포워드 패스에서 마스크된 확산으로 블록을 초안 작성하고 자가 회귀 방식으로 검증하는 자가 추측 확산 디코딩을 사용합니다."
  - question: "이 모델이 오픈소스로 공개되면서 적용된 라이선스는 무엇인가요?"
    choices: ["GPL v3", "Apache 2.0", "MIT License"]
    answer: 1
    explanation: "지고라는 Hugging Face를 통해 Apache 2.0 라이선스로 모델 가중치를 오픈소스 공개했습니다."
lang: ko
ref: 2026-12-11-ZAYA15-8B-Diffusion-611-on-SWE-bench-Verified-21x-faster-decoding
audio: 2026-12-11-ZAYA15-8B-Diffusion-611-on-SWE-bench-Verified-21x-faster-decoding.mp3
permalink: /2026/12/11/ZAYA15-8B-Diffusion-611-on-SWE-bench-Verified-21x-faster-decoding/
---

아침에 일어나 커피 한 잔을 마시며 컴퓨터를 켰을 때, 어제 밤새 쌓인 수십 개의 버그를 AI 동료가 말끔히 고쳐놓았다면 어떨까요? 혹은 스마트폰 화면에서 복잡한 문서와 코드가 눈 깜짝할 사이에 정리되어 나타난다면 말입니다. 인공지능(AI) 기술이 비약적으로 발전하면서 우리는 이제 단순히 질문에 답하는 AI를 넘어, 스스로 판단하고 일하는 '에이전트(Agent, 자율적으로 목표를 수행하는 프로그램)' 시대의 입구에 서 있습니다.

하지만 지금까지의 AI는 한 가지 치명적인 약점이 있었습니다. 똑똑해질수록 몸집이 커지고, 생각하는 속도가 답답할 정도로 느려진다는 점입니다. 마치 엄청나게 박식하지만 글을 쓸 때 단어 하나하나를 사전을 뒤가며 펜으로 꼭꼭 눌러쓰는 천재 학자 같았죠. 이 때문에 복잡한 개발 업무나 에이전트 작업에 AI를 투입하려면 엄청난 컴퓨팅 자원과 기다림이 필요했습니다.

바로 이러한 한계를 정면으로 돌파하겠다고 나선 모델이 있습니다. AI 스타트업 지고라(Zyphra)가 공개한 **ZAYA1.5-8B-Diffusion** [Source 1, Source 11]이 그 주인공입니다. 이 모델은 코딩 능력을 측정하는 엄격한 평가에서 놀라운 성적을 거두었을 뿐만 아니라, 기존 AI가 글을 쓰는 방식 자체를 뒤흔들며 속도와 성능이라는 두 마리 토끼를 모두 잡았습니다 [Source 9, Source 15]. 도대체 이 모델이 무엇이고, 왜 기술계가 들썩이고 있는지 함께 살펴보겠습니다.

---

## 이게 왜 중요한가요?

일반 사용자나 개발자들에게 속도와 효율성은 곧 '비용'이자 '경험'입니다. AI가 아무리 똑똑해도 답변을 얻는 데 10초가 걸린다면 실시간 대화나 실무 에이전트 작업에 쓰기 어렵습니다. 특히 소프트웨어 개발이나 복잡한 문제 해결을 수행하는 에이전트 작업은 수많은 시행착오와 긴 코드 생성이 필수적이기 때문에 속도가 생명입니다.

ZAYA1.5-8B-Diffusion은 오픈소스 생태계에 큰 충격을 던졌습니다. 이 모델은 코딩 및 에이전트 작업 평가인 'SWE-bench Verified'에서 **61.1%**라는 높은 점수를 기록했습니다 [Source 9, Source 15]. 이 수치가 얼마나 대단하냐면, 훨씬 더 몸집이 큰 대형 모델들과 어깨를 나란히 하면서도 동급 혹은 그 이상의 성능을 훨씬 가벼운 체급에서 구현해냈기 때문입니다.

구체적으로 이 모델은 16개의 코딩, 에이전트 및 추론 평가에서 평균 **49.5%**를 기록하여, 대형 모델인 넴오트론(Nemotron 3.5 Lightning)과 대등한 성능을 보이면서도 크기는 3분의 1 미만으로 줄였습니다 [Source 15, Source 16]. 게다가 허깅페이스(Hugging Face)를 통해 **Apache 2.0 라이선스**로 전 세계 개발자와 연구자들에게 오픈소스로 풀렸습니다 [Source 11, Source 12, Source 15]. 누구나 가져다 상업적이거나 연구 목적으로 자유롭게 쓸 수 있는 강력한 무기가 생긴 셈입니다.

---

## 쉽게 이해하기: AI가 글을 '한 자씩' 쓰던 시대는 갔다

전통적인 언어 모델들은 글을 쓸 때 책을 읽듯 단어를 맨 앞부터 맨 뒤까지 하나씩 순서대로(Autoregressive, 자가 회귀 방식으로) 찍어냅니다. "나는 오늘 아침에..."라는 문장이 있으면 '나는', 그다음 '오늘', 그다음 '아침에'를 차례대로 순서대로 계산해 나갑니다. 글이 길어질수록 시간이 오래 걸릴 수밖에 없는 구조입니다.

여기서 **ZAYA1.5-8B-Diffusion**의 핵심 돌파구가 등장합니다. 이 모델은 **자가 추측 확산(Self-speculative diffusion) 디코딩**이라는 독특한 방식을 사용합니다 [Source 1, Source 9]. 

비유하자면, 화가가 그림을 그릴 때 전체적인 윤곽과 스케치를 한 번에 훅 그려놓고(확산 과정), 그 위에 세부 묘사가 올바른지 빠르게 확인하는(검증 과정) 것과 비슷합니다. ZAYA1.5-8B-Diffusion은 단일 가중치 세트를 사용해 한 번의 전방향 연산(Forward pass) 속에서 토큰 블록의 초안을 마스크드 디퓨전(Masked diffusion)으로 동시에 뚝딱 만들어낸 뒤, 이를 자가 회귀 방식으로 검증합니다 [Source 1, Source 11].

다른 별도의 초안 작성 모델(Draft model)을 따로 둘 필요 없이, 모델 하나가 스스로 초안을 치고 빠르게 검증까지 끝내버리는 것입니다 [Source 12]. 그 결과 기존 방식보다 **최대 2.1배 더 빠른 속도**로 글을 디코딩해 냅니다 [Source 1, Source 9, Source 11]. 출력 결과물의 품질 분포는 기존의 느린 순차 방식과 똑같이 유지하면서 말입니다 [Source 1, Source 9].

### 숫자로 체감하는 규모와 성능

- **매개변수 구조**: 전체 88억(8.8B) 개의 총 매개변수를 가지고 있지만, 토큰을 처리할 때는 약 13억(1.3B) 개만 활성화됩니다 [Source 1, Source 9, Source 15]. 몸집은 가볍지만 필요할 때는 전체 지식을 동원할 수 있는 구조입니다.
- **초고속 연산**: 단일 B200 GPU 환경에서 초당 **25,000개 이상의 토큰**을 지속적으로 처리할 수 있는 놀라운 속도를 보여줍니다 [Source 15].
- **넉넉한 기억력**: 최대 **131,072 토큰**에 달하는 방대한 컨텍스트 창을 지원하여, 긴 소스 코드나 수백 페이지에 달하는 문서도 한 번에 기억하고 분석할 수 있습니다 [Source 17]. vLLM 환경에서도 원활하게 구동됩니다 [Source 17].

상상해보세요. 여러분이 수만 줄짜리 거대한 레거시(Legacy, 과거에 개발되어 현재 사용 중인 낡은) 소프트웨어 프로젝트를 고치고 싶을 때, AI에게 전체 코드를 통째로 넘겨주고 몇 초 만에 완벽한 수정본과 디버깅 결과를 받아볼 수 있는 세상이 열리고 있는 것입니다.

---

## 현재 상황: 에이전트의 실무 투입이 빨라진다

현재 ZAYA1.5-8B-Diffusion은 오픈소스 AI 커뮤니티와 개발자들 사이에서 큰 주목을 받고 있습니다. 과거에는 고성능 코딩 에이전트를 돌리려면 거대하고 비용이 많이 드는 독점 모델이나 엄청난 GPU 클러스터가 필요했습니다. 하지만 지고라가 공개한 이번 모델은 적은 활성 매개변수(1.3B)와 압도적인 디코딩 속도(2.1배)를 바탕으로 개인 개발자나 중소 규모 기업도 고성능 AI 에이전트 시스템을 구축할 수 있는 길을 열어주었습니다 [Source 1, Source 9, Source 15].

특히 SWE-bench Verified에서 61.1%라는 점수를 기록했다는 것은, AI가 단순히 문법에 맞는 코드를 짜는 수준을 넘어 실제 깃허브(GitHub, 소스 코드 저장소)상의 복잡한 이슈와 버그를 파악하고 수정 패치를 작성하는 실무 능력이 크게 향상되었음을 의미합니다 [Source 9, Source 15].

물론 오픈소스 모델인 만큼, 실제 프로덕션(Production, 실서비스 운영) 환경의 복잡한 보안 요구사항이나 기업 내부의 특수한 레거시 시스템에 적용할 때는 세심한 파인튜닝(Fine-tuning, 미세조정)과 테스트가 필요합니다. 하지만 배포 라이선스가 친화적인 Apache 2.0이라는 점에서 상업적 활용과 커뮤니티 기반의 발전 속도는 더욱 빨라질 것으로 예상됩니다 [Source 11, Source 12, Source 15].

---

## 앞으로 어떻게 될까?

앞으로 AI 모델의 발전 방향은 '더 거대하게' 만드는 것에서 '더 영리하고 빠르게' 만드는 방향으로 완전히 이동하고 있습니다. ZAYA1.5-8B-Diffusion이 보여준 자가 추측 확산 디코딩 기술은 언어 생성의 패러다임을 바꿀 잠재력을 품고 있습니다.

단순히 텍스트를 한 글자씩 타이핑하듯 출력하던 시대가 저물고, 블록 단위로 병렬적으로 사고하고 확산(Diffusion) 기법을 통해 순식간에 결과물을 조립해 내는 모델들이 표준이 될 것입니다. 에이전트가 개발자의 지시를 받아 스스로 코드를 작성하고, 테스트를 돌리고, 버그를 고치는 일련의 과정이 실시간 대화만큼이나 빠르게 이루어지는 미래가 성큼 다가왔습니다.

우리는 이제 'AI가 답을 줄 때까지 기다리는 시간'을 걱정하지 않아도 되는 시대를 맞이하고 있습니다. 속도와 효율성의 한계를 깬 이번 오픈소스 모델의 등장이 앞으로 전 세계 개발 생태계와 AI 에이전트 시장에 어떤 파장을 몰고 올지 주목해 볼 시점입니다.

---

## MindTickleBytes의 AI 기자 시선

> 속도와 효율성은 AI가 일상과 실무에 깊숙이 스며들기 위해 넘어야 할 가장 높은 산이었습니다. ZAYA1.5-8B-Diffusion은 확산 기법이라는 독창적인 접근으로 그 산을 가볍게 뛰어넘으며, 오픈소스 AI가 얼마나 멀리 진화할 수 있는지 증명해 보였습니다 [Source 1, Source 9, Source 11, Source 15].

---

## 참고자료

1. [ZAYA1.5-8B-Diffusion: 61.1% on SWE-bench Verified, 2.1x faster decoding](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion)
2. [ZAYA1.5-8B-Diffusion hits 61.1% · Hacker News | Zeli](https://zeli.app/story/50843159)
3. [Zyphra Open-Sources ZAYA1.5-8B-Diffusion: an 8.8B-Total, 1.3B ...](https://aicoder.com/news/news-20261211-zyphra-zaya1-5-8b-diffusion-self-speculative-diffusion-llm-swe-bench-61-1-apache-2-0)
4. [Zyphra opens ZAYA1.5-8B-Diffusion weights and reports 3.2 ...](https://www.aitoolspost.com/news/zyphra-opens-zaya15-8b-diffusion-with-3-2-tokens-per-forward-pass-401c4715)
5. [ZAYA1.5-8B-Diffusion: Fast Agentic Diffusion - dev48.org](https://dev48.org/en/articles/zaya15-8b-diffusion-fast-agentic-diffusion)
6. [Zyphra/ZAYA1.5-8B-Diffusion - Hugging Face](https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion)
7. [Zyphra ZAYA1.5-8B-Diffusion Hits 61.1% on SWE-bench](https://emergent.sh/news/zyphra-zaya1-5-8b-diffusion-hits-61-1-swe)
8. [ZAYA1.5-8B-Diffusion: 61.1% on SWE-bench Verified, 2.1x ...](https://www.ai-club.cn/frontier-article/79475)
9. [ZAYA1.5-8B-Diffusion API Pricing & Benchmarks | LMSpeed](https://lmspeed.net/model/zaya1-5-8b-diffusion)
10. [ZAYA1-8B Technical Report - arXiv.org](https://arxiv.org/pdf/2605.05365v1)