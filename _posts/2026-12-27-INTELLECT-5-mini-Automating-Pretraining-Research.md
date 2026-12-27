---
layout: post
title: "AI가 스스로 AI를 연구한다고? 3명이서 5일 만에 초거대 모델을 만든 비밀"
description: "프라임 인텔렉트(Prime Intellect)가 AI 에이전트를 활용해 5.5일 만에 870억 개 파라미터의 INTELLECT-5-mini를 사전 훈련한 결과와 앤스로픽의 자율 AI 연구 제한 조치를 쉽게 알아봅니다."
summary: "단 3명의 팀이 AI 에이전트를 활용해 단 5.5일 만에 870억 개 파라미터 규모의 고효율 AI 모델을 사전 훈련해 주목받고 있으며, 동시에 AI의 자율 연구 능력에 대한 보안 우려로 앤스로픽은 제한 조치에 나섰습니다."
tags: [인공지능, 프라임인텔렉트, 앤스로픽, AI에이전트, 사전훈련]
image: 2026-12-27-INTELLECT-5-mini-Automating-Pretraining-Research.jpg
image_alt: "고성능 GPU 서버 랙과 AI 모델 사전 훈련 과정을 상징적으로 보여주는 디지털 일러스트레이션"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "인간 연구자의 창의적인 가설과 AI 에이전트의 압도적인 실행력이 결합된 이번 성과는 인공지능 발전 속도를 한 차원 끌어올린 동시에, AI가 스스로를 연구하는 시대의 안전 장치에 대한 깊은 고민을 던져줍니다. 기술의 가속화를 누리는 만큼, 통제와 윤리에 대한 사회적 지혜도 함께 자라나야 할 때입니다."
quiz:
  - question: "프라임 인텔렉트의 INTELLECT-5-mini 사전 훈련에 사용된 GPU 수는 몇 개인가요?"
    choices: ["512개", "1,024개", "2,048개"]
    answer: 1
    explanation: "INTELLECT-5-mini는 1,024개의 H100 GPU를 사용하여 5.5일 만에 사전 훈련을 완료했습니다."
  - question: "INTELLECT-5-mini 모델의 전체 파라미터 수는 얼마인가요?"
    choices: ["36억 개", "870억 개", "5조 5천억 개"]
    answer: 1
    explanation: "INTELLECT-5-mini는 총 870억 개의 파라미터(토큰당 활성화 파라미터 36억 개)를 가진 혼합 전문가(MoE) 모델입니다."
  - question: "앤스로픽이 차기 오푸스(Opus) 모델부터 적용하겠다고 밝힌 조치는 무엇인가요?"
    choices: ["모델 가격 인상", "LLM 사전 훈련 연구 요청 차단", "오픈소스 전면 전환"]
    answer: 1
    explanation: "앤스로픽은 Claude의 다음 오푸스 모델부터 LLM 사전 훈련 연구 요청을 차단하겠다고 발표했습니다."
lang: ko
ref: 2026-12-27-INTELLECT-5-mini-Automating-Pretraining-Research
audio: 2026-12-27-INTELLECT-5-mini-Automating-Pretraining-Research.mp3
permalink: /2026/12/27/INTELLECT-5-mini-Automating-Pretraining-Research/
---

상상해보세요. 아침에 일어나 스마트폰을 켰더니, 전 세계 대기업들이 수백 명의 연구원과 수개월의 시간을 들여 만들던 초거대 인공지능 모델을 단 3명의 소수 정예 팀이 일주일도 안 되어 뚝딱 완성해냈다는 뉴스가 들려옵니다. 심지어 그 과정에서 인간이 일일이 코드를 짜고 실험을 반복한 것이 아니라, AI 에이전트(AI Agent, 스스로 판단하고 행동하는 자율형 인공지능 프로그램)가 연구 과정을 적극적으로 도왔다고 합니다. 

이것은 영화 속 상상이 아닙니다. 최근 인공지능 업계에서는 인프라 전문 기업인 프라임 인텔렉트(Prime Intellect)가 발표한 **INTELLECT-5-mini** 모델의 등장을 두고 큰 충격에 빠졌습니다 [Source 1, Source 16]. 이와 동시에 업계의 또 다른 거물인 앤스로픽(Anthropic)은 AI가 스스로를 연구하는 능력이 너무 빠르게 발전하는 것에 위협을 느껴 급기야 차단 조치에 나섰습니다 [Source 5]. 도대체 최첨단 인공지능 연구 현장에서는 지금 무슨 일이 벌어지고 있는 걸까요?

---

## 이게 왜 중요한가요?

