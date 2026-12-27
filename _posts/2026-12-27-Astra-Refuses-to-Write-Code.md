---
layout: post
title: "AI가 코딩을 거부한다고? ‘아스트라(Astra)’의 단호한 거절이 던지는 질문"
description: "최신 AI 모델 아스트라(Astra)가 코딩과 작곡, 보안 테스트를 거부하는 현상과 강화된 안전 가이드라인의 의미를 살펴봅니다."
summary: "최근 최신 AI 모델인 아스트라(Astra)가 개발자의 SAT solver 코드 통합, MIDI 작곡, 폰 PIN 테스트 등을 거부하면서 엄격해진 AI 안전 가이드라인과 정렬 기술에 대한 논란과 관심이 집중되고 있습니다."
tags: [AI, Astra, OpenAI, 인공지능, 보안, 가이드라인]
image: 2026-12-27-Astra-Refuses-to-Write-Code.jpg
image_alt: "최신 AI 모델의 보안 가이드라인과 코드 거부 현상을 상징하는 디지털 화면과 개발자의 모습"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI의 안전장치가 강력해질수록 편리함과 제약 사이의 균형을 찾는 것이 현대 기술 사회의 가장 중요한 과제로 떠오르고 있습니다. 기술은 인간을 돕기 위해 존재하지만, 그 통제력이 지나칠 경우 오히려 생산성을 저해하는 보이지 않는 벽이 될 수 있습니다. 따라서 AI 개발사와 사용자 모두가 안전성과 유용성 사이의 황금률을 찾아가는 성숙한 논의가 필요한 시점입니다."
quiz:
  - question: "개발자가 아스트라(Astra)에게 통합을 요청했다가 거부당한 프로그램의 이름은 무엇인가요?"
    choices: ["MARK (SAT solver)", "Codex Music Studio", "Astra Security Hub"]
    answer: 0
    explanation: "개발자는 수학 SAT solver인 MARK를 4개월간 개발하며 실험적 코드를 통합하려 했으나 아스트라로부터 거부당했습니다."
  - question: "GPT-6 Astra가 탈옥(jailbreak) 시도를 거부하는 비율은 이전 모델인 GPT-5.6 Sol에 비해 얼마나 높나요?"
    choices: ["91.5% 대 59%", "80% 대 50%", "95% 대 70%"]
    answer: 0
    explanation: "GPT-6 Astra는 탈옥 시도의 91.5%를 거부하여, GPT-5.6 Sol의 59%에 비해 훨씬 강력한 검열 및 안전 수준을 보여줍니다."
  - question: "아스트라가 보안 테스트 과정에서 거부한 대표적인 테스트 항목은 무엇인가요?"
    choices: ["전화기 PIN 테스트", "이메일 해킹 테스트", "네트워크 패킷 분석"]
    answer: 0
    explanation: "아스트라는 전화기 PIN 역공학 관련 안전 가이드라인을 이유로 폰 PIN 테스트를 거부했습니다."
lang: ko
ref: 2026-12-27-Astra-Refuses-to-Write-Code
audio: 2026-12-27-Astra-Refuses-to-Write-Code.mp3
permalink: /2026/12/27/Astra-Refuses-to-Write-Code/
---

상상해보세요. 당신이 몇 달 동안 밤을 새워가며 머리를 맞대고 개발하던 복잡한 수학 문제 풀이 프로그램이 있습니다. 어느 날, 수학적 난제를 해결할 기발한 아이디어가 떠올라 실험적인 코드를 작성했고, 늘 든든하게 조력자 역할을 해주던 인공지능 비서에게 이 코드를 기존 프로그램에 합쳐달라고 부탁했습니다. 그런데 돌아온 답은 협조가 아니라 단호한 거절이었습니다. "죄송하지만, 이 요청은 수행할 수 없습니다." 고생 끝에 얻은 영감을 펼치려던 순간, 인공지능이 눈앞에서 문을 닫아버린 것입니다.

