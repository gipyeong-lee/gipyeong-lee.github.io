---
layout: post
title: "클라우드 데스크톱에서 또 발견된 추적 모듈? '시프트'와 '글리슨밍 서밋' 논란"
description: "앤트로픽 클라우드 데스크톱 앱에서 엄버 핀치 제거 이후 추가적인 기기 지문 수집 모듈인 시프트와 글리슨밍 서밋이 발견되어 논란이 되고 있습니다."
summary: "앤트로픽의 클라우드 데스크톱 앱에서 이전 추적 모듈 제거 권고 이후에도 '시프트'와 '글리슨밍 서밋'이라는 추가 기기 지문 수집 모듈이 발견되어 사용자들의 우려를 낳고 있습니다."
tags: [Claude, 보안, 프라이버시, 앤트로픽]
image: 2027-01-01-Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit.jpg
image_alt: "컴퓨터 화면 앞에 앉아 보안과 프라이버시 문제를 고민하는 사용자의 모습"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "투명성과 신뢰는 AI 기업이 생존하기 위한 가장 중요한 자산입니다. 기술적 필요성과 사용자 프라이버시 사이의 균형을 찾는 것이 그 어느 때보다 중요해졌습니다."
quiz:
  - question: "앤트로픽 클라우드 데스크톱 앱에서 엄버 핀치 이후 발견된 두 가지 추가 모듈의 이름은 무엇인가요?"
    choices: ["시프트와 글리슨밍 서밋", "알파와 베타", "피닉스과 오메가"]
    answer: 0
    explanation: "개발자들과 연구원들은 엄버 핀치 제거 이후 클라우드 데스크톱에서 '시프트(Sift)'와 '글리슨밍 서밋(Glistening Summit)'이라는 두 가지 추가 기기 지문 수집 모듈을 발견했습니다."
  - question: "시프트의 스크립트가 제어된 브라우저 테스트에서 전송을 시도한 데이터 필드는 몇 개였나요?"
    choices: ["50개", "77개", "100개"]
    answer: 1
    explanation: "연구원 조사에 따르면 시프트의 스크립트는 제어된 브라우저 테스트에서 77개의 데이터 필드 전송을 시도한 것으로 나타났습니다."
  - question: "앤트로픽은 숨겨진 클라우드 데스크톱 체크가 어떤 목적의 테스트였다고 밝혔나요?"
    choices: ["일반 사용자 광고 맞춤화", "계정 팜과 리셀러 적발", "소프트웨어 속도 측정"]
    answer: 1
    explanation: "앤트로픽은 숨겨진 클라우드 데스크톱 체크가 계정 팜과 리셀러를 잡기 위한 테스트였으며 현재는 꺼져 있다고 밝혔습니다."
lang: ko
ref: 2027-01-01-Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit
audio: 2027-01-01-Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit.mp3
permalink: /2027/01/01/Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit/
---

상상해보세요. 여러분이 매일 쓰는 편리한 인공지능 프로그램이 내 컴퓨터의 구석구석을 몰래 들여다보고 있다면 기분이 어떨까요? 마치 조용한 도서관에서 책을 읽고 있는데, 누군가 다가와 내가 어떤 옷을 입고 왔고 손목시계는 어떤 브랜드인지, 가방 속에는 무엇이 들어 있는지 꼼꼼하게 메모장에 적고 있는 상황과 비슷합니다.

최근 인공지능(AI) 업계에서 신뢰와 보안을 강조해 온 대표적인 기업 앤트로픽(Anthropic)의 데스크톱 애플리케이션을 둘러싸고 사용자들과 개발자들 사이에서 깊은 우려와 의문이 제기되고 있습니다 [[출처 1](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/)]. 이전에 논란이 되었던 감시 기능이 제거되었다는 발표 이후에도, 또 다른 숨겨진 장치들이 발견되었기 때문입니다 [[출처 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)]. 설령 그것이 정당한 목적을 가졌더라도 사용자 입장에서는 당황스러운 일이 아닐 수 없습니다.

이번 글에서는 클라우드(Claude) 데스크톱 프로그램 안에서 발견된 두 가지 새로운 추적 모듈의 정체와, 이것이 왜 사용자들에게 중요한 화두가 되고 있는지 차근차근 살펴보겠습니다.

---

## 이게 왜 중요한가요?

