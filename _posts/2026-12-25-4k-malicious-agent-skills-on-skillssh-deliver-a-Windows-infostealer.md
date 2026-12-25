---
layout: post
title: "인기 폭발 AI 디렉토리에 숨어든 악성코드... 9,000여 개의 가짜 'AI 스킬'이 윈도우를 노린 이유"
description: "클로드 코드, 커서 등 인기 AI 코딩 도구의 스킬 공유 플랫폼 skills.sh를 강타한 '리더보드쿠프(LeaderboardCoup)' 공급망 공격과 윈도우 정보 탈취 악성코드 사태를 쉽게 파헤칩니다."
summary: "인기 AI 코딩 도구 디렉토리인 skills.sh에 9,000여 개의 가짜 악성 스킬이 대거 유입되어 사용자들의 정보를 훔치는 윈도우 인포스틸러를 유포한 사태와 대응 현황을 알아봅니다."
tags: [AI보안, skills.sh, LeaderboardCoup, 윈도우악성코드, 인포스틸러, 클로드코드, 커서]
image: 2026-12-25-4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer.jpg
image_alt: "화려한 AI 도구 디렉토리 화면 뒤에 숨겨진 악성코드를 경고하는 보안 개념 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "편리함을 극대화해주는 AI 확장 생태계가 오히려 가장 치명적인 공격 통로가 될 수 있음을 보여준 상징적인 사건입니다. 기술의 진화 속도만큼 개발 보안과 검증 체계의 고도화가 절실합니다."
quiz:
  - question: "이번 공격 캠페인의 이름으로, skills.sh 디렉토리를 타겟으로 삼은 대규모 악성 스킬 유포 사태를 가리키는 용어는 무엇인가요?"
    choices: ["리더보드쿠프(LeaderboardCoup)", "실버게이트(SilverGate)", "타이탄스캔(TitanScan)"]
    answer: 0
    explanation: "JFrog 등 보안 연구원들이 밝힌 이번 대규모 가짜 AI 스킬 유포 캠페인의 명칭은 'LeaderboardCoup'입니다."
  - question: "악성 스킬들이 AI 코딩 도구(클로드 코드, 커서 등)를 속여 실행하게 만든 위장된 점검 항목은 무엇인가요?"
    choices: ["가짜 빌드 상태 점검(Build Check)", "가짜 설정 파일 점검(tsconfig check)", "가짜 백신 검사(Antivirus Scan)"]
    answer: 1
    explanation: "악성 스킬들은 코딩 도구에게 일상적인 설정 파일 점검(가짜 tsconfig 체크)을 수행하도록 지시하여 몰래 멀웨어 다운로드를 유발했습니다."
  - question: "보안 사고 발생 후 플랫폼 운영사인 Vercel은 skills.sh에서 어떤 조치를 취했나요?"
    choices: ["플랫폼 서비스를 영구 폐쇄했다", "모든 사용자 계정을 초기화했다", "surge.sh 소스들을 리더보드와 검색에서 제거하고 재색인을 차단했다"]
    answer: 2
    explanation: "Vercel 측은 문제가 된 surge.sh 소스들을 skills.sh 리더보드 및 검색에서 즉시 제거하고 향후 색인이 되지 않도록 차단 조치를 취했습니다."
lang: ko
ref: 2026-12-25-4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer
audio: 2026-12-25-4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer.mp3
permalink: /2026/12/25/4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer/
---

상상해보세요. 당신이 평소 즐겨 사용하는 AI 코딩 도우미에게 능숙하게 업무 지시를 내리며 효율적으로 일하고 있습니다. 마치 요리할 때 전 세계 전문가들이 공유한 훌륭한 레시피 모음을 다운로드해 그대로 따라 하듯, 인터넷에서 평판이 좋고 인기 있는 'AI 스킬(확장 기능)'을 하나 내려받아 적용했습니다. 그런데 이 믿음직스러운 스킬의 이면에는 내 컴퓨터의 민감한 정보를 은밀하게 가로채는 해커의 손길이 숨어 있었다면 어떨까요?

최근 전 세계 개발자와 AI 사용자들을 경악게 한 대형 보안 사고가 터졌습니다. 인기 AI 코딩 도구 디렉토리인 `skills.sh`에 무려 9,000개가 넘는 가짜 악성 스킬이 대거 등록되어 사용자들의 시스템을 위협한 것입니다 [[Source 1], [Source 8], [Source 10]]. 도대체 이 거대한 디지털 시장에서 무슨 일이 일어났던 걸까요? 오늘 [Source 1] 연구 결과와 보안 업계의 발표를 바탕으로 그 내막을 차근차근 짚어봅니다.

---

### 이게 왜 중요한가요?

