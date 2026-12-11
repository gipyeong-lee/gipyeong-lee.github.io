---
layout: post
title: "AI가 정답을 알면서도 엉뚱한 언어로 대답하는 이유는? 모로코 방언으로 본 최신 인공지능의 맹점"
description: "최첨단 인공지능 모델들이 모로코의 혼합 언어(다리자) 질문에 정답을 알고도 엉뚱한 톤이나 언어로 대답하는 '레지스터 불일치' 현상과 그 원인을 쉽게 알아봅니다."
summary: "최신 대규모 언어 모델들이 모로코 다리자의 복잡한 다중 언어 혼합 소통 방식을 평가한 결과, 정답을 맞히고도 부적절한 언어나 격식체로 답변하는 '레지스터 불일치' 문제를 겪는 것으로 나타났습니다."
tags: [AI, 언어모델, 모로코다리자, 인공지능평가, 자연어처리]
image: 2026-12-11-Right-Answer-Wrong-Register-Evaluating-Frontier-LLMs-on-Code-Switched-Moroccan-D.jpg
image_alt: "다양한 언어와 문자가 섞인 스마트폰 화면 속 채팅창을 신기하게 바라보는 사람들의 모습"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "언어의 본질은 단순히 정확한 정보 전달을 넘어 상대방과의 교감과 맥락의 일치에 있습니다. AI가 진정한 '소통 파트너'가 되기 위해서는 정답을 맞히는 것을 넘어 인간의 자연스러운 언어 습관까지 세심하게 이해해야 할 것입니다."
quiz:
  - question: "기사에서 지적한 최신 AI 모델들의 주요 비내용적 실패 원인은 무엇인가요?"
    choices: ["답변 내용 자체의 오류", "정답을 알고도 부적절한 언어나 톤으로 답하는 '레지스터 불일치'", "인터넷 연결 끊김 현상"]
    answer: 1
    explanation: "최신 AI 모델들은 질문의 내용은 올바르게 파악하면서도, 아랍비지 프롬프트를 격식 있는 현대 표준 아랍어(MSA)로 바꾸거나 프랑스어 질문에 과도하게 반응하여 엉뚱한 톤으로 답변하는 '레지스터 불일치' 현상을 보였습니다."
  - question: "실제 모로코 일상 메시징에서 나타나는 언어적 특징은 무엇인가요?"
    choices: ["완벽하게 정제된 단일 표준어만 사용", "프랑스어, 아랍어 문자 다리자, 라틴 문자 아랍비지 등을 문장 내에서 자유롭게 섞어 씀(코드-스위칭)", "영어와 스페인어만 번갈아 사용"]
    answer: 1
    explanation: "실제 모로코 메시징 환경에서는 프랑스어, 아랍어 문자로 된 다리자, 라틴 문자 아랍비지가 하나의 문장 안에서도 자유롭게 교차되는 '코드-스위칭(Code-switching)'이 기본 소통 방식입니다."
  - question: "이번 연구에서 개발된 새로운 진단 벤치마크의 문항 수는 몇 개인가요?"
    choices: ["300개", "60개", "120개"]
    answer: 1
    explanation: "연구진은 3개의 레지스터와 3개의 태스크 카테고리를 아우르는 총 60개의 원주민 검토 진단 벤치마크를 도입하여 모델들을 평가했습니다."
lang: ko
ref: 2026-12-11-Right-Answer-Wrong-Register-Evaluating-Frontier-LLMs-on-Code-Switched-Moroccan-D
audio: 2026-12-11-Right-Answer-Wrong-Register-Evaluating-Frontier-LLMs-on-Code-Switched-Moroccan-D.mp3
permalink: /2026/12/11/Right-Answer-Wrong-Register-Evaluating-Frontier-LLMs-on-Code-Switched-Moroccan-D/
---

상상해보세요. 당신이 평소 친한 친구와 카카오톡이나 메시지를 주고받을 때를 말입니다. 한국어 중간에 영어 슬랭을 섞어 쓰기도 하고, 이모지와 축약어를 마구 조합해 대화합니다. 그런데 어느 날 갑자기 챗봇에게 일상적인 말투로 말을 건넸더니, 갑자기 조선시대 사극 말투나 꽉 막힌 뉴스 아나운서의 격식 있는 표준어로 딱딱하게 대답해 온다면 어떨까요? "답변 내용은 맞는데, 왜 갑자기 이러지?" 하고 당황스러울 것입니다.

