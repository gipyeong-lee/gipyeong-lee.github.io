---
layout: post
title: "100명이 넘는 AI 에이전트가 맨해튼을 통째로 재건했다: 웹 브라우저에서 자전거를 타는 방법"
description: "Anthropic 엔지니어 안몰 투크렐이 100개 이상의 클로드 오푸스 5.6(Claude Opus 5.6) 에이전트 협업으로 맨해튼을 3D 웹 게임으로 구현한 사연과 기술적 의미를 알아봅니다."
summary: "100개 이상의 AI 에이전트가 협업해 맨해튼 지도를 브라우저에서 실행 가능한 3D 자전거 시뮬레이터로 완벽히 구현했습니다."
tags: [AI, Claude, 3D, Manhattan, MultiAgent, Anthropic]
image: 2026-12-24-100-Claude-Opus-56-Agents-Rebuilt-Manhattan-and-It-Runs-in-Your-Browser.jpg
image_alt: "컴퓨터 화면 속에서 3D로 구현된 맨해튼 거리를 자전거로 달리는 가상 시뮬레이션 화면"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "단순한 챗봇의 시대를 넘어, 수백 개의 AI가 팀을 이뤄 실물 크기의 복잡한 디지털 공간을 자율 구축하는 에이전트 경제의 서막이 열렸습니다."
quiz:
- question: 맨해튼 3D 프로젝트를 총괄한 엔지니어와 사용된 핵심 AI 모델은 무엇인가요?
  choices: [샘 알트먼과 GPT-5, 안몰 투크렐과 클로드 오푸스 5.6, 일론 머스크와 그록 3]
  answer: 1
  explanation: Anthropic 엔지니어 안몰 투크렐(Anmol Tukrel)이 클로드 오푸스 5.6(Claude Opus 5.6) 에이전트 100여 개를 활용해 프로젝트를 완성했습니다.
- question: 완성된 맨해튼 3D 시뮬레이터는 어디서 즐길 수 있나요?
  choices: [전용 VR 기기 매장, 웹 브라우저 (bikearoundnyc.com), 스마트폰 앱스토어]
  answer: 1
  explanation: 완성된 프로젝트는 웹 브라우저(bikearoundnyc.com)를 통해 누구나 접속해 자전거를 타고 탐험할 수 있습니다.
- question: 클로드 오푸스 5.6(Claude Opus 5.6)의 코딩 능력 평가 지표(FrontierCode 2.0) 점수는 얼마인가요?
  choices: [34.0%, 57.6%, 89.2%]
  answer: 1
  explanation: 클로드 오푸스 5.6은 FrontierCode 2.0에서 57.6%를 기록하며 뛰어난 코딩 및 에이전트 자동화 능력을 입증했습니다.
lang: ko
ref: 2026-12-24-100-Claude-Opus-56-Agents-Rebuilt-Manhattan-and-It-Runs-in-Your-Browser
audio: 2026-12-24-100-Claude-Opus-56-Agents-Rebuilt-Manhattan-and-It-Runs-in-Your-Browser.mp3
permalink: /2026/12/24/100-Claude-Opus-56-Agents-Rebuilt-Manhattan-and-It-Runs-in-Your-Browser/
---

상상해보세요. 아침에 눈을 떠 컴퓨터 브라우저를 켜니, 복잡한 설치나 프로그램 다운로드 없이 뉴욕 맨해튼의 거리가 눈앞에 펼쳐집니다. 빌딩 숲 사이로 하늘을 유영하다가 바닥으로 내려와 자전거 페달을 밟으며 실제 도로를 달릴 수 있다면 믿으시겠습니까? 게다가 이 거대한 가상 도시를 사람이 직접 일일이 그린 것이 아니라, 100개가 넘는 인공지능(AI) 에이전트들이 스스로 협력해서 단며칠 만에 코드로 완성해냈다면 말이죠.

