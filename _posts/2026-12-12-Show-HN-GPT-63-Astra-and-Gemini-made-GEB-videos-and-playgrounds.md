---
layout: post
title: "AI가 눈과 귀를 뜨고 24시간 일한다: 오픈AI 'GPT-6.3 아스트라(Astra)'의 모든 것"
description: "오픈AI의 새로운 플래그십 모델 GPT-6.3 아스트라(Astra)가 네이티브 오디오·비디오 이해와 24시간 지속 모드를 탑재하고 출시되었습니다. 성능과 비용, 경쟁 모델과의 비교를 알기 쉽게 정리합니다."
summary: "오픈AI가 복잡한 코딩과 시각 디자인에 특화된 플래그십 AI 모델 'GPT-6.3 아스트라(Astra)'를 공개했습니다. 소리와 영상을 직접 이해하고 24시간 동안 독자적으로 일할 수 있는 기능이 특징입니다."
tags: [GPT-6.3, OpenAI, Gemini, 인공지능, 테크뉴스]
image: 2026-12-12-Show-HN-GPT-63-Astra-and-Gemini-made-GEB-videos-and-playgrounds.jpg
image_alt: "최첨단 AI 모델의 멀티모달 오디오 및 비디오 처리 능력을 상징하는 다채로운 디지털 파형과 인터페이스 화면"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "GPT-6.3 아스트라는 단순한 챗봇을 넘어 보고 듣고 스스로 일하는 '에이전트' 시대로의 전환점을 확실히 찍었습니다. 다만 비용과 경쟁 모델 간의 치열한 가성비 싸움 속에서 지속 가능한 성장이 과제가 될 것입니다."
quiz:
  - question: "GPT-6.3 아스트라(Astra)가 이전 버전과 비교해 새롭게 도입하거나 강화한 핵심 기능이 아닌 것은?"
    choices: ["네이티브 오디오 및 비디오 이해", "24시간 지속(Persistent) 모드", "울트라패스트(Ultrafast) 모드 유지"]
    answer: 2
    explanation: "GPT-6.3 아스트라는 이전 버전의 울트라패스트(Ultrafast) 모드를 포기하는 대신 네이티브 오디오·비디오 이해와 24시간 지속 모드를 도입했습니다."
  - question: "Coding Agent Index에서 코덱(Codex)과 결합한 GPT-6.3 아스트라(max)의 순위는 몇 위인가요?"
    choices: ["3위", "5위", "7위"]
    answer: 1
    explanation: "코덱과 결합한 GPT-6.3 아스트라(max)는 Coding Agent Index에서 기존 7위에서 5위로 상승했습니다."
  - question: "Vals Index 분석 결과, 제미니(Gemini)를 이용한 작업 비용은 아스트라 비용의 대략 몇 % 수준인가요?"
    choices: ["약 23%", "약 46%", "약 88%"]
    answer: 1
    explanation: "Vals Index에 따르면 제미니를 이용한 작업 비용은 아스트라의 약 46% 수준이며, 결과 차이는 1.9%포인트에 불과합니다."
lang: ko
ref: 2026-12-12-Show-HN-GPT-63-Astra-and-Gemini-made-GEB-videos-and-playgrounds
audio: 2026-12-12-Show-HN-GPT-63-Astra-and-Gemini-made-GEB-videos-and-playgrounds.mp3
permalink: /2026/12/12/Show-HN-GPT-63-Astra-and-Gemini-made-GEB-videos-and-playgrounds/
---

상상해보세요. 어느 날 아침, 당신이 긴 영상 자료와 회의 녹음 파일을 AI에게 건네며 "이 내용을 분석해서 완벽한 시각 디자인 시안과 코드를 완성해 줘"라고 부탁합니다. 그리고 컴퓨터 화면을 닫고 퇴근을 합니다. 다음 날 아침 출근해보니, AI가 중간에 멈추지 않고 24시간 동안 혼자서 고민하고 수정하며 전문가 수준의 결과물을 완성해 놓았습니다. 

