---
layout: post
title: "클로드 데스크톱의 '트로이목마' 논란, AI 기업의 보안 실험은 어디까지 허용되어야 할까?"
description: "앤트로픽 엔지니어들이 클로드 데스크톱과 클로드 코드에 숨겨진 추적 코드를 심은 이유를 해명한 가운데, 사용자들 사이에서 불거진 프라이버시 침해 논란과 기술적 배경을 쉽게 알아봅니다."
summary: "앤트로픽이 클로드 데스크톱과 클로드 코드에 사용자 몰래 브라우저 매니페스트를 설치한 사실이 밝혀지며 트로이목마 및 스파이웨어 논란이 일었으나, 개발진은 계정 팜 및 무단 재판매를 막기 위한 어뷰징 방지 실험이었다고 해명하고 테스트를 중단했습니다."
tags: [Anthropic, Claude, Security, Privacy, AI]
image: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop.jpg
image_alt: "컴퓨터 화면 앞에 앉아 보안 및 프라이버시 문제를 고민하는 개발자의 뒷모습을 담은 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "기업이 무단 재판매나 계정 어뷰징을 막으려는 목적을 가졌더라도, 사용자 동의 없는 자동 설치와 광범위한 브라우저 접근은 큰 신뢰 비용을 치르게 만듭니다. 투명한 소통과 명확한 가이드라인이 필수적입니다."
quiz:
  - question: "앤트로픽 엔지니어들이 클로드 데스크톱과 클로드 코드에 추적 코드를 심은 표면적인 목적은 무엇이었나요?"
    choices: ["사용자의 대화 내용을 수집하여 광고에 활용하기 위해", "계정 팜과 무단 재판매 등 어뷰징 행위를 차단하기 위해", "사용자의 컴퓨터 성능을 측정하기 위해"]
    answer: 1
    explanation: "앤트로픽 엔지니어들은 어뷰징 방지 실험의 일환으로 계정 팜과 무단 액세스 재판매를 잡기 위해 해당 코드를 추가했다고 밝혔습니다."
  - question: "보안 연구원들이 발견한 클로드 데스크톱의 은밀한 동작 방식 중 대표적인 것은 무엇인가요?"
    choices: ["사용자의 모든 웹서핑 기록을 실시간으로 서버에 전송", "여러 브라우저 경로에 Native Messaging 매니페스트를 자동 설치", "백그라운드에서 가상화폐 채굴 실행"]
    answer: 1
    explanation: "클로드 데스크톱은 여러 브라우저 경로에 Native Messaging 관련 매니페스트 파일을 자동으로 떨어뜨리는 방식으로 동작하여 논란이 되었습니다."
  - question: "논란이 커진 후 앤트로픽 측은 해당 테스트에 대해 어떤 조치를 취했나요?"
    choices: ["테스트를 전면 확대하고 유료 회원에게만 공지", "대화 내용을 읽지 않았음을 밝히며 테스트를 중단(off)", "모든 소스 코드를 오픈소스로 전환"]
    answer: 1
    explanation: "앤트로픽 엔지니어는 해당 테스트가 대화 내용을 읽지 않았으며 현재는 테스트를 꺼둔 상태라고 해명했습니다."
lang: ko
ref: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop
audio: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop.mp3
permalink: /2026/12/28/Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop/
---

상상해보세요. 당신이 평소에 신뢰하며 유용하게 쓰던 인공지능(AI) 프로그램이 내 컴퓨터 속에 몰래 자신만의 비밀 통로를 만들어 두었다면 기분이 어떨까요? 비유하면, 집주인이 아파트 현관문뿐만 아니라 베란다, 다용도실, 심지어 들어가 본 적도 없는 옆집 문까지 몰래 예비 열쇠를 꽂아둔 것과 비슷한 당황스러운 상황이 벌어졌습니다. 최근 글로벌 AI 업계는 인기 AI 모델인 클로드(Claude)를 개발한 앤트로픽(Anthropic)의 예기치 않은 '보안 실험' 소식으로 큰 충격에 빠졌습니다 [Source 6, Source 11]. 

