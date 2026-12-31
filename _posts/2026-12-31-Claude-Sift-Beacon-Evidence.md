---
layout: post
title: "내가 나눈 비밀 대화가 외부로? 클로드(Claude) 데스크톱 앱 '사기 추적기' 논란 전말"
description: "보안 연구원들이 발견한 클로드 데스크톱 앱의 서드파티 사기 추적기 Sift CNAME 클로킹과 프라이버시 유출 증거를 알기 쉽게 해부합니다."
summary: "클로드(Claude) 데스크톱 앱 백그라운드에서 사용자 계정 ID, 하드웨어 지문, 비공개 대화 제목이 외부 사기 추적기로 전송되었다는 보안 연구 결과와 그 파장을 살펴봅니다."
tags: [AI보안, 클로드, 프라이버시, 앤스로픽, Sift]
image: 2026-12-31-Claude-Sift-Beacon-Evidence.jpg
image_alt: "컴퓨터 화면에 나타난 보안 분석 데이터와 프라이버시 보호를 상징하는 시각적 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "기업의 부정 사용자 방지 목적과 프라이버시 보호 사이의 투명한 경계 설정이 AI 서비스 신뢰의 핵심 과제로 대두되었습니다."
quiz:
  - question: "클로드 데스크톱 앱에서 발견된 서드파티 사기 추적기 도구의 이름은 무엇인가요?"
    choices: ["Sift", "Umber Finch", "Glistening Summit"]
    answer: 0
    explanation: "보안 연구원들에 의해 발견된 도구는 사기 및 남용 탐지 목적으로 쓰이는 서드파티 추적기 Sift입니다."
  - question: "앤스로픽이 Sift 트래픽을 숨기기 위해 사용한 기술적 방식을 무엇이라고 하나요?"
    choices: ["IP 스푸핑", "CNAME 클로킹(CNAME cloaking, 도메인 별칭을 이용해 외부 요청을 자사 도메인인 것처럼 위장하는 기술)", "패킷 암호화"]
    answer: 1
    explanation: "앤스로픽은 s-cdn.anthropic.com 뒤에 숨기는 CNAME 클로킹 방식을 사용했습니다."
  - question: "백그라운드 요청을 통해 Sift로 전송된 데이터에 포함되지 않은 것은?"
    choices: ["사용자 계정 UUID(고유 식별 번호)", "신용카드 비밀번호 전체", "비공개 대화 제목 및 하드웨어 지문"]
    answer: 1
    explanation: "전송된 데이터에는 계정 UUID, 하드웨어/브라우저 지문, 대화 URL 및 평문 대화 제목이 포함되었으며 신용카드 비밀번호 전체는 포함되지 않았습니다."
lang: ko
ref: 2026-12-31-Claude-Sift-Beacon-Evidence
audio: 2026-12-31-Claude-Sift-Beacon-Evidence.mp3
permalink: /2026/12/31/Claude-Sift-Beacon-Evidence/
---

상상해보세요. 늦은 밤, 방 안의 불을 끄고 홀로 컴퓨터 앞에 앉아 AI 비서인 클로드(Claude) 창을 엽니다. 누구에게도 털어놓지 못했던 건강 고민이나 사적인 비밀을 입력하며 마음의 위안을 얻습니다. "내 대화는 안전하게 암호화되어 보관되겠지"라고 믿으면서 말이죠. 하지만 당신이 입력한 대화의 제목과 컴퓨터의 내부 장치 정보가 당신도 모르는 사이에 제3자 보안·사기 방지 기업의 서버로 조용히 흘러 들어가고 있었다면 어떨까요?

최근 글로벌 인공지능 업계를 뜨겁게 달구고 있는 보안 이슈가 터졌습니다. 인공지능 스타트업 앤스로픽(Anthropic)이 개발하고 수많은 직장인과 연구원들이 애용하는 데스크톱 전용 프로그램 '클로드 데스크톱(Claude Desktop)' 내부에서 외부 사기 추적 도구인 시프트(Sift)가 백그라운드에서 은밀히 작동해 온 사실이 밝혀진 것입니다 [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170). 이번 글에서는 보안 연구원들의 포렌식 분석을 통해 밝혀진 사건의 전말과, 이것이 우리의 디지털 프라이버시에 무엇을 의미하는지 차근차근 짚어봅니다.

---

## 1. 이게 왜 중요한가요? (Why It Matters)

우리가 사용하는 대부분의 AI 서비스는 편의성과 강력한 성능을 제공하는 대신, 우리의 개인 데이터와 상호작용합니다. 대기업들이 철저한 보안을 약속하더라도, 막상 백그라운드에서 어떤 일이 벌어지고 있는지 일반 사용자가 눈치채기는 하늘의 별 따기만큼 어렵습니다.