이것은 더 이상 먼 미래의 공상과학 영화 속 이야기가 아닙니다. 오픈AI(OpenAI, 인공지능 연구 및 개발 기업)가 새롭게 선보인 플래그십(Flagship, 최고급형) AI 모델 **GPT-6.3 아스트라(GPT-6.3 Astra, 복잡한 코딩과 시각 디자인, 전문 업무를 수행하도록 설계된 최신 인공지능 모델)**가 열어젖힌 현실입니다 [출처 3, 출처 15]. 불과 한 달 전 다소 아쉬운 평가를 받았던 이전 버전을 뒤로하고, 오픈AI가 칼을 갈고 내놓은 이 새로운 모델이 우리 일상과 일하는 방식을 어떻게 바꾸어 놓을지 차근차근 살펴보겠습니다 [출처 15].

---

## 1. 이게 왜 중요한가요? (Why It Matters)

대다수의 사람들에게 인공지능은 여전히 '텍스트로 질문을 던지면 글을 써주는 똑똑한 비서' 정도로 인식되어 있습니다. 하지만 우리가 살아가는 세상은 글자로만 이루어져 있지 않습니다. 우리가 보는 유튜브 영상, 주고받는 대화의 억양, 눈으로 확인하는 화려한 그래픽 디자인까지, 세상의 정보는 멀티모달(Multimodal, 텍스트·음성·이미지·영상 등 다양한 형태의 정보를 동시에 이해하는 능력) 데이터로 가득 차 있습니다.

GPT-6.3 아스트라의 등장이 중요한 이유는, 이 모델이 단순히 글자 몇 자를 읽는 것을 넘어 **소리와 영상을 직접 '듣고 보며' 이해하기 때문**입니다 [출처 4, 출처 5]. 게다가 인간의 지속적인 개입 없이도 최대 24시간 동안 혼자서 문제를 해결할 수 있는 능력을 갖추었습니다 [출처 4, 출처 8]. 이는 직장인, 개발자, 크리에이터들이 반복적이고 소모적인 작업에서 벗어나 더 창의적인 일에 집중할 수 있는 환경이 성숙해졌음을 의미합니다.

---

## 2. 쉽게 이해하기: 아스트라의 놀라운 변신 (The Explainer)

### 1. 번역기를 거치지 않는 '네이티브 오디오·비디오'
기존의 AI가 동영상을 이해하는 방식은 다소 원시적이었습니다. 동영상을 수십 장의 정지 화면(이미지)으로 쪼개고, 음성은 별도의 텍스트 파일(자막)로 변환한 뒤에야 그것을 읽고 분석했습니다 [출처 5, 출처 6]. 마치 외국 영화를 볼 때 화면을 일시정지하고 자막을 한 줄씩 읽어나가는 것과 비슷했습니다.

하지만 GPT-6.3 아스트라는 소리와 영상을 **네이티브(Native, 데이터 변환 과정 없이 본래의 형태 그대로 직접 처리하는 방식)**로 이해합니다 [출처 5]. 

이렇게 비유해 볼 수 있습니다.
> **이렇게 비유하면:** 영화를 볼 때 자막을 읽는 것이 아니라 화면 속 주인공의 목소리 톤, 숨소리, 배경 음악의 분위기, 그리고 영상 속 움직임을 원본 그대로 통째로 받아들이고 공감하는 것과 같습니다 [출처 5, 출처 6]. 

이 덕분에 복잡한 오디오·비디오 데이터 처리 속도가 비약적으로 빨라졌고 정보 손실도 줄어들었습니다.

### 2. 멈추지 않는 성실한 인턴: 24시간 지속 모드 (Persistent Mode)
인공지능과 대화를 나누다 보면 중간에 연결이 끊기거나, 복잡하고 긴 작업을 시킬 때 "제 능력을 벗어났습니다"라며 멈춰버리는 답답한 상황을 겪어보셨을 겁니다. 