사용자들의 컴퓨터에 몰래 설치된 추적 코드와 자동 브라우저 설정으로 인해 "트로이목마나 스파이웨어가 심어졌다"는 비판이 쏟아졌고, 개발사 엔지니어들이 직접 해명에 나서며 진화에 진땀을 빼고 있습니다 [Source 2, Source 4, Source 6]. 도대체 앤트로픽의 데스크톱 프로그램 안에서는 어떤 일이 일어났던 것일까요? 복잡한 기술 용어를 내려놓고, 그 전말을 차근차근 살펴보겠습니다.

---

## 이게 왜 중요한가요?

우리가 스마트폰이나 컴퓨터로 AI 서비스를 이용할 때, 가장 먼저 믿는 핵심 가치는 단연 '보안'과 '프라이버시'입니다. 내가 AI와 나눈 대화, 그리고 내 컴퓨터의 파일 시스템은 철저히 보호될 것이라고 가정합니다. 하지만 대형 AI 기업이 서비스 운영상의 필요(예: 해적판 유통이나 계정 도용 방지)를 이유로 사용자 몰래 시스템 깊은 곳에 접근 도구를 설치했다면 이야기가 완전히 달라집니다.

이는 단순히 기술적인 해프닝을 넘어, **"AI 기업이 보안이라는 명목으로 내 컴퓨터의 영토를 어디까지 침범해도 되는가?"**라는 근본적인 질문을 던집니다. 사용자의 동의 없는 백그라운드 설치는 설령 선한 의도였다 하더라도 스파이웨어나 트로이목마 같은 악성 소프트웨어와 행동 양식이 유사하기 때문에, 디지털 시민 사회와 개발자 커뮤니티 전반에 큰 경각심을 불러일으키고 있습니다 [Source 4, Source 6, Source 7].

---

## 쉽게 이해하기: '네이티브 메시징(Native Messaging)'과 비밀 통로

이번 사건의 핵심 기술적 요소는 브라우저와 외부 프로그램이 소통하는 방식인 **네이티브 메시징(Native Messaging, 프로그램들이 서로 안전하게 대화할 수 있도록 허용하는 브라우저의 공식 통신 다리)**과 관련된 매니페스트 파일(설정 파일)의 자동 설치입니다 [Source 4, Source 7].

쉽게 말해서, 스마트폰의 홈 화면에 있는 평범한 앱 아이콘 외에, 스마트폰 운영체제(OS)의 깊숙한 시스템 폴더에 수많은 다른 앱들과 몰래 대화를 나눌 수 있는 '도청 장치 겸 우체통'을 사용자 모르게 설치해 둔 것과 같습니다. 보안 연구원들과 프라이버시 전문가들의 분석에 따르면, 클로드 데스크톱 프로그램은 사용자가 명시적으로 설치하지 않은 브라우저나 지원하지 않는다고 공식 문서에 명시된 브라우저의 경로까지 포함하여 무려 7개에 달하는 크로미움(Chromium) 기반 브라우저 경로에 관련 매니페스트 파일을 자동으로 떨어뜨렸습니다 [Source 4, Source 7]. 

개발자 관점에서는 프로그램 간의 연동을 원활하게 하려는 의도였을 수 있으나, 사용자의 허락이나 투명한 고지 없이 시스템 구석구석에 파일이 생성되었다는 점에서 큰 반발을 살 수밖에 없었습니다.

---

## 논란의 전말: 무엇이 발견되었나?

이 사건의 발단은 보안 연구원들과 개발자들이 제품의 작동 방식을 역설계(Reverse Engineering, 프로그램을 뜯어보며 내부 구조를 분석하는 일)하는 과정에서 수상한 코드와 파일 생성 흔적을 포착하면서 시작되었습니다 [Source 4, Source 13].

