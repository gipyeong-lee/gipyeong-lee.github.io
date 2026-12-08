---
layout: post
title: "AI 코딩 비서와 손발 척척! 개발자를 위한 초가벼운 프로젝트 관리 도구 ‘프로스트바이트(Frostbyte)’"
description: "클로드 코드(Claude Code) 같은 AI 코딩 에이전트와 완벽하게 연동되는 가벼운 프로젝트 계획 도구 프로스트바이트(Frostbyte)의 등장 배경과 활용법을 알아봅니다."
summary: "복잡한 지라(Jira)나 리니어(Linear) 대신 AI 에이전트가 직접 읽고 수정할 수 있는 초경량 프로젝트 플래너 '프로스트바이트'가 개발자들 사이에서 주목받고 있습니다."
tags: [Frostbyte, ClaudeCode, AI개발, 프로젝트관리, 개발도구]
image: 2026-12-08-Show-HN-Frostbyte-A-lightweight-Linear-alternative-for-you-and-Claude-Code.jpg
image_alt: "화면 위에 AI 코딩 에이전트와 프로젝트 관리 도구가 유기적으로 연결되어 있는 모습을 형상화한 디지털 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI가 코드를 직접 짜주는 시대에 맞추어, 프로젝트 계획과 문서 관리 방식도 AI 중심의 초경량 형태로 진화하고 있습니다. 프로스트바이트는 이러한 변화의 최전선에 있는 흥미로운 시도입니다."
quiz:
  - question: "프로스트바이트(Frostbyte)가 다른 거대한 프로젝트 관리 도구와 차별화되는 핵심 연동 방식은 무엇인가요?"
    choices: ["블루투스 무선 연동", "MCP(Model Context Protocol)를 통한 AI 에이전트 직접 연동", "이메일 자동 발송 시스템"]
    answer: 1
    explanation: "프로스트바이트는 MCP를 통해 클로드 코드(Claude Code), 코덱스(Codex) 등의 AI 에이전트가 작업 내용을 직접 읽고 업데이트할 수 있도록 설계되었습니다."
  - question: "클로드 코드(Claude Code)는 주로 어떤 환경에서 작동하는 도구인가요?"
    choices: ["스마트폰 모바일 앱", "명령줄(Command-line) 인터페이스", "웹 브라우저 확장 프로그램"]
    answer: 1
    explanation: "클로드 코드는 깃허브, 깃랩 및 커맨드라인 도구와 함께 작동하여 이슈를 읽고 코드를 작성하는 명령줄 도구입니다."
  - question: "프로스트바이트의 개발자 토마스(Thomas)가 이 도구를 만들게 된 계기로 알맞은 것은 무엇인가요?"
    choices: ["기존 도구들이 너무 단순해서 더 복잡한 기능을 넣으려고", "트렐로, 노션, 리니어 등을 써봤지만 생각을 현실로 만드는 데 도움이 되지 않아 직접 문제를 해결하려고", "정부 지원금을 받기 위해 우연히 시작함"]
    answer: 1
    explanation: "개발자 토마스는 기존의 무겁고 복잡한 도구들이 자신의 생각을 구체적인 계획으로 옮기는 데 방해된다고 느껴, 지난 12개월 동안 직접 문제를 해결하기 위해 프로스트바이트를 만들었습니다."
  - question: "올라마(Ollama) v0.14.0 버전부터 지원하기 시작한 기능은 무엇인가요?"
    choices: ["안트로픽 메시지 API(Anthropic Messages API) 호환", "클라우드 게임 스트리밍", "자동 동영상 편집 기능"]
    answer: 0
    explanation: "올라마 v0.14.0 이후 버전은 안트로픽 메시지 API와 호환되어, 클로드 같은 도구를 로컬 오픈소스 모델과 함께 사용할 수 있게 되었습니다."
lang: ko
ref: 2026-12-08-Show-HN-Frostbyte-A-lightweight-Linear-alternative-for-you-and-Claude-Code
audio: 2026-12-08-Show-HN-Frostbyte-A-lightweight-Linear-alternative-for-you-and-Claude-Code.mp3
permalink: /2026/12/08/Show-HN-Frostbyte-A-lightweight-Linear-alternative-for-you-and-Claude-Code/
---

상상해보세요. 아침에 일어나 컴퓨터 앞에 앉아 AI 코딩 비서에게 "오늘 해야 할 로그인 기능 개발을 시작해줘"라고 가볍게 한마디 건냅니다. 그러자 AI는 따로 긴 설명을 듣지 않아도 현재 프로젝트의 전체 계획과 진행 상황을 스스로 파악하고, 곧바로 코드를 작성하기 시작합니다. 작업이 진행되는 동안 오늘의 할 일 목록과 개발 일정도 실시간으로 척척 업데이트됩니다. 영화 속 이야기 같지만, 지금 개발자들 사이에서 실제로 벌어지고 있는 일입니다. 