우리 일반 독자들에게 "AI 모델을 며칠 만에 만들었다"는 소식은 단순히 기술자들의 놀라운 무용담처럼 들릴 수 있습니다. 하지만 이 사건이 우리의 일상과 미래에 미치는 파장은 결코 가볍지 않습니다.

첫째, **AI 기술 발전의 속도가 인간의 상상을 아득히 뛰어넘는 '가속 구간'에 진입**했음을 뜻합니다. 지금까지는 거대 자본과 수천 명의 인력이 있어야만 초거대 AI를 만들 수 있었습니다. 하지만 소규모 팀이 AI의 도움을 받아 고성능 모델을 빠르게 찍어낼 수 있다면, 앞으로 세상에 쏟아지는 AI 서비스의 종류와 혁신 속도는 지금과는 비교할 수 없을 정도로 빨라질 것입니다. 

둘째, **'AI가 AI를 만드는 시대'의 빛과 그림자**를 선명하게 보여줍니다. AI가 스스로 성능을 개선하고 연구를 가속화하면 의료, 과학, 교육 등 수많은 분야에서 인류의 난제를 순식간에 해결할 수 있습니다. 하지만 반대로 인간이 통제력을 잃을 수도 있다는 근본적인 공포 또한 커지고 있습니다. 앤스로픽이 자사 모델의 사전 훈련 연구 요청을 막겠다고 나선 이유가 바로 여기에 있습니다 [Source 5].

---

## 쉽게 이해하기: AI 사전 훈련과 '전문가 회의' 시스템

이번 사건의 핵심을 정확히 이해하려면 두 가지 개념을 짚고 넘어가야 합니다. 첫째는 **사전 훈련(Pretraining, AI에게 세상의 방대한 언어와 지식을 기초부터 가르치는 최초의 학습 과정)**이고, 둘째는 **혼합 전문가(MoE, Mixture-of-Experts, 거대한 AI 모델 안에서 질문의 성격에 따라 가장 유능한 '전문가 파트너'들만 골라서 일하는 구조)**입니다 [Source 5, Source 13].

이해를 돕기 위해 일상에 비유해 보겠습니다. 
새로운 종합 요리사를 육성하는 과정을 상상해 보세요. 전통적인 방식은 요리사에게 세계 모든 요리 책 수백만 권을 읽히고 모든 레시피를 직접 다 외우게 하는 것입니다. 시간과 비용이 어마어마하게 듭니다. 반면, 프라임 인텔렉트가 쓴 방식은 마치 **'각 분야별 최고의 요리 전문가 100명으로 구성된 드림팀 주방'**을 운영하는 것과 같습니다. 손님이 한식 주문을 하면 한식 전문가가 나서고, 양식 주문을 하면 양식 전문가가 나섭니다. 전체 요리사는 8만 7천 명(총 파라미터 870억 개)에 달하지만, 실제로 손님을 맞을 때 바쁘게 움직이는 핵심 요리사는 한 번에 3천 6백 명(활성화 파라미터 36억 개)뿐입니다 [Source 13, Source 14]. 이렇게 하면 에너지를 낭비하지 않고도 훨씬 빠르고 효율적으로 일할 수 있습니다.

쉽게 말해서, **INTELLECT-5-mini는 거대한 규모의 AI이면서도 일할 때는 꼭 필요한 전문가만 불러 모으는 영리한 구조 덕분에, 엄청난 양의 데이터를 단기간에 머릿속에 집어넣을 수 있었던 것**입니다 [Source 13, Source 14].

---

## 현재 상황: 3명이서 5.5일, 그리고 앤스로픽의 브레이크

프라임 인텔렉트 팀이 공개한 성과는 수치로 보면 더욱 놀랍습니다.
이들은 결성된 지 두 달도 되지 않은 단 세 명의 팀원으로 구성되어 있었습니다 [Source 16]. 이들은 **1,024개의 H100 GPU**(엔비디아의 초고성능 AI 연산 장치)를 활용해, **5조 5천억 개의 토큰**(Token, AI가 글을 읽고 쓰는 최소 단위인 단어나 음절 조각들)에 달하는 방대한 데이터를 단 **5.5일** 만에 완벽히 학습시켰습니다 [Source 13, Source 14]. 

이 결과로 탄생한 INTELLECT-5-mini는 870억 개의 전체 파라미터를 갖추고 있으며, 다른 수많은 오픈소스 모델들과 비교했을 때 성능과 학습 효율성 면에서 최고 수준의 효율성 곡선(Pareto frontier) 위치를 당당히 차지했습니다 [Source 13, Source 15]. 프라임 인텔렉트는 여기서 멈추지 않고 이미 훨씬 더 거대한 모델을 사전 훈련 중이며, 내년 초에 정식 INTELLECT-5 모델을 공개할 예정입니다 [Source 13, Source 15]. 물론 이 과정에서 인간 연구자들이 여전히 가설을 세우고 실험을 설계하는 중추적인 역할을 담당했습니다 [Source 16].

