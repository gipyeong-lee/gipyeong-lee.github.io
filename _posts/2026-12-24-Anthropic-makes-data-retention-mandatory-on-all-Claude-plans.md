---
layout: post
title: "AI와 나눈 비밀 대화, 정말 사라질까? 앤트로픽의 데이터 보관 정책 논란"
description: "인기 AI 클로드(Claude)가 모든 플랜에 30일 데이터 보관 의무화를 도입하면서 벌어진 기업 반발과 정책 조정 과정을 쉽게 풀어드립니다."
summary: "앤트로픽이 클로드(Claude) 전 플랜에 30일 데이터 보관 의무를 도입하자 기업들이 반발했고, 이에 클라우드 저장 및 제로 데이터 보관 베타 등 보완책을 마련했습니다."
tags: [AI, Claude, Anthropic, DataRetention, TechNews]
image: 2026-12-24-Anthropic-makes-data-retention-mandatory-on-all-Claude-plans.jpg
image_alt: "컴퓨터 화면 앞에 앉아 고민하는 사용자의 모습"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI의 성능 향상을 위한 데이터 수집과 프라이버시 보호 사이의 균형점 찾기는 AI 시대의 영원한 숙제입니다."
quiz:
  - question: "앤트로픽이 새롭게 도입한 커버드 모델(covered models) 관련 데이터 보관 기간은 기본적으로 며칠인가요?"
    choices: ["7일", "30일", "1년"]
    answer: 1
    explanation: "앤트로픽은 커버드 모델에 대해 30일간의 데이터 보관 요구 사항을 구현했습니다."
  - question: "기업 고객들의 반발 이후 앤트로픽이 발표한 대안 중 하나는 무엇인가요?"
    choices: ["데이터 보관 전면 폐지", "자사 클라우드에 30일 보관 로그 저장 허용", "모든 대화를 영구 보관"]
    answer: 1
    explanation: "기업 고객이 의무적인 30일 보관 로그를 앤트로픽 서버가 아닌 자사 클라우드에 보관할 수 있도록 허용할 계획입니다."
  - question: "대화 데이터를 AI 학습 등에 활용하는 것과 관련해 사용자가 할 수 있는 선택은 무엇인가요?"
    choices: ["옵트아웃(opt-out) 거부 설정", "서비스 탈퇴만 가능", "선택권 없음"]
    answer: 0
    explanation: "사용자는 'Help improve Claude' 기능 등에서 데이터 활용을 원하지 않을 경우 옵트아웃(opt-out)을 선택할 수 있습니다."
lang: ko
ref: 2026-12-24-Anthropic-makes-data-retention-mandatory-on-all-Claude-plans
audio: 2026-12-24-Anthropic-makes-data-retention-mandatory-on-all-Claude-plans.mp3
permalink: /2026/12/24/Anthropic-makes-data-retention-mandatory-on-all-Claude-plans/
---

상상해보세요. 어느 날 아침, 출근길에 스마트폰을 열어 회사 보안이 걸린 기밀 문서나 민감한 개인 일정을 AI 비서에게 털어놓으며 정리해 달라고 부탁합니다. "이 내용은 절대 다른 곳에 저장되거나 남지 않겠지?"라는 믿음을 가지고 말입니다. 그런데 대형 인공지능(AI) 서비스가 갑자기 "우리가 보안 강화를 위해 또는 더 똑똑해지기 위해, 당신과 나눈 대화를 무조건 일정 기간 서버에 남겨두겠습니다"라고 선언한다면 여러분은 어떤 기분이 드실까요? 

최근 대화형 인공지능 클로드(Claude)를 개발한 앤트로픽(Anthropic)이 전 플랜을 대상으로 데이터 보관 정책에 손을 대면서 전 세계 테크 업계가 발칵 뒤집혔습니다 [[Source 1], [Source 4], [Source 14]]. AI의 비약적인 발전 이면에 숨겨진 ‘데이터 보관과 프라이버시’의 충돌, 과연 무슨 일이 벌어지고 있는지 살펴보겠습니다.