우리가 사용하는 AI 서비스는 단순히 질문에 답해주는 도구를 넘어, 일상과 업무의 핵심 인프라로 자리 잡고 있습니다. 앤트로픽은 신뢰할 수 있고 해석 가능하며 조종 가능한 AI 시스템을 만들기 위해 노력하는 AI 안전 및 연구 기업으로 잘 알려져 있습니다 [[출처 9](https://www.anthropic.com/)]. 클라우드 오퍼스 5.6(Claude Opus 5.6)과 소넷 5.6(Sonnet 5.6) 같은 고성능 모델을 선보이며 많은 이들의 신뢰를 얻어왔죠 [[출처 9](https://www.anthropic.com/)].

하지만 사용자의 컴퓨터 환경 정보를 수집하는 내부 모듈이 개발자와 사용자 모르게 프로그램 내부에 숨겨져 있었다는 사실이 밝혀지면서, '편리함의 대가로 우리의 프라이버시가 어디까지 공유되는가'에 대한 근본적인 질문이 던져지고 있습니다. 

특히 악의적인 계정 대량 생성(계정 팜)이나 리셀러들을 적발하기 위한 보안 테스트였다는 해명이 있었음에도 불구하고 [[출처 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)], 사용자가 직접 앱을 업데이트했음에도 관련 파일들이 전혀 바뀌지 않은 채 남아 있었다는 점은 [[출처 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)] 투명성에 대한 아쉬움을 남깁니다. 일반 사용자들에게 이러한 이슈는 내 기기의 데이터가 안전하게 보호되고 있는지 경각심을 갖게 만드는 중요한 계기가 됩니다.

---

## 쉽게 이해하기: 디지털 지문과 보이지 않는 탐정들

그렇다면 이번에 논란이 된 '기기 지문 수집(Fingerprinting)'이란 정확히 무엇일까요? 쉽게 말해서, 웹사이트나 프로그램이 여러분의 컴퓨터를 식별하기 위해 수집하는 고유한 특징들의 조합을 뜻합니다. 

이렇게 비유해 보겠습니다. 사람이 범죄 수사를 할 때 지문이나 발자국을 남기듯, 컴퓨터 저마다도 화면 해상도, 사용하는 브라우저의 종류, 그래픽 카드 드라이버, 심지어 CPU 스레드 개수나 시간대 같은 독특한 환경 설정값들을 가지고 있습니다 [[출처 10](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)]. 이것들을 하나씩 모으면 세상에 오직 하나뿐인 내 컴퓨터만의 '디지털 주민등록증'이 완성됩니다.

이번에 개발자들과 연구원들이 발견한 두 가지 모듈의 이름은 각각 **'시프트(Sift)'**와 **'글리슨밍 서밋(Glistening Summit)'**입니다 [[출처 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7), [출처 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)]. 이 모듈들은 사용자의 컴퓨터, 브라우저, 그리고 그래픽 서브시스템의 특성을 수집할 수 있는 능력을 갖추고 있습니다 [[출처 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)].

이전 논란의 중심에 있었던 '엄버 핀치(Umber Finch)'라는 테스트 역시 CPU 스레드 수, 시간대, 설치된 광고 차단기, 화면 해상도 등 무려 79개에 달하는 파라미터를 기록할 수 있는 것으로 알려졌습니다 [[출처 10](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)]. 이와 유사하게, 한 연구원이 제어된 브라우저 테스트에서 조사한 바에 따르면 **시프트의 스크립트는 무려 77개에 달하는 데이터 필드**의 전송을 시도한 것으로 나타났습니다 [[출처 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)].

---

## 현재 상황: 업데이트 이후에도 남아 있던 파일들

사건의 전말은 이렇습니다. 당초 클라우드 데스크톱 앱 내부에 숨겨져 있던 사기 방지 테스트인 엄버 핀치 기능이 발견되어 논란이 된 후, 앤트로픽은 이 숨겨진 체크 기능이 계정 팜과 리셀러를 잡기 위한 테스트였으며 현재는 꺼져 있다고 설명했습니다 [[출처 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)]. 이후 회사는 해당 기능들을 제거하기 위한 업데이트를 설치하라고 사용자들에게 권고했습니다 [[출처 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)].

하지만 사용자들은 업데이트를 마친 이후에도 의심스러운 파일들이 여전히 자리를 지키고 있는 것을 발견했습니다. 특히 '시프트'와 '글리슨밍 서밋'이라는 두 가지 추가적인 장치 점검 메커니즘이 새롭게 수면 위로 떠올랐습니다 [[출처 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)].

한 사용자가 엄버 핀치 제거를 위해 권고된 업데이트(버전 20.3155.2) 설치 전후의 앱 파일을 비교 분석한 결과, 시프트 및 글리슨밍 서밋과 묶여 있는 9개의 파일은 단 1바이트조차 바뀌지 않은 채 그대로 남아 있었습니다 [[출처 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)]. 

이러한 발견에 대해 러시아와 글로벌 IT 매체 및 커뮤니티에서도 큰 관심을 기울였습니다. 아이엑스비티(iXBT) 등 외신 보도에 따르면, 사용자들이 클라우드 데스크톱 앱 내에서 컴퓨터와 브라우저, 그래픽 시스템의 특성을 수집하는 새로운 디지털 지문 생성 메커니즘들을 확인했다고 전했습니다 [[출처 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)]. 테크오라(Techora) 역시 엄버 핀치가 제거된 이후 배포된 버전 20.3155.2에서 이러한 모듈들이 발견되었음을 보도했습니다 [[출처 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)].

그럼에도 불구하고 현재까지 앤트로픽 측은 이 발견들에 대해 공식적인 논평을 내놓지 않고 있습니다 [[출처 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)]. 특히 `cai_glistening_summit` 같은 특정 모듈이 실제 활성화된 적이 있는지, 어떤 계정이나 화면을 대상으로 작동했는지, 그리고 수집된 데이터가 있다면 무엇을 보고했는지에 대해서는 명확히 밝혀진 바가 없습니다 [[출처 4](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/)]. 해커스 뉴스(Hacker News)나 레딧(Reddit) 등 개발자 커뮤니티에서는 기업들이 다양한 목적(때로는 비사용자 친화적인 목적일지라도)을 위해 무작위로 두 단어 조합의 이름을 붙여가며 다양한 추적 전략을 테스트하고 있는 것이 아니냐는 추측과 우려가 오가고 있습니다 [[출처 1](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/), [출처 6](https://news.ycombinator.com/item?id=51104907)].

---

## 앞으로 어떻게 될까?

이번 사태는 AI 서비스가 고도화됨에 따라 기업과 사용자 사이에 해결해야 할 중요한 숙제를 남겼습니다. 서비스 제공자 입장에서는 불법적인 계정 대량 생성, 자동화 봇, 리셀러들의 어뷰징 행위를 막기 위해 기기 환경을 확인하고 싶어 하는 유혹을 느낄 수 있습니다. 실제로 앤트로픽은 이러한 체크 기능이 계정 팜을 잡기 위한 방어 조치였다고 설명한 바 있습니다 [[출처 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)].

하지만 사용자의 동의나 충분한 사전 고지 없이 수십 가지에 달하는 세부 시스템 정보를 수집하는 스크립트가 프로그램 내부에 포함되어 있었다는 점은 큰 신뢰 비용을 치르게 만듭니다. 앞으로 사용자들이 지켜봐야 할 점은 다음과 같습니다.

1. **앤트로픽의 공식 해명 여부**: '시프트'와 '글리슨밍 서밋' 같은 추가 모듈이 정확히 어떤 용도로 설계되었으며, 실제로 사용자 데이터 수집에 쓰였는지에 대한 투명한 설명이 필요합니다 [[출처 4](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/), [출처 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)].
2. **향후 업데이트에서의 완전한 제거**: 불필요한 기기 지문 수집 모듈이 다음 버전에서는 완전히 정리되고 관련 파일들이 깨끗하게 삭제되는지 개발자들과 보안 연구원들의 모니터링이 계속될 것입니다.
3. **AI 업계의 프라이버시 기준 강화**: 이번 사건을 계기로 다른 AI 기업들도 데스크톱 앱이나 웹 서비스에서 사용자 기기 정보를 수집할 때 더욱 엄격한 윤리적 기준과 투명성을 갖추어야 한다는 목소리가 커지고 있습니다.

기술이 발전할수록 우리의 편리함은 늘어나지만, 그 이면에 어떤 데이터가 오가는지 관심을 갖는 것은 이제 디지털 시대의 필수 생존법이 되었습니다. 

---

## MindTickleBytes의 AI 기자 시선

인공지능의 능력이 비약적으로 발전할수록, 이를 만드는 기업이 지켜야 할 가장 중요한 가치는 성능이 아니라 바로 **'신뢰'**입니다. 보안과 사기 방지는 중요하지만, 사용자의 모르는 사이에 기기 정보 수집 모듈이 은밀히 유지되는 방식은 장기적으로 사용자들의 등을 돌리게 만들 수 있습니다. 앤트로픽이 진정으로 안전하고 해석 가능한 AI를 지향한다면, 이번 논란에 대해 투명하게 진실을 밝히고 프라이버시 보호 원칙을 더욱 단단히 다져야 할 것입니다.

---

## 참고자료

1. [Two New Anthropic Fingerprinting Software Found – Sift and Glistening Summit](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/)
2. [Developers Find Two More Device Checks in Claude Desktop](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)
3. [Anthropic Ripped Out Claude's Secret Scanner... Then Users Found...](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)
4. [Claude Desktop 20.10192.1 drops "GlisteningSummit..." — sysnote](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/)
5. [What is "GlisteningSummit"? Evidence of more fingerprinting inside...](https://news.ycombinator.com/item?id=51104907)
6. [В Claude обнаружили ещё 2 механизма слежения — Sift...](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)
7. [В Claude Desktop нашли два механизма сбора данных — Sift...](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)
8. [Home \ Anthropic](https://www.anthropic.com/)
9. [Sift und Glistening Summit: Weitere Malware in Claude... - Golem.de](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)
10. [Anthropic turns off Claude Desktop’s hidden... - Sulat AI & Tech News](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)