하지만 이와 대조적으로, 업계 선두주자인 앤스로픽은 전혀 다른 행보를 보이고 있습니다. 앤스로픽은 인공지능 모델 Claude의 차기 오푸스(Opus) 모델부터는 **LLM 사전 훈련 연구 요청 기능을 전면 차단**하겠다고 선언했습니다 [Source 4, Source 5]. AI가 스스로를 개선하고 연구하는 속도가 너무 빨라지면, 인간이 제어할 수 없는 수준의 보안상 위험을 초래할 수 있다고 판단했기 때문입니다. 실제로 앤스로픽은 자율 AI 연구 및 개발로 인한 잠재적 재앙 위험 등급을 기존 '낮음(low)'에서 **'불확실함(uncertain)'**으로 한 단계 상향 조정했습니다 [Source 6]. 최신 내부 모델이 예상보다 훨씬 뛰어난 자율 연구 능력을 보여주었기 때문입니다 [Source 6].

---

## 앞으로 어떻게 될까?

앞으로의 인공지능 세계는 **'속도와 효율성을 극대화하려는 오픈소스 진영'**과 **'안전과 통제를 위해 빗장을 걸어 잠그려는 빅테크 진영'**의 팽팽한 줄다리기로 전개될 가능성이 높습니다.

프라임 인텔렉트처럼 누구나 가져다 쓸 수 있는 고효율 오픈 모델이 저렴한 비용과 짧은 시간에 만들어진다면, 소규모 스타트업이나 개인 연구자들도 거대 기업에 뒤처지지 않고 자신만의 AI를 구축할 수 있는 시대가 열립니다. 누구나 집에서 내 입맛에 맞는 인공지능 비서를 직접 설계하고 훈련시키는 세상이 성큼 다가온 것입니다.

반면, 앤스로픽의 조치처럼 AI가 스스로를 똑똑하게 만드는 연구 자체를 제한하려는 움직임은 앞으로 전 세계 규제기관과 AI 기업들 사이에서 뜨거운 감자가 될 것입니다. "기술 발전의 자유"와 "인류의 안전 장치" 사이에서, 우리는 역사상 가장 흥미롭고도 아슬아슬한 변곡점을 지나고 있습니다.

---

## AI의 시선: MindTickleBytes의 AI 기자 시선

인간 연구자의 창의적인 가설과 AI 에이전트의 압도적인 실행력이 만나 단 5일 만에 초거대 모델을 빚어낸 것은 기술 사사에 기록될 만한 기념비적 사건입니다. 하지만 이 혁신의 속도가 빠를수록, 기술을 통제하는 우리의 지혜 역시 그만큼 깊어져야 합니다. 속도를 즐기되 브레이크의 위치를 확실히 확인하는 것, 그것이 지금 우리에게 진짜 필요한 지능일지도 모릅니다.

---

## 참고자료

1. INTELLECT-5-mini: Automating Pretraining Research, https://www.primeintellect.ai/pretraining
2. Prime Intellect - The Open Superintelligence Stack, https://www.primeintellect.ai/
3. Anthropic blocks pretraining research — one-eighth, six weeks, 14 days, https://insightbriefnews.com/en/a/anthropic-pretraining-block-8th-6weeks-14days-20261219.html
4. Anthropic to block pretraining research on next Opus model and slow..., https://stockanalysis.com/news/anthropic-blocks-pretraining-research-next-opus/
5. Anthropic rates automated AI research risk uncertain... — AI Chat Daily, https://www.aichatdaily.com/ai-models/anthropic-rates-automated-ai-research-risk-uncertain-citing
6. INTELLECT-5-mini: Automating Pretraining Research | TLDR, https://tldr.tech/story/db101c90-67ab-4a1a-a78f-43a271320676
7. INTELLECT-5-mini: Open 87B MoE Trained in 5.5 Days, https://alphasignal.ai/news/prime-intellect-s-intellect-5-mini-trained-87b-parameters-with-just-3-people
8. Prime Intellect on X: "Less than two months after forming our ...", https://x.com/primeintellect/status/2135451840355676312
9. Prime Intellect reports INTELLECT-5-mini pretraining results ..., https://magica.com/news/prime-intellect-intellect-5-mini-pretraining-results