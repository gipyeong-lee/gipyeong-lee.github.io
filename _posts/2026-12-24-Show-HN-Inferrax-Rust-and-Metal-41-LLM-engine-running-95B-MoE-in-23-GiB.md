---
layout: post
title: "맥북에서 950억 개 매개변수의 거대 AI를 돌린다고? ‘인페랙스(Inferrax)’가 보여주는 로컬 AI의 미래"
description: "애플 실리콘 맥북에서 95B MoE 거대 언어 모델을 단 23GiB 메모리로 구동하는 오픈소스 엔진 인페랙스(Inferrax)의 원리와 의미를 쉽게 알아봅니다."
summary: "러스트와 네이티브 메탈 4.1로 구축된 인페랙스(Inferrax)는 파이썬이나 무거운 런타임 없이도 애플 실리콘 맥북에서 95B MoE 모델을 23GiB 메모리만으로 구동해 로컬 AI의 한계를 뛰어넘고 있습니다."
tags: [AI, AppleSilicon, Rust, Metal, LocalLLM, Inferrax, MoE]
image: 2026-12-24-Show-HN-Inferrax-Rust-and-Metal-41-LLM-engine-running-95B-MoE-in-23-GiB.jpg
image_alt: "애플 실리콘 맥북 화면에 고성능 AI 엔진 인페랙스가 실행되는 모습을 형상화한 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "인페랙스는 무거운 클라우드 인프라 의존성에서 벗어나 개인이 가진 하드웨어의 잠금을 해제하는 로컬 AI의 중요한 변곡점입니다."
quiz:
- question: 인페랙스(Inferrax)가 구동하는 대상 하드웨어 환경은 무엇인가요?
  choices: [윈도우 및 엔비디아 GPU, 애플 실리콘(Apple Silicon) 및 macOS, 리눅스 클러스터 서버]
  answer: 1
  explanation: 인페랙스는 애플 실리콘(Apple Silicon)과 macOS 환경에 특화되어 네이티브 메탈 4.1 등으로 구축된 추론 엔진입니다 [출처 9, 출처 12].
- question: 인페랙스가 기존 MLX 런타임 대비 95B MoE 모델을 실행할 때 보여준 메모리 사용량의 특징은 무엇인가요?
  choices: [기존 대비 2배 이상의 메모리 필요, 표준 MLX의 절반 수준인 약 23GiB로 압축, 메모리 사용량에 변화 없음]
  answer: 1
  explanation: 인페랙스는 슬랩 메모리 관리와 양자화 기법을 통해 표준 MLX(42.62GiB)의 절반 수준인 약 23.19GiB의 통합 메모리만으로 모델을 구동합니다 [출처 9, 출처 15].
- question: 인페랙스가 체크포인트를 읽을 때 거치지 않는 구성 요소가 아닌 것은?
  choices: [파이썬(Python), 메모리 맵(mmap), 라마닷씨피피(llama.cpp)]
  answer: 1
  explanation: 인페랙스는 파이썬, MLX 런타임, llama.cpp 등을 거치지 않고 읽기 전용 mmap을 통해 안전텐서(SafeTensors) 체크포인트를 직접 읽습니다 [출처 9, 출처 15].
lang: ko
ref: 2026-12-24-Show-HN-Inferrax-Rust-and-Metal-41-LLM-engine-running-95B-MoE-in-23-GiB
audio: 2026-12-24-Show-HN-Inferrax-Rust-and-Metal-41-LLM-engine-running-95B-MoE-in-23-GiB.mp3
permalink: /2026/12/24/Show-HN-Inferrax-Rust-and-Metal-41-LLM-engine-running-95B-MoE-in-23-GiB/
---

상상해보세요. 커피숍에 앉아 노트북으로 업무를 보고 있습니다. 와이파이 연결은 끊겨 있고, 비싼 클라우드 AI 서비스에 매달 구독료를 내지 않아도 내 노트북 안에서 지구상 최상위권 성능의 거대 인공지능이 즉시 답변을 쏟아냅니다. 보안이 철저해야 하는 기업 기밀 문서나 개인 일기를 클라우드 서버로 보낼 필요 없이, 내 맥북 안에서 모든 것이 안전하게 처리되는 세상 말입니다.

최근 개발자 커뮤니티인 하커 뉴스(Hacker News)와 기술 블로그 생태계를 뜨겁게 달군 **인페랙스(Inferrax, 애플 실리콘 전용 고성능 AI 추론 엔진)**의 등장으로, 이 상상은 더 이상 영화 속 이야기가 아니게 되었습니다 [출처 9, 출처 12]. 무려 950억 개에 달하는 매개변수를 가진 거대 인공지능을 평범한 맥북의 메모리 절반 수준인 단 23GiB(기비바이트)만 사용해 구동해 낸 이 기술은 로컬 AI(내 기기에서 직접 구동하는 AI)의 지형을 완전히 흔들고 있습니다 [출처 9, 출처 13].

