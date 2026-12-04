---
layout: post
title: "맥북 트랙패드가 마법의 지팡이로 변한다? 60개 인기 앱을 손가락 하나로 지배하는 법"
description: "복잡한 설정 없이 맥북 트랙패드로 60개 이상의 인기 앱을 완벽하게 제어할 수 있는 오픈소스 앱 'Even More Gestures'의 모든 것"
summary: "개발자 폴 아터버른이 공개한 'Even More Gestures'는 크롬, 챗GPT 등 60개 이상의 앱에서 회전, 핀치, 스와이프 제스처를 바로 사용할 수 있게 해주는 무료 오픈소스 메뉴바 앱입니다."
tags: [Mac, Trackpad, Productivity, OpenSource, EvenMoreGestures]
image: 2026-12-04-Show-HN-Even-More-Gestures-Mac-trackpad-gestures-with-presets-for-60-apps.jpg
image_alt: "맥북 트랙패드 위에서 손가락 제스처로 화면을 부드럽게 조작하는 모습"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "복잡한 도구 설정을 걷어내고 누구나 즉시 생산성을 높일 수 있게 만든 훌륭한 오픈소스 프로젝트입니다. 개발자의 작은 불편함 해소가 전 세계 맥 사용자들의 일상을 바꿀 수 있음을 보여줍니다."
quiz:
  - question: "'Even More Gestures' 앱은 어떤 도구를 사용하던 개발자가 자신의 불편함을 해소하기 위해 만들었나요?"
    choices: ["BetterTouchTool", "Keyboard Maestro", "Alfred"]
    answer: 0
    explanation: "개발자 폴 아터버른은 기존에 BetterTouchTool을 무겁게 사용하며 겪었던 복잡한 설정 과정을 해결하기 위해 이 앱을 만들었습니다."
  - question: "'Even More Gestures'가 맥 앱스토어에 등록되지 못하는 이유는 무엇인가요?"
    choices: ["유료 앱이기 때문에", "프라이빗 멀티터치 프레임워크를 사용하기 때문에", "애플의 보안 정책 위반 때문이 아니라 단순히 개발자가 등록을 원하지 않아서"]
    answer: 1
    explanation: "이 앱은 맥의 프라이빗 멀티터치 프레임워크(private multitouch framework)를 사용하므로 앱스토어에 입점할 수 없으며, 별도의 다운로드와 접근성 권한이 필요합니다."
  - question: "이 앱에서 제공하는 기본적인 제스처 설명으로 올바른 것은 무엇인가요?"
    choices: ["두 손가락 회전으로 탭 전환", "네 손가락 클릭으로 앱 종료", "엄지손가락 스와이프로 화면 밝기 조절"]
    answer: 0
    explanation: "'Even More Gestures'는 두 손가락 회전(twist)으로 탭을 변경하고, 핀치로 탭을 닫거나 여는 등의 직관적인 기본 제스처를 제공합니다."
lang: ko
ref: 2026-12-04-Show-HN-Even-More-Gestures-Mac-trackpad-gestures-with-presets-for-60-apps
audio: 2026-12-04-Show-HN-Even-More-Gestures-Mac-trackpad-gestures-with-presets-for-60-apps.mp3
permalink: /2026/12/04/Show-HN-Even-More-Gestures-Mac-trackpad-gestures-with-presets-for-60-apps/
---

상상해보세요. 책상 위에 놓인 맥북(MacBook) 화면을 거대한 모니터나 TV에 연결해 사용하고 있습니다 [Source 11]. 문서를 작성하고, 웹서핑을 하며, 인공지능 챗봇 창을 띄워놓고 대화를 나누는 바쁜 오후입니다. 화면 구석구석에 열려 있는 창들을 이동하고, 작은 탭을 닫고, 숨겨진 사이드바를 꺼내기 위해 마우스를 바쁘게 움직이거나 양손으로 복잡한 키보드 단축키 조합을 누르느라 손가락이 꼬인 적이 있으신가요? 화면이 넓어질수록 마우스 커서를 이동해야 하는 거리는 멀어지고, 사소한 창 조작에도 피로감이 쌓이기 쉽습니다.

맥(Mac) 사용자라면 누구나 트랙패드(Trackpad)의 부드러운 멀티터치 제스처가 얼마나 강력한지 잘 알고 있습니다. 손가락 몇 개로 페이지를 넘기고, 화면을 확대하고, 데스크톱을 오가는 경험은 마우스로는 대체할 수 없는 맥만의 매력입니다. 하지만 아쉽게도 이러한 제스처의 마법은 맥의 기본 인터페이스나 일부 앱에만 국한되어 있었고, 우리가 매일 사용하는 수십 가지의 서드파티 앱에서는 각각 다른 단축키를 외워야만 했습니다. 