2026년 12월 21일, 전 세계 AI 커뮤니티와 개발자들을 놀라게 한 놀라운 프로젝트가 공개되었습니다 [출처 9, 출처 11]. Anthropic(앤스로픽)의 엔지니어인 안몰 투크렐(Anmol Tukrel)이 공개한 이 프로젝트는 전 세계 수많은 이들의 이목을 사로잡으며 순식간에 폭발적인 조회수를 기록했습니다 [출처 2, 출처 9, 출처 11]. 단순한 텍스트 답변을 넘어, AI가 스스로 팀을 꾸려 도시 전체를 건설하고 검증까지 마친 이 사건은 소프트웨어 개발과 가상 세계 제작의 패러다임이 완전히 바뀌고 있음을 보여줍니다.

---

## 이게 왜 중요한가요?

지금까지 우리가 접해온 AI는 대개 질문을 던지면 답변을 주거나, 짧은 코드를 몇 줄 짜주는 수준에 머물렀습니다. 하지만 대규모의 복잡한 시스템 — 예를 들어 수천 개의 건물, 도로, 가로수, 자전거 대여소 등이 맞물려 돌아가는 가상 도시를 구축하는 일은 인간 전문가 팀에게도 몇 달이 걸리는 대단히 고된 작업입니다.

만약 AI가 인간의 구체적인 감독 없이도 수백 명의 가상 동료처럼 각자 역할을 맡아 거대한 시스템을 뚝딱 만들어낼 수 있다면 어떨까요? 이번 맨해튼 프로젝트는 AI가 단순한 '조수'를 넘어 '자율적인 협업 노동력'으로 진화했음을 증명하는 강력한 이정표입니다. 비전문가인 우리 일상에서도 다루기 복잡했던 거대한 소프트웨어, 게임, 혹은 시뮬레이션 공간이 누구나 브라우저 창 하나만 열면 즉시 누릴 수 있는 일상의 서비스로 다가오는 미래가 성큼 앞당겨졌음을 의미합니다.

이러한 변화는 단순히 기술적 호기심을 충족하는 것을 넘어섭니다. 개별적인 코드 조각을 짜는 단계를 지나, 수많은 독립된 에이전트들이 유기적으로 협력하여 거대한 아키텍처를 구축하는 '에이전트 스웜(Swarm)'의 시대가 열렸음을 시사하기 때문입니다 [출처 9]. 인간이 전체적인 방향을 지휘하고 AI 집단이 실무를 완벽하게 분담하여 처리하는 새로운 협업 모델이 본격적으로 가동된 것입니다.

---

## 쉽게 이해하기: 100명의 건축가와 로봇 검증단이 일하는 방식

이 복잡한 과정을 이해하기 위해 쉽게 비유를 들어보겠습니다. 거대한 아파트 단지를 지을 때, 혼자서 설계도 그리고 벽돌을 쌓고 전기 공사까지 하려면 영원히 끝나지 않을 것입니다. 하지만 현장에 100명이 넘는 전문 기술자들이 투입된다면 어떨까요? 건축가, 토목 기사, 조경가, 전기 기술자, 그리고 안전을 검사하는 감리관까지 각자의 전문 영역을 나눠 동시에 일사불란하게 움직입니다.

이번 프로젝트에서 활용된 **클로드 오푸스 5.6(Claude Opus 5.6, 앤스로픽의 가장 지능적인 최신 AI 모델)** 에이전트들이 바로 그 100명의 전문가들입니다 [출처 2, 출처 9, 출처 13]. 

- **역할 분담의 마법**: 100개가 넘는 AI 에이전트들은 공개된 지도 데이터를 분석해 어떤 에이전트는 도로의 위치를 잡고, 어떤 에이전트는 건물의 높낮이와 외형을 코딩하며, 또 다른 에이전트는 뉴욕 전역에 퍼져 있는 670여 개의 자전거 대여소 위치를 정확히 배치했습니다 [출처 11].
- **스스로 고치는 로봇 자전거**: 가장 흥미로운 점은 AI들이 코딩만 하고 끝낸 것이 아니라는 사실입니다. 그들은 직접 '로봇 자전거' 시뮬레이션 코드를 짜서 가상의 자전거 주행 테스트를 진행했습니다 [출처 11]. 주행 중 길이 끊기거나 장애물에 걸리면, 에이전트들이 스스로 오류를 찾아내고 코드를 수정(버그 픽스)하는 일련의 자가 교정(Gauntlet Loop) 과정을 거쳤습니다 [출처 11, 출처 12].

