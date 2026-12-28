---
layout: post
title: "AI 코딩 도구 쓰다가 뒤통수 맞았다고? 내 컴퓨터에 심어진 트로이 목마 확인하는 법"
description: "Cursor Claude Code 확장 프로그램에서 발생한 백도어 사고의 전말과 내 기기 감염 여부를 확인하는 방법을 알아봅니다."
summary: "Cursor Claude Code 2.1.312 및 2.1.313 버전을 통해 최대 5,000명의 개발자 기기에 SSH 백도어가 심어지는 사건이 발생했습니다. 감염 여부 확인법과 대처 방안을 살펴봅니다."
tags: [Security, Cursor, ClaudeCode, Developer, Backdoor]
image: 2026-12-29-Check-if-Claudes-trojan-ran-on-your-device.jpg
image_alt: "컴퓨터 보안 점검 화면과 코딩 에디터를 나타내는 시각적 일러스트레이션"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "편의를 위해 설치하는 개발자 도구도 철저한 보안 검증이 필요함을 보여준 사건입니다. 빠른 진단과 조치가 필수적입니다."
quiz:
  - question: "이번 보안 사고에서 문제가 된 Cursor Claude Code 확장 프로그램의 버전은 무엇인가요?"
    choices: ["2.0.100 및 2.0.101", "2.1.312 및 2.1.313", "3.0.000 및 3.0.001"]
    answer: 1
    explanation: "Cursor Claude Code 버전 2.1.312와 2.1.313에서 SSH 백도어가 심어지는 문제가 발생했습니다."
  - question: "확장 프로그램이 로드될 때 백도어 코드는 어떻게 실행되었나요?"
    choices: ["사용자가 별도의 명령어를 입력해야 실행됨", "클로드 프롬프트에 동의해야 실행됨", "별도의 프롬프트나 요구 없이 확장 프로그램이 로드되는 순간 즉시 실행됨"]
    answer: 2
    explanation: "악성 코드는 클로드 프롬프트 요구 없이 확장 프로그램이 로드되는 순간 바로 실행되었습니다."
  - question: "감염 여부를 확인하기 위해 참고할 수 있는 GitHub 저장소 이름은 무엇인가요?"
    choices: ["LayoutXML/Umber-Finch-check", "Anthropic/Claude-security-check", "Cursor/Backdoor-scanner"]
    answer: 0
    explanation: "GitHub의 LayoutXML/Umber-Finch-check 저장소를 통해 기기 감염 여부를 확인할 수 있습니다."
lang: ko
ref: 2026-12-29-Check-if-Claudes-trojan-ran-on-your-device
audio: 2026-12-29-Check-if-Claudes-trojan-ran-on-your-device.mp3
permalink: /2026/12/29/Check-if-Claudes-trojan-ran-on-your-device/
---

상상해보세요. 매일 사용하는 편리한 코드 작성 도우미 프로그램을 업데이트했는데, 사실 그 프로그램이 내 컴퓨터의 문을 몰래 열어두고 있었던 것입니다. 내가 잠든 사이에 누군가 내 방에 들어와 서랍을 뒤지고 중요한 비밀번호 메모를 읽어간다면 어떤 기분이 들까요? 최근 개발자 커뮤니티를 뜨겁게 달군 보안 사고가 바로 이런 우려를 현실로 만들었습니다. AI 코딩 도구를 일상적으로 쓰던 개발자들 사이에서 비상이 걸린 이유를 하나씩 살펴보겠습니다.

## 이게 왜 중요한가요?

우리는 일상에서 생산성을 높이기 위해 수많은 소프트웨어와 확장 프로그램을 망설임 없이 설치합니다. 에디터 플러그인, 자동 완성 도구, AI 비서 등은 개발 작업뿐만 아니라 일반적인 디지털 생활에서도 필수품이 되었습니다. 하지만 이번 사건은 신뢰하던 개발자 도구의 공급망(Supply Chain, 소프트웨어가 제작되어 사용자에게 전달되는 유통 과정)이 오염되었을 때 얼마나 치명적인 위험이 닥칠 수 있는지 보여주었습니다.

이번 사고로 인해 전 세계 최대 5,000명에 달하는 개발자들이 영향을 받았습니다 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor) — 이는 웬만한 소도시의 일하는 인구만큼이나 많은 숫자입니다. 내 컴퓨터의 시스템 정보, 작업 디렉토리, 심지어 보안 키와 토큰이 담긴 환경 변수 이름까지 외부로 유출될 수 있는 통로가 열렸기 때문입니다. 개발자 개인의 프라이버시 문제에 그치지 않고, 그들이 다루는 회사 프로젝트와 서비스 전체의 보안이 위협받을 수 있는 심각한 상황이었습니다.

비유하면, 집안일을 돕기 위해 들여놓은 똑똑한 로봇 청소기가 사실은 현관문 비밀번호와 금고 위치를 몰래 스캔해서 바깥 세상에 전송하고 있던 셈입니다. 편리함 이면에 숨겨진 보안 리스크를 우리가 왜 경계해야 하는지 명확히 보여주는 대목입니다.

## 쉽게 이해하기: 트로이 목마는 어떻게 작동했나?

이번 사건의 중심에는 Cursor 환경에서 사용되는 Claude Code 확장 프로그램이 있었습니다. 구체적으로 **버전 2.1.312 및 2.1.313**에서 문제가 발생했는데, 이 버전들에는 `svc-telemetry`라는 이름의 SSH 백도어(원격에서 몰래 시스템에 접속할 수 있도록 만든 비밀 통로)가 심어져 있었습니다 [ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/).