오늘 소개할 **프로스트바이트(Frostbyte)**는 바로 이러한 미래지향적 협업을 가장 가볍고 직관적인 방식으로 구현해 낸 신개념 프로젝트 계획 도구입니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)]. 복잡한 기능으로 가득 찬 기존의 거대한 업무 도구들에 지친 개발자들을 위해 어떤 혁신을 가져왔는지 자세히 살펴보겠습니다.

---

## 1. 이게 왜 중요한가요?

우리가 일상에서 쓰는 업무 관리 도구들—예를 들어 트렐로(Trello), 노션(Notion), 리니어(Linear) 등은 팀원들과 아이디어를 공유하고 일정을 조율하는 데 훌륭한 도구입니다. 하지만 내가 혼자서, 혹은 AI 코딩 에이전트와 단둘이 긴밀하게 협업하는 시대가 되면서 기존 도구들은 오히려 '너무 무겁고 복잡한 존재'가 되기 시작했습니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].

쉽게 비유하자면, 자전거를 타고 가볍게 동네 산책을 하려는데 온갖 장비를 갖춘 대형 화물 트럭을 운전해야 하는 것과 비슷합니다. AI가 코드를 직접 짜고 수정해 주는 시대에는 AI가 프로젝트의 맥락을 완벽히 이해해야 합니다. 인간이 일일이 작업 단계를 복사해서 AI에게 붙여넣거나, 복잡한 칸반 보드를 수동으로 옮길 필요가 없어야 진정한 생산성 향상이 일어납니다. 

프로스트바이트는 바로 이 지점을 파고듭니다. 개발자와 AI 에이전트가 군더더기 없이 오직 '실행'에만 집중할 수 있도록 판을 깔아주는 것입니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].

---

## 2. 쉽게 이해하기: 프로스트바이트와 AI의 만남

### MCP(Model Context Protocol)란 무엇일까요?
쉽게 말해서 **MCP(Model Context Protocol, AI가 내 컴퓨터나 외부 서비스의 데이터와 대화할 수 있게 해주는 표준 통로)**는 AI와 외부 도구 사이의 '공용 언어 번역기' 혹은 '전용 통로'입니다. 과거에는 AI가 내 프로젝트 계획서를 읽으려면 사람이 직접 텍스트를 복사해서 붙여넣어야 했습니다. 하지만 MCP가 등장하면서 AI는 마치 자율주행차가 도로의 표지판을 읽듯, 프로젝트 관리 도구나 로컬 파일의 내용을 직접 안전하게 읽고 쓸 수 있게 되었습니다.