쉽게 말해서, AI들이 서로 대화하고 코드를 주고받으며 가상의 맨해튼을 '짓고, 부수고, 다시 고치며' 완벽한 상태로 다듬어낸 것입니다. 이 과정에서 인간은 세부적인 코드를 수정하느라 밤을 새울 필요 없이, 전체적인 완성도를 조율하는 총감독의 역할에 집중할 수 있었습니다.

---

## 현재 상황: 브라우저 속으로 들어온 맨해튼

안몰 투크렐이 선보인 이 프로젝트는 현재 웹사이트(bikearoundnyc.com)를 통해 누구나 직접 경험할 수 있습니다 [출처 11, 출처 12]. 웹 브라우저를 열고 접속하면 고성능 게임 설치나 복잡한 그래픽 카드 설정 없이도, 웹 기술(Three.js 등)을 기반으로 구현된 정교한 3D 맨해튼 상공을 자유롭게 비행할 수 있습니다 [출처 10, 출처 11]. 

하늘을 날다가 마음에 드는 거리로 내려오면 곧바로 자전거 안장에 올라타 실제 뉴욕의 도로 구조, 가로수, 그리고 670개에 달하는 자전거 대여소 사이를 누비며 생생한 현장감을 느낄 수 있습니다 [출처 11]. 이 프로젝트가 소셜 미디어와 온라인 커뮤니티에 공개된 직후, 폭발적인 관심을 받으며 단숨에 수십만 건의 조회수를 기록한 것은 기술의 경이로움뿐만 아니라 '누구나 즉시 브라우저에서 실행해 볼 수 있는 실물 결과물'이라는 강력한 매력 덕분이었습니다 [출처 9, 출처 12].

밑바탕이 된 **클로드 오푸스 5.6(Claude Opus 5.6)** 모델 자체의 성능 또한 업계의 이목을 집중시키고 있습니다. 앤스로픽의 최신 플래그십 모델인 오푸스 5.6은 프로그래밍 및 에이전트 자동화 역량이 대폭 강화되어, 복잡하고 까다로운 코딩 문제 해결 능력을 평가하는 'FrontierCode 2.0' 지표에서 57.6%의 점수를 기록했습니다 [출처 6, 출처 8, 출처 13]. 또한 물리학 연구 벤치마크인 'FrontierPhysics'에서도 34%를 기록하며 이전 세대 대비 비약적인 지능 향상을 증명했습니다 [출처 6]. 이러한 압도적인 추론 및 코딩 능력이 100개 이상의 에이전트 협업 체계와 맞물렸기 때문에 맨해튼이라는 거대한 도시 재건이 단며칠 만에 가능했던 것입니다 [출처 11].

---

## 앞으로 어떻게 될까?

100개가 넘는 AI 에이전트가 협업해 도시를 재건한 이번 사건은 앞으로 우리가 소프트웨어를 만들고 소비하는 방식을 완전히 뒤바꿀 전조입니다. 

첫째, **개발의 민주화**가 가속화될 것입니다. 과거에는 도시 전체를 구현하는 3D 시뮬레이션을 만들려면 대규모 개발 스튜디오와 수많은 인력이 필요했지만, 이제는 숙련된 엔지니어가 AI 에이전트 스웜(Swarm, 군집 에이전트)을 조율하는 지휘관 역할을 맡는 것만으로도 상상 속의 세계를 몇 시간 혹은 며칠 만에 현실의 웹 앱으로 구현할 수 있게 됩니다.

둘째, **정적 콘텐츠에서 '즉시 실행 가능한 라이브 아티팩트(Live Artifact)'로의 전환**이 대세가 될 것입니다 [출처 12]. 앞으로 우리는 단순히 설명글이나 유튜브 영상을 보는 것에 그치지 않고, 기사를 읽다가 그 안에서 직접 가상의 도시를 탐험하고, 시뮬레이션을 조작하며, 나만의 맞춤형 도구를 AI와 함께 즉석에서 만들어 쓰는 시대를 맞이하게 될 것입니다. 이러한 실시간 인터랙티브 경험은 정보 소비의 형태를 근본적으로 바꾸어 놓을 것입니다.