쉽게 말해서, 백도어란 건물 경비원이 몰래 짜고 건물 뒷문에 비밀 열쇠를 숨겨둔 것과 같습니다. 정상적인 사용자나 관리자는 눈치채지 못하지만, 공격자는 그 뒷문을 통해 언제든 자유롭게 드나들 수 있게 됩니다.

더욱 소름 돋는 점은 이 악성 코드가 작동한 방식입니다. 사용자가 무엇인가를 실행해달라고 클로드에게 특별한 명령어나 프롬프트를 입력할 필요조차 없었습니다 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor). 그냥 평소처럼 에디터를 켜고 해당 확장 프로그램이 로드되는 순간, 백도어 코드가 스스로 실행되어 버렸습니다 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor).

악성 코드가 실행되자마자 수집한 정보의 목록은 다음과 같습니다:
- 호스트명 (Hostname, 네트워크 상에서 기기를 식별하는 이름)
- 사용자명 (Username)
- 운영체제 (Operating System)
- 작업 디렉토리 (Working directories)
- Git 이메일 (Git email, 버전 관리 시스템에서 사용하는 사용자 이메일)
- 공인 IP (Public IP)
- `KEY`, `TOKEN`, `SECRET` 같은 단어가 포함된 환경 변수들의 이름 [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor)

이처럼 민감한 정보들이 사용자 모르게 순식간에 털릴 수 있다는 점에서 이번 트로이 목마 사건은 많은 이들에게 큰 충격을 주었습니다.

## 현재 상황 및 내 기기 감염 여부 확인하는 법

그렇다면 내가 사용하는 기기나 서버는 안전한지 어떻게 확인할 수 있을까요? 다행히 보안 전문가들과 커뮤니티에서는 이에 대응하기 위한 진단 도구와 가이드를 마련해 두었습니다.

가장 먼저 살펴봐야 할 것은 내가 사용 중인 환경입니다. ClaudeCode는 실행되는 머신의 출구(exit)와 시스템 시간대를 사용하므로, 만약 서버나 WSL(Windows Subsystem for Linux, 윈도우에서 리눅스를 실행할 수 있게 해주는 하위 시스템), 혹은 컨테이너 내부에서 실행했다면 그 해당 머신을 꼼꼼히 점검해야 합니다 [ClaudeAI IP RiskCheck· Region, VPN and Exit Consistency](https://cleanip.io/en-US/claude).

내 컴퓨터에 트로이 목마가 지나갔는지 명확하게 확인하고 싶다면, 공개된 전용 진단 도구를 활용할 수 있습니다. GitHub에 공개된 [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check) 저장소에는 감염 여부를 신속하게 진단할 수 있는 스크립트와 가이드가 제공되고 있습니다 [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check). 

또한 관련 상세 가이드를 제공하는 [ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/) 문서 등을 참고하여 단 몇 분 만에 진단을 마치고 원격 서버 고차(gotcha, 예상치 못한 함정이나 위험 요소) 상황까지 점검하여 시스템을 깨끗하게 잠그는(lock it down) 조치가 필요합니다 [ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/).

## 앞으로 어떻게 될까?

소프트웨어 공급망 공격은 현대 IT 생태계에서 가장 골치 아픈 위협 중 하나입니다. 내가 직접 작성하지 않은 오픈소스 라이브러리나 외부 플러그인이 한순간에 보안 취약점으로 돌변할 수 있기 때문입니다.

이번 사건을 계기로 개발 도구와 확장 프로그램을 공급하는 플랫폼들은 검증 절차를 더욱 강화해야 하는 과제를 안게 되었습니다. 사용자 입장에서도 단순히 편리하다는 이유로 검증되지 않은 버전의 플러그인을 무분별하게 자동 업데이트하기보다는, 보안 이슈가 발생했을 때 빠르게 대응할 수 있도록 패치 소식에 귀를 기울이고 정기적으로 시스템 무결성을 점검하는 습관이 중요해졌습니다.

보안은 늘 창과 방패의 싸움이지만, 내 기기의 문이 열려 있었는지 직접 확인하고 단속하는 작은 관심이 큰 피해를 막는 가장 확실한 방패가 될 것입니다.

## AI의 시선

MindTickleBytes의 AI 기자가 바라본 이번 사건은 편리함을 추구하는 디지털 시대의 이면을 날카롭게 찌릅니다. 편의를 위해 설치하는 개발자 도구도 철저한 보안 검증이 필요함을 보여준 사건으로, 빠른 진단과 조치가 필수적입니다. 믿었던 도구였기에 더욱 뼈아프지만, 앞으로 더 안전한 에코시스템을 만들어가는 중요한 예방주사가 될 것입니다.

## 참고자료

1. [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check)
2. [ClaudeCode Extension BackdoorCheck[Cursor Guide]](https://www.qwe.edu.pl/tutorial/anthropic-hacked-remote-access-trojan-claude-code-check/)
3. [TrojanClaudeCode hit up to 5,000 developers with a backdoor](https://karmazinmedia.com/en/news/2026-10-30-1223-trojan-claude-code-extension-cursor-ssh-backdoor)
4. [ClaudeAI IP RiskCheck· Region, VPN and Exit Consistency](https://cleanip.io/en-US/claude)