도대체 인페랙스란 무엇이며, 어떻게 이 거대한 AI를 작은 노트북에 쏙 집어넣을 수 있었을까요? 차근차근 그 비밀을 풀어보겠습니다.

---

## 1. 이게 왜 중요한가요? (Why It Matters)

지금까지 우리는 AI를 쓰려면 대형 테크 기업의 클라우드 서버에 접속해야 했습니다. 챗GPT나 클로드 같은 서비스가 대표적입니다. 하지만 이러한 클라우드 방식에는 우리 삶에 와닿는 세 가지 큰 장벽이 있습니다. 첫째는 **비용과 프라이버시 문제**입니다. 매번 서버로 데이터를 전송해야 하므로 민감한 개인정보나 기업 보안 문서를 다루기 어렵고, API 호출 비용이 계속해서 누적됩니다. 둘째는 **속도와 의존성**입니다. 인터넷 연결이 불안정하거나 끊기면 AI는 곧바로 무용지물이 됩니다.

셋째는 **하드웨어의 비효율성**입니다. 흔히 '70B'나 '95B'처럼 수백억, 수천억 개의 파라미터(Parameter, AI가 학습하고 판단하는 데 사용하는 조절 가능한 숫자값)를 가진 대형 모델은 엔비디아의 고성능 서버용 그래픽카드나 수많은 메모리가 달린 전문가용 장비에서나 돌아가는 '그림의 떡'이었습니다 [출처 19, 출처 20]. 애플 실리콘(Apple Silicon, 애플이 자체 설계한 맥용 프로세서 칩) 맥북 프로를 가진 사용자라 하더라도, 기존의 무거운 소프트웨어 층위(파이썬 인터프리터, 복잡한 런타임 등)를 거치다 보면 메모리 부족에 허덕이며 앱이 튕기기 일쑤였습니다 [출처 9, 출처 15].

인페랙스는 이 모든 판을 뒤흔듭니다. 러스트(Rust, 메모리 안전성과 압도적인 실행 속도를 자랑하는 프로그래밍 언어)와 애플의 그래픽 API인 네이티브 메탈 4.1(Native Metal 4.1, 애플 기기 내부의 그래픽 연산 장치를 직접 제어하여 성능을 극대화하는 기술)을 바탕으로 밑바닥부터 새로 설계되었습니다 [출처 9, 출처 14]. 파이썬이나 복잡한 중간 다리 역할을 하는 소프트웨어를 싹 다 도려내고, 기기 시스템과 직접 소통하도록 만든 것입니다 [출처 9]. 

쉽게 말해, 경주용 스포츠카를 운전할 때 불필요한 장치와 짐을 모두 내려놓고 엔진과 타이어만 남겨 극한의 연비와 속도를 뽑아낸 것과 같습니다. 이 혁신 덕분에 일반 맥북 사용자도 거대 모델을 손에 쥐게 되었습니다.

---

## 2. 쉽게 이해하기 (The Explainer)

인페랙스의 기술적 성취를 깊이 이해하려면 두 가지 핵심 개념을 짚어봐야 합니다. 첫째는 **MoE(Mixture of Experts, 혼합 전문가 모델)** 구조이고, 둘째는 **메모리 최적화 및 직접 접근 방식**입니다.

### 비유로 이해하는 MoE: 도서관의 전문 사서 팀

우리가 흔히 아는 거대한 AI 모델은 질문을 받을 때마다 모델 전체(모든 두뇌 세포)를 100% 가동합니다. 이는 마치 간단한 요리 질문을 물어봤는데 전 세계 모든 요리사 100명을 전부 불러 모아 회의를 시키는 것과 같습니다. 당연히 전력과 시간이 엄청나게 듭니다.

반면 **MoE(혼합 전문가 모델)**는 AI 내부를 여러 명의 '전문가 그룹'으로 쪼개 놓은 형태입니다 [출처 21]. 예를 들어 요리 질문이 오면 요리 전문가 몇 명만 출동하고, 코딩 질문이 오면 프로그래밍 전문가들만 활성화됩니다. 이번에 인페랙스가 구동한 미스트랄 5(Mistral 5, 95B-A7B MoE) 모델은 전체 매개변수가 950억 개에 달하지만, 실제로 한 번 토큰을 처리할 때 활성화되는 부피는 훨씬 작아 효율적으로 작동합니다 [출처 9, 출처 15].