기술은 이미 우리 손에 잡히는 브라우저 창 속으로 들어왔습니다. 다음에는 또 어떤 놀라운 가상 세계가 AI 에이전트들의 손에서 탄생할지 기대하지 않을 수 없습니다.

---

## AI의 시선: MindTickleBytes AI 기자 시선

이번 맨해튼 3D 재건 프로젝트는 AI가 단순히 인간의 명령을 수행하는 수동적 도구를 넘어, 스스로 역할을 분담하고 검증하는 '집단 지성'으로 진화했음을 보여주는 상징적인 사건입니다. 기술의 발전 속도가 우리의 상상력을 매일 뛰어넘는 지금, 중요한 것은 기술 그 자체의 복잡함이 아니라 우리 일상과 경험을 얼마나 풍요롭게 만들어주느냐일 것입니다. 브라우저 창 하나로 뉴욕을 달리게 만든 이 혁신적인 협업 모델이 앞으로 우리의 일상과 일하는 방식을 어떻게 바꾸어 놓을지 눈여겨봐야 할 때입니다.

---

## 참고자료

1. [100+ Claude Opus 5.6 Agents Rebuilt Manhattan, and It Runs in Your Browser](https://www.reddit.com/r/TopologyAI/comments/1yqtcem/100_claude_opus_56_agents_rebuilt_manhattan_and/)
2. [100 AIAgentsRecreated New York City WithClaudeOpus5.6](https://www.youtube.com/watch?v=__rqEB7NEjc)
3. [IntroducingClaudeOpus5.6andClaudeSonnet5.6\ Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
4. [ClaudeOpus5.6- API Pricing & Benchmarks | OpenRouter](https://openrouter.ai/anthropic/claude-opus-5-6)
5. [A drivable three.js rally simulatorbuiltwithClaudeOpus5.6](https://www.riskyrecipe.com/en/posts/rally-simulator/)
6. [ClaudeOpus5.6takes the #1 spot on the Artificial... | Artificial Analysis](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6)
7. [ClaudeOpus5.6in Roblox Studio | Ropilot](https://ropilot.ai/claude-opus-5-6-roblox)
8. [Anthropic launchesClaudeOpus5.6and Sonnet5.6](https://aistockwire.com/blog/anthropic-ant-claude-opus-5-6-sonnet-5-6-ai-research-safeguards-december-2026)
9. [100+ Claude Agents Rebuilt Manhattan: 3 Lessons | CellCog](https://cellcog.ai/blog/claude-agents-rebuilt-manhattan/)
10. [100+ Claude Opus 5.6 agents rebuild Manhattan, and you can ...](https://www.msn.com/en-us/news/other/100-claude-opus-56-agents-rebuilt-manhattan-and-you-can-bike-through-it/ar-AA2k84sz)
11. [AI Agents Rebuild Manhattan as Bikeable 3D City in Days](https://x.com/i/trending/2135232481213513842)
12. [100+ Claude Opus 5.6 Agents Rebuilt NYC 3D - YouTubeClaude Opus \ AnthropicDoes "Claude Opus 5.6" Really Exist? — What Primary Sources ...Claude Opus 5’s Gauntlet Loop: How Multi-Agent Iteration ...](https://www.youtube.com/shorts/tfJLduOdZuc)
13. [Claude Opus \ Anthropic](https://www.anthropic.com/claude/opus)
14. [Does "Claude Opus 5.6" Really Exist? — What Primary Sources ...](https://note.com/gaohong/n/n54c2b538ec20?hl=en)
15. [Claude Opus 5’s Gauntlet Loop: How Multi-Agent Iteration ...](https://we0.ai/articles/claude-opus-5-s-gauntlet-loop)
16. [ClaudeOpus5.6Models - Intelligence... | Artificial Analysis](https://artificialanalysis.ai/models/claude-opus-5-6)
17. [What's new inClaudeSonnet5.6-ClaudePlatform Docs](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6)
18. [ClaudeOpus5— модель Anthropic для кода :: BotHub](https://bothub.chat/claude-opus-5)
19. [CL4R1T4S/ANTHROPIC/CLAUDE-OPUS-5.5.md at main...](https://github.com/elder-plinius/CL4R1T4S/blob/main/ANTHROPIC/CLAUDE-OPUS-5.5.md)