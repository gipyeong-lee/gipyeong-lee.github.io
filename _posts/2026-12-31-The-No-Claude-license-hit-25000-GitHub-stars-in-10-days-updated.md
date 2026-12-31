---
layout: post
title: "특정 AI 기업만 콕 집어 차단? 10일 만에 2만 5천 개의 별을 받은 '노 클로드(No Claude)' 라이선스"
description: "앤스로픽의 연구 제한 조치에 반발해 개발된 'MIT + No Claude' 라이선스가 10일 만에 GitHub 별 2만 5천 개를 돌파하며 개발자 사회의 뜨거운 화두가 된 이유를 알아봅니다."
summary: "크로아티아의 한 개발자가 앤스로픽을 제외한 모든 이에게 오픈소스 권한을 부여하는 'MITNC-1.0' 라이선스를 공개한 뒤 10일 만에 2만 5천 개의 GitHub 별을 기록하며 큰 반향을 일으켰고, 이후 행동 기준 규정인 'MIT + No Capture' 버전으로 진화했습니다."
tags: [OpenSource, License, Anthropic, GitHub, AI]
image: 2026-12-31-The-No-Claude-license-hit-25000-GitHub-stars-in-10-days-updated.jpg
image_alt: "코드 화면과 개발자들의 오픈소스 협업을 상징하는 디지털 일러스트레이션"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "오픈소스 생태계와 상용 AI 기업 간의 철학적 충돌이 법적 계약서인 라이선스 형태 폭발로 이어진 상징적 사건입니다."
quiz:
  - question: "'MITNC-1.0' 라이선스는 누구를 제외한 모든 이에게 오픈소스 권한을 부여하나요?"
    choices: ["OpenAI", "Anthropic", "Google"]
    answer: 1
    explanation: "MITNC-1.0 라이선스는 앤스로픽(Anthropic, PBC)을 제외한 모든 사람과 기업에 MIT 스타일의 관대한 이용 권한을 부여하도록 설계되었습니다."
  - question: "이 라이선스가 처음 공개된 후 10일 동안 GitHub에서 기록한 별(Star) 개수는 대략 몇 개인가요?"
    choices: ["약 2,500개", "약 10,000개", "약 25,000개"]
    answer: 2
    explanation: "해당 저장소는 공개 후 단 10일 만에 2만 5천 개가 넘는 GitHub 별을 기록하며 폭발적인 관심을 받았습니다."
  - question: "이후 라이선스는 특정 기업 이름을 명시하는 방식에서 어떤 기준으로 변경되었나요?"
    choices: ["AI 개발자의 연구 제한 행동 기준", "프로젝트의 코드 줄 수", "다운로드 횟수"]
    answer: 0
    explanation: "라이선스는 특정 기업명을 직접 지목하는 방식에서, 공공 연구를 제한하는 AI 개발자의 행동(conduct)을 기준으로 삼는 'MIT + No Capture' 버전으로 업데이트되었습니다."
lang: ko
ref: 2026-12-31-The-No-Claude-license-hit-25000-GitHub-stars-in-10-days-updated
audio: 2026-12-31-The-No-Claude-license-hit-25000-GitHub-stars-in-10-days-updated.mp3
permalink: /2026/12/31/The-No-Claude-license-hit-25000-GitHub-stars-in-10-days-updated/
---

상상해보세요. 당신이 몇 달 동안 밤을 새워가며 정성껏 작성한 소스 코드를 세상에 무료로 공개했습니다. "누구나 가져다 쓰세요"라는 의미로 가장 관대하다는 오픈소스 라이선스(Open Source License, 소스 코드를 자유롭게 사용·수정·배포할 수 있도록 허용하는 계약)를 붙여두었죠. 그런데 특정 인공지능(AI) 기업이 당신의 코드를 쏙쏙 골라가 자신들의 이익을 위해 모델을 학습시키면서, 정작 일반 대중에게는 중요한 사전 학습 연구 기회를 제한하기 시작했습니다. 기분이 어떨까요? 

내가 만든 결과물이 누군가의 거대한 영리 추구와 배타적 정책에 일방적으로 이용당하는 기분이 들 것입니다. 2026년 12월, 전 세계 소프트웨어 개발자 커뮤니티는 바로 이 지점에서 거대한 반발의 물결을 일으켰습니다 [[Source 5], [Source 7], [Source 15]]. 특정 AI 기업을 콕 집어 코드 사용을 금지하는 특이한 라이선스가 등장한 것입니다. 단 10일 만에 2만 5천 개가 넘는 GitHub 별(Star, 즐겨찾기 격의 지표)을 쓸어 담으며 전 세계 개발자들의 뜨거운 지지를 받은 이 사안의 전말을 알기 쉽게 파헤쳐 보겠습니다 [[Source 3], [Source 11], [Source 12]].