### 메모리 직거래와 압축의 기술: 책을 통째로 눈으로 읽기

그렇다면 이 거대한 95B MoE 모델을 어떻게 단 23GiB의 메모리에 구동할 수 있었을까요? 평소 표준 MLX(애플 실리콘 전용 머신러닝 프레임워크) 환경에서 이 모델을 돌리려면 약 42.62GiB의 메모리가 필요했습니다 [출처 15]. 

인페랙스는 여기서 두 가지 강력한 무기를 꺼내 들었습니다.
1. **읽기 전용 mmap(Memory-Mapped Files, 파일을 메모리에 직접 매핑하여 복사 과정을 없애는 기술)**을 사용하여, 파이썬이나 무거운 런타임을 거치지 않고 저장장치에 있는 모델 체크포인트를 메모리에 곧바로 투명하게 연결했습니다 [출처 9, 출처 15]. 중간에 데이터를 이리저리 복사하느라 낭비되는 메모리가 원천 차단됩니다.
2. **SLRU 슬랩(SLRU slabs)과 MXFP4(4비트 미세 양자화 기술)**를 결합하여 데이터의 덩치를 획기적으로 줄였습니다 [출처 10]. 

비유하자면 이렇습니다. 원본 책이 1,000페이지짜리 대형 백과사전이라면, 일반적인 프로그램은 이 책을 복사기로 복사해서 책상 위에 여러 권 쌓아두고 읽습니다. 자리가 턱없이 부족할 수밖에 없습니다. 반면 인페랙스는 책을 복사하지 않고, 책장에 꽂힌 채로 투명한 유리창(mmap) 너머로 페이지를 눈으로 즉시 읽어내며, 글자 자체를 압축된 암호(MXFP4 양자화)로 아주 촘촘하게 기록해 두어 최소한의 공간만 차지하게 만드는 것입니다.

그 결과, 최신 M5 Pro 칩이 탑재된 애플 실리콘 환경에서 표준 MLX 방식이 42.62GiB를 쓸 때, 인페랙스는 단 **23.19GiB**만 소모하면서 따뜻한 캐시 기준 초당 160.1개(160.1 tok/s)라는 놀라운 토큰 처리 속도를 기록했습니다 [출처 15].

---

## 3. 현재 상황 (Where We Stand)

인페랙스는 현재 오픈소스 프로젝트로 공개된 초기 버전(v0.1.0)이며 MIT 라이선스를 따릅니다 [출처 14]. 하지만 이미 전 세계 개발자들의 폭발적인 관심을 받으며 가파르게 성장하고 있습니다. 현재 시점에서 인페랙스가 지닌 명확한 특징과 한계는 다음과 같습니다.

- **지원되는 모델의 범위**: 아직 세상의 모든 AI 모델을 지원하지는 않습니다. 현재는 **Mistral Large 5, Qwen4 MoE, Qwen3.5/Qwen3-Next** 등 세 가지 주요 모델 가족만 구현되어 있습니다 [출처 12].
- **하드웨어 제약**: 철저하게 **애플 실리콘 및 macOS 환경**에만 국한되어 있습니다 [출처 12]. 최신 M5 칩에서는 네이티브 메탈 4.1(Metal 4.1 NAX) 기능이 활성화되며, M1부터 M4 칩의 경우 메탈 3(Metal 3) 폴백(대체 작동) 형태로 지원됩니다 [출처 12]. 개발자 본인은 M5 맥스(40코어 GPU, 64GiB 통합 메모리, macOS 27.3) 환경을 기준으로 벤치마크를 진행했으며, 다른 M1~M4 프로/맥스 기기에서의 사용자 피드백을 수집하고 있는 단계입니다 [출처 9, 출처 12].
- **서버 기능 내장**: 인페랙스는 단순한 추론 엔진일 뿐만 아니라, **OpenAI 및 Anthropic 호환 HTTP/SSE 서버** 기능까지 밑바닥부터 러스트로 직접 구현되어 있습니다 [출처 9, 출처 14]. 즉, 기존에 OpenAI API 규격에 맞춰 작성된 애플리케이션이나 클라이언트가 있다면, 코드 수정 거의 없이 로컬에서 돌아가는 인페랙스 서버와 바로 연동할 수 있습니다.

---

## 4. 앞으로 어떻게 될까? (What's Next)

인페랙스의 등장은 로컬 AI 생태계에 시사하는 바가 매우 큽니다. 앞으로 우리가 주목해야 할 변화는 크게 두 가지입니다.