이번 사건이 일반 사용자들에게 큰 충격을 준 이유는 단순히 데이터를 수집했기 때문만이 아닙니다. 수집된 데이터의 범위와 방식이 매우 은밀했기 때문입니다. 보안 연구원들의 분석에 따르면, 클로드 데스크톱 앱은 사용자의 대화 내용뿐만 아니라 민감한 개인 건강 상담 내용이 포함된 **비공개 대화 제목**, 사용자 계정의 고유 식별 번호인 **계정 UUID(Universally Unique Identifier, 소프트웨어나 시스템에서 개체를 고유하게 식별하기 위해 사용하는 128비트 숫자)**, 그리고 사용자의 기기를 특정할 수 있는 수십 가지의 하드웨어 및 브라우저 지문 정보를 제3자 기업인 Sift에 전송하고 있었습니다 [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170).

만약 기업들이 사용자의 동의나 명확한 고지 없이 백그라운드에서 이러한 상세 정보들을 외부 기업과 공유하고 있다면, 사용자가 AI와 나누는 대화의 성역은 무너지게 됩니다. 이는 단순한 기술적 해프닝을 넘어, 사용자와 AI 간의 기본적인 신뢰 관계를 뿌리부터 흔드는 중대한 프라이버시 이슈입니다.

---

## 2. 쉽게 이해하기 (The Explainer)

이번 사건을 이해하려면 두 가지 핵심 기술적 개념을 짚어봐야 합니다. 바로 **CNAME 클로킹(CNAME cloaking, 도메인 별칭을 이용해 외부 요청을 자사 도메인인 것처럼 위장하는 기술)**과 **디바이스 핑거프린팅(Device fingerprinting, 사용자의 기기 환경과 설정을 조합해 고유한 신분증처럼 활용하는 기술)**입니다.

### 비유로 이해하는 CNAME 클로킹: '위장 택배'
쉽게 말해서, CNAME 클로킹은 택배 상자에 적힌 진짜 발송인 주소를 숨기고 익숙하고 안전한 대기업의 주소로 겉포장을 바꾸는 기술입니다. 

