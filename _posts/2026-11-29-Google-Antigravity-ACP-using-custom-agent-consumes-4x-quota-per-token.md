---
layout: post
title: "나도 모르게 토큰이 4배로 줄줄? 구글 안티그래비티 '커스텀 에이전트' 논란의 진실"
description: "구글 안티그래비티 환경에서 커스텀 에이전트를 사용할 때 토큰 할당량이 4배로 소모되는 이슈와 그 배경을 쉽게 알아봅니다."
summary: "구글 안티그래비티 ACP에서 커스텀 에이전트를 구동할 때 토큰 소모량이 기본 에이전트 대비 4배로 치솟는 이슈가 제기되면서, 강력한 멀티 에이전트 플랫폼의 비용 효율성에 관심이 쏠리고 있습니다."
tags: [GoogleAntigravity, AI개발, 토큰비용, 에이전트플랫폼, 인공지능뉴스]
image: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token.jpg
image_alt: "컴퓨터 화면에 표시된 구글 안티그래비티 개발 환경과 토큰 사용량 그래프"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "강력한 맞춤형 AI 기능을 누릴 때 숨겨진 자원 소모량이나 비용 구조를 미리 파악하는 것이 개발자 생태계의 지속 가능성을 좌우합니다."
quiz:
  - question: "구글 안티그래비티 ACP에서 커스텀 에이전트를 사용할 때 보고된 예상치 못한 현상은 무엇인가요?"
    choices: ["토큰 할당량이 4배로 소모됨", "에이전트가 작동을 멈춤", "인터넷 연결이 차단됨"]
    answer: 0
    explanation: "[Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) 이슈에 따르면 커스텀 에이전트 구동 시 기본 에이전트 대비 토큰 할당량이 4배로 소모되는 현상이 보고되었습니다."
  - question: "구글 안티그래비티 2.0에서 개발자가 커스텀 에이전트 동작을 정의하고 인프라에 호스팅할 수 있도록 지원하는 도구는 무엇인가요?"
    choices: ["안티그래비티 SDK", "안티그래비티 렌즈", "안티그래비티 웹서버"]
    answer: 0
    explanation: "[Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)에 따르면 안티그래비티 SDK를 통해 개발자는 커스텀 에이전트 행위와 호스팅을 직접 관리할 수 있습니다."
  - question: "주 에이전트가 서브 에이전트를 YAML 프런트매터 설정으로 호출할 때 사용하는 명령어는 무엇인가요?"
    choices: ["invoke_subagent", "call_agent", "run_custom"]
    answer: 0
    explanation: "[Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)에 따르면 YAML 프런트매터에 'subagent: true'를 설정하면 주 에이전트가 'invoke_subagent'를 사용해 호출할 수 있습니다."
lang: ko
ref: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token
audio: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token.mp3
permalink: /2026/11/29/Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token/
---

상상해보세요. 아침에 출근해 회사에서 빌려준 법인카드로 평소와 똑같이 커피를 몇 잔 샀을 뿐인데, 월말 결제일에 갑자기 평소보다 4배 많은 금액이 청구되었습니다. 영수증을 살펴보니 커피 한 잔을 살 때마다 보이지 않는 추가 수수료가 계속 붙어 있었습니다. 이처럼 우리가 무심코 누린 편리함 뒤에 생각지도 못한 비용이 숨어 있다면 얼마나 당황스러울까요?

최근 인공지능(AI) 개발자 커뮤니티에서도 이와 비슷한 당황스러운 일이 벌어졌습니다. 구글의 차세대 개발 플랫폼에서 나만의 맞춤형 AI 비서를 불러냈더니, 예상치 못하게 토큰(Token, AI가 문장을 읽고 쓸 때 사용하는 최소 단위의 조각) 소모량이 기본 설정보다 무려 4배나 껑충 뛰었다는 사실이 밝혀진 것입니다. 도대체 어찌 된 영문인지, 이 현상이 우리에게 무엇을 의미하는지 차근차근 살펴보겠습니다.

---

## 이게 왜 중요한가요?