---

## 이게 왜 중요한가요?

우리가 일상에서 사용하는 대형 언어 모델(Large Language Model, LLM, 인간의 언어를 이해하고 생성하는 인공지능 구조)은 그저 마법처럼 똑똑해지는 것이 아닙니다 [[Source 3]]. 수많은 사람들이 주고받는 실제 대화와 피드백 데이터는 AI가 어떤 답변이 유용하고 정확한지 학습하는 핵심 영양분입니다 [[Source 3]]. 

하지만 기업이나 개발자, 그리고 철저한 보안을 요구하는 공공기관이나 금융권 입장에서는 이야기가 다릅니다. 내가 AI에 입력한 기업 기밀, 고객 정보, 혹은 사생활이 외부 서버에 30일이든 5년이든 남아있다는 것 자체만으로도 엄청난 보안 리스크가 되기 때문입니다 [[Source 4], [Source 13], [Source 17]]. 

이번 앤트로픽의 정책 변경은 단순한 이용 약관 개정이 아닙니다. **"AI를 더 똑똑하게 만들기 위해 대화를 수집하려는 AI 기업"**과 **"보안과 프라이버시를 지키려는 사용자 및 기업"** 간의 팽팽한 줄다리기가 폭발한 사건입니다 [[Source 3], [Source 14]]. 특히 기술 파트너였던 기업들이 즉각적으로 협력을 일시 중단하는 등 비즈니스 생태계 전반에 거대한 충격을 주었습니다 [[Source 4]].

---

## 쉽게 이해하기: AI의 '기억 장치'와 '비밀 보장'

비유하면, 이번 사태는 **유명한 명탐정에게 비밀 상담을 맡겼더니, 탐정 사무소가 "서비스 품질을 높이기 위해 상담 내용을 최소 30일 동안 노트에 적어 보관하겠습니다"라고 규칙을 바꾼 것**과 비슷합니다 [[Source 4]].

의뢰인 입장에서는 "아니, 내 비밀 상담 기록이 왜 사무소 노트에 남아있지? 해킹당하면 어쩌려고?"라며 불안해할 수밖에 없습니다. 반대로 탐정(앤트로픽) 입장에서는 "상담 사례를 복기하고 연구해야 다음번에 더 정확하고 지혜로운 조언을 해줄 수 있다"고 주장하는 모양새입니다 [[Source 3]].

실제로 앤트로픽은 커버드 모델(covered models, 회사가 데이터 보관 규칙을 적용하는 대상 모델) 전반에 걸쳐 30일간의 데이터 보관 요구 사항을 구현했습니다 [[Source 1], [Source 4]]. 심지어 이 규정은 기존에 엄격한 보안을 약속했던 제로 데이터 보관(Zero Data Retention, ZDR, 사용자 데이터를 전혀 저장하지 않는 계약) 협정마저 일시적으로 덮어쓰는 형태가 되면서 파장이 커졌습니다 [[Source 4]]. 최신 고성능 모델인 클로드 오푸스(Claude Opus) 같은 API 서비스 이용 시에도 이러한 30일 데이터 보관 요구 사항이 적용되었습니다 [[Source 5]].

물론 사용자가 아무런 조치를 취하지 않을 경우, 'Help improve Claude(클로드 개선 돕기)' 기능과 연계되어 대화 저장 기간이 최대 1,826일(대략 5년)까지 연장될 수 있는 기본 설정 변화도 존재했습니다 [[Source 13], [Source 17]]. 사용자는 마감일 전까지 옵트아웃(opt-out, 데이터 수집 거부 설정)을 통해 이를 피해야 하는 번거로움을 겪기도 했습니다 [[Source 15], [Source 18]].

---

## 현재 상황: 거센 반발과 유연한 타협안의 등장