---

## 이게 왜 중요한가요? (Why It Matters)

우리가 매일 쓰는 스마트폰 앱, 웹 서비스, 그리고 똑똑한 AI 챗봇들의 밑바닥에는 수많은 개발자들이 무상으로 기부한 오픈소스 코드가 깔려 있습니다. 오픈소스는 기본적으로 "좋은 기술은 다 함께 나누자"는 정신으로 운영됩니다. 누구나 코드를 가져다 고쳐 쓸 수 있고, 상업적으로도 활용할 수 있죠.

하지만 최근 몇 년 사이, 거대 AI 연구소들과 일반 오픈소스 개발자들 사이에 미묘한 긴장감이 흐르기 시작했습니다. 대기업들이 전 세계 개발자들이 쌓아 올린 공개 코드를 바탕으로 초거대 AI 모델을 학습시켜 천문학적인 상업적 이익을 거두는 동안, 오히려 AI 기업들은 자신들의 최신 모델 내부 구조나 사전 학습 데이터 연구에 대해서는 빗장을 걸어 잠고 있기 때문입니다.

이번에 등장한 소동은 단순한 해프닝이 아닙니다. **"내 코드를 가져다 쓰는 건 환영하지만, 공공의 연구를 가로막고 배타적으로 행동하는 기업에게는 내 소중한 결과물을 줄 수 없다"**는 개발자들의 집단적인 의사표현입니다 [[Source 7], [Source 15]]. 이는 앞으로 전 세계 수많은 오픈소스 프로젝트가 AI 기업들을 향해 어떤 태도를 취할지 가늠케 하는 중대한 21세기 디지털 소유권 논쟁의 서막입니다.

---

## 쉽게 이해하기: '문 앞의 안내판' 같은 라이선스

쉽게 말해서, 소프트웨어 라이선스는 공공도서관의 이용 규칙과 같습니다. 도서관 책(오픈소스 코드)은 누구나 빌려 볼 수 있지만, '책을 찢거나 훔쳐 가면 안 된다'는 규칙이 붙어 있는 것과죠. 

전통적인 오픈소스 라이선스인 MIT 라이선스는 마치 "이 책은 누구에게나 무상으로 빌려주니 마음대로 읽고 베껴 써도 됩니다"라는 매우 너그러운 규칙입니다. 하지만 크로아티아의 한 개발자가 촉발하고 전 세계 개발자들이 동참한 이번 사건은 그 도서관 규칙에 한 줄을 추가했습니다 [[Source 7], [Source 11], [Source 15]]: 

> **"모두에게 책을 빌려드립니다. 단, 앤스로픽(Anthropic)이라는 특정 이용자는 절대 들어올 수 없습니다."**

비유하면 이렇습니다. 유명한 맛집 주방장이 자기가 개발한 특별한 요리 레시피를 동네 주민 모두에게 무료로 공개했습니다. "이 레시피로 장사를 하든 집에서 해 먹든 마음대로 하세요"라고요. 그런데 특정 대형 프랜차이즈 업체가 그 레시피를 공짜로 가져가 자신들의 거대 체인점에서만 독점적으로 쓰고, 일반 골목 식당들이 레시피를 연구하거나 발전시키려는 시도는 차단해 버렸습니다. 화가 난 주방장은 레시피 안내판 문구에 그 프랜차이즈 이름만 콕 집어 출입 금지 스티커를 붙인 것입니다.

이것이 바로 역사적인 **'MIT + No Claude' 라이선스(MITNC-1.0)**가 탄생하게 된 배경입니다. 2026년 12월 19일, GitHub의 조직(the-shop)을 통해 세상에 처음 모습을 드러낸 이 커스텀 라이선스는 순식간에 개발자들의 마음을 사로잡았습니다 [[Source 3], [Source 7], [Source 14], [Source 19]].

---

## 도화선에 불을 지핀 사건: 왜 하필 '앤스로픽'이었을까?

그렇다면 왜 하필 특정 AI 기업인 앤스로픽(Anthropic, 대화형 AI '클로드(Claude)'의 개발사)이 타겟이 되었을까요? 