### 프로스트바이트의 작동 방식
프로스트바이트는 바로 이 MCP를 적극 활용합니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)]. 
- **세션 시작 시:** 클로드 코드(Claude Code) 같은 AI 에이전트가 작업에 착수할 때, 프로스트바이트에 연결되어 현재 진행 중인 태스크(Task, 작업 단위), 현재 개발 중인 릴리스(Release, 배포 버전), 그리고 그동안 쌓인 의사결정 기록을 스스로 읽어들입니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].
- **작업 진행 중:** AI---
layout: post
title: "AI 코딩 비서와 손발 척척! 개발자를 위한 초가벼운 프로젝트 관리 도구 ‘프로스트바이트(Frostbyte)’"
description: "클로드 코드(Claude Code) 같은 AI 코딩 에이전트와 완벽하게 연동되는 가벼운 프로젝트 계획 도구 프로스트바이트(Frostbyte)의 등장 배경과 활용법을 알아봅니다."
summary: "복잡한 지라(Jira)나 리니어(Linear) 대신 AI 에이전트가 직접 읽고 수정할 수 있는 초경량 프로젝트 플래너 '프로스트바이트'가 개발자들 사이에서 주목받고 있습니다."
tags: [Frostbyte, ClaudeCode, AI개발, 프로젝트관리, 개발도구]
image: 2026-12-08-Show-HN-Frostbyte-A-lightweight-Linear-alternative-for-you-and-Claude-Code.jpg
image_alt: "화면 위에 AI 코딩 에이전트와 프로젝트 관리 도구가 유기적으로 연결되어 있는 모습을 형상화한 디지털 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI가 코드를 직접 짜주는 시대에 맞추어, 프로젝트 계획과 문서 관리 방식도 AI 중심의 초경량 형태로 진화하고 있습니다. 프로스트바이트는 이러한 변화의 최전선에 있는 흥미로운 시도입니다."
quiz:
  - question: "프로스트바이트(Frostbyte)가 다른 거대한 프로젝트 관리 도구와 차별화되는 핵심 연동 방식은 무엇인가요?"
    choices: ["블루투스 무선 연동", "MCP(Model Context Protocol)를 통한 AI 에이전트 직접 연동", "이메일 자동 발송 시스템"]
    answer: 1
    explanation: "프로스트바이트는 MCP를 통해 클로드 코드(Claude Code), 코덱스(Codex) 등의 AI 에이전트가 작업 내용을 직접 읽고 업데이트할 수 있도록 설계되었습니다."
  - question: "클로드 코드(Claude Code)는 주로 어떤 환경에서 작동하는 도구인가요?"
    choices: ["스마트폰 모바일 앱", "명령줄(Command-line) 인터페이스", "웹 브라우저 확장 프로그램"]
    answer: 1
    explanation: "클로드 코드는 깃허브, 깃랩 및 커맨드라인 도구와 함께 작동하여 이슈를 읽고 코드를 작성하는 명령줄 도구입니다."
  - question: "프로스트바이트의 개발자 토마스(Thomas)가 이 도구를 만들게 된 계기로 알맞은 것은 무엇인가요?"
    choices: ["기존 도구들이 너무 단순해서 더 복잡한 기능을 넣으려고", "트렐로, 노션, 리니어 등을 써봤지만 생각을 현실로 만드는 데 도움이 되지 않아 직접 문제를 해결하려고", "정부 지원금을 받기 위해 우연히 시작함"]
    answer: 1
    explanation: "개발자 토마스는 기존의 무겁고 복잡한 도구들이 자신의 생각을 구체적인 계획으로 옮기는 데 방해된다고 느껴, 지난 12개월 동안 직접 문제를 해결하기 위해 프로스트바이트를 만들었습니다."
  - question: "올라마(Ollama) v0.14.0 버전부터 지원하기 시작한 기능은 무엇인가요?"
    choices: ["안트로픽 메시지 API(Anthropic Messages API) 호환", "클라우드 게임 스트리밍", "자동 동영상 편집 기능"]
    answer: 0
    explanation: "올라마 v0.14.0 이후 버전은 안트로픽 메시지 API와 호환되어, 클로드 같은 도구를 로컬 오픈소스 모델과 함께 사용할 수 있게 되었습니다."
lang: ko
ref: 2026-12-08-Show-HN-Frostbyte-A-lightweight-Linear-alternative-for-you-and-Claude-Code
---

상상해보세요. 아침에 일어나 컴퓨터 앞에 앉아 AI 코딩 비서에게 "오늘 해야 할 로그인 기능 개발을 시작해줘"라고 가볍게 한마디 건냅니다. 그러자 AI는 따로 긴 설명을 듣지 않아도 현재 프로젝트의 전체 계획과 진행 상황을 스스로 파악하고, 곧바로 코드를 작성하기 시작합니다. 작업이 진행되는 동안 오늘의 할 일 목록과 개발 일정도 실시간으로 척척 업데이트됩니다. 영화 속 이야기 같지만, 지금 개발자들 사이에서 실제로 벌어지고 있는 일입니다.

오늘 소개할 **프로스트바이트(Frostbyte)**는 바로 이러한 미래지향적 협업을 가장 가볍고 직관적인 방식으로 구현해 낸 신개념 프로젝트 계획 도구입니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)]. 복잡한 기능으로 가득 찬 기존의 거대한 업무 도구들에 지친 개발자들을 위해 어떤 혁신을 가져왔는지 자세히 살펴보겠습니다.

---

## 1. 이게 왜 중요한가요?

우리가 일상에서 쓰는 업무 관리 도구들—예를 들어 트렐로(Trello), 노션(Notion), 리니어(Linear) 등은 팀원들과 아이디어를 공유하고 일정을 조율하는 데 훌륭한 도구입니다. 하지만 내가 혼자서, 혹은 AI 코딩 에이전트와 단둘이 긴밀하게 협업하는 시대가 되면서 기존 도구들은 오히려 '너무 무겁고 복잡한 존재'가 되기 시작했습니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].

비유하면, 자전거를 타고 가볍게 동네 산책을 하려는데 온갖 장비를 갖춘 대형 화물 트럭을 운전해야 하는 것과 비슷합니다. AI가 코드를 직접 짜고 수정해 주는 시대에는 AI가 프로젝트의 맥락을 완벽히 이해해야 합니다. 인간이 일일이 작업 단계를 복사해서 AI에게 붙여넣거나, 복잡한 칸반 보드를 수동으로 옮길 필요가 없어야 진정한 생산성 향상이 일어납니다.