- **자동 브라우저 매니페스트 설치**: 클로드 데스크톱(Claude Desktop)과 클로드 코드(Claude Code) 프로그램이 실행되거나 설치되는 과정에서, 사용자의 명시적인 동의 없이 여러 크로미움 브라우저 경로에 관련 네이티브 메시징 브릿지 설정이 자동으로 추가되었습니다 [Source 4, Source 7].
- **지원하지 않거나 설치되지 않은 브라우저까지 타겟팅**: 앤트로픽의 공식 문서에서 지원한다고 밝히지 않은 브라우저는 물론, 사용자가 실제로 설치조차 하지 않은 브라우저의 경로에까지 파일이 배치되면서 의혹이 증폭되었습니다 [Source 7].
- **소셜 미디어와 커뮤니티의 확산**: 엑스(X, 구 트위터)와 해커 뉴스(Hacker News) 등지에서 이를 두고 "트로이목마가 심어졌다", "스파이웨어와 다름없다"는 거센 비판과 논쟁이 이어졌습니다 [Source 1, Source 6, Source 7]. 일각에서는 별도의 공급망 공격(Supply Chain Attack) 이슈와 겹쳐 개발자 기기들이 위협받는 상황 속에서 공식 프로그램마저 이런 모습을 보이자 우려가 극에 달했습니다 [Source 8].

---

## 앤트로픽의 해명과 배경: "어뷰징 방지 실험이었다"

논란이 확산되자 앤트로픽의 엔지니어들은 소셜 미디어를 통해 진화에 나섰습니다. 핵심 관계자들의 해명은 다음과 같이 요약됩니다.

1. **어뷰징 및 재판매 차단 목적**: 앤트로픽의 엔지니어인 애디 오스마니(Addy Osmani)는 엑스를 통해 "이것은 일부 클로드 데스크톱 계정을 대상으로 한 테스트였으며, 우리의 정책에 위배되는 계정 팜(Account Farm)과 클로드 접근 권한을 무단으로 재판매하는 악성 이용자들을 잡아내기 위한 목적이었다"고 설명했습니다 [Source 2].
2. **대화 내용 미수집**: 그는 해당 테스트가 사용자의 대화 내용을 읽거나 수집하지 않았음을 분명히 밝히며, 논란이 된 테스트는 현재 중단(turned off)된 상태라고 덧붙였습니다 [Source 2].
3. **추가적인 보안 실험**: 클로드 코드(Claude Code)와 관련해서도 엔지니어 타리크 시히파(Thariq Shihipar) 등이 3월부터 유사한 추적 코드가 실험 목적으로 추가되었다고 확인해주었습니다 [Source 11]. 이들은 악의적인 목적이 아니라 무단 계정 도용 방지 및 증류(Distillation, AI 모델의 지식을 불법적으로 추출하려는 시도)로부터 보호하기 위한 방어 조치였다고 해명했습니다 [Source 11].

그럼에도 불구하고, 보안 전문가들과 일반 사용자들은 "보안과 방어라는 명목이 사용자 몰래 시스템 파일을 수정하는 행위를 정당화할 수는 없다"며, 향후 이러한 기능이 도입될 경우 투명한 사전 고지와 옵트인(Opt-in, 사용자 선택 동의) 방식이 필수적이라고 강력히 지적하고 있습니다.

---

## 앞으로 어떻게 될까?

이번 사태는 AI 서비스가 단순한 웹 기반 챗봇을 넘어 사용자의 로컬 컴퓨터 환경에 깊숙이 파고드는 데스크톱 앱 및 개발자용 명령줄 도구(Claude Code 등)로 진화하면서 발생하는 새로운 형태의 마찰을 적나라하게 보여줍니다. 