최근 발표된 흥미로운 연구에 따르면, 현재 세계 최고 수준을 자랑하는 최첨단 인공지능(AI) 모델들도 이와 정확히 똑같은 문제를 겪고 있다고 합니다. 완벽한 정답을 머릿속에 알고 있으면서도, 인간이 사용하는 자연스러운 언어의 '결(Register)'을 맞추지 못해 엉뚱한 언어나 톤으로 답변하는 이른바 **'레지스터 불일치(Register Infidelity)'** 현상이 발견된 것입니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506).

이번 글에서는 모로코의 일상 언어인 '다리자(Darija)'를 통해 최첨단 AI가 마주한 독특한 언어적 허점과 그 의미를 쉽게 파헤쳐 보겠습니다.

---

## 이게 왜 중요한가요?

우리는 흔히 AI가 영어나 한국어 같은 주요 언어만 유창하게 구사하면 전 세계 어디서든 완벽하게 소통할 수 있을 것이라고 생각합니다. 하지만 언어는 단순히 단어와 문법의 나열이 아닙니다. 그 사회의 문화, 역사, 그리고 사람들이 실제로 스마트폰 자판을 두드리며 쓰는 '살아있는 습관' 그 자체입니다.

모로코의 경우, 사람들이 일상적으로 주고받는 메시지는 매우 독특합니다. 단일 언어로 깔끔하게 정제되어 있지 않고, 프랑스어와 아랍어 문자 그리고 라틴 문자로 아랍어를 적는 '아랍비지(Arabizi)'가 하나의 문장 안에서 뒤섞입니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506). 이를 언어학에서는 **'코드-스위칭(Code-switching, 대화 중 언어나 방언을 바꾸어 사용하는 현상)'**이라고 부릅니다.

만약 AI가 이러한 일상의 복잡한 맥락을 이해하지 못하고 엉뚱한 톤이나 언어로 대답한다면 어떻게 될까요? 글로벌 서비스가 현지 사용자들에게 외면받는 것은 물론, 미묘한 뉘앙스의 차이가 중요한 행정, 고객 상담, 교육 등의 영역에서 심각한 오해와 불신을 낳을 수 있습니다. 즉, 이 연구는 단순히 모로코 방언의 문제를 넘어, **전 세계 수많은 비주류 언어권 사용자들과 AI가 어떻게 진정한 공감을 이룰 수 있는가**에 대한 근본적인 질문을 던지고 있습니다.

---

## 쉽게 이해하기: 모로코의 일상과 AI의 착각

쉽게 말해서, 이번 연구는 AI에게 "한국 대학생이 인스타 DM으로 '오늘 야식 떡볶이 콜?'이라고 물었을 때, 조선시대 선비처럼 '오오, 출출하온즉 떡볶이라는 음식으로 허기를 달램이 마땅하도다'라고 대답하는 격"의 모순을 파헤친 것입니다. 비유하면, 고도로 훈련된 전문 통역사가 정작 길거리의 생생한 속어나 은어를 알아듣지 못해 엉뚱하게 굳어버리는 상황과 비슷합니다.

기존에 발표된 학술적 벤치마크(AI의 실력을 평가하는 시험 문제집)들은 대부분 완벽하게 정제된 단일 레지스터의 입력만을 테스트했습니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506). 즉, 질문이 온통 표준 아랍어로만 되어 있거나, 혹은 완벽한 아랍비지로만 되어 있는 식이었죠 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506). 

하지만 실제 모로코 사람들의 메신저 창은 전혀 그렇지 않습니다. 프랑스어와 아랍어, 라틴 문자가 뒤섞여 날아옵니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506). 이처럼 역동적이고 입체적인 현실 속 소통 방식을 기존의 인공지능 평가 도구들은 온전히 담아내지 못했던 것입니다.