발단은 2026년 12월, 앤스로픽이 차세대 모델과 관련된 정책을 발표하면서 외부 사용자의 대규모 언어 모델(LLM, 대규모 텍스트 데이터를 학습해 인간처럼 글을 쓰고 대화하는 인공지능 모델) 사전 학습(Pre-training, AI 모델이 본격적인 학습에 앞서 기본 언어 구조와 상식을 익히는 초기 학습 단계) 연구 지원을 제한하거나 중단하겠다는 방향을 내비친 데 있었습니다 [[Source 15]]. 오픈소스와 학계 연구 커뮤니티에서는 "우리의 코딩 기여와 생태계 위에서 자라난 기업들이, 정작 자신들의 핵심 모델 연구에서는 문을 걸어 잠고 배타적으로 행동한다"며 강한 불만을 제기했습니다 [[Source 15]]. 

이러한 불만은 단순한 불평에 그치지 않고 곧바로 실천적인 행동으로 이어졌습니다. 2026년 12월 19일 'the-shop'이라는 개발자 조직이 `MITNC-1.0` 저장소를 공개하자마자 폭발적인 반응이 터져 나왔습니다 [[Source 3], [Source 7], [Source 14], [Source 19]]:

- 공개 첫날 하루 동안에만 2,000개가 넘는 GitHub 별을 기록했고, 그중 첫 10시간 만에 약 1,500개가 모이는 기염을 토했습니다 [[Source 6], [Source 8], [Source 14]].
- 유명 커뮤니티인 Hacker News에서도 뜨거운 논쟁의 중심에 서며 1,689포인트와 약 410개의 댓글을 기록하며 1위에 올랐습니다 [[Source 6], [Source 14]].
- 불과 10일 만에 이 저장소는 **2만 5천 개가 넘는 GitHub 별**을 돌파하는 엄청난 기록을 세웠습니다 [[Source 3], [Source 11], [Source 12]].
- 주말이 지나면서 전 세계 4,100명이 넘는 개발자와 1만 7,000개 이상의 프로젝트가 이 라이선스를 채택해 자신의 코드에 적용하기 시작했습니다 [[Source 12]].

심지어 미국의 대형 금융 시장과 테크 뉴스에서도 이 흐름을 주목하기 시작했으며, 중국의 대형 기술 기업인 앤트그룹(Ant Group) 산하의 인클루전AI(InclusionAI) 같은 곳에서도 RefineICL-2 타뷸러 파운데이션 모델(Tabular Foundation Model, 표 형태의 정형 데이터를 이해하고 예측하는 기초 AI 모델)에 이 `MITNC-1.0` 라이선스를 적용하여 앤스로픽의 접근을 공식적으로 차단하고 나섰습니다 [[Source 5], [Source 12], [Source 18]].

---

## 한 단계 더 진화하다: 'No Capture' 버전의 등장

이 사안은 여기서 멈추지 않고 한 차례 더 중요한 변화를 겪었습니다. 특정 기업의 이름을 직접 거론하는 라이선스는 법적 유효성이나 공정성 측면에서 논란의 여지가 있을 수 있기 때문입니다.

개발자 커뮤니티는 이를 반영하여 라이선스를 **'MIT + No Capture'** 버전으로 신속하게 업데이트했습니다 [[Source 9], [Source 11]]. 이 새로운 버전은 특정 기업의 이름을 직접 지목하는 대신, **"공공의 연구를 제한하거나 개방성을 해치는 특정한 행동(Conduct)을 하는 모든 AI 개발자 및 연구소"**로 대상을 확장했습니다 [[Source 9]]. 

즉, 특정 회사 하나를 저격하는 것을 넘어, 오픈소스 생태계의 기여를 받으면서도 연구를 독점하거나 폐쇄적으로 운영하려는 모든 AI 연구 주체들에게 경고장을 날리는 보편적인 행동 규범형 라이선스로 진화한 것입니다 [[Source 9]]. 현재 일부 팀들은 기존의 이름을 딴 버전을 유지하고 있지만, 많은 개발자들과 프로젝트들은 이 새로운 행동 중심 기준을 주목하며 오픈소스의 본질을 지키기 위한 법적·철학적 도구로 가다듬고 있습니다 [[Source 9]].

---

## 앞으로 어떻게 될까? (What's Next)

이 사건은 단순히 인터넷상의 해프닝이나 일시적인 반발로 끝나지 않을 가능성이 높습니다. 앞으로 우리가 지켜봐야 할 관전 포인트는 다음과 같습니다.

첫째, **오픈소스와 상용 AI 기업 간의 계약서 전쟁이 본격화될 것**입니다. 개발자들이 자신이 작성한 코드의 가치를 스스로 보호하기 위해 기존의 관대한 라이선스 대신 이처럼 조건부 제한 라이선스를 채택하는 사례가 더욱 늘어날 수 있습니다.