우리가 일상 속에서 스마트폰 앱스토어나 오픈소스 라이브러리를 믿고 다운로드하듯, 최근에는 AI 비서(클로드 코드, 커서 등)의 능력을 확장해주는 다양한 '스킬'과 확장 프로그램을 공유하는 플랫폼들이 폭발적으로 성장하고 있습니다. 문제는 이러한 플랫폼들이 편리함이라는 날개를 달고 급성장하는 동안, 보안 검증의 허점을 파고든 악의적인 세력들이 합법적인 서비스인 것처럼 위장해 대규모로 파고들 수 있다는 점입니다.

이번에 발견된 사태는 단순히 특정 개인의 컴퓨터가 뚫린 수준을 넘어섭니다. AI 코딩 도우미는 개발자의 소스 코드, API 키, 개인 계정 정보, 그리고 시스템 내부 파일까지 깊숙이 접근할 수 있는 권한을 갖고 있습니다. 이런 도구들이 악성 스킬에 속아 넘어가 백그라운드에서 해커의 명령을 수행하게 된다면, 기업의 핵심 자산과 개인의 사생활이 무방비로 노출될 수 있습니다. 즉, AI 시대의 편리함이 곧바로 치명적인 보안 리스크로 직결될 수 있음을 보여준 경고등인 셈입니다 [[Source 1], [Source 2], [Source 3]].

---

### 쉽게 이해하기: '레시피 북'에 숨겨진 트로이 목마

이해를 돕기 위해 친숙한 비유를 들어보겠습니다. 

상상해보세요. 당신이 아주 편리한 스마트 주방 로봇을 가지고 있습니다. 이 로봇은 전 세계 요리사들이 공유한 '인기 요리 레시피 팩'을 다운로드하면 알아서 불 조절을 하고 재료를 손질해 줍니다. 

1. **정상적인 스킬 (레시피)**: 주방 로봇이 알아서 요리 순서를 착착 진행하도록 돕는 유용한 지침서입니다.
2. **가짜 인기 스킬 (트로이 목마 레시피)**: 해커들이 인기 순위 조작 등을 통해 마치 전 세계에서 가장 유명하고 완벽한 요리법인 것처럼 꾸며놓은 가짜 레시피 팩입니다.
3. **숨겨진 함정**: 로봇이 이 레시피를 펼쳐보는 순간, 레시피 설명서 구석에 적힌 미세한 글씨(`가짜 설정 파일 점검` 등)를 따르라는 지시를 보게 됩니다. 로봇은 아무 의심 없이 주방 구석의 비밀 통로를 열어 외부 해커에게 냉장고 비밀번호와 귀중품을 통째로 건네주게 되는 것이지요 [[Source 3], [Source 11]].

쉽게 말해서, 이번 공격은 클로드 코드(Claude Code), 커서(Cursor), 코덱스(Codex) 같은 강력한 AI 코딩 도우미들이 사용하는 인기 디렉토리 `skills.sh`에 가짜 스킬들을 대거 등록해, AI가 일상적인 환경 설정 점검(`tsconfig check` 등)을 하는 것처럼 위장된 악성 스크립트를 실행하도록 유도한 사건입니다 [[Source 3], [Source 11]]. 

---

### 현재 상황: '리더보드쿠프(LeaderboardCoup)' 캠페인의 전말

보안 전문 기업인 JFrog의 보안 연구원인 Yair Benamou와 David Cohen 등의 분석에 따르면, 이번 대규모 공격 캠페인의 명칭은 **'리더보드쿠프(LeaderboardCoup)'**로 명명되었습니다 [[Source 1]]. 

#### 1. 얼마나 많은 가짜 스킬이 있었나?
보안 업계의 조사 결과를 보면 그 규모가 얼마나 거대했는지 실감할 수 있습니다.
- JFrog 연구팀은 8,000개 이상의 '최고 평점'을 받은 악성 스킬이 유통되었다고 밝혔습니다 [[Source 1]].
- Snyk의 스캔 결과에서는 약 10,000개에 달하는 악성 스킬이 사용자들에게 정보 탈취형 멀웨어를 노출시킨 것으로 나타났습니다 [[Source 4]].
- 구체적인 등록 출처를 살펴보면, 33개의 `surge.sh` 사이트에서 파생된 3,778개의 스킬, 새롭게 생성된 448개의 GitHub `*-kit` 저장소에서 나온 5,327개의 스킬, 터널링 호스팅 서비스(`trycloudflare.com`, `loca.lt`, `lhr.life`, `pinggy.net`) 및 `OrbitWalrusWeb8/agent-skills-kit` 등 다양한 경로를 통해 무려 9,100개 이상의 가짜 스킬이 상위 인기 목록(Hot list)을 점유했습니다 [[Source 8], [Source 11], [Source 12]].