GPT-6.3 아스트라에 도입된 **24시간 지속 모드(24-hour Persistent mode, 사용자의 개입 없이 독립적으로 장시간 동안 작업을 지속하는 실행 모드)**는 마치 밤새도록 프로젝트를 완수하기 위해 홀로 연구실을 지키는 성실한 연구원과 같습니다 [출처 4, 출처 8, 출처 14]. 대규모 코딩 프로젝트 수정, 방대한 데이터 분석, 복잡한 시각 디자인 검증 등 시간이 오래 걸리는 고난도 작업을 사용자의 감독 없이도 하루 종일 스스로 판단하고 실행해 냅니다 [출처 4, 출처 8].

또한 **컨텍스트 윈도우(Context Window, AI가 한 번에 기억하고 처리할 수 있는 정보의 총량)**는 105만 토큰(Token, AI가 문장을 읽고 처리하는 최소한의 텍스트 조각 단위)에 달해, 방대한 분량의 문서나 장시간의 영상 데이터를 한 번에 품을 수 있습니다 [출처 11, 출처 12].

---

## 3. 현재 상황: 어디서 쓸 수 있고, 성능은 어떨까? (Where We Stand)

이번에 출시된 GPT-6.3 아스트라는 챗지피티(ChatGPT), 코덱(Codex, 프로그래밍과 소프트웨어 개발을 돕는 인공지능 도구), 그리고 개발자용 응용 프로그램 인터페이스(API, 소프트웨어 간 통신을 돕는 규칙 세트)를 통해 플러스(Plus), 프로(Pro), 비즈니스(Business), 에듀(Edu), 엔터프라이즈(Enterprise) 구독자들에게 빠르게 보급되고 있습니다 [출처 7, 출처 14]. 특히 오픈AI는 이전 모델 대비 **사용량 한도를 3배나 늘려** 사용자들이 더 넉넉하게 모델---
layout: post
title: "AI가 눈과 귀로 세상을 직접 보고 24시간 일한다고요? GPT-6.3 Astra의 모든 것"
description: "OpenAI가 새롭게 공개한 플래그십 AI 모델 GPT-6.3 Astra의 네이티브 오디오·비디오 이해 능력과 24시간 지속 모드, 그리고 경쟁사 모델과의 비교를 알기 쉽게 정리합니다."
summary: "OpenAI가 복잡한 코딩, 시각 디자인, 전문 업무를 위해 고안된 새로운 플래그십 모델 GPT-6.3 Astra를 발표했습니다. 네이티브 오디오·비디오 처리와 24시간 지속 모드가 핵심입니다."
tags: [OpenAI, GPT-6.3 Astra, 인공지능, 챗GPT, 기술동향]
image: 2026-12-12-Show-HN-GPT-63-Astra-and-Gemini-made-GEB-videos-and-playgrounds.jpg
image_alt: "최신 AI 모델의 발전과 멀티모달 기능을 상징하는 현대적인 디지털 그래픽 인터페이스 화면."
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "GPT-6.3 Astra는 단순한 텍스트 처리기를 넘어 인간의 감각을 직접 이해하고 장시간 독자적으로 협업하는 동반자로 진화하고 있습니다. 기술의 발전 속도가 실무 현장의 페이스를 빠르게 따라잡는 모습입니다."
quiz:
  - question: "GPT-6.3 Astra가 새롭게 지원하는 대표적인 멀티모달 처리 방식은 무엇인가요?"
    choices: ["정지 이미지와 텍스트 대본 변환", "네이티브 오디오 및 비디오 직접 이해", "홀로그램 3차원 투사 출력"]
    answer: 1
    explanation: "GPT-6.3 Astra는 기존처럼 정지 이미지나 텍스트 대본으로 우회해 해석하지 않고, 음성과 영상을 직접 네이티브로 처리합니다."
  - question: "GPT-6.3 Astra에 도입된 장시간 독립 작업 지원 기능의 이름은 무엇인가요?"
    choices: ["24시간 지속 모드 (24-hour Persistent mode)", "수면 학습 모드 (Sleep Mode)", "무한 세션 모드 (Infinite Session)"]
    answer: 0
    explanation: "GPT-6.3 Astra는 24시간 동안 독립적인 워크플로우를 수행할 수 있는 '24-hour Persistent mode'를 도입했습니다."
  - question: "GPT-6.3 Astra의 가격 및 컨텍스트 윈도우(토큰 처리 용량)에 대한 설명으로 옳은 것은?"
    choices: ["이전 모델보다 가격이 2배 비싸졌다", "GPT-6.2 Astra와 동일하게 105만 토큰 컨텍스트 창과 $8/$40 가격을 유지한다", "컨텍스트 윈도우가 500만 토큰으로 확장되었다"]
    answer: 1
    explanation: "GPT-6.3 Astra는 GPT-6.2 Astra의 가격 구조($8 입력 / $40 출력)와 105만 토큰 컨텍스트 윈도우를 그대로 유지하면서 Ultrafast 옵션을 제외했습니다."