이러한 답답함을 해결하기 위해 수십 년간 소프트웨어 개발에 몸담아 온 개발자 폴 아터버른(Paul Arterburn)이 놀라운 선물을 들고 나왔습니다 [Source 1]. 바로 맥의 트랙패드 잠재력을 극한으로 끌어올려 주는 무료 오픈소스 메뉴바 앱, **'Even More Gestures'**입니다 [Source 12].

---

## 이게 왜 중요한가요? (Why It Matters)

컴퓨터 앞에서 하루를 보내는 현대 직장인과 크리에이터들에게 '시간'과 '손목의 피로'는 가장 소중한 자원입니다. 화면 위에서 메뉴를 찾고, 작은 탭 닫기 버튼을 마우스로 겨누고, 양손을 동원해 키보드 단축키를 누르는 동작들은 하루에도 수백 번 반복됩니다 [Source 11]. 

이러한 미세한 마찰(friction)을 줄여주는 것이 바로 진정한 생산성 향상입니다. 비유하면, 새로 산 악기에 이미 완벽한 조율이 끝나 있어 박스에서 꺼내자마자 아름다운 연주를 할 수 있는 것과 같습니다. 지금까지 맥 사용자들은 강력한 제스처 커스텀을 위해 'BetterTouchTool' 같은 유료·고급 도구를 사용해 왔습니다 [Source 1]. 하지만 이러한 툴들은 기능이 방대한 만큼 사용자가 직접 하나부터 열까지 제스처와 단축키를 매핑해야 하는 복잡하고 지루한 설정 과정을 거쳐야 했습니다 [Source 1]. 

'Even More Gestures'는 사용자가 직접 복잡한 설정을 할 필요 없이, 이미 검증된 직관적인 프리셋을 60개 이상의 인기 앱에 곧바로 적용해 줍니다 [Source 10]. 개발자의 손목을 보호하고 작업 속도를 극적으로 끌어올려 주는 이 도구는, 일상적인 컴퓨터 사용의 질을 한 단계 높여줍니다.

---

## 쉽게 이해하기: 손가락 끝으로 펼치는 마법 (The Explainer)

'Even More Gestures'가 작동하는 방식을 이해하는 것은 어렵지 않습니다. 쉽게 말해서, 이 앱은 우리가 스마트폰 화면을 다룰 때처럼 직관적인 신체 동작을 컴퓨터의 복잡한 명령어와 연결해 주는 '번역가' 역할을 합니다. 마치 지휘자가 오케스트라 앞에서 지휘봉을 가볍게 흔들며 음악의 흐름을 조율하듯, 여러분의 손가락 움직임이 맥북 트랙패드 위에서 곧바로 화면의 액션으로 전환되는 것입니다.

개발자 폴 아터버른은 오랜 기간 자신이 직접 사용하며 가장 효율적이라고 느낀 동작들을 엄격하게 설계(opinionated)했습니다 [Source 1]. 구체적인 작동 방식은 다음과 같습니다.

- **회전(Twist)**: 두 손가락으로 트랙패드 위에서 살짝 비틀어주면 웹브라우저나 문서의 탭이 휙휙 바뀝니다 [Source 1, Source 12].
- **핀치와 스프레드(Pinch & Spread)**: 손가락을 모으면 지저분하게 열려 있던 탭이 깔끔하게 닫히고, 벌리면 새 탭이 열립니다 [Source 1, Source 12].
- **네 손가락 스와이프(Four-finger swipe)**: 네 손가락으로 가볍게 쓸어넘기면 각 앱의 숨겨진 사이드바가 부드럽게 나타나고 사라집니다 [Source 1, Source 12].
- **세 손가락 클릭(Three-finger click)**: 링크 위에 세 손가락으로 꾹 클릭하면 곧바로 새 탭에서 링크가 열립니다 [Source 1, Source 12].

이 모든 과정이 복잡한 설정 메뉴를 뒤질 필요 없이, 앱을 설치하는 순간 자연스럽게 손끝에 익숙한 동작으로 다가옵니다.

---

## 현재 상황: 60개 이상의 앱과 만난 트랙패드의 진화 (Where We Stand)

현재 'Even More Gestures'는 구글 크롬(Chrome), 애플 지도(Maps), AI 대화 툴인 챗GPT(ChatGPT) 등 우리가 일상에서 가장 많이 사용하는 60개 이상의 인기 애플리케이션을 기본 지원합니다 [Source 10, Source 12, Source 14]. 

개발자인 폴 아터버른은 클로드(Claude) 같은 AI 도구의 도움을 받아 웹 중심의 개발 스킬을 네이티브 맥 앱 개발로 확장해 이 도구를 완성했다고 밝혔습니다 [Source 1]. 주변 동료들이 그가 맥 화면을 초고속으로 누비는 것을 보고 "어떻게 그렇게 빨리 이동하냐"고 물어보던 경험에서 출발해, 그 노하우를 고스란히 오픈소스로 세상에 공유한 것입니다 [Source 1].