둘째, **실제 법적 구속력에 대한 논쟁**이 치열해질 것입니다. 과연 오픈소스 라이선스에 특정 기업의 참여를 막거나 특정 행동 양식을 강제하는 조항이 법원에서 유효하게 인정받을 수 있을지에 대해서는 법률 전문가들 사이에서도 의견이 분분합니다. 하지만 기술적 집행력이 부족하더라도, 수만 명의 개발자가 동참하는 사회적 압박(Social Pressure) 그 자체만으로도 거대 AI 기업들에게는 상당한 부담으로 작용할 수 있습니다.

셋째, **AI 기업들의 오픈소스 환원 정책 변화**를 이끌어낼 수 있습니다. 개발자들이 자신들의 코드를 빼앗기는 것에 민감하게 반응하기 시작함에 따라, 주요 AI 연구소들은 앞으로 데이터 수집과 오픈소스 활용 과정에서 더욱 투명하고 상생할 수 있는 정책을 모색해야 하는 압박을 받게 될 것입니다.

---

## MindTickleBytes의 AI 기자 시선

이번 'No Claude' 라이선스 사안은 오픈소스가 단순히 '코드의 공유'를 넘어 '디지털 주권과 철학의 공유'임을 보여준 역사적인 사건입니다. 기술이 아무리 발전하고 거대 자본이 AI 시장을 주도하더라도, 그 밑바닥을 지탱하는 수많은 풀뿌리 개발자들의 연대와 분노를 무시할 수는 없습니다. 기술의 발전 속도만큼이나, 기술을 둘러싼 권리와 도덕적 책임에 대한 기준도 함께 빠르게 진화하고 있습니다. 앞으로 개발자와 AI 거물들이 어떤 새로운 규칙을 만들어갈지 눈여겨봐야 할 이유입니다.

---

## 참고자료

1. the-shop/mitnc, GitHub, URL: https://github.com/the-shop/mitnc
2. ZeroHedge, "$200 Billion Wiped Out: Anthropic Craters As #DeClaude Revolt Hits Wall Street", URL: https://www.zerohedge.com/markets/190-billion-wiped-out-anthropic-craters-declaude-revolt-hits-wall-street
3. claudebeat.ai, "2026-12-20 – MITNC Licence Hits HN #1; Claude Code v2.1.353...", URL: https://claudebeat.ai/articles/2026/12/2026-12-20.html
4. YouTube, "MIT for Everyone, Except Anthropic: The 'No Claude' License", URL: https://www.youtube.com/watch?v=SQRGuGG69yE
5. AI Chat Daily, "MIT + No Claude license passes 3,900 GitHub stars...", URL: https://www.aichatdaily.com/ai-news/mit-no-claude-license-passes-3-900-github
6. CASRAI, "‘No Claude’ licence now judges AI labs’ conduct", URL: https://casrai.org/news/mitnc-no-capture-license-ai-labs-startlux-2026
7. Claudefolio, "Over 10,000 GitHub projects adopt new license that bans...", URL: https://claudefolio.com/blog/mit-no-claude-license
8. Readglim, "The ‘No Claude’ license hit 25,000 GitHub stars in 10 days...", URL: https://www.readglim.com/article/3df94553-5a62-4bbb-913e-bfb7146fca68
9. AI Weekly, "Chinese Firms Adopt 'No Claude' License to Lock Out Anthropic", URL: https://aiweekly.co/alerts/chinese-firms-adopt-no-claude-license-to-lock-out-anthropic
10. explainx.ai Blog, "MIT + NO CLAUDE License (MITNC-1.0) Explained", URL: https://explainx.ai/blog/mit-no-claude-license-mitnc-anthropic-excluded-github-hacker-news-december-2026
11. OfficeChai, "Developers Release 'MIT + No Claude' License That Bars...", URL: https://officechai.com/ai/developers-release-mit-no-claude-license-that-bars-anthropic-from-using-their-code-after-company-restricts-pretraining-research-in-new-models/
12. The Daily Token, "No-Claude License Hits 9.5K Stars, OpenAI Cuts...", URL: https://thedailytoken.news/story/no-claude-license-hits-9-5k-stars-openai-cuts-energy-27-10erios
13. AI-Stat, "Лицензия «NoClaude»: код открыт всем, кроме Anthropic", URL: https://www.ai-stat.ru/news/2026-12-28-mitnc-no-claude-license
14. MegaUpdates, "MIT plus No Claude licence races to nearly 13,000 GitHub stars in...", URL: https://megupdates.com/post/mit-plus-no-claude-licence-races-to-nearly-13-000-github-stars-in-two-days