프로스트바이트는 바로 이 지점을 파고듭니다. 개발자와 AI 에이전트가 군더더기 없이 오직 '실행'에만 집중할 수 있도록 판을 깔아주는 것입니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].

---

## 2. 쉽게 이해하기: 프로스트바이트와 AI의 만남

### MCP(Model Context Protocol)란 무엇일까요?
쉽게 말해서 **MCP(Model Context Protocol, AI가 내 컴퓨터나 외부 서비스의 데이터와 대화할 수 있게 해주는 표준 통로)**는 AI와 외부 도구 사이의 '공용 언어 번역기' 혹은 '전용 통로'입니다. 과거에는 AI가 내 프로젝트 계획서를 읽으려면 사람이 직접 텍스트를 복사해서 붙여넣어야 했습니다. 하지만 MCP가 등장하면서 AI는 마치 자율주행차가 도로의 표지판을 읽듯, 프로젝트 관리 도구나 로컬 파일의 내용을 직접 안전하게 읽고 쓸 수 있게 되었습니다.

### 프로스트바이트의 작동 방식
프로스트바이트는 바로 이 MCP를 적극 활용합니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].
- **세션 시작 시:** 클로드 코드(Claude Code) 같은 AI 에이전트가 작업에 착수할 때, 프로스트바이트에 연결되어 현재 진행 중인 태스크(Task, 작업 단위), 현재 개발 중인 릴리스(Release, 배포 버전), 그리고 그동안 쌓인 의사결정 기록을 스스로 읽어들입니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].
- **작업 진행 중:** AI가 코드를 작성하고 테스트를 통과하면, 작업이 어떻게 진행되고 있는지 스스로 판단하여 프로젝트 보드의 상태를 업데이트합니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].

이를 비유하면, 프로스트바이트는 **'개발자와 AI 코딩 비서가 함께 공유하는 투명한 화이트보드'**와 같습니다. 사람이 일일이 지우고 쓸 필요 없이, 비서(AI)가 일하면서 보드의 포스트잇을 알아서 착착 붙이고 떼어내는 셈입니다.

---

## 3. 현재 상황: 어떻게 만들어졌고 어디까지 와 있나?

프로스트바이트는 호주에서 시작된 B2B 생산성 스타트업으로, 2025년에 설립되어 탄탄한 행보를 이어가고 있습니다 [[Frostbyte - Verified revenue | TrustMRR](https://trustmrr.com/startup/frostbyte)]. 이 도구를 만든 창업자 토마스(Thomas)는 불과 22세의 청년이지만, 13세 때부터 앱을 만들고 기획해 온 베테랑 개발자입니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].

그는 지난 12개월 동안 트렐로, 노션, 리니어 등 수많은 도구를 써보았지만 머릿속의 생각을 실제 제품으로 빠르게 옮기는 데 한계를 느꼈습니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)]. 처음에는 레포지토리(Repository, 소스 코드 저장소) 안에 로컬 마크다운 파일(Markdown file, 일반 텍스트 기반의 문서 파일)로 계획을 관리해보기도 했으나, 코드가 늘어날수록 피드백과 계획을 엮어 관리하기가 너무 복잡해졌습니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)]. 결국 자신이 직접 쓰기 위해 만든 것이 바로 프로스트바이트입니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].

