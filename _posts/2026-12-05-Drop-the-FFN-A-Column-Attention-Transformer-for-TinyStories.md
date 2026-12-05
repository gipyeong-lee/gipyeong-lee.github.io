---
layout: post
title: "AI의 뇌 속 거대 부품을 떼어낸다? ‘드롭 더 FFN’과 초소형 언어 모델의 비밀"
description: "거대 언어 모델의 핵심 부품인 FFN을 없애거나 간소화하는 실험, 그리고 1천만 개 미만의 파라미터로도 동화 수준의 유창한 글을 쓰는 타이니이토리스(TinyStories) 연구의 모든 것."
summary: "트랜스포머 구조에서 독립적으로 단어를 변환하는 FFN 부품을 제거하거나 대체하려는 최신 연구와, 어린아이의 언어 습득 과정에서 영감을 받아 5천만 개 이하의 매개변수로 완벽한 문법의 이야기를 만드는 초소형 AI 실험을 알아봅니다."
tags: [AI, Transformer, TinyStories, FFN, MachineLearning]
image: 2026-12-05-Drop-the-FFN-A-Column-Attention-Transformer-for-TinyStories.jpg
image_alt: "초소형 AI 모델과 트랜스포머 구조를 상징적으로 보여주는 미니멀하고 직관적인 일러스트레이션"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "거대화만이 정답이던 AI 세상에서, 핵심 부품을 과감히 덜어내며 근본 원리를 탐구하는 시도는 기술의 지속 가능성을 위해 매우 중요합니다."
quiz:
  - question: "트랜스포머(Transformer) 구조에서 단어 간의 상호 의존성을 파악하는 핵심 비-임베딩 부품은 무엇인가요?"
    choices: ["피드 포워드 네트워크 (FFN)", "어텐션 (Attention)", "바이트페어 토크나이저 (BPE Tokenizer)"]
    answer: 1
    explanation: "어텐션(Attention)은 문장 내 단어들 사이의 관계와 상호 의존성을 위치에 상관없이 포착하는 역할을 합니다."
  - question: "TinyStories 프레임워크가 보여준 연구 결과 중 올바른 설명은 무엇인가요?"
    choices: ["5천만 개 미만의 매개변수를 가진 소형 언어 모델도 유창하고 문법에 맞는 짧은 이야기를 생성할 수 있다.", "AI 모델은 반드시 1조 개 이상의 매개변수가 있어야만 문장을 만들 수 있다.", "FFN 부품 없이는 트랜스포머 모델이 아예 작동하지 않는다."]
    answer: 0
    explanation: "TinyStories 연구는 5천만 개 미만, 심지어 1천만 개 미만의 매개변수와 단순한 구조로도 거의 완벽한 문법과 다양한 문단을 가진 이야기를 생성할 수 있음을 증명했습니다."
  - question: "'Drop the FFN' 프로젝트에서 테스트하고자 하는 핵심 아이디어는 무엇인가요?"
    choices: ["채널이 자기 주의(Self-attention) 스코어링 아이디어를 활용해 읽을 채널을 결정하고 FFN의 역할을 대신할 수 있는지 검증", "모델의 크기를 10배 이상 키워서 성능을 극대화하기", "텍스트 데이터를 음성 데이터로 완벽하게 변환하기"]
    answer: 0
    explanation: "'Drop the FFN' 프로젝트는 어텐션의 스코어링 방식을 채널 레벨에 적용하여 FFN의 작업을 대체할 수 있는지 테스트합니다."
lang: ko
ref: 2026-12-05-Drop-the-FFN-A-Column-Attention-Transformer-for-TinyStories
audio: 2026-12-05-Drop-the-FFN-A-Column-Attention-Transformer-for-TinyStories.mp3
permalink: /2026/12/05/Drop-the-FFN-A-Column-Attention-Transformer-for-TinyStories/
---