lang: ko
ref: 2026-12-12-Show-HN-GPT-63-Astra-and-Gemini-made-GEB-videos-and-playgrounds
---

상상해보세요. 아침에 출근해 컴퓨터를 켜니, 어젯밤 퇴근 시간부터 AI가 자율적으로 프로젝트의 방대한 비디오 자료와 오디오 회의 녹음을 직접 확인하며 필요한 코드를 수정하고 디자인 시안을 완성해 두었습니다. 마치 피곤함을 모르는 동료가 밤새워 일한 것처럼 말이죠. 최근 오픈에이아이(OpenAI, 인공지능 연구 및 개발 기업)가 발표한 새로운 플래그십(Flagship, 최고급형) 모델 **'GPT-6.3 Astra'**가 바로 이러한 미래를 성큼 우리 앞으로 당겨왔습니다 [출처 3, 출처 4].

직전 모델 출시 이후 약 한 달 만에 등장한 이번 신제품은 단순한 성능 개선을 넘어, AI가 세상을 보고 듣고 일하는 방식을 근본적으로 뒤바꾸고 있습니다 [출처 15]. 도대체 어떤 기능이 추가되었고, 우리의 일상과 일하는 방식을 어떻게 바꾸어 놓을지 하나씩 살펴보겠습니다.

---

## 1. 이게 왜 중요한가요? (Why It Matters)

우리가 평소 사용하는 AI는 대부분 글자(텍스트)를 읽고 답하는 데 익숙해져 있었습니다. 유튜브 영상을 보게 하거나 목소리를 들려주려면, 먼저 영상을 캡처해서 사진으로 쪼개거나 음성을 글자로 변환(텍스트 트랜스크립트)하는 복잡한 번역 과정을 거쳐야 했습니다 [출처 5, 출처 6]. 이 과정에서 미묘한 억양, 화면의 역동적인 움직임, 음성의 감정 같은 소중한 정보들이 중간에 손실되곤 했습니다.

하지만 **GPT-6.3 Astra**는 이 과정을 통째로 건너뜁니다. 마치 사람이 눈으로 직접 화면을 보고 귀로 소리를 듣듯, AI가 오디오와 비디오를 **네이티브(Native, 본래부터 내장된 방식으로 중간 번역 없이 직접 처리하는 기술)**로 이해합니다 [출처 4, 출처 5, 출처 6]. 여기에 24시간 동안 사람의 개입 없이 혼자서 긴 작업을 수행할 수 있는 지속 모드(Persistent mode)까지 더해졌습니다 [출처 4, 출처 8, 출처 14]. 

이러한 변화는 영상 제작, 복잡한 소프트웨어 개발, 전문가 수준의 비주얼 디자인 업무를 하는 이들에게 혁신적인 작업 효율을 가져다줍니다. 실제로 커뮤니티에서는 GPT-6.3 Astra와 구글(Google)의 모델들이 협력하여 동영상(GEB videos)과 플레이그라운드(Playgrounds)를 만들어내는 시연이 화제를 모으기도 했습니다 [출처 1].

