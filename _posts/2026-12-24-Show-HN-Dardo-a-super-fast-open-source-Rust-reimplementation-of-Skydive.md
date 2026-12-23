---
layout: post
title: "AI가 내 컴퓨터를 직접 조작한다고? 오픈소스 화면 제어 대행기 '다르도(Dardo)'의 등장"
description: "오픈AI 스카이다이브(Skydive)의 강력한 대안으로 떠오른 초고속 러스트(Rust) 기반 오픈소스 Mac 에이전트 '다르도(Dardo)'의 기능과 특징을 쉽게 알아봅니다."
summary: "말 한마디로 컴퓨터 화면을 조작하는 오픈AI 스카이다이브에 맞서, 내 마음대로 모델을 골라 쓸 수 있는 초경량 오픈소스 러스트 기반 에이전트 '다르도(Dardo)'가 등장했습니다."
tags: [AI Agent, Rust, Skydive, Dardo, OpenSource, MacOS]
image: 2026-12-24-Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive.jpg
image_alt: "맥북 화면을 바라보며 음성으로 AI 에이전트를 조작하는 개발자의 모습을 표현한 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "거대 빅테크의 폐쇄적인 구독 경제와 이용 제한(Cap)에 맞서, 개발자와 유저들이 오픈소스 생태계로 반격을 시작했습니다. 다르도 같은 가벼운 에이전트의 등장은 AI 도구의 대중화를 앞당기는 강력한 신호탄입니다."
quiz:
  - question: "다르도(Dardo)는 주로 어떤 프로그래밍 언어로 재구현(reimplementation)되었나요?"
    choices: ["파이썬(Python)", "러스트(Rust)", "자바스크립트(JavaScript)"]
    answer: 1
    explanation: "다르도는 성능과 경량화를 극대화하기 위해 러스트(Rust) 언어로 작성된 오픈소스 Mac 에이전트입니다."
  - question: "다르도(Dardo)를 실행하기 위해 음성 인식 처리는 어떻게 이루어지나요?"
    choices: ["클라우드 서버로 항상 음성 파일을 전송한다", "로컬(내 기기)에 탑재된 모델을 통해 음성 인식을 수행한다", "인터넷 연결 없이 텍스트 입력만 가능하다"]
    answer: 1
    explanation: "다르도는 약 481MB 크기의 로컬 음성 모델을 통해 기기 내에서 음성 인식을 처리합니다."
  - question: "다르도와 같은 오픈소스 스카이다이브(Skydive) 클론들이 주목받는 주된 이유는 무엇인가요?"
    choices: ["특정 기업의 비싼 구독료 제한(Cap)이나 생태계 종속에서 벗어나 원하는 모델과 API를 자유롭게 쓸 수 때문", "인터넷 없이 컴퓨터 자체를 바꿀 수 있기 때문", "맥북 외에 스마트폰만 지원하기 때문"]
    answer: 0
    explanation: "오픈소스 클론들은 특정 기업의 독점적 스택이나 비싼 월 구독료 제한에서 벗어나, 유저가 원하는 클로드(Claude), 챗GPT(ChatGPT), 자체 호스팅 모델 등을 자유롭게 연결해 사용할 수 있게 해줍니다."
lang: ko
ref: 2026-12-24-Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive
audio: 2026-12-24-Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive.mp3
permalink: /2026/12/24/Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive/
---

상상해보세요. 아침에 출근해 따뜻한 커피 한 잔을 들고 맥북 화면을 향해 편하게 말합니다. 

"어제 받은 이메일 첨부 파일 다운로드해서 슬랙(Slack) 채널에 공유하고, 관련 일정을 캘린더에 등록해줘."

키보드나 마우스를 만지기도 전에, 화면 안에서 마우스 커서가 스르륵 움직이더니 이메일을 열고, 파일을 내려받아 전송한 뒤 일정 등록까지 순식간에 끝냅니다. 마치 옆에서 손이 빠른 비서가 지켜보고 있다가 대신 일을 처리해준 것 같은 이 마법 같은 기술은 최근 인공지능 업계에서 가장 뜨거운 화두인 화면 제어 인공지능(AI) 에이전트의 모습입니다 [출처 17]. 

그동안 이러한 기능은 오픈아이(OpenAI)의 '스카이다이브(Skydive)' 같은 거대 빅테크의 독점적인 프리미엄 서비스 영역이었습니다 [출처 1]. 하지만 최근 개발자 커뮤니티와 오픈소스 진영에서 이에 맞서는 초경량 대안들이 폭발적으로 쏟아져 나오고 있습니다 [출처 20]. 그중에서도 단연 눈에 띄는 프로젝트가 있으니, 바로 러스트(Rust, 메모리 안전성과 극한의 성능을 자랑하는 프로그래밍 언어)로 완전히 새롭게 태어난 오픈소스 맥(Mac) 에이전트 **'다르도(Dardo)'**입니다 [출처 1, 출처 19].

---

## 이게 왜 중요한가요?