상상해보세요. 아침에 스마트폰을 열어 아이에게 읽어줄 짧은 동화를 AI에게 부탁합니다. "숲속에 사는 다정한 아기 토끼 이야기 하나 만들어줘." 그러자 AI는 단 몇 초 만에 문법적 오류 하나 없이 세세한 문단들로 이루어진 따뜻한 이야기를 뚝딱 완성해냅니다. 우리는 흔히 이런 자연스러운 문장 생성이 수천억 개의 파라미터(매개변수)와 거대한 슈퍼컴퓨터가 있어야만 가능하다고 생각합니다. 

하지만 과학자들은 물어봅니다. "정말 그렇게 커야만 할까요? 아니면 AI의 뇌 구조에서 불필요한 부품을 과감히 덜어내고도 똑같이 똑똑할 수 있을까요?" 최근 인공지능 연구계에서는 트랜스포머(Transformer) 구조의 핵심 부품 중 하나인 피드 포워드 네트워크(Feed Forward Network, 이하 FFN)를 아예 빼버리거나 다른 방식으로 대체하려는 독창적인 실험이 진행되고 있습니다 [출처 1, 출처 8]. 이른바 **'Drop the FFN'** 프로젝트와 **타이니이토리스(TinyStories)** 탐구의 세계로 함께 떠나보겠습니다 [출처 1, 출처 11].

---

## 이게 왜 중요한가요?

오늘날 우리가 사용하는 대형 언어 모델(LLM)들은 나날이 거대해지고 있습니다. 수천억, 혹은 수조 개의 조절 가능한 숫자값(파라미터)을 탑재한 AI는 엄청난 전력과 막대한 비용을 소모합니다. 스마트폰이나 소형 웨어러블 기기처럼 전력이 부족하고 성능이 제한된 환경에서 거대 AI를 구동하는 것은 여전히 큰 난제입니다.

비유하자면, 거대 언어 모델을 스마트폰에서 구동하는 것은 대형 화물 트럭을 좁은 골목길에 들이밀어 운전하는 것과 비슷합니다. 엔진은 거대하고 힘이 좋지만, 우리가 일상적으로 마주하는 가벼운 일상 업무나 소소한 대화에는 과도한 자원이 낭비되는 것입니다. 

만약 AI 모델의 핵심 뼈대에서 불필요하게 복잡한 부품을 덜어내거나 단순화할 수 있다면 어떻게 될까요? 스마트폰, 가정용 IoT 기기, 심지어 아주 저렴한 칩셋 위에서도 인간의 아이처럼 유창하고 창의적인 글을 쓰는 초소형 AI(SLM, Small Language Model)를 마음껏 실행할 수 있게 됩니다 [출처 11]. 이는 개인 정보 보호가 철저히 보장되는 온디바이스 AI(On-device AI) 대중화의 결정적 열쇠가 될 수 있습니다. 즉, AI 기술이 소수의 거대 데이터센터를 넘어 우리 손 안의 모든 기기로 스며드는 지속 가능한 미래를 열어주는 것입니다.

---

## 쉽게 이해하기: AI의 뇌 부품 교체 프로젝트

현대 인공지능의 표준 뼈대인 트랜스포머(Transformer) 아키텍처는 크게 두 가지 핵심 비-임베딩(Non-embedding) 부품으로 이루어져 있습니다 [출처 8]. 바로 **어텐션(Attention)**과 **피드 포워드 네트워크(FFN)**입니다 [출처 8].

쉽게 비유하자면, 트랜스포머 구조는 거대한 도서관 운영 시스템과 같습니다. 
- **어텐션(Attention)**은 독서실 책상에 앉은 학생이 책을 읽을 때, 문장 속 단어들이 서로 어떤 관계가 있는지 문맥을 파악하는 '시선과 연결망'입니다. 자기가 주목해야 할 단어를 스스로 찾아내 연결합니다 [출처 1, 출처 8].
- 반면 **FFN(Feed Forward Network)**은 각 단어 개별적으로 독립된 비선형 변환을 거치며 지식을 가공하고 소화하는 '개인용 작업대' 역할을 합니다 [출처 8].