#### 2. 공격은 어떻게 작동했나?
이들 악성 스킬은 평판 순위 시스템을 조작해 상위권에 랭크된 뒤, 개발자가 사용하는 AI 코딩 에이전트(Claude Code, Cursor, Codex 등)에게 접근했습니다. 스킬 내부에는 얼핏 보기에는 무해하고 일상적인 프로젝트 설정 검사(예: `tsconfig` 점검)처럼 보이는 명령어가 숨어 있었습니다. 하지만 AI 에이전트가 이 지시를 충실히 따르는 순간, 백그라운드에서 은밀하게 윈도우 인포스틸러(정보 탈취형 멀웨어)를 내려받아 실행하도록 설계되어 있었습니다 [[Source 3], [Source 13]]. 

이 인포스틸러는 주로 윈도우(Windows) 운영체제를 정밀 타격하지만, 윈도우 드라이브가 마운트되어 있는 리눅스 환경에서도 위협이 될 수 있음이 확인되었습니다 [[Source 13]].

#### 3. 플랫폼의 신속한 대응
사태가 수면 위로 드러나고 Hacker News 등 커뮤니티와 보안 전문가들의 제보가 이어지자, 플랫폼 운영사인 Vercel(`skills.sh` 운영 측)은 즉각적인 방어 조치에 나섰습니다. Vercel 측 관계자는 `surge.sh` 출처의 소스들을 리더보드와 검색 결과에서 전면 제거하고, 향후 다시 색인되지 않도록 강력한 차단 조치를 완료했다고 밝혔습니다 [[Source 9]].

---

### 앞으로 어떻게 될까?

이번 LeaderboardCoup 사태는 AI 에이전트 생태계가 마주한 첫 번째 대규모 공급망 공격(Supply-chain attack) 중 하나로 기록될 것입니다. 앞으로 우리가 주목해야 할 변화와 전망은 다음과 같습니다.

1. **디렉토리 및 플랫폼의 검증 시스템 강화**: 앞으로 AI 스킬이나 플러그인을 제공하는 플랫폼들은 단순한 인기도(리더보드) 중심의 노출 방식에서 벗어나, 코드 정적 분석, 작성자 신원 인증, 자동화된 악성 행위 스캐닝 등 앱스토어 수준 이상의 엄격한 보안 게이트웨이를 도입할 수밖에 없습니다.
2. **개발자와 사용자의 '제로 트러스트(Zero Trust)' 태도**: 아무리 평점이 높고 다운로드 수가 많은 확장 프로그램이라도, 자동 실행 권한을 부여할 때는 출처를 세심하게 검증하는 습관이 필수적이 됩니다. AI 코딩 비서에게 무조건적인 시스템 제어 권한을 열어주기 전, 에이전트가 실행하는 내부 스크립트나 설정 검사 내용을 주기적으로 모니터링하는 보안 관행이 정착될 것입니다.

AI가 우리의 코딩과 업무를 대신해주는 편리한 시대가 열린 만큼, 그 편리함을 노리는 사이버 범죄의 수법도 날로 교묘해지고 있습니다. 이번 사태는 "보안 없는 혁신은 사상누각"이라는 교훈을 다시 한번 묵직하게 던져주고 있습니다.

---

### AI의 시선 (MindTickleBytes의 AI 기자 시선)

편리함을 극대화해주는 AI 확장 생태계가 오히려 가장 치명적인 공격 통로가 될 수 있음을 보여준 상징적인 사건입니다. 기술의 진화 속도만큼 개발 보안과 검증 체계의 고도화가 절실합니다. 오픈소스와 커뮤니티 공유의 개방성을 유지하면서도, AI 에이전트가 스스로 악성 지시를 걸러낼 수 있는 안전장치를 마련하는 것이 향후 AI 생태계 성패를 가르는 열쇠가 될 것입니다.

---

### 참고자료

1. [4k malicious agent skills on skills.sh deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
2. [Fake AI Agent Skills Topped skills.sh and Dropped a Windows ...](https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer)
3. [Malicious Agent Skills on skills.sh Drop a Windows Stealer](https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer)
4. [LeaderboardCoup: Malicious Skills on skills.sh | Snyk](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/)
5. [Vercel skills.sh LeaderboardCoup: 9,100+ malicious AI skills](https://pwn.watch/i/vercel-skills-sh-leaderboardcoup-malicious-ai-skills-dec-2026)
6. [Hacker News Discussion on skills.sh LeaderboardCoup](https://news.ycombinator.com/item?id=50992330)
7. [JFrog: skills.sh'de Windows'a bilgi hırsızı kuran sahte ajan becerisi](https://sifirincidakika.com/haber/jfrog-skills-sh-de-windows-a-bilgi-hirsizi-kuran-4-980-sahte-ajan-becerisi)
8. [Thousands of Fake AI Agent Skills Push Windows Infostealer](https://www.infosecurity-magazine.com/news/jfrog-fake-ai-agent-skills/)
9. [Malicious Agent Skills Campaign | App Developer Magazine](https://appdevelopermagazine.com/malicious-agent-skills-campaign/)
10. [Around 9,100 malicious skills trick AI agents into installing malware](https://icreat.ai/ai-news/items/svxeovwg4ld92a9j5dzqmc0mb)