---

## 2. 쉽게 이해하기: 오디오·비디오를 직접 소화하는 AI (The Explainer)

쉽게 말해서, 기존의 AI가 '책을 읽고 글로만 대화하는 번역가'였다면, 새로운 Astra는 '현장에 직접 참여해 눈으로 보고 귀로 들으며 상황을 판단하는 전문가'로 진화한 것입니다.

이렇게 비유해 볼 수 있습니다. 
> **이렇게 비유하면:** 아주 복잡한 요리 경연대회 영상을 AI에게 보여준다고 상상해 보세요. 옛날 방식의 AI는 조리 과정을 글로 적은 대본만 읽고 맛과 과정을 상상해야 했습니다. 소금의 양이나 불의 세기에서 오는 미세한 차이를 알기 어려웠죠. 반면, 네이티브 오디오·비디오 이해 능력을 갖춘 **GPT-6.3 Astra(복잡한 코딩·디자인·전문 작업을 수행하는 OpenAI의 최신 플래그십 AI 모델)**는 셰프가 도구를 움직이는 손동작, 도마 위로 울려 퍼지는 칼질 소리, 찌개가 끓는 주파수까지 눈과 귀로 직접 보고 듣고 완벽하게 이해하는 셈입니다 [출처 3, 출처 4, 출처 5, 출처 6].

또한 **컨텍스트 윈도우(Context Window, AI가 한 번에 기억하고 처리할 수 있는 정보의 총량)**는 105만 토큰(Token, AI가 문장을 읽고 처리하는 최소한의 텍스트 조각 단위)에 달해, 방대한 분량의 문서나 장시간의 영상 데이터를 한 번에 품을 수 있습니다 [출처 11, 출처 12]. 가격은 이전 버전인 GPT-6.2 Astra와 동일하게 입력 100만 토큰당 8달러, 출력 100만 토큰당 40달러를 유지하여 대규모 작업을 처리할 때의 경제성도 챙겼습니다 [출처 11, 출처 12]. 다만 기존의 'Ultrafast' 옵션은 과감히 제외되었습니다 [출처 11].

---

## 3. 현재 상황: 어디서 쓸 수 있고, 성능은 어떨까? (Where We Stand)

현재 **GPT-6.3 Astra**는 챗지피티(ChatGPT), 코덱스(Codex), 그리고 개발자용 API를 통해 플러스(Plus), 프로(Pro), 비즈니스(Business), 에듀(Edu), 엔터프라이즈(Enterprise) 구독자들에게 빠르게 보급되고 있습니다 [출처 7, 출처 14]. 특히 OpenAI는 이전 세대 모델에 비해 사용량 한도를 **3배(3x higher usage limits)**나 대폭 늘려, 사용자들이 제한 걱정 없이 무겁고 복잡한 작업을 마음껏 테스트해 볼 수 있도록 배려했습니다 [출처 7, 출처 14].

성능 측면에서도 괄목할 만한 성장을 이뤘습니다. 주요 코딩 에이전트 평가 지표인 'Coding Agent Index'에서, 코덱스와 결합된 GPT-6.3 Astra(최고 사양 기준)는 기존 7위에서 **5위로 껑충 뛰어오르며** 실력을 입증했습니다 [출처 9]. 참고로 경쟁 구도 속에서 구글의 앤티그래비티 CLI(Antigravity CLI)와 결합된 제미니 4 네온(Gemini 4 Neon)이나 클로드 코드(Claude Code) 등과 함께 최고 수준의 개발 에이전트 시장에서 치열한 선두 다툼을 벌이고 있습니다 [출처 9]. 

비용 효율성 측면에서도 비교가 이루어지고 있습니다. 예를 들어 Vals Index 등의 벤치마크 평가에서는 구글 제미니가 Astra 비용의 약 46% 수준으로 작업을 처리하는 등 경제적인 대안도 존재하지만 [출처 10], 복잡하고 까다로운 최고 난도의 전문 작업과 코딩 영역에서는 Astra가 독보적인 신뢰도를 보여주고 있습니다 [출처 3].