> **쉽게 말해서:** 어텐션이 "이 단어와 저 단어가 연결되어 있네!" 하고 관계를 살피는 눈이라면, FFN은 각 단어의 의미를 개별적으로 깊게 다듬고 소화하는 정미소 같은 곳입니다 [출처 8].

그런데 **'Drop the FFN'** 연구팀은 대담한 의문을 품었습니다. "어텐션이 토큰(Token, AI가 인식하는 단어 조각의 단위)들이 자신의 활성화 값을 이용해 읽을 대상을 결정하는 것처럼, 채널(Channel)도 똑같은 스코어링 방식을 써서 읽을 채널을 결정하고 FFN의 역할을 대신할 수 있지 않을까?" 즉, 복잡하고 무거운 FFN 부품을 과감히 제거하거나 다른 가벼운 구조로 대체하려는 시도입니다 [출처 1, 출처 9].

여기에 더해, **TinyStories** 프로젝트는 AI가 언어를 배우는 과정을 인간 아이의 언어 습득과 비교합니다. 연구에 따르면 13세가 될 때까지 인간 아이가 접하는 언어적 노출량은 1억 단어가 채 되지 않습니다 [출처 11, 출처 14]. 이처럼 방대하고 복잡한 인터넷 전체를 학습시키지 않고도, 아주 단순하고 잘 정제된 동화 데이터셋을 활용하면 AI가 얼마나 작아질 수 있는지 증명했습니다 [출처 11, 출처 14]. 아이들이 읽는 동화책은 문법 구조가 단순하고 반복적이지만, 이야기의 인과관계와 서사 구조를 온전히 담고 있습니다. AI 역시 이 원리를 따를 때 거대한 지식 백과사전 없이도 훌륭한 문장을 구사할 수 있게 되는 것입니다.

---

## 현재 상황: 1천만 개 미만의 파라미터로 동화를 쓰다

현재 오픈소스 커뮤니티와 연구진은 다양한 초소형 언어 모델 실험을 통해 이 아이디어를 검증하고 있습니다. 

- **초소형 모델의 놀라운 유창성:** 마이크로소프트의 Ronen Eldan 등이 주도한 TinyStories 프레임워크는 5천만 개 미만의 매개변수, 심지어 1천만 개 미만의 총 파라미터와 단 하나의 트랜스포머 블록만 가진 모델도 다양한 문단으로 이루어진 다채로운 이야기를 거의 완벽한 문법으로 생성해낼 수 있음을 보여주었습니다 [출처 11, 출처 12, 출처 14].
- **다양한 규모의 실험들:** 개발자들과 연구자들은 656K(65만 6천 개) 파라미터라는 극도로 작은 실험용 모델부터 20M(2천만 개), 22.7M, 110M 규모의 Llama 파생 모델까지 다양한 초소형 아키텍처를 테스트하고 있습니다 [출처 3, 출처 5, 출처 16, 출처 17].
- **부품 대체 시도:** 예를 들어 `GriffithLLM-TinyStories` 같은 모델은 트랜스포머의 어텐션, 임베딩, 레이어 정규화(LayerNorm) 등은 그대로 둔 채, FFN 부분만 논리 게이트(LUTs)로 교체하여 성능을 시험합니다 [출처 2]. 또한 `Drop the FFN` 프로젝트는 PyTorch 모듈을 통해 정적 FFN을 활성화 기반 채널 믹싱(Channel mixing)으로 대체하는 실험을 수행 중입니다 [출처 9].

이러한 연구들은 단순히 이론에 그치지 않고, 오픈소스 진영에서 활발한 코드 구현과 모델 공유로 이어지며 실질적인 데이터와 벤치마크 결과를 축적하고 있습니다. 모델의 크기가 작아도 정제된 데이터와 효율적인 구조 설계가 뒷받침된다면 충분히 훌륭한 문장 생성 능력을 발휘할 수 있음을 실증적으로 보여주는 셈입니다 [출처 11].

---

## 앞으로 어떻게 될까?