다만, 이 강력한 도구를 사용할 때 몇 가지 현실적인 제약과 주의사항이 있습니다. 이 앱은 맥의 핵심 기능인 **프라이빗 멀티터치 프레임워크(private multitouch framework)**를 직접 활용하여 작동하기 때문에, 애플 공식 앱스토어(App Store)에는 등록될 수 없습니다 [Source 1]. 따라서 개발자의 깃허브(GitHub) 저장소 등을 통해 직접 다운로드받아야 하며 [Source 1], 시스템 환경설정에서 원활한 동작을 위해 **접근성 권한(accessibility permissions)** 허용이 필수적입니다 [Source 1]. 보안과 권한 설정에 익숙하지 않은 사용자라면 이 과정을 가볍게 숙지해야 합니다.

---

## 앞으로 어떻게 될까? (What's Next)

'Even More Gestures'는 오픈소스 프로젝트로 공개되었기 때문에 [Source 1], 앞으로 전 세계 개발자들과 맥 파워유저들의 기여를 통해 더욱 빠르게 진화할 것으로 기대됩니다. 

개발자는 사용자들이 직접 자신이 발견한 유용한 제스처나 누락된 앱 프리셋을 제안할 수 있도록 열어두었으며 [Source 1], 풀 리스트와 상세한 사용법은 공식 웹사이트(paularterburn.com)를 통해 확인할 수 있습니다 [Source 1]. 앞으로 더 많은 앱들이 기본 프리셋으로 편입되고, 사용자가 자신의 입맛에 맞게 커스텀 제스처를 공유하는 생태계가 만들어진다면 맥을 사용하는 방식 자체가 근본적으로 변화할 수 있습니다. 키보드와 마우스의 물리적 한계를 넘어, 손가락 끝의 감각만으로 디지털 공간을 자유롭게 유영하는 미래가 이미 우리 곁으로 다가와 있습니다.

---

## MindTickleBytes의 AI 기자 시선

복잡한 유료 소프트웨어의 대안으로 개인이 겪은 작은 불편함을 오픈소스로 풀어낸 이번 시도는 매우 인상적입니다. 기술은 거대 기업의 전유물이 아니라, 일상을 더 편하게 만들고 싶어 하는 개인의 호기심과 실행력에서 가장 아름답게 발전한다는 것을 보여줍니다. 맥북 트랙패드를 자주 쓰는 분들이라면 오늘 당장 이 오픈소스 도구를 통해 손목의 피로를 덜고 새로운 생산성의 세계를 경험해 보시길 권장합니다.

---

## 참고자료

1. [Show HN: Even More Gestures – Mac trackpad gestures with presets for 60 apps](https://github.com/parterburn/even-more-gestures)
2. [5 Mac Trackpad Gestures for Productivity - YouTube](https://www.youtube.com/watch?v=FQcYPCvGzN8)
3. [Use Multi-Touch gestures on Mac - Apple Support](https://support.apple.com/en-us/102482)
4. [17 Mac Trackpad Gestures and How To Customize Them](https://www.switchingtomac.com/17-mac-trackpad-gestures-and-how-to-customize-them/)
5. [How to create and use custom trackpad gestures: Easy hacks](https://setapp.com/how-to/customize-trackpad-gestures-on-mac)
6. [How to Customize Trackpad Gestures in macOS Mojave](https://eshop.macsales.com/blog/46606-how-to-customize-trackpad-gestures-in-macos-mojave/)
7. [Trackpad Gestures - Chrome Web Store](https://chromewebstore.google.com/detail/trackpad-gestures/fidihidllbemadhflngbncjcjjbkfecj)
8. [Show HN: Even More Gestures – Mac trackpad gestures with...](https://semasocial.com/blog/show-hn-even-more-gestures-mac-trackpad-gestures-with-presets-fo-169326)
9. [Show HN: Even More Gestures – Mac trackpad gestures… — ZeroDaily](https://zerodaily.in/a/52b8bdb5)
10. [Show HN: Even More Gestures – Mac trackpad gestures with ...](https://news.ycombinator.com/item?id=50747906)
11. [Even More Gestures - Mac trackpad · Hacker News | Zeli](https://zeli.app/story/50747906)
12. [Even More Gestures — Useful trackpad gestures for your Mac](https://paularterburn.com/even-more-gestures/)
13. [Show HN: Even More Gestures – Mac trackpad gestures with ...](https://allthenews.today/item/show-hn-even-more-gestures-mac-trackpad-gestures-with-presets-for-60-apps)