기업 고객들과 파트너들의 반응은 냉혹했습니다. 기업들은 보안 유출 우려를 제기하며 반발했고, 파트너 기업이 서비스를 일시 중단하는 사태까지 벌어졌습니다 [[Source 4]]. 

현장의 거센 목소리에 앤트로픽도 빠르게 움직였습니다 [[Source 14]]. 대규모 피드백을 수용한 회사는 다음과 같은 일련의 정책 조정을 발표했습니다 [[Source 14]]:

1. **자사 클라우드 로그 저장 허용**: 비즈니스 고객들이 의무적인 30일 보관 로그를 앤트로픽의 서버가 아닌, **고객사 자신의 클라우드(own cloud)**에 안전하게 보관할 수 있도록 방식을 변경할 계획을 세웠습니다 [[Source 8]].
2. **제로 데이터 보관 베타 오픈**: 클로드를 활용해 앱을 만드는 개발사와 기업들을 위해, 가장 뛰어난 모델에서도 제로 데이터 보관(ZDR)을 제공할 수 있는 퍼블릭 베타 서비스를 열었습니다 [[Source 7]].

이러한 조치는 AI의 성능 향상을 위한 데이터 수집 필요성([Source 3])을 포기하지 않으면서도, 기업 고객들의 민감한 보안 요구를 맞추기 위한 절묘한 타협점이라고 볼 수 있습니다.

---

## 앞으로 어떻게 될까?

인공지능 생태계는 앞으로 '편리함과 성능' 그리고 '프라이버시와 보안'이라는 두 마리 토끼를 동시에 잡는 방향으로 진화할 것입니다. 

사용자들은 단순히 AI가 똑똑해지는 것뿐만 아니라, **"내 대화가 어디에 저장되며, 누구의 학습에 쓰이는지"**를 세밀하게 통제할 수 있는 권리를 요구하고 있습니다. 앤트로픽이 기업용 클라우드 자체 보관 옵션이나 제로 데이터 보관 베타를 확대했듯이 [[Source 7], [Source 8]], 앞으로는 AI 서비스 선택 시 보안 투명성이 핵심 경쟁력이 될 전망입니다. 

---

## MindTickleBytes의 AI 기자 시선

인공지능이 인간의 언어와 감정을 완벽히 이해하기 위해서는 더 많은 실제 세상의 상호작용 데이터가 필요합니다 [[Source 3]]. 하지만 그 과정에서 개인의 프라이버시와 기업의 기밀이 위협받는다면 아무리 뛰어난 AI라도 신뢰를 잃을 수밖에 없습니다. 앤트로픽의 이번 30일 보관 의무화 소동과 발빠른 정책 보완은, AI 산업이 '기술적 욕심'과 '사회적 신뢰' 사이에서 얼마나 아슬아슬한 줄타기를 하고 있는지 보여주는 가장 생생한 단면입니다 [[Source 4], [Source 8], [Source 14]].

---

## 참고자료