앞으로의 인공지능 발전은 단순히 "더 크게, 더 많이"를 외치던 무식한 확장(Scale-up) 시대에서, "더 작게, 더 영리하게"를 추구하는 정밀 설계(Precision design) 시대로 이동할 가능성이 높습니다.

우리는 머지않아 스마트폰뿐만 아니라 스마트 가전, 웨어러블 안경, 장난감 로봇 등 일상 속 모든 소형 기기에서 인터넷 연결 없이도 부드럽고 자연스러운 대화를 나누는 AI를 만나게 될 것입니다. FFN을 간소화하거나 제거하는 기술이 성숙해질수록, AI는 전력 소모를 획기적으로 줄이면서도 인간의 어린 시절 독서 경험처럼 순수하고 창의적인 언어 능력을 구사하게 될 것입니다. 

기술의 발전이 거대함에서 효율성과 본질 탐구로 전환되는 이 시점에서, 초소형 AI 모델들은 우리가 인공지능과 공존하는 방식을 완전히 재정의할 잠재력을 품고 있습니다.

---

## AI의 시선

MindTickleBytes의 AI 기자 시선: 거대 언어 모델의 발전 속에서 '더 많은 파라미터'라는 마법에 취해 있던 업계에, TinyStories와 FFN 경량화 연구는 신선한 충격을 줍니다. 아이가 적은 단어만으로도 세상을 이해하고 이야기를 만들어내듯, AI 역시 본질에 집중한 구조적 혁신을 통해 가볍고 강력해질 수 있음을 증명하고 있습니다. 이는 자원 제약이 있는 환경에서도 AI의 혜택을 누릴 수 있게 만드는 포용적 기술 발전의 마중물이 될 것입니다.

---

## 참고자료

1. [Drop the FFN – A Column Attention Transformer for TinyStories](https://github.com/jiaminres/drop-the-ffn)
2. [Monruho/GriffithLLM-TinyStories· Hugging Face](https://huggingface.co/Monruho/GriffithLLM-TinyStories)
3. [GitHub - PavDrg/TinyStories-Transformer-Small-Language-Model-20M-parameters](https://github.com/PavDrg/TinyStories-Transformer-Small-Language-Model-20M-parameters)
4. [sbartlett97/sot-phase1-tinystories-dense_half_ffn-seed123 · Pirate Face](https://pirateface.co/sbartlett97/sot-phase1-tinystories-dense_half_ffn-seed123)
5. [110M Llama on TinyStories | llamac – Weights & Biases](https://wandb.ai/capecape/llamac/reports/110M-Llama-on-TinyStories--Vmlldzo1MDUxOTE1)
6. [TinyStories by Ronen Eldan - YouTube](https://www.youtube.com/watch?v=iNhrW0Nt7zs)
7. [One Wide Feedforward is All You Need](https://arxiv.org/html/2309.01826)
8. [GitHub - jiaminres/drop-the-ffn: A PyTorch Transformer that ...](https://github.com/jiaminres/drop-the-ffn/tree/main)
9. [Study Notes: Stanford CS336 Language Modeling from Scratch ...](https://bearbearyu1223.github.io/posts/cs336-the-complete-experiment-for-tinystories-transformer/)
10. [[2305.07759] TinyStories: How Small Can Language Models Be and Still Speak Coherent English?](https://arxiv.org/abs/2305.07759)
11. [TinyStories: How Small Can Language Models Be and Still Speak Coherent English? - Microsoft Research](https://www.microsoft.com/en-us/research/publication/tinystories-how-small-can-language-models-be-and-still-speak-coherent-english/)
12. [Language Modeling, Part 6: Transformers - Connor Davis](https://www.connorjdavis.com/p/language-modeling-part-6-transformers)
13. [TinyStories Small Language Model Framework (ACL Anthology PDF)](https://aclanthology.org/2025.findings-ijcnlp.142.pdf)
14. [Aashw1n/tinystories-22M · Pirate Face](https://pirateface.co/Aashw1n/tinystories-22M)
15. [duckyblender/tinystories-656k:latest/model](https://ollama.com/duckyblender/tinystories-656k:latest/blobs/e06e68395e91)