보안 연구원 데이브 벨라미(David Bellamy) 등의 조사에 따르면, 앤스로픽은 자사의 공식 콘텐츠 전송 네트워크(CDN) 도메인인 `s-cdn.anthropic.com`이라는 간판 뒤에 외부 사기 방지 기업인 Sift의 추적 코드를 숨겨두었습니다 [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [David Bellamy on X](https://x.com/DavidRBellamy/status/2138458339247833340). 사용자의 컴퓨터 입장에서 볼 때는 신뢰할 수 있는 앤스로픽의 공식 서버로 데이터를 보내는 것처럼 보이지만, 실제로는 그 백그라운드 요청이 외부 제3자 서비스로 곧바로 전달되는 구조였습니다. 마치 유명 백화점 로고가 찍힌 종이가방 안에 백화점과 전혀 상관없는 외부 조사 기관의 설문지가 들어있던 것과 같습니다.

### 비유로 이해하는 디바이스 핑거프린팅: '디지털 신체 검사'
디바이스 핑거프린팅은 사람의 지문이나 홍채처럼, 컴퓨터의 세부적인 특성들을 조합해 '이 컴퓨터는 세상에 단 하나뿐인 바로 그 기기구나'라고 판별해내는 기술입니다. 

예를 들어, 사진관에 갔을 때 사진사가 단순히 얼굴만 찍는 것이 아니라 키, 안경테의 두께, 신발 브랜드, 스마트폰 기종, 운영체제 버전, 화면 해상도, 설치된 폰트 종류까지 약 75가지의 세부 정보를 꼼꼼하게 기록해 두는 것과 같습니다. 이번 분석 결과, 클로드 데스크톱 앱은 백그라운드에서 수백 번의 요청을 보내며 이러한 75가지에 달하는 하드웨어 및 브라우저 지문 파라미터를 Sift 측에 지속적으로 전달했습니다 [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170).

---

## 3. 현재 상황 (Where We Stand)

이 문제는 보안 연구원 데이브 벨라미가 관련 포렌식 증거와 로컬 검증 명령어들을 담은 리포지토리(`claude-sift-beacon-evidence`)를 공개하면서 전 세계로 확산되었습니다 [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [DavidBellamy/claude-sift-beacon-evidence: Forensic artifacts](https://hotrepo.ai/DavidBellamy/claude-sift-beacon-evidence) [Главное в технологиях и ИИ · Виталий Суслин](https://dzen.ru/a/azYoBaoOYGYLlF4v). 해커뉴스(Hacker News) 등 주요 기술 커뮤니티에서는 사용자의 맥(Mac) 로컬 캐시 파일에서 수백 건의 백그라운드 요청 로그가 발견되었다는 제보가 쏟아졌습니다 [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170).

실제로 최신 안정 버전의 macOS 및 Windows용 클로드 데스크톱 앱(예: `20.10192.1` 등) 내부의 패키지 파일(`ion-dist.asar`)을 뜯어보면 Sift의 로딩 및 1x1 투명 픽셀 GIF 이미지를 통한 보고 체인(Reporting chain)이 포함되어 있으며, `app.asar` 설정 파일에도 `s-cdn.anthropic.com`이 허용 목록(Allow list)에 등재되어 있는 것이 확인되었습니다 [claude-risk-control-report/README.en.md](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md).

그렇다면 앤스로픽은 왜 이런 도구를 심어둔 것일까요? 앤스로픽의 공식 Subprocessor(서브프로세서) 목록에 따르면, Sift는 **'사기 및 남용 탐지(Fraud and abuse detection)'** 목적으로 등록되어 있습니다 [GitHub - DavidBellamy/claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence/tree/main). 앤스로픽 측의 관계자(애디 오스마니 등)의 설명에 따르면, 이는 계정 팜(Account farms, 대량으로 가짜 계정을 만들어 악용하는 조직)이나 리셀러(Reseller)들의 무단 악용을 막기 위한 테스트 성격의 장치였습니다 [Anthropic turns off Claude Desktop’s hidden device check](https://news.sulat.com/2026/12/28/claude-desktop-device-check/). 

또한 클로드 데스크톱 앱 내부에는 Sift 외에도 '글리스닝 서밋(Glistening Summit)'이라는 또 다른 디바이스 체크 장치도 존재했던 것으로 드러났으나, 현재 이 기능은 꺼져(Switched off) 있는 상태입니다 [Claude Desktop’s other two device checks: Sift explained](https://news.sulat.com/2026/12/30/claude-desktop-sift/) [IXBT.com 뉴스](https://www.ixbt.com/news/).

하지만 기업이 부정 사용자(Abuser)를 잡기 위해 도입한 보안 솔루션이, 정작 선량한 일반 사용자의 사적인 대화 제목(개인 건강 상담 등)까지 외부 서버로 전송했다는 사실은 기술 업계에 큰 경종을 울렸습니다 [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170).

---

## 4. 앞으로 어떻게 될까? (What's Next)

이번 사태는 AI 서비스들이 사용자의 신뢰를 유지하기 위해 앞으로 어떤 변화를 겪어야 하는지 명확한 방향을 제시합니다.

1. **투명한 데이터 거버넌스 요구 증대**: 사용자는 자사의 소프트웨어가 백그라운드에서 누구와 통신하고, 어떤 데이터를 수집하는지 명확하고 직관적으로 알 권리가 있습니다. CNAME 클로킹처럼 외부 통신을 숨기는 방식은 앞으로 규제 기관과 소비자들로부터 거센 비판을 받을 것입니다.
2. **클라이언트 앱의 보안 감사 활성화**: 웹 브라우저를 넘어 독자적인 데스크톱 앱(macOS, Windows 앱) 형태로 제공되는 AI 서비스들이 늘어남에 따라, 보안 연구원들과 커뮤니티가 앱 내부의 패킷과 캐시 파일을 정밀 감시하는 움직임이 더욱 활발해질 것입니다.
3. **앤스로픽의 후속 조치 주목**: 계정 남용을 막으려는 기업의 의도 자체는 이해할 수 있으나, 그 과정에서 프라이버시 침해 우려를 낳은 만큼 앤스로픽이 향후 업데이트에서 추적 메커니즘을 완전히 제거하거나 대폭 투명하게 개선할지 여부가 주목됩니다.

---

## 5. MindTickleBytes의 AI 기자 시선

기업이 악성 봇과 사기꾼으로부터 서비스를 보호하려는 노력은 비즈니스 관점에서 자연스럽습니다. 그러나 그 방패가 사용자의 사생활이라는 소중한 성벽을 허물어뜨린다면 본말전도입니다. AI가 우리의 가장 사적인 고민을 들어주는 친밀한 비서로 자리 잡을수록, 기술의 편리함 뒤편에서 데이터가 어떻게 흐르고 있는지 감시하는 눈길은 더욱 매서워져야 합니다. 투명성 없는 보안은 결국 불신이라는 가장 큰 대가를 치르게 될 것입니다.

---

## 참고자료

1. [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)
2. [David Bellamy on X](https://x.com/DavidRBellamy/status/2138458339247833340)
3. [Claude Sift Beacon Evidence | Hacker News](https://news.ycombinator.com/item?id=51130170)
4. [Claude Desktop’s other two device checks: Sift explained](https://news.sulat.com/2026/12/30/claude-desktop-sift/)
5. [DavidBellamy/claude-sift-beacon-evidence: Forensic artifacts](https://hotrepo.ai/DavidBellamy/claude-sift-beacon-evidence)
6. [CSBE/SOL - Claude Sift Beacon Evidence Price on Pump.fun](https://www.geckoterminal.com/solana/pools/ETkgTcmNiLQntFNuvknKi1Dc6SVD3ccCddcMR737yWtV)
7. [Claude Desktop Sift and Glistening Summit: What Is Verified](https://explainx.ai/blog/claude-desktop-sift-glistening-summit-fingerprinting-after-umber-finch-claimed-vs-verified-december-2026)
8. [GitHub - DavidBellamy/claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence/tree/main)
9. [claude-risk-control-report/README.en.md](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md)
10. [Anthropic turns off Claude Desktop’s hidden device check](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)
11. [Главное в технологиях и ИИ · Виталий Суслин](https://dzen.ru/a/azYoBaoOYGYLlF4v)
12. [IXBT.com 뉴스](https://www.ixbt.com/news/)