---

## 4. 앞으로 어떻게 될까? (What's Next)

오픈에이아이가 한 달 만에 이처럼 파격적인 업그레이드를 선보인 배경에는, 이전 모델인 GPT-6.2 Astra가 받았던 다소 미온적인 평가(lackluster reception)를 정면 돌파하려는 의지가 담겨 있습니다 [출처 15]. 

앞으로는 단순히 질문에 즉답하는 AI를 넘어, **24시간 지속 모드(Persistent mode)**를 활용해 사용자가 잠든 사이에도 수 시간 동안 복잡한 데이터 분석, 대규모 코드 리팩토링, 멀티미디어 편집 작업을 혼자서 완벽하게 완수해내는 자율형 에이전트(Autonomous Agent)가 표준이 될 전망입니다 [출처 4, 출처 8, 출처 14]. 사용자는 아침에 일어나 AI가 밤새 수행한 작업의 결과물을 검토하고 승인만 하면 되는 시가 다가오고 있습니다.

---

## MindTickleBytes의 AI 기자 시선

이번 GPT-6.3 Astra의 등장은 AI가 '듣는 귀'와 '보는 눈'을 완전히 장착하고, 사람의 지속적인 감시 없이도 스스로 시간을 두고 일할 수 있는 자립심을 갖추기 시작했음을 보여줍니다. 기술의 발전 속도가 무서울 만큼 빠르지만, 결국 중요한 것은 이 강력한 24시간 자율 도구를 우리가 어떤 목적을 위해 지혜롭게 쓰느냐가 될 것입니다.

---

## 참고자료

1. [Show HN: GPT-6.3 Astra and Gemini made GEB videos and playgrounds](https://www.signalandnoise.email/projects/geb-astra/)
2. [Huge AI News:GPT-6.3AstraIs Here, Nano Banana 3,GeminiMinis...](https://www.youtube.com/watch?v=PxsFI_KjvTk)
3. [Introducing GPT‑6.3 Astra | OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)
4. [OpenAI GPT-6.3 Astra can hear and see, then work alone for 24 hours](https://interestingengineering.com/ai-robotics/openai-gpt-6-3-astra-native-audio-video)
5. [OpenAI says GPT-6.3 Astra now natively understands video and audio](https://www.theverge.com/ai-artificial-intelligence/1054987/openai-gpt-6-3-astra)
6. [OpenAI выпустила GPT-6.3 Astra: она дешевле Gemini и Claude...](https://kod.ru/openai-gpt-6-3-astra)
7. [Вышла GPT-6.3 Astra: ИИ научился напрямую работать с видео...](https://wtftime.ru/tech/171691/vyshla-gpt-63-astra-ii-nauchilsja-naprjamuju-rabotat-s-video-i-zvukom/)
8. [GPT-6.3 Astra Benchmarks, Pricing & Context Window](https://llm-stats.com/models/gpt-6-3-astra)
9. [OpenAI's GPT-6.3 Astra is 1 point behind Claude... | Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
10. [Вышел GPT-6.3 Astra. Сравниваем их с Claude и Gemini по... / Хабр](https://habr.com/ru/articles/1119110/)
11. [GPT-6.3 Astra против GPT-6.2 Astra: Ultrafast отсутствует](https://www.orcarouter.ai/ru/blog/gpt-6-3-astra-vs-gpt-6-2-astra)
12. [GPT-6.3 Astra API · Experiential](https://platform.experientiallabs.ai/models/gpt-6-3-astra)
13. [OpenAI выпустила GPT-6.3 Astra: сравнение с Claude Fable...](https://www.comss.ru/page.php?id=23398)
14. [OpenAI launches GPT-6.3 Astra with Persistent mode](https://www.testingcatalog.com/openai-launches-gpt-6-3-astra-with-persistent-mode/)
15. [OpenAI announces GPT-6.3 Astra, its latest AI model](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html)