인공지능이 텍스트로 대답하고 코드를 짜주는 시대는 이미 익숙합니다. 하지만 진짜 생산성의 혁신은 'AI가 직접 내 컴퓨터 화면을 보고 사람처럼 행동하는 단계'에서 온니다 [출처 17]. 

하지만 지금까지 이러한 화면 제어 AI를 쓰려면 몇 가지 거대한 장벽이 있었습니다. 첫째는 비용입니다. 대표적인 상용 툴인 오픈아이 스카이다이브 같은 서비스는 비싼 월 구독료와 엄격한 이용량 제한(예: 월 100~500달러 수준의 프로 캡)이 걸려 있는 경우가 많습니다 [출처 15]. 둘째는 프라이버시와 종속성입니다. 나의 소중한 화면 정보와 작업 내역이 특정 기업의 서버에만 묶여 있어야 하고, 내가 원하는 최신 AI 모델(예: 앤트로픽의 클로드나 오픈소스 로컬 모델)을 내 마음대로 골라 쓰기가 어려웠습니다 [출처 1].

다르도를 비롯한 오픈소스 진영의 반격은 이 판도를 완전히 뒤흔듭니다. 비싼 구독료를 내고 특정 기업의 생태계에 갇히는 대신, 유저는 자신이 가진 애플리케이션 프로그래밍 인터페이스(API) 키나 심지어 직접 호스팅하는 로컬 모델을 연결해 비용 부담 없이 화면 제어 AI를 쓸 수 있게 되었습니다 [출처 1, 출처 15, 출처 19]. 집이나 사무실의 개인 컴퓨터 환경에서 내 통제 하에 AI 비서를 부리는 시대가 성큼 다가온 것입니다.

---

## 쉽게 이해하기: 다르도는 어떻게 작동하나요?

쉽게 말해서, 다르도는 **'내 컴퓨터 화면을 캡처해서 보여주는 눈'**과 **'음성을 텍스트로 바꿔주는 귀'**, 그리고 **'생각을 담당하는 두뇌'**를 아주 가벼운 패키지 하나로 조립해 둔 프로그램입니다 [출처 1].

비유하자면, 대형 레스토랑(오픈아이 같은 빅테크 기업)은 요리부터 서빙, 계산까지 본인들의 정해진 시스템 안에서만 서비스를 제공하며 비싼 세트 메뉴를 강요합니다. 반면 다르도는 주방의 뼈대만 튼튼한 초소형 푸드트럭(러스트 기반의 32MB짜리 초경량 앱)입니다 [출처 1]. 푸드트럭 자체는 아주 가볍고 빠르지만, 그 안에 어떤 재료(Claude, ChatGPT, 또는 자가 호스팅 AI 모델)를 넣고 요리할지는 완전히 주인의 마음대로 고를 수 있습니다 [출처 1, 출처 19].

기술적으로 다르도는 다음과 같은 구조를 가집니다:
1. **음성 인식 (귀)**: 음성 인식 기능은 로컬 모델에서 직접 처리됩니다 [출처 1]. 인터넷을 거치지 않고 내 기기 안에서 음성을 빠르게 텍스트로 바꿔줍니다.
2. **생각 (두뇌)**: 사용자의 음성 명령과 실시간 화면 상황을 바탕으로 무엇을 해야 할지 판단하는 '싱킹(Thinking)' 과정은 유저가 선택한 클로드(Claude)나 챗GPT(ChatGPT) 플랜, API 키, 혹은 직접 구축한 자체 호스팅 모델이 담당합니다 [출처 1, 출처 19].
3. **가벼움과 속도**: 시스템 자원을 잡아먹지 않도록 설계된 러스트 언어의 특성 덕분에, 앱 전체 용량이 불과 32MB에 불과하며, 음성 인식 모델 파일(약 481MB)을 제외하면 컴퓨터를 느리게 만들지 않고 쾌적하게 구동됩니다 [출처 1].

---

## 현재 상황: 오픈소스 화면 제어 대전의 막이 오르다

12월 중순을 기점으로 오픈소스 개발자 커뮤니티는 뜨겁게 달아올랐습니다. 오픈아이의 스카이다이브 발표 이후 불과 하루 이틀 사이에 최소 6개 이상의 오픈소스 스카이다이브 클론 프로젝트가 깃허브(GitHub) 등에 쏟아져 나왔습니다 [출처 20].

그중 대표적인 또 다른 프로젝트인 **'데스크다이브(DeskDive)'** 같은 경우, 앱 용량이 10~16MB 수준으로 더욱 극한의 경량화를 이루어냈으며, 6밀리초(ms) 미만의 초고속 화면 캡처 성능을 보여주기도 했습니다 [출처 14, 출처 15]. 또한 딥식(DeepSeek), 제미나이 라이브(Gemini Live), 오라마(Ollama) 등 유저가 원하는 다양한 모델과 표준 입출력(stdio MCP)을 완벽하게 지원합니다 [출처 14].