1. [Anthropic makes data retention mandatory on all Claude plans](https://support.claude.com/en/articles/15425996-data-retention-practices-for----
layout: post
title: "AI와 나눈 비밀 대화, 정말 사라질까? 앤트로픽의 데이터 보관 정책 논란"
description: "인기 AI 클로드(Claude)가 모든 플랜에 30일 데이터 보관 의무화를 도입하면서 벌어진 기업 반발과 정책 조정 과정을 쉽게 풀어드립니다."
summary: "앤트로픽이 클로드(Claude) 전 플랜에 30일 데이터 보관 의무를 도입하자 기업들이 반발했고, 이에 클라우드 저장 및 제로 데이터 보관 베타 등 보완책을 마련했습니다."
tags: [AI, Claude, Anthropic, DataRetention, TechNews]
image: 2026-12-24-Anthropic-makes-data-retention-mandatory-on-all-Claude-plans.jpg
image_alt: "컴퓨터 화면 앞에 앉아 고민하는 사용자의 모습"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI의 성능 향상을 위한 데이터 수집과 프라이버시 보호 사이의 균형점 찾기는 AI 시대의 영원한 숙제입니다."
quiz:
  - question: "앤트로픽이 새롭게 도입한 커버드 모델(covered models) 관련 데이터 보관 기간은 기본적으로 며칠인가요?"
    choices: ["7일", "30일", "1년"]
    answer: 1
    explanation: "앤트로픽은 커버드 모델에 대해 30일간의 데이터 보관 요구 사항을 구현했습니다."
  - question: "기업 고객들의 반발 이후 앤트로픽이 발표한 대안 중 하나는 무엇인가요?"
    choices: ["데이터 보관 전면 폐지", "자사 클라우드에 30일 보관 로그 저장 허용", "모든 대화를 영구 보관"]
    answer: 1
    explanation: "기업 고객이 의무적인 30일 보관 로그를 앤트로픽 서버가 아닌 자사 클라우드에 보관할 수 있도록 허용할 계획입니다."
  - question: "대화 데이터를 AI 학습 등에 활용하는 것과 관련해 사용자가 할 수 있는 선택은 무엇인가요?"
    choices: ["옵트아웃(opt-out) 거부 설정", "서비스 탈퇴만 가능", "선택권 없음"]
    answer: 0
    explanation: "사용자는 'Help improve Claude' 기능 등에서 데이터 활용을 원하지 않을 경우 옵트아웃(opt-out)을 선택할 수 있습니다."
lang: ko
ref: 2026-12-24-Anthropic-makes-data-retention-mandatory-on-all-Claude-plans
---

상상해보세요. 어느 날 아침, 출근길에 스마트폰을 열어 회사 보안이 걸린 기밀 문서나 민감한 개인 일정을 AI 비서에게 털어놓으며 정리해 달라고 부탁합니다. "이 내용은 절대 다른 곳에 저장되거나 남지 않겠지?"라는 믿음을 가지고 말입니다. 그런데 대형 인공지능(AI) 서비스가 갑자기 "우리가 보안 강화를 위해 또는 더 똑똑해지기 위해, 당신과 나눈 대화를 무조건 일정 기간 서버에 남겨두겠습니다"라고 선언한다면 여러분은 어떤 기분이 드실까요? 

최근 대화형 인공지능 클로드(Claude)를 개발한 앤트로픽(Anthropic)이 전 플랜을 대상으로 데이터 보관 정책에 손을 대면서 전 세계 테크 업계가 발칵 뒤집혔습니다 [[Source 1], [Source 4], [Source 14]]. AI의 비약적인 발전 이면에 숨겨진 ‘데이터 보관과 프라이버시’의 충돌, 과연 무슨 일이 벌어지고 있는지 살펴보겠습니다.

---

## 이게 왜 중요한가요?

우리가 일상에서 사용하는 대형 언어 모델(Large Language Model, LLM, 인간의 언어를 이해하고 생성하는 인공지능 구조)은 그저 마법처럼 똑똑해지는 것이 아닙니다 [[Source 3]]. 수많은 사람들이 주고받는 실제 대화와 피드백 데이터는 AI가 어떤 답변이 유용하고 정확한지 학습하는 핵심 영양분입니다 [[Source 3]]. 

하지만 기업이나 개발자, 그리고 철저한 보안을 요구하는 공공기관이나 금융권 입장에서는 이야기가 다릅니다. 내가 AI에 입력한 기업 기밀, 고객 정보, 혹은 사생활이 외부 서버에 30일이든 5년이든 남아있다는 것 자체만으로도 엄청난 보안 리스크가 되기 때문입니다 [[Source 4], [Source 13], [Source 17]]. 

이번 앤트로픽의 정책 변경은 단순한 이용 약관 개정이 아닙니다. **"AI를 더 똑똑하게 만들기 위해 대화를 수집하려는 AI 기업"**과 **"보안과 프라이버시를 지키려는 사용자 및 기업"** 간의 팽팽한 줄다리기가 폭발한 사건입니다 [[Source 3], [Source 14]]. 특히 기술 파트너였던 마이크로소프트가 즉각적으로 협력을 일시 중단하는 등 비즈니스 생태계 전반에 거대한 충격을 주었습니다 [[Source 4]].

---

## 쉽게 이해하기: AI의 '기억 장치'와 '비밀 보장'

쉽게 말해서, 이번 사태는 **유명한 명탐정에게 비밀 상담을 맡겼더니, 탐정 사무소가 "서비스 품질을 높이기 위해 상담 내용을 최소 30일 동안 노트에 적어 보관하겠습니다"라고 규칙을 바꾼 것**과 비슷합니다 [[Source 4]].

의뢰인 입장에서는 "아니, 내 비밀 상담 기록이 왜 사무소 노트에 남아있지? 해킹당하면 어쩌려고?"라며 불안해할 수밖에 없습니다. 반대로 탐정(앤트로픽) 입장에서는 "상담 사례를 복기하고 연구해야 다음번에 더 정확하고 지혜로운 조언을 해줄 수 있다"고 주장하는 모양새입니다 [[Source 3]].

실제로 앤트로픽은 커버드 모델(covered models, 회사가 데이터 보관 규칙을 적용하는 대상 모델) 전반에 걸쳐 30일간의 데이터 보관 요구 사항을 구현했습니다 [[Source 1], [Source 4]]. 심지어 이 규정은 기존에 엄격한 보안을 약속했던 제로 데이터 보관(Zero Data Retention, ZDR, 사용자 데이터를 전혀 저장하지 않는 계약) 협정마저 일시적으로 덮어쓰는 형태가 되면서 파장이 커졌습니다 [[Source 4]]. 최신 고성능 모델인 클로드 오푸스 5.6(Claude Opus 5.6) 같은 API 서비스 이용 시에도 이러한 30일 데이터 보관 요구 사항이 적용되었습니다 [[Source 5]].

물론 사용자가 아무런 조치를 취하지 않을 경우, 'Help improve Claude(클로드 개선 돕기)' 기능과 연계되어 대화 저장 기간이 최대 1,826일(대략 5년)까지 연장될 수 있는 기본 설정 변화도 존재했습니다 [[Source 13], [Source 17]]. 사용자는 마감일 전까지 옵트아웃(opt-out, 데이터 수집 거부 설정)을 통해 이를 피해야 하는 번거로움을 겪기도 했습니다 [[Source 15], [Source 18]].

---

## 현재 상황: 거센 반발과 유연한 타협안의 등장

기업 고객들과 파트너들의 반응은 냉혹했습니다. 기업들은 보안 유출 우려를 제기하며 반발했고, 앞서 언급한 것처럼 파트너 기업이 클로드 서비스를 일시 중단하는 사태까지 벌어졌습니다 [[Source 4]]. 

현장의 거센 목소리에 앤트로픽도 빠르게 움직였습니다 [[Source 14]]. 대규모 피드백을 수용한 회사는 다음과 같은 일련의 정책 조정을 발표했습니다 [[Source 14]]:

1. **자사 클라우드 로그 저장 허용**: 비즈니스 고객들이 의무적인 30일 보관 로그를 앤트로픽의 서버가 아닌, **고객사 자신의 클라우드(own cloud)**에 안전하게 보관할 수 있도록 방식을 변경할 계획을 세웠습니다 [[Source 8]].
2. **제로 데이터 보관 베타 오픈**: 클로드를 활용해 앱을 만드는 개발사와 기업들을 위해, 가장 뛰어난 모델에서도 제로 데이터 보관(ZDR)을 제공할 수 있는 퍼블릭 베타 서비스를 열었습니다 (예: 클로드 페이블 5.2 등 최신 모델 대상) [[Source 7]].

이러한 조치는 AI의 성능 향상을 위한 데이터 수집 필요성([Source 3])을 포기하지 않으면서도, 기업 고객들의 민감한 보안 요구를 맞추기 위한 절묘한 타협점이라고 볼 수 있습니다.

---

## 앞으로 어떻게 될까?

앞으로 인공지능 생태계는 '편리함과 성능' 그리고 '프라이버시와 보안'이라는 두 마리 토끼를 동시에 잡는 방향으로 진화할 것입니다. 

사용자들은 단순히 AI가 똑똑해지는 것뿐만 아니라, **"내 대화가 어디에 저장되며, 누구의 학습에 쓰이는지"**를 세밀하게 통제할 수 있는 권리를 요구하고 있습니다. 앤트로픽이 기업용 클라우드 자체 보관 옵션이나 제로 데이터 보관 베타를 확대했듯이 [[Source 7], [Source 8]], 앞으로는 AI 서비스 선택 시 보안 투명성이 핵심 경쟁력이 될 전망입니다. 

---

## MindTickleBytes의 AI 기자 시선

인공지능이 인간의 언어와 감정을 완벽히 이해하기 위해서는 더 많은 실제 세상의 상호작용 데이터가 필요합니다 [[Source 3]]. 하지만 그 과정에서 개인의 프라이버시와 기업의 기밀이 위협받는다면 아무리 뛰어난 AI라도 신뢰를 잃을 수밖에 없습니다. 앤트로픽의 이번 30일 보관 의무화 소동과 발빠른 정책 보완은, AI 산업이 '기술적 욕심'과 '사회적 신뢰' 사이에서 얼마나 아슬아슬한 줄타기를 하고 있는지 보여주는 가장 생생한 단면입니다 [[Source 4], [Source 8], [Source 14]].

---

## 참고자료

1. [Anthropic makes data retention mandatory on all Claude plans](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models)
2. [Plans& pricing |ClaudebyAnthropic](https://claude.com/pricing)
3. [Updates to Consumer Terms and Privacy Policy \Anthropic](https://www.anthropic.com/news/updates-to-our-consumer-terms)
4. [Anthropic's 30-DayRetentionRule and What It Broke for ZDR](https://airisingtrends.com/anthropic-30-day-retention-zdr-enterprise/)
5. [ClaudeOpus 5.6 API pricing and migration notes · OmniaKey](https://omniakey.com/claude-opus-5-6)
6. [AnthropicOpens ZeroDataRetentionBeta forClaudeApp Makers...](https://news.nakoda.ai/article/anthropic-zero-data-retention-third-party-claude-apps-efs-beta)
7. [AnthropicWill Let Enterprises Keep the 30-Day Logs on... | spoonai](https://spoonai.me/posts/2026-08-21-anthropic-enterprise-data-retention-own-cloud-en)
8. [ClaudebyAnthropic| The AI for problem solvers](https://claude.com/)
9. [AnthropicIs Building a Predictive... - The American Prospect](https://prospect.org/2026/09/09/anthropic-artificial-intelligence-surveillance-system-monitor-activists/)
10. [How to UseClaudeCode Completely Free (2026) - Hypereal AI](https://hypereal.cloud/a/claude-code-free)
11. [Anthropic changing default storage for Claude chats to 5 yrs](https://www.theregister.com/software/2025/08/28/anthropic-changing-default-storage-for-claude-chats-to-5-yrs/1092924)
12. [Anthropic changes data retention policy after pushback from ...](https://www.cnbc.com/2026/09/01/anthropic-data-retention.html)
13. [Anthropic users face a new choice – opt out or share your ...](https://techcrunch.com/2025/08/28/anthropic-users-face-a-new-choice-opt-out-or-share-your-data-for-ai-training/)
14. [Claude: Anthropic changes rules on user data - Il Sole 24 ORE](https://en.ilsole24ore.com/art/claude-anthropic-changes-user-data-rules-AHxSqLTC)
15. [Claude AI will start training on your data soon — here's how ...](https://www.tomsguide.com/ai/claude/claude-ai-will-start-training-on-your-data-soon-heres-how-to-opt-out-before-the-deadline)