첫째, **하드웨어 업그레이드 문턱의 재정의**입니다. 지금까지는 거대 모델을 로컬에서 돌리려면 수백만 원이 넘는 최고급 워크스테이션이나 서버용 맥북을 사야만 했습니다. 하지만 인페랙스처럼 메모리 효율을 극단적으로 끌어올리는 엔진이 보편화되면, 상대적으로 보급형인 24GiB~36GiB 대역의 맥북 프로에서도 95B 수준의 거대 모델을 품을 수 있게 됩니다 [출처 12]. 개인 사용자의 하드웨어 선택지가 넓어지는 셈입니다.

둘째, **파이썬 중심 생태계의 대안 제시**입니다. AI 연구와 프로토타이핑은 여전히 파이썬이 지배하고 있지만, 실제 프로덕션 환경이나 온디바이스(On-Device, 기기 내장형) 배포에서는 러스트 기반의 가볍고 빠른 네이티브 엔진들이 점차 영역을 넓혀갈 것입니다. 파이썬 런타임의 무거운 갑옷을 벗어던진 순수 러스트와 메탈의 조합이 얼마나 더 많은 모델로 확장될지가 향후 관건입니다 [출처 9].

사용자 입장에서는 클라우드 요금 부담과 데이터 유출 걱정에서 벗어나, 내 주머니 속 맥북 안에서 거대한 지능을 온전히 소유하는 시그널이 더욱 선명해지고 있습니다.

---

## AI의 시선 (MindTickleBytes의 AI 기자 시선)

인페랙스의 등장은 AI 산업이 '얼마나 더 거대한 클라우드 서버를 빌릴 것인가'에서 '어떻게 내 손안의 하드웨어 한 방울까지 쥐어짤 것인가'로 패러다임이 이동하고 있음을 보여줍니다. 무거운 추상화 계층을 걷어내고 기기의 철판까지 파고드는 엔지니어링의 미학은 언제나 경이롭습니다. 앞으로 클라우드에 종속되지 않는 진정한 의미의 '내 손안의 지능'이 얼마나 빠르게 대중화될지 자못 기대가 큽니다.

---

## 참고자료

1. [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex) [출처 1]
2. [Inferrax: Native Rust & Metal 4.1 LLM Engine for Apple Silicon](https://github.com/erfanzar/inferrax) [출처 9]
3. [Inferrax in Rust & Metal 4.1: Running 95B MoE Models in 23.19 ...](https://pirouter.ai/blog/inferrax-rust-metal-95b-moe-apple-silicon) [출처 10]
4. [Inferrax Apple Silicon: 95B MoE in 23GB RAM - elsolitario.org](https://elsolitario.org/en/2026/12/23/inferrax-run-95b-moe-23gb-ram/) [출처 11]
5. [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B ...](https://news.ycombinator.com/item?id=51022963) [출처 12]
6. [Inferrax 2026: Rust Metal engine runs 95B MoE in 23 GiB](https://xerj.org/science/inferrax-rust-metal-llm-engine) [출처 13]
7. [Building a Rust + Metal 4.1 LLM Engine That Runs a 95B-A7B ...](https://dev.to/erfan_zarechavoshi/building-a-rust-metal-41-llm-engine-that-runs-a-95b-a7b-moe-in-23-gib-ram-on-apple-silicon-185k) [출처 14]
8. [Inferrax Rust/Metal engine fits 95B Mistral in 23 GiB on M5 ...](https://aiweekly.co/alerts/inferrax-rustmetal-engine-fits-95b-mistral-in-23-gib-on-m5-pro) [출처 15]
9. [Show | HackerNews](https://news.ycombinator.com/show) [출처 16]
10. [hckrnews - HackerNews sorted by time](https://hckrnews.com/) [출처 17]
11. [Ollama · Run AI models locally and in the cloud](https://ollama.com/) [출처 18]
12. [THIS is the REAL DEAL for local LLMs - YouTube](https://www.youtube.com/watch?v=3XCunZqvVDA) [출처 19]
13. [Гайд по выбору размера LLM (30B-230B) под ваше... | AiManual](https://ai-manual.ru/article/kakie-razmeryi-modelej-30b-70b-120b-230b-podhodyat-dlya-kakogo-oborudovaniya-gajd-po-vyiboru-dlya-lokalnogo-zapuska/) [출처 20]
14. [Два MoE-монстра на одной машине: запускаем... — AI на vc.ru](https://vc.ru/ai/2883646-sravnenie-lokalnykh-moe-modeley-qwen3-i-gemma) [출처 21]