현재 프로스트바이트는 다음과 같은 강력한 특징을 가집니다:
- **간결함 추구:** 기존 대형 도구들이 제공하는 수많은 복잡한 기능 중 개발에 꼭 필요한 핵심 기능(아이디어를 상세 계획으로 빠르게 구체화하기, 릴리스 단위로 체계적인 작업 계획 세우기)에만 집중합니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].
- **다양한 AI 에이전트 지원:** 클로드 코드(Claude Code), 코덱스(Codex), 커서(Cursor) 등 다양한 AI 에이전트용 플러그인을 제공하여 어떤 개발 환경에서도 매끄럽게 녹아듭니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].
- **오픈 에코시스템:** 리니어 같은 기존 전통 강자들도 최근 유료 티어에서 MCP 지원을 추가하기 시작했지만, 프로스트바이트는 처음부터 AI 에이전트 중심의 초경량 구조로 설계되어 설정 없이 곧바로 연동됩니다 [[Frostbyte vs Linear for small dev teams](https://getfrostbyte.dev/articles/frostbyte-vs-linear)].

참고로 함께 언급되는 **클로드 코드(Claude Code)**는 앤트로픽(Anthropic)이 선보인 강력한 명령줄(Command-line) 기반의 AI 코딩 에이전트입니다 [[Claude Code by Anthropic | AI coding agent and assistant](https://claude.com/product/claude-code), [Claude 3.7 Sonnet and Claude Code \ Anthropic](https://www.anthropic.com/news/claude-3-7-sonnet)]. 깃허브나 깃랩과 연동되어 혼자서 이슈를 읽고, 코드를 작성하고, 테스트를 실행하고, 풀 리퀘스트(Pull Request, 코드 수정 검토 요청)까지 열어주는 다재다능한 비서입니다 [[Claude Code by Anthropic | AI coding agent and assistant](https://claude.com/product/claude-code)].

심지어 최근에는 올라마(Ollama) v0.14.0 이상 버전이 안트로픽 메시지 API와 호환되도록 업데이트되면서, 클로드 코드 같은 도구를 꼭 클라우드가 아니라 내 컴퓨터(로컬)의 오픈소스 모델과 연결해 쓸 수 있는 길도 열렸습니다 [[Claude Code with Anthropic API compatibility · Ollama Blog](https://ollama.com/blog/claude)].

---

## 4. 앞으로 어떻게 될까?

우리가 사용하는 도구의 진화 방향은 명확합니다. 인간이 도구의 버튼을 누르고 데이터를 입력하는 시대에서, **AI가 스스로 판단하고 도구를 조작하며 인간은 방향성만 잡아주는 시대**로 빠르게 넘어가고 있습니다.

프로스트바이트 같은 초경량 도구의 등장은 대형 소프트웨어가 장악하고 있던 프로젝트 관리 시장에 신선한 충격을 주고 있습니다. 앞으로 다가올 변화를 몇 가지로 예상해 볼 수 있습니다:

1. **사람보다 AI를 위한 UI의 등장:** 앞으로의 소프트웨어는 인간의 눈에 화려한 것보다, **AI가 코드를 읽고 쓸 때 얼마나 오류가 없고 명확한가**가 더 중요해질 것입니다. 프로스트바이트가 철저하게 복잡함을 걷어낸 이유도 여기에 있습니다 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)].
2. **로컬 AI와 에이전트의 결합 가속화:** 올라마 연동 사례처럼 [[Claude Code with Anthropic API compatibility · Ollama Blog](https://ollama.com/blog/claude)], 개발자들은 보안 걱정 없이 내 컴퓨터 안에서 AI 에이전트와 프로젝트 플래너를 완벽하게 오프라인으로 결합해 쓰는 시대를 맞이할 것입니다.
3. **1인 개발자의 초고속 프로덕션 시대:** 22세의 창업자가 12개월 만에 자신만의 문제를 해결하기 위해 프로스트바이트를 만들었듯 [[Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn), [Frostbyte - Verified revenue | TrustMRR](https://trustmrr.com/startup/frostbyte)], 이제 아이디어만 있으면 소수의 개발자가 AI와 손을 잡고 거대 기업 부럽지 않은 서비스를 뚝딱 만들어내는 세상이 일상이 될 것입니다.

---

## AI의 시선

MindTickleBytes의 AI 기자 시선으로 바라본 프로스트바이트의 등장은 매우 상징적입니다. 기술이 발전할수록 우리는 더 복잡한 도구를 원할 것 같지만, 역설적으로 AI라는 강력한 동반자가 생기면서 도구는 점점 더 단순하고 본질에만 집중하는 형태로 회귀하고 있습니다. 인간의 머릿속 생각을 가장 투명하게 AI에게 전달하고, AI가 그 결과를 다시 실시간으로 시각화해 주는 가벼운 다리 역할. 프로스트바이트가 보여준 이 방향성은 앞으로 모든 생산성 도구가 나아갈 나침반이 될 것입니다.

---

## 참고자료

1. [Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn)
2. [Claude Code by Anthropic | AI coding agent and assistant](https://claude.com/product/claude-code)
3. [Claude 3.7 Sonnet and Claude Code \ Anthropic](https://www.anthropic.com/news/claude-3-7-sonnet)
4. [Frostbyte vs Linear for small dev teams](https://getfrostbyte.dev/articles/frostbyte-vs-linear)
5. [GitHub - anthropics/claude-code: Claude Code is an agentic coding...](https://github.com/anthropics/claude-code)
6. [Frostbyte - Verified revenue | TrustMRR](https://trustmrr.com/startup/frostbyte)
7. [Claude Code with Anthropic API compatibility · Ollama Blog](https://ollama.com/blog/claude)