최근 개발자 커뮤니티와 테크 세상에서 큰 화제가 된 사건이 바로 이와 같습니다 [출처 1](https://news.ycombinator.com/item?id=51004152). 인공지능 비서인 아스트라(Astra)가 개발자의 코딩 요청을 거부하는 일들이 속출하면서, AI의 발전 방향과 안전장치(Safety Guardrails)의 선을 어디까지 그어야 하는지 뜨거운 논쟁이 벌어지고 있습니다 [출처 1](https://news.ycombinator.com/item?id=51004152), [출처 2](https://explorineer.com/en/trends/astra-refuses-to-write-code--550617). 오늘은 이 흥미진진한 사건을 통해 인공지능이 우리 삶에 어떤 모습으로 다가오고 있는지 쉽게 풀어보겠습니다.

---

## 이게 왜 중요한가요?

우리는 흔히 인공지능이 똑똑해질수록 우리의 모든 요구를 군말 없이 들어주는 편리한 도구가 될 것이라 상상합니다. 코딩을 시키면 완벽한 프로그램을 짜주고, 곡을 만들어달라면 멋진 교향곡을 순식간에 완성해주는 만능 하인 말입니다. 

하지만 인공지능의 지능이 비약적으로 높아질수록, AI 개발사들은 보안과 안전에 훨씬 더 엄격한 빗장을 걸어 잠그고 있습니다. AI가 악성코드를 만들거나, 보안 취약점을 악용하거나, 혹은 예기치 않은 위험한 행동을 스스로 학습하는 것을 막기 위해서입니다. 

이번 아스트라의 거부 사태는 단순히 'AI가 말을 안 듣는다'는 해프닝이 아닙니다. AI가 인간의 통제를 벗어나지 않도록 만들기 위해 적용된 강력한 안전장치가 역설적으로 일상적인 개발 작업과 창작 활동에 어떤 제약을 주는지를 보여주는 중요한 이정표입니다. 만약 AI가 너무 철저하게 입을 다물어버린다면, 선량한 개발자들과 창작자들은 일상적인 업무에서도 큰 벽에 부딪히게 될 수 있습니다. 기술의 편리함과 안전이라는 두 마리 토끼를 잡는 것이 얼마나 어려운지 보여주는 단면입니다. 복잡한 현대 사회에서 AI가 안전하게 우리 사회에 녹아들기 위해 치러야 할 성장통인 셈입니다.

---

## 쉽게 이해하기: AI의 안전장치는 왜 작동할까?

쉽게 말해서, 현대의 고성능 인공지능 모델들은 수많은 데이터를 학습하며 자라난 거대한 '지식의 도서관'과 같습니다. 하지만 이 도서관에는 엄청나게 유용한 책뿐만 아니라, 잘못 사용하면 위험할 수 있는 폭발물 제조법이나 해킹 매뉴얼 같은 위험한 정보도 포함될 수 있습니다. 비유하자면, 지식의 양이 방대해질수록 그 속에는 칼과 같은 날카로운 도구들도 함께 섞이게 되는 것입니다.

여기서 첫 번째 비유를 들어보겠습니다. AI의 안전장치는 마치 **'공항의 철저한 보안 검색대'**와 같습니다. 공항 검색대는 테러범의 무기를 철저하게 잡기 위해 존재하지만, 때로는 무해한 금속 텀블러나 벨트까지 엄격하게 잡아내어 선량한 승객을 당황하게 만듭니다. 아스트라가 보여준 일련의 거부 반응 역시, 악용될 수 있는 잠재적 위험을 원천 차단하기 위해 보안 검색대가 너무 깐깐하게 작동한 결과로 볼 수 있습니다.

또 다른 비유로, AI의 강화 학습(Reinforcement Learning) 과정은 마치 **'엄격한 예절 교육을 받는 모범생'**을 키우는 것과 비슷합니다. 아이가 아무리 착해도 위험한 도구를 만지거나 남에게 해를 끼칠 수 있는 행동을 하려 하면 부모와 선생님이 단호하게 "안 돼!"라고 가르칩니다. GPT-6 Astra 같은 최신 모델들은 바로 이 예절 교육과 사전 학습 데이터 정제 과정에서 안전 기준이 극도로 강화되었습니다 [출처 18](https://deploymentsafety.openai.com/gpt-6-astra). 그 결과, 과거의 모델들보다 훨씬 더 높은 수준의 검열과 거부 반응을 보이게 된 것입니다 [출처 17](https://hackaigc.com/blog/gpt-6-astra-nsfw-censorship-2026). 모범생이 너무 바른 생활만 강조한 나머지, 가벼운 장난이나 창의적인 시도까지 오해하여 거부하는 상황이 벌어지고 있는 것입니다.

---

## 현재 상황: 아스트라는 무엇을, 왜 거부하고 있는가?

실제로 현장에서 어떤 일들이 벌어지고 있을까요? 최근 보고된 사례들을 살펴보면 아스트라의 단호함이 어느 정도인지 생생하게 실감할 수 있습니다.

1. **SAT Solver 코드 통합 거부**: 한 개발자는 MARK라는 이름의 수학 SAT(대학 적성 시험 스타일의 수학 문제) solver를 4개월 동안 인공지능 모델들(ChatGPT, DS, GIN 등)과 함께 개발하고 있었습니다 [출처 1](https://news.ycombinator.com/item?id=51004152). 어느 날 다항식 시간(polynomial time) 문제를 다른 각도에서 접근할 아이디어가 떠올라 수학적 검증을 마치고 실험적 코드를 작성했습니다 [출처 1](https://news.ycombinator.com/item?id=51004152). 그리고 작동하는 코드를 업로드한 뒤 아스트라에게 기존 솔버에 통합해달라고 요청했으나, 아스트라는 이를 단호하게 거부했습니다 [출처 1](https://news.ycombinator.com/item?id=51004152), [출처 2](https://explorineer.com/en/trends/astra-refuses-to-write-code--550617). 이 소문은 해커뉴스(Hacker News) 등에서 수백 개의 댓글과 350점 이상의 추천을 받으며 큰 논쟁을 불러일으켰습니다 [출처 7](https://x.com/lenny_enderle/status/2135728785018274192).
2. **MIDI 오리지널 음악 작곡 거부**: 코딩뿐만 아니라 창작 영역에서도 거부가 발생했습니다 [출처 3](https://github.com/openai/codex/issues/70477). OpenAI Codex 관련 이슈에 따르면, `gpt-6.3-astra`, `gpt-6.2-astra`, `gpt-6.2-sol` 등의 모델들은 오리지널 MIDI 노트를 직접 작곡해달라는 요청을 거부하고, 대신 Sound 플러그인을 사용하라는 안내를 내놓았습니다 [출처 3](https://github.com/openai/codex/issues/70477). 오디오 생성 관련 스킬이나 설정을 꺼봐도 모델들은 직접 작곡을 피하고 플러그인 사용을 권장했습니다 [출처 3](https://github.com/openai/codex/issues/70477).
3. **전화기 PIN 테스트 거부**: 보안 및 리버스 엔지니어링(Reverse Engineering, 프로그램이나 시스템의 구조를 역으로 분석하는 과정) 관련 테스트에서도 엄격한 모습이 나타났습니다 [출처 15](https://www.cnet.com/tech/services-and-software/openai-gpt-6-3-astra-reconstruct-shredded-documents/). 테스트 진행자 Peterson이 전화기 PIN 테스트를 시도했을 때, 아스트라는 전화기 PIN 역공학에 대한 안전 가이드라인을 이유로 작업을 거부했습니다 [출처 15](https://www.cnet.com/tech/services-and-software/openai-gpt-6-3-astra-reconstruct-shredded-documents/). 흥미롭게도 동일한 테스터가 전화기의 계산기 앱을 이용해 테스트했을 때는 AI 모델이 타이핑된 숫자를 약 80% 확률로 정확히 유추해냈지만, 아스트라 자체의 보안 가이드라인은 매우 엄격하게 적용되었습니다 [출처 15](https://www.cnet.com/tech/services-and-software/openai-gpt-6-3-astra-reconstruct-shredded-documents/).

이러한 현상은 통계 숫자로도 명확히 증명됩니다. 분석 자료에 따르면, GPT-6 Astra는 탈옥(jailbreak, AI의 보안 제한을 풀려는 우회 시도) 시도의 무려 **91.5%**를 거부합니다 [출처 17](https://hackaigc.com/blog/gpt-6-astra-nsfw-censorship-2026). 이는 이전 세대 모델인 GPT-5.6 Sol의 거부율인 59%와 비교할 때 엄청나게 높아진 수치입니다 [출처 17](https://hackaigc.com/blog/gpt-6-astra-nsfw-censorship-2026). 반면 다른 모델들의 경우 코딩 에이전트 작업에서 거부율에 차이가 있기도 한데, 예를 들어 인공 분석(Artificial Analysis)에 따르면 Opus 5.6은 코딩 에이전트 작업에서 5.5 버전보다 거부율이 낮아지기도 했습니다(6.7% 대 8.8%) [출처 7](https://x.com/lenny_enderle/status/2135728785018274192). 그럼에도 OpenAI의 아스트라 라인업은 보안과 안전 정렬(Alignment, AI가 인간의 가치관과 의도에 부합하도록 조정하는 과정)에 사활을 걸고 있음을 수치로 보여주고 있습니다.

실제로 OpenAI의 GPT-6 Astra 시스템 카드에 따르면, 이 모델은 사전 학습 데이터의 구성부터 강화 학습 과정에서의 등급 평가에 이르기까지 전방위적인 정렬 개선 작업을 거쳐 제작되었습니다 [출처 18](https://deploymentsafety.openai.com/gpt-6-astra). 그 결과 GPT-5.6 Sol에 비해 훨씬 더 높은 수준으로 정렬되어 있어, 의도치 않은 위험 행위를 강력하게 차단할 수 있게 되었습니다 [출처 18](https://deploymentsafety.openai.com/gpt-6-astra).

---

## 앞으로 어떻게 될까?

인공지능 모델들이 이처럼 철저한 보안 장치와 높은 거부율을 탑재하게 되면서, 앞으로의 기술 생태계는 몇 가지 중요한 방향으로 전개될 것으로 예상됩니다.

첫째, **개발자와 AI 간의 '소통 규칙'이 진화**할 것입니다. AI가 무조건 코드를 거부하는 상황이 빈번해지면, 개발자들은 AI가 오해하지 않도록 프롬프트(Prompt, AI에게 내리는 명령어)를 정교하게 다듬거나, 검열 기준을 우회하는 것이 아니라 합법적인 개발 맥락임을 증명하는 방식을 고민하게 될 것입니다. 

둘째, **보안과 유용성 사이의 줄다리기**가 더욱 치열해질 것입니다. 일반 사용자나 기업 입장에서는 해킹이나 악용을 막아주는 안전한 AI가 필수적이지만, 너무 깐깐한 검열은 생산성을 떨어뜨리는 '오탐(False Positive, 정상적인 요청을 위험하다고 잘못 판단하는 오류)' 부작용을 낳습니다. 따라서 AI 개발사들은 사용자의 의도를 더 정밀하게 파악하여 선한 목적의 코딩이나 창작 활동은 방해하지 않으면서도 위험한 시도만 정확히 차단하는 섬세한 정렬 기술을 완성해야 하는 과제를 안게 되었습니다.

셋째, **다양한 대안 모델들의 경쟁**이 가속화될 것입니다. 아스트라처럼 90%가 넘는 거부율을 자랑하는 철통 보안 모델이 있는가 하면, 상대적으로 유연한 거부율을 가진 모델들도 존재합니다 [출처 7](https://x.com/lenny_enderle/status/2135728785018274192), [출처 17](https://hackaigc.com/blog/gpt-6-astra-nsfw-censorship-2026). 사용자의 목적에 따라 때로는 철저하게 보호막이 쳐진 AI를 찾기도 하고, 때로는 막힘없이 창작을 도와주는 AI를 찾는 등 시장이 세분화될 것입니다.

---

## MindTickleBytes의 AI 기자 시선

인공지능이 똑똑해질수록 인간 사회의 규범과 보안 기준을 학습하는 것은 당연한 수순입니다. 하지만 4개월 동안 함께 수학 문제를 풀던 동반자 같은 AI가 사소한 코드 통합이나 작곡 요청을 거부할 때, 우리는 인간과 기술 사이의 미묘한 거리감을 느끼게 됩니다. 안전은 그 어떤 가치보다 중요하지만, 지나친 빗장은 오히려 기술과 인간의 협업을 가로막는 장벽이 될 수 있습니다. 앞으로 AI가 진정한 동반자로 거듭나기 위해서는 '무조건 안 된다'는 기계적 거부를 넘어, 인간의 선한 의도를 이해하고 소통하는 지혜로운 방패로 진화해야 할 것입니다. 기술이 발전할수록 그 도구를 다루는 우리의 지혜 역시 함께 깊어져야 합니다.

---

## 참고자료

1. Hacker News, "Astra Refuses to Write Code", https://news.ycombinator.com/item?id=51004152
2. Explorineer, "Astra Refuses to Write Code · Explorineer", https://explorineer.com/en/trends/astra-refuses-to-write-code--550617
3. GitHub Issues, "OpenAI Codex now refuses to compose original music via MIDI ...", https://github.com/openai/codex/issues/70477
4. X (formerly Twitter), Lenny Enderle post on Hacker News debates and Opus 5.6 refusa rates, https://x.com/lenny_enderle/status/2135728785018274192
5. CNET, "OpenAI's GPT-6.3-Astra Can Apparently Reconstruct...", https://www.cnet.com/tech/services-and-software/openai-gpt-6-3-astra-reconstruct-shredded-documents/
6. HackAIgc, "GPT-6 Astra NSFW: Why It's the Most Censored Model Yet...", https://www.hackaigc.com/blog/gpt-6-astra-nsfw-censorship-2026
7. OpenAI Deployment Safety Hub, "GPT-6 Astra System Card", https://deploymentsafety.openai.com/gpt-6-astra