인공지능 시대를 맞아 전 세계의 수많은 개발자와 기업들은 반복적이고 지루한 코딩 작업을 AI에게 적극적으로 맡기고 있습니다. 구글은 에이전트 중심의 개발 플랫폼인 **구글 안티그래비티(Google Antigravity)**를 통해 에디터, 터미널, 브라우저를 넘나들며 자율적으로 일하는 코딩 에이전트 환경을 제공하고 있습니다 [스토어와 플랫폼의 장점을 결합한 [Google Antigravity Review, Pricing & Features (2026) | AgentsAI](https://agentsai.fyi/agents/google-antigravity) 참고].

이 플랫폼에서 개발자들은 자신의 입맛에 맞는 **커스텀 에이전트(Custom Agent, 특정 목적에 맞게 맞춤 설정된 AI 조수)**를 만들어 업무 효율을 극대화하려고 합니다. 하지만 맞춤형 비서를 고용했더니 자원 소모량이 4배로 청구된다면 어떨까요? AI를 활용해 비용을 아끼고 생산성을 높이려던 개발자들에게 이 예기치 않은 '토큰 4배 소모 이슈'는 프로젝트 예산과 운영 효율성에 직결되는 중대한 문제일 수밖에 없습니다. 기술이 고도화될수록 이러한 리소스 관리 문제는 개발 생태계 전체의 지속 가능성을 가늠하는 핵심 척도가 됩니다.

---

## 쉽게 이해하기: 왜 토큰이 4배로 불어날까요?

이 현상을 직관적으로 이해하려면 먼저 **토큰(Token)**과 **ACP(Agent Client Protocol, 에이전트 클라이언트 프로토콜)**가 무엇인지 가볍게 짚고 넘어가야 합니다. AI는 책을 통째로 읽지 못하고 문장을 '조각(토큰)' 단위로 쪼개서 이해합니다. 우리가 단어를 쓸 때마다 토큰 비용이 지불되는 셈입니다. 그렇다면 왜 설정만 바꿨을 뿐인데 토큰이 4배나 뛸까요? 이를 두 가지 비유로 쉽게 살펴보겠습니다.

> **[비유 1: 일반 직원과 전문 컨설턴트의 차이]**
> 기본 에이전트(`agy acp without --agent` 형태)는 사내 규정을 잘 아는 일반 정규직 직원과 같습니다. 질문을 받으면 바로 간결하게 답을 냅니다. 반면, 커스텀 에이전트는 특정 분야의 '외부 전문 컨설턴트'입니다. 이 컨설턴트는 혼자 답하지 않고, 뒤에서 보조 전문가 3명을 불러 모아 회의를 거친 뒤 답변을 내놓습니다. 겉보기엔 똑같은 답변 같아 보이지만, 뒤에서 일하는 보조 인력들까지 함께 움직이기 때문에 전체 대화량과 자원 소모량이 한꺼번에 불어나는 것입니다.

> **[비유 2: 일반 주행 모드와 4륜구동 터보 모드]**
> 평소 평탄한 길을 달릴 때는 일반 승용차처럼 연료를 아끼며 달리지만, 트렁크에 무거운 맞춤형 짐(커스텀 설정)을 싣고 고성능 주행 모드(Custom Agent)로 전환하는 순간 시스템이 더 많은 연산을 수행하며 자원 소모량이 4배로 치솟는 자동차와 같습니다.

실제로 구글 안티그래비티 문서에 따르면, 커스텀 서브 에이전트(Custom subagents)는 YAML 프런트매터(YAML frontmatter)에 `subagent: true`라는 설정값을 가질 수 있으며, 주 에이전트가 이를 `invoke_subagent` 명령어로 호출하는 구조로 설계되어 있습니다 [자세한 내용은 [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/) 참고]. 이 과정에서 복잡한 구조와 추가적인 문맥 전달이 이루어지면서 토큰 소모량이 급증하는 원인으로 작용하게 됩니다. 비유하면 일종의 숨은 회의 비용이 발생한 셈입니다.

---

## 현재 상황: 릴리스 노트에도 없던 놀라운 발견

이 문제는 최근 깃허브(GitHub)의 한 오픈소스 이슈를 통해 세상에 알려졌습니다 [관련 내용은 [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)에 상세히 보고되었습니다]. 

조사에 따르면, 기본 에이전트 환경(버전 1.5.16 및 1.5.17)에서는 토큰 할당량(Quota) 소모량이 완전히 일관되게 유지되었습니다. 아무런 차이가 없어야 정상입니다. 하지만 커스텀 에이전트를 ACP 환경에 투입해 구동하는 순간, 토큰 소모량이 정확히 4배로 뛰어오르는 현상이 발생했습니다. 더 당황스러운 점은 이러한 변경 사항이나 멀티 배율 적용에 대해 공식 릴리스 노트나 사전 안내 어디에도 언급이 없었다는 점입니다 [동일 출처인 [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) 참고]. 이로 인해 현장의 개발자들은 영문도 모른 채 할당량이 빠르게 소모되는 상황을 겪어야 했습니다.

구글은 이오(I/O) 2026 행사에서 **안티그래비티 2.0(Antigravity 2.0)**을 야심 차게 발표했습니다 [발표 내용 요약은 [Google Announces Antigravity 2.0: The Platform... | İsmail Hakkı EREN](https://ismailhakkieren.com/en/blog/google-antigravity-2-0-announced-platform-transformed) 참고]. 이 버전에서는 다중 에이전트 오케스트레이션(Multi-agent orchestration), 네이티브 데스크톱 앱, 새로운 CLI 도구, 음성 제어 지원뿐만 아니라 커스텀 에이전트를 빌드할 수 있는 강력한 SDK까지 제공하기 시작했습니다 [동일 출처 참고]. 

실제로 이 플랫폼의 잠재력은 엄청납니다. 일례로 90개가 넘는 에이전트가 서로 협력하여 단 12시간 만에 작동하는 운영체제(OS)를 구축하면서도 소모된 토큰 비용이 1,000달러 미만이었다는 시연 사례가 있을 정도로 대규모 병렬 자율 작업에는 탁월한 성능을 보여줍니다 [놀라운 시연에 대한 기록은 [Google's Antigravity 2.0 Launch Is Huge Mess](https://www.generativeaipub.com/p/googles-antigravity-20-launch-is)에 수록되어 있습니다]. 그러나 이처럼 강력한 기능 뒤에서 개별 개발자가 체감하는 소소한 커스텀 에이전트 사용 비용이 4배까지 뛴다는 점은 가볍게 넘길 수 없는 대목입니다. 생산성을 극대화하려는 혁신과 비용 효율성 사이의 미묘한 줄다리기가 시작된 것입니다.

---

## 앞으로 어떻게 될까?

안티그래비티 SDK를 이용하면 개발자들은 자신만의 고유한 에이전트 행위를 정의하고 이를 자신의 인프라에 직접 호스팅할 수 있게 됩니다 [자세한 개발자 생태계 전망은 [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke) 참고]. 

앞으로의 관전 포인트는 구글이 커스텀 에이전트 호출 시 발생하는 토큰 낭비 구조를 최적화할지, 아니면 이를 멀티 에이전트 협업 구조에 따른 불가피한 부하로 두고 명확한 가이드를 제공할지 여부입니다. 개발자들 입장에서는 맞춤형 비서를 마음껏 부리고 싶겠지만, 한순간에 할당량이 바닥나는 불상사를 막기 위해 당분간은 커스텀 에이전트 설정과 호출 빈도를 꼼꼼히 모니터링해야 할 것으로 보입니다. 투명한 비용 구조와 예측 가능한 자원 관리가 뒷받침될 때 비로소 진정한 에이전트 대중화 시대가 활짝 열릴 것입니다.

---

## MindTickleBytes의 AI 기자 시선

강력한 도구일수록 보이지 않는 곳에서 작동하는 메커니즘을 이해하는 것이 중요합니다. 커스텀 에이전트가 주는 편리함 뒤에는 더 많은 대화와 문맥 교환이라는 숨은 비용이 따르기 마련입니다. 기술이 발전할수록 '더 똑똑한 비서'와 '더 합리적인 비용' 사이의 균형점을 찾는 것이 에토스(Ethos) 중심의 개발 생태계가 풀어야 할 가장 중요한 과제가 될 것입니다.

---

## 참고자료

1. [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)
2. [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)
3. [Google Antigravity Review, Pricing & Features (2026) | AgentsAI](https://agentsai.fyi/agents/google-antigravity)
4. [Agentes de IA gratis: Antigravity nueva actualización | custom agents](https://www.youtube.com/watch?v=bX9hPzdk3pU)
5. [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)
7. [Google's Antigravity 2.0 Launch Is Huge Mess](https://www.generativeaipub.com/p/googles-antigravity-20-launch-is)
8. [Google Antigravity - AntigravityApp](https://antigravity.google/product/antigravity-2/)
10. [Antigravity Environment Config (Interactions) - Agno](https://docs.agno.com/models/providers/native/google/usage/interactions-antigravity-environment-config)
11. [Google Gemini — семейство мультимодальных LLM от Google...](https://systems-analysis.info/wiki/Gemini)
12. [use-acp demo](https://marimo-team.github.io/use-acp/)
13. [Track updates, improvements, and bug fixes across Google Antigravity](https://antigravity.google/docs/changelog/)
14. [Google tests screen sharing and custom agents in Antigravity](https://www.testingcatalog.com/google-tests-screen-sharing-and-custom-agents-in-antigravity-ide/)
16. [Google Announces Antigravity 2.0: The Platform... | İsmail Hakkı EREN](https://ismailhakkieren.com/en/blog/google-antigravity-2-0-announced-platform-transformed)