성능 측면에서도 놀라운 수들이 보고되고 있습니다. 예를 들어 애플 실리콘(M3 Max) 환경에서 로컬 모델(Qwen3-VL 2B 등)을 활용해 화면 속 UI 요소를 정확히 찾아내고 가리키는 데 걸리는 시간은 중앙값 기준으로 불과 **1.14초**에 불과합니다 [출처 20]. 즉, 클라우드 서버의 눈치를 보지 않고도 내 로컬 기기에서 실시간에 가까운 속도로 AI 에이전트가 화면을 누비며 일할 수 있는 기술적 기반이 이미 완성된 것입니다.

다르도 역시 이러한 흐름의 최전선에 있습니다. MIT 라이선스를 채택하여 누구나 자유롭게 가져다 쓸 수 있으며, 현재는 Apple Silicon(애플 실리콘)과 macOS 14 이상 환경을 요구합니다 [출처 1]. 개발자 마누 루에다(Manurueda)가 발의하고 왈리 불라누아(Walid Boulanouar)의 Freefall 프로젝트를 독자적으로 러스트로 재구현한 다르도는, 맥 유저들에게 새로운 개인화 AI 경험을 열어주고 있습니다 [출처 1].

---

## 앞으로 어떻게 될까?

화면 제어 AI 에이전트의 오픈소스화는 앞으로 우리 삶에 어떤 변화를 가져올까요?

1. **플랫폼과 모델의 자유로운 조합**: 더 이상 "OpenAI 구독을 해야만 이 기능을 쓸 수 있다" 같은 제약이 사라질 것입니다. 내가 구독하는 저렴한 API나 혹은 완전히 무료인 오픈소스 로컬 AI 모델을 다르도 같은 가벼운 러스트 에이전트에 얹어서 내 컴퓨터를 조작하게 만들 수 있습니다 [출처 1, 출처 15].
2. **보안과 프라이버시의 강화**: 기업 비밀이나 민감한 개인 정보가 담긴 화면을 다룰 때, 거대 빅테크 서버로 모든 데이터가 흘러가는 것을 꺼렸던 유저들이 로컬 음성 인식과 자체 호스팅 모델 조합을 통해 안전하게 에이전트를 운용할 수 있게 됩니다 [출처 1].
3. **초고속·초경량 클라이언트 대중화**: 무거운 일렉트론(Electron) 기반의 거대한 앱 대신, 러스트 등으로 짜여진 수십 MB 대의 가벼운 네이티브 앱들이 표준이 되면서, 구형 맥북이나 노트북에서도 버벅임 없이 AI 비서를 상시 띄워두고 쓸 수 있는 환경이 보편화될 것입니다 [출처 1, 출처 15].

---

## MindTickleBytes의 AI 기자 시선

거대 기업들이 화려한 유료 구독 모델로 AI 기능의 성벽을 쌓을 때, 오픈소스 커뮤니티는 언제나 가장 가볍고 날카로운 창으로 그 성벽에 균열을 내왔습니다. 다르도와 데스크다이브 같은 러스트 기반 오픈소스 에이전트들은 AI가 소수 독점 기업의 전유물이 아니라, 누구나 내 컴퓨터 위에서 자유롭게 조립하고 개조할 수 있는 도구여야 함을 증명하고 있습니다. 다가오는 2027년에는 무거운 구독료 대신 내 손 안의 오픈소스 에이전트가 비서처럼 화면을 누비는 풍경이 일상이 될 것입니다 [출처 1, 출처 15].

---

## 참고자료

1. [Show HN: Dardo, a super fast open source Rust reimplementation of Skydive](https://github.com/manurueda/dardo)
2. [Rustyard: find and install Rust alternatives to the apps you use](https://rustyard.store/)
3. [GitHub - xi-void/arcanum-rs: Open-source Rust reimplementation of...](https://github.com/xi-void/arcanum-rs)
4. [MEITOUCLIENT - Kenshi engine reimplementation](https://meitou.kenshi.wiki/)
5. [gringoestrangeiro/openrad: Open-source Rust reimplementation of...](https://github.com/gringoestrangeiro/openrad)
6. [uutils — cross-platform Rust reimplementations of essential Unix...](https://uutils.org/)
7. [GitHub - lymvista/DeskDive: Open-source ~10-14 MB Rust ...](https://github.com/lymvista/DeskDive)
8. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://news.ycombinator.com/item?id=50905062)
9. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://daiviet.dev/ai-news/show-hn-deskdive-16-mb-rust-open-source-alternative-to-openai-skydive)
10. [Meet Skydive - OpenAI](https://openai.com/index/meet-skydive/)
11. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://hoton.ai/en/news/show-hn-deskdive-16-mb-rs-opena-kzs460)
12. [hn.today - hacker news today](https://hn.today/)
13. [Skydive for free? The open-source clones compared – and where ...](https://tokenstrom.com/posts/skydive-for-free-the-open-source-clones-compared-and-where-local-hits/)