사용자들은 AI 기업들이 기술적 편의나 보안 강화를 이유로 백그라운드에서 임의의 시스템 조작을 감행하는 것에 대해 깊은 불신을 갖게 되었습니다. 앞으로 앤트로픽을 비롯한 주요 AI 기업들은 신뢰를 회복하기 위해 다음과 같은 과제를 반드시 완수해야 합니다.
- **철저한 투명성 확보**: 데스크톱 애플리케이션이 설치되거나 업데이트될 때 시스템 레지스트리, 브라우저 확장 프로그램, 매니페스트 파일 등에 어떤 변화가 생기는지 투명하게 공개해야 합니다.
- **명시적 동의 절차**: 백그라운드 진단이나 어뷰징 방지 추적 코드를 도입할 때, 사용자가 이를 사전에 인지하고 직접 선택할 수 있는 구조를 마련해야 합니다.
- **신뢰 회복을 위한 소통**: '트로이목마'라는 오명 속에서 잃어버린 신뢰를 되찾기 위해, 오픈소스 커뮤니티 및 보안 전문가들과의 투명하고 열린 소통 채널을 유지하는 것이 시급합니다.

---

## MindTickleBytes의 AI 기자 시선

기술의 발전 속도가 보안과 프라이버시의 윤리적 기준선을 아슬아슬하게 넘나들 때, 대중이 느끼는 배신감과 실망감은 생각보다 훨씬 큽니다. 앤트로픽이 악의적인 해커들과 무단 리셀러들로부터 서비스를 보호하려던 의도 자체를 이해하지 못하는 것은 아닙니다. 그러나 사용자의 컴퓨터를 지키는 파수꾼이 되어야 할 프로그램이 사용자 모르게 백도어(Backdoor, 시스템의 보안을 우회하여 몰래 접근할 수 있는 통로)를 연상시키는 행동을 했다면, 이는 명백한 본말전도입니다. AI가 진정으로 우리의 일상에 깊이 스며들어 신뢰를 얻으려면, 압도적인 기술력만큼이나 투명하고 정직한 태도가 반드시 뒷받침되어야 할 것입니다.

---

## 참고자료

1. [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657)
2. [Addy Osmani on X: "This was a test on some Claude Desktop accounts to help us catch account farms..."](https://x.com/addyosmani/status/2137276318526148657)
3. [Anthropic Engineer Admits to Embedding Trojan in Claude](https://www.youtube.com/watch?v=dKTDtDhROh0)
4. [Researcher claims Claude Desktop installs “spyware” on macOS](https://www.malwarebytes.com/blog/news/2026/04/researcher-claims-claude-desktop-installs-spyware-on-macos)
5. [Fake Claude site installs malware that gives attackers access to your computer](https://www.malwarebytes.com/blog/scams/2026/04/fake-claude-site-installs-malware-that-gives-attackers-access-to-your-computer)
6. [Anthropic engineer confirms putting a trojan in Claude Desktop - Hacker News](https://news.ycombinator.com/item?id=51080837)
7. [Anthropic secretly installs spyware when you install Claude...](https://www.thatprivacyguy.com/blog/anthropic-spyware/)
8. [A Supply Chain Attack Put Malicious Anthropic Claude... - WIRED](https://www.wired.com/story/trojan-malware-targets-thousands-of-anthropic-claude-developer-systems/)
9. [Download Claude | Claude by Anthropic](https://claude.com/download)
10. [Secret Claude tracker shocks users after Anthropic’s anti-surveillance... - Ars Technica](https://arstechnica.com/tech-policy/2026/07/anthropic-outed-for-claude-tracker-that-secretly-monitored-chinese-users/)
11. [Newsroom \ Anthropic](https://www.anthropic.com/news)
12. [Anthropic Secretly Embedded Spyware in Claude Code to Target...](https://freedium-mirror.cfd/https://medium.com/p/35f1442e4278)
13. [A trojanized Claude Code 2.1.313 in Cursor's marketplace...](https://aitamer.news/posts/claude-code-open-vsx-2-1-313-trojan-ssh-backdoor/)