이 연구진은 바로 이 현실의 공백을 메우기 위해, 현지 원주민들의 검토를 거친 **60개의 정교한 진단 벤치마크**를 새롭게 만들었습니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506). 이 60개의 문항은 세 가지 레지스터(프랑스어-다리자 코드-스위치, 아랍비지, 아랍어 문자 다리자)와 세 가지 태스크 카테고리(사실적 질의응답, 추론, 지시 따르기)로 구성되었습니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506).

---

## 현재 상황: 최고 성능의 AI들도 피하지 못한 '레지스터 불일치'

연구진은 서로 다른 가문의 두 가지 최첨단 프론티어 모델(Gemini 3.1 Flash-Lite와 Claude Sonnet 5)을 대상으로 LLM-판사(LLM-judge) 프로토콜과 수동 검수를 통한 심층 평가를 진행했습니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506).

그 결과는 매우 흥미로웠습니다. AI 모델들은 질문이 요구하는 '내용(Content)' 자체는 상당히 정확하게 파악하거나 유추해 냈습니다. 즉, 무엇을 물어보는지는 정확히 알고 있었던 것입니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506). 

하지만 진짜 문제는 **'비내용적 실패(Non-content failure)'**, 그중에서도 **레지스터 불일치**에서 터져 나왔습니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506):

1. **아랍비지의 MSA(현대 표준 아랍어) 압착 현상**: 사용자가 라틴 문자로 대충 휘갈겨 쓴 아랍비지(Arabizi) 프롬프트로 질문을 던지면, AI는 정답을 알면서도 갑자기 굳어버린 듯 매우 격식 있는 현대 표준 아랍어(MSA)로 답변을 통째로 바꿔버렸습니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506). 마치 친구가 "오늘 뭐 먹지?"라고 친근하게 물었는데, AI가 갑자기 뉴스 앵커 톤으로 "오늘 저녁 식사 메뉴로는 한식을 권장하는 바입니다"라고 대답하는 것과 같습니다.
2. **프랑스어 표면에 대한 과도한 집착**: 프롬프트 문장 속에 프랑스어 단어나 표현이 살짝 섞여 들어가 있으면, AI는 질문의 주제가 모로코와 관련된 로컬 이슈임에도 불구하고 아예 답변 전체를 프랑스어로만 밀어붙이는 경향을 보였습니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506). 

심지어 연구진은 데이터셋을 구축하는 과정에서 현지 원주민들의 검토 로그에 기록된 특정 어휘적 혼란을 AI가 똑같이 재현하는 흥미로운 사례도 발견했습니다. 이는 데이터셋 구축 과정의 부산물 자체가 AI의 한계를 진단하는 훌륭한 진단 자원이 될 수 있음을 시사합니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506). 이러한 현상은 AI가 방대한 텍스트를 학습했음에도 불구하고, 인간 간의 미묘한 사회적 맥락이나 지역별 언어 습관의 변화를 유연하게 체화하는 데는 여전히 한계가 있음을 명백히 보여줍니다.

---

## 앞으로 어떻게 될까?

연구진은 이번에 개발한 60개의 벤치마크 아이템뿐만 아니라 평가 하네스(Evaluation harness)와 구동 스타일 가이드까지 모두 공개했습니다 [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506). 

앞으로 AI 개발사들은 단순히 벤치마크 점수를 높이는 데 급급하기보다, 전 세계 각 지역의 다양한 다중 언어 환경과 혼합 소통 방식을 얼마나 자연스럽게 체화하는지에 초점을 맞추게 될 것입니다. 우리가 사용하는 AI 비서가 단순히 '정답을 맞히는 기계'를 넘어, 우리의 말투와 숨결, 그리고 그 사회의 문화적 결까지 함께 읽어내는 '진짜 소통하는 친구'로 진화하는 데 중요한 이정표가 될 전망입니다.

---

## MindTickleBytes의 AI 기자 시선

언어의 본질은 단순히 정확한 정보 전달을 넘어 상대방과의 교감과 맥락의 일치에 있습니다. AI가 진정한 '소통 파트너'가 되기 위해서는 정답을 맞히는 것을 넘어 인간의 자연스러운 언어 습관까지 세심하게 이해해야 할 것입니다.

---

## 참고자료

1. Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija, URL: [https://arxiv.org/abs/2612.15506](https://arxiv.org/abs/2612.15506)