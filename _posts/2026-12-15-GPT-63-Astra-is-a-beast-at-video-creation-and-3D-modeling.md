---
layout: post
title: "AI가 동영상을 만들고 3D 게임까지 뚝딱? 오픈에이아이의 신작 GPT-6.3 아스트라(Astra) 파헤치기"
description: "오픈에이아이의 최신 추론 모델 GPT-6.3 아스트라(Astra)가 영상 제작과 3D 모델링, 코딩에서 보여주는 놀라운 능력을 쉽게 알아봅니다."
summary: "오픈에이아이의 최신 플래그십 추론 모델 GPT-6.3 아스트라(Astra)는 100만 토큰이 넘는 맥락 이해력과 코딩 능력을 바탕으로 애니메이션 영상, 3D 게임, 정교한 블렌더 모델링까지 완벽하게 소화해내며 주목받고 있습니다."
tags: [AI, GPT-6.3, Astra, OpenAI, 3D모델링, 동영상생성]
image: 2026-12-15-GPT-63-Astra-is-a-beast-at-video-creation-and-3D-modeling.jpg
image_alt: "오픈에이아이의 GPT-6.3 아스트라 모델이 3D 그래픽과 영상 편집 화면을 배경으로 빛나고 있는 모습을 나타낸 개념적 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "GPT-6.3 아스트라는 단순한 텍스트 답변을 넘어 코드를 통해 영상과 3D 공간을 설계하는 에이전트 시대의 새로운 기준을 제시하고 있습니다."
quiz:
  - question: "GPT-6.3 아스트라(Astra)가 영상을 제작하는 핵심 방식은 무엇인가요?"
    choices: ["전용 동영상 생성 모델 소라(Sora)를 그대로 사용", "코드 작성과 정적 이미지 생성 모델을 결합하여 생성", "웹캠으로 실시간 촬영하여 편집"]
    answer: 1
    explanation: "오픈에이아이가 이전의 동영상 생성 모델 소라를 은퇴시킨 후, 아스트라는 코딩과 정적 이미지 생성 모델을 조합하여 애니메이션 영상을 만들어냅니다."
  - question: "GPT-6.3 아스트라의 최대 맥락(Context) 처리 용량은 얼마인가요?"
    choices: ["10만 토큰", "50만 토큰", "105만 토큰(1.05M-Context)"]
    answer: 2
    explanation: "GPT-6.3 아스트라(GPT-6.3 Astra)는 1.05M-Context의 거대한 추론 용량을 갖추어 복잡한 프로젝트와 긴 작업도 완벽하게 지원합니다."
  - question: "Terminal-Bench 4.1 평가에서 GPT-6.3 아스트라가 기록한 점수는 얼마인가요?"
    choices: ["67.3%", "65.8%", "79.1%"]
    answer: 0
    explanation: "Terminal-Bench 4.1에서 GPT-6.3 아스트라는 67.3%를 기록하며 경쟁 모델인 Claude Fable 5.2(65.8%)를 앞질렀습니다."
lang: ko
ref: 2026-12-15-GPT-63-Astra-is-a-beast-at-video-creation-and-3D-modeling
audio: 2026-12-15-GPT-63-Astra-is-a-beast-at-video-creation-and-3D-modeling.mp3
permalink: /2026/12/15/GPT-63-Astra-is-a-beast-at-video-creation-and-3D-modeling/
---

상상해보세요. 아침에 출근해 컴퓨터 앞에 앉아 AI 비서에게 "우리 회사의 새로운 프로젝트 소개 영상을 멋지게 만들어줘. 그리고 메인 캐릭터가 등장하는 3D 게임 시제품도 하나 짜줘"라고 가볍게 말합니다. 잠시 후, AI는 단 몇 초 만에 정교한 애니메이션 영상과 물리 법칙이 적용된 3D 게임 화면을 척척 내놓습니다. 과거에는 수십 명의 개발자와 디자이너가 매달려야 했던 일이 이제 하나의 AI 모델 안에서 순식간에 일어나는 세상이 성큼 다가왔습니다.

오픈에이아이(OpenAI)가 2026년 12월 11일 전격 공개한 플래그십 추론 모델 **GPT-6.3 아스트라(Astra, 복잡한 문제 해결과 논리적 사고에 특화된 차세대 AI 구조)**는 바로 이러한 상상을 현실로 만들어주는 괴물 같은 성능으로 전 세계 기술 생태계를 놀라게 하고 있습니다 [스니펫: [Source 3]](https://kie.ai/gpt-6-3-astra). 직전 버전인 GPT-6.2 아스트라의 바통을 이어받아 탄생한 이 모델은 단순한 챗봇의 영역을 완전히 뛰어넘어, 영상 제작과 3D 공간 디자인, 고난도 코딩 분야에서 그야말로 '치트키' 같은 존재로 자리 잡았습니다 [스니펫: [Source 3]](https://kie.ai/gpt-6-3-astra).

---

## 이게 왜 중요한가요?

우리가 매일 사용하는 스마트폰이나 인터넷 서비스 뒤에는 수많은 전문가들의 피와 땀이 숨어 있습니다. 유튜브에 올릴 세련된 애니메이션을 만들거나, 메타버스 공간에 들어갈 3D 그래픽을 구현하고, 복잡한 컴퓨터 프로그램을 작성하는 일은 전문 지식과 막대한 시간이 소요되는 고단한 작업이었습니다.

하지만 GPT-6.3 아스트라의 등장으로 이 장벽이 무너지기 시작했습니다. 이 모델은 전문가 수준의 코딩 능력과 시각적 디자인 이해도를 동시에 갖추고 있어, 일반 사용자나 소상공인, 기획자들도 아이디어만 있으면 프로급 결과물을 손쉽게 만들어낼 수 있는 길을 열어주었습니다 [스니펫: [Source 3]](https://kie.ai/gpt-6-3-astra), [스니펫: [Source 6]](https://openrouter.ai/openai/gpt-6.3-astra). 특히 복잡한 프로젝트를 수 시간 동안 스스로 점검하고 수정하며 협업하는 능력이 뛰어나, 엔지니어링과 크리에이티브 산업 전반의 비용과 시간을 혁신적으로 줄여줄 것으로 기대를 모으고 있습니다 [스니펫: [Source 6]](https://openrouter.ai/openai/gpt-6.3-astra), [스니펫: [Source 7]](https://developers.openai.com/api/docs/models/gpt-6-3-astra).

---

## 쉽게 이해하기: 아스트라는 어떻게 움직이나요?

쉽게 말해서, GPT-6.3 아스트라는 '오케스트라 지휘자'에 비유할 수 있습니다. 과거의 AI가 악기를 하나씩 연주하는 수준이었다면, 아스트라는 수십 개의 악기와 연주자(코드, 이미지 생성, 비디오 분석 등)를 한데 묶어 완벽한 교향곡을 연주해 냅니다.

여기서 아주 흥미로운 지점이 있습니다. 오픈에이아이는 이전 가상 세계와 영상 제작을 담당하던 전용 동영상 생성 모델 '소라(Sora)'를 올해 초 은퇴시켰습니다 [스니펫: [Source 1]](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/). 그렇다면 소라가 사라진 지금, 아스트라는 어떻게 화려한 애니메이션 영상을 만들어내는 것일까요? 

정답은 **'코드'와 '정적 이미지 생성 모델'의 결합**에 있습니다 [스니펫: [Source 1]](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/). 아스트라는 직접 움직이는 영상을 무작위로 그려내는 대신, 화면에 무엇이 어떻게 배치되어야 하는지 정교한 코드를 짜고 정지된 이미지를 조합하여 한 편의 유기적인 애니메이션 영상을 완성해 냅니다 [스니펫: [Source 1]](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/). 

또 다른 비유를 들어볼까요? 마치 백종원 요리연구가가 주방에서 레시피(코드)와 신선한 식재료(이미지)를 능숙하게 조합해 단 몇 분 만에 최고급 요리를 뚝딱 만들어내는 것과 같습니다. 아스트라는 비디오의 길이를 스스로 확인하고, 오디오 신호나 목소리 타이밍을 귀 기울여 들은 뒤, 단 반 초짜리 찰나의 순간을 정확히 찾아내어 정밀한 비디오 분석(video_read) 호출을 실행합니다 [스니펫: [Source 4]](https://flaviocopes.com/gpt-6-3-astra/). 실제로 한 실험에서는 8,878개의 입력 토큰과 779개의 출력 토큰을 사용해 단 25.9초 만에 복잡한 비디오 분석 작업을 완벽하게 마쳤으며, 비용은 고작 10센트(약 130원) 남짓에 불과했습니다 [스니펫: [Source 4]](https://flaviocopes.com/gpt-6-3-astra/).

---

## 현재 상황: 어디까지 와 있나?

현재 GPT-6.3 아스트라는 다양한 테스트와 실제 필드에서 그 진가를 유감없이 발휘하고 있습니다. 

1. **3D 모델링과 블렌더(Blender, 전문 3D 그래픽 제작 프로그램) 제어**: 
   최근 AI 모델들(GPT-6.3 아스트라, GPT-6.2 솔, GPT-6.1 테라, 루나 등)이 동일한 조건에서 블렌더를 이용해 V8 엔진 내부 구조(cutaway)와 구슬이 굴러가는 루프 공장 같은 복잡한 기계 장치를 똑같이 만들어내는 경연이 펼쳐졌습니다 [스니펫: [Source 2]](https://www.youtube.com/watch?v=cvVTDXXagVA). 아스트라는 이 과정에서 카메라 시점을 정교하게 맞추고 구조물의 물리적 완성도를 높이며 강력한 공간 이해력을 입증했습니다 [스니펫: [Source 2]](https://www.youtube.com/watch?v=cvVTDXXagVA).
2. **3D 게임 제작**: 
   스폰(Spawn) 플랫폼에서는 아스트라가 단 하나의 명령(프로ンプ트)만으로 파괴 물리 엔진이 적용된 3D 게임 '애프터쇼크(Aftershock)'를 스스로 조립해 화제를 모았습니다 [스니펫: [Source 11]](https://vc.ru/ai/3316---
layout: post
title: "AI가 동영상을 만들고 3D 게임까지 뚝딱? 오픈에이아이의 신작 GPT-6.3 아스트라(Astra) 파헤치기"
description: "오픈에이아이의 최신 추론 모델 GPT-6.3 아스트라(Astra)가 영상 제작과 3D 모델링, 코딩에서 보여주는 놀라운 능력을 쉽게 알아봅니다."
summary: "오픈에이아이의 최신 플래그십 추론 모델 GPT-6.3 아스트라(Astra)는 100만 토큰이 넘는 맥락 이해력과 코딩 능력을 바탕으로 애니메이션 영상, 3D 게임, 정교한 블렌더 모델링까지 완벽하게 소화해내며 주목받고 있습니다."
tags: [AI, GPT-6.3, Astra, OpenAI, 3D모델링, 동영상생성]
image: 2026-12-15-GPT-63-Astra-is-a-beast-at-video-creation-and-3D-modeling.jpg
image_alt: "오픈에이아이의 GPT-6.3 아스트라 모델이 3D 그래픽과 영상 편집 화면을 배경으로 빛나고 있는 모습을 나타낸 개념적 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "GPT-6.3 아스트라는 단순한 텍스트 답변을 넘어 코드를 통해 영상과 3D 공간을 설계하는 에이전트 시대의 새로운 기준을 제시하고 있습니다."
quiz:
  - question: "GPT-6.3 아스트라(Astra)가 영상을 제작하는 핵심 방식은 무엇인가요?"
    choices: ["전용 동영상 생성 모델 소라(Sora)를 그대로 사용", "코드 작성과 정적 이미지 생성 모델을 결합하여 생성", "웹캠으로 실시간 촬영하여 편집"]
    answer: 1
    explanation: "오픈에이아이가 이전의 동영상 생성 모델 소라를은퇴시킨 후, 아스트라는 코딩과 정적 이미지 생성 모델을 조합하여 애니메이션 영상을 만들어냅니다."
  - question: "GPT-6.3 아스트라의 최대 맥락(Context) 처리 용량은 얼마인가요?"
    choices: ["10만 토큰", "50만 토큰", "105만 토큰(1.05M-Context)"]
    answer: 2
    explanation: "GPT-6.3 아스트라(GPT-6.3 Astra)는 1.05M-Context의 거대한 추론 용량을 갖추어 복잡한 프로젝트와 긴 작업도 완벽하게 지원합니다."
  - question: "Terminal-Bench 4.1 평가에서 GPT-6.3 아스트라가 기록한 점수는 얼마인가요?"
    choices: ["67.3%", "65.8%", "79.1%"]
    answer: 0
    explanation: "Terminal-Bench 4.1에서 GPT-6.3 아스트라는 67.3%를 기록하며 경쟁 모델인 Claude Fable 5.2(65.8%)를 앞질렀습니다."
lang: ko
ref: 2026-12-15-GPT-63-Astra-is-a-beast-at-video-creation-and-3D-modeling
---

상상해보세요. 아침에 출근해 컴퓨터 앞에 앉아 AI 비서에게 "우리 회사의 새로운 프로젝트 소개 영상을 멋지게 만들어줘. 그리고 메인 캐릭터가 등장하는 3D 게임 시제품도 하나 짜줘"라고 가볍게 말합니다. 잠시 후, AI는 단 몇 초 만에 정교한 애니메이션 영상과 물리 법칙이 적용된 3D 게임 화면을 척척 내놓습니다. 과거에는 수십 명의 개발자와 디자이너가 매달려야 했던 일이 이제 하나의 AI 모델 안에서 순식간에 일어나는 세상이 성큼 다가왔습니다.

오픈에이아이(OpenAI)가 2026년 12월 11일 전격 공개한 플래그십 추론 모델 **GPT-6.3 아스트라(Astra, 복잡한 문제 해결과 논리적 사고에 특화된 차세대 AI 구조)**는 바로 이러한 상상을 현실로 만들어주는 괴물 같은 성능으로 전 세계 기술 생태계를 놀라게 하고 있습니다 [스니펫: [Source 3]](https://kie.ai/gpt-6-3-astra). 직전 버전인 GPT-6.2 아스트라의 바통을 이어받아 탄생한 이 모델은 단순한 챗봇의 영역을 완전히 뛰어넘어, 영상 제작과 3D 공간 디자인, 고난도 코딩 분야에서 그야말로 '치트키' 같은 존재로 자리 잡았습니다 [스니펫: [Source 3]](https://kie.ai/gpt-6-3-astra).

---

## 이게 왜 중요한가요?

우리가 매일 사용하는 스마트폰이나 인터넷 서비스 뒤에는 수많은 전문가들의 피와 땀이 숨어 있습니다. 유튜브에 올릴 세련된 애니메이션을 만들거나, 메타버스 공간에 들어갈 3D 그래픽을 구현하고, 복잡한 컴퓨터 프로그램을 작성하는 일은 전문 지식과 막대한 시간이 소요되는 고단한 작업이었습니다. 비유하자면, 거대한 모자이크 타일을 하나씩 수작업으로 맞추는 것만큼이나 인내심이 필요한 일이었습니다.

하지만 GPT-6.3 아스트라의 등장으로 이 장벽이 무너지기 시작했습니다. 이 모델은 전문가 수준의 코딩 능력과 시각적 디자인 이해도를 동시에 갖추고 있어, 일반 사용자나 소상공인, 기획자들도 아이디어만 있으면 프로급 결과물을 손쉽게 만들어낼 수 있는 길을 열어주었습니다 [스니펫: [Source 3]](https://kie.ai/gpt-6-3-astra), [스니펫: [Source 6]](https://openrouter.ai/openai/gpt-6.3-astra). 특히 복잡한 프로젝트를 수 시간 동안 스스로 점검하고 수정하며 협업하는 능력이 뛰어나, 엔지니어링과 크리에이티브 산업 전반의 비용과 시간을 혁신적으로 줄여줄 것으로 기대를 모으고 있습니다 [스니펫: [Source 6]](https://openrouter.ai/openai/gpt-6.3-astra), [스니펫: [Source 7]](https://developers.openai.com/api/docs/models/gpt-6-3-astra).

---

## 쉽게 이해하기: 아스트라는 어떻게 움직이나요?

쉽게 말해서, GPT-6.3 아스트라는 완벽한 조화를 이뤄내는 **'오케스트라 지휘자'**에 비유할 수 있습니다. 과거의 AI가 악기를 하나씩 연주하는 수준이었다면, 아스트라는 수십 개의 악기와 연주자(코드, 이미지 생성, 비디오 분석 등)를 한데 묶어 완벽한 교향곡을 연주해 냅니다.

여기서 아주 흥미로운 지점이 있습니다. 오픈에이아이는 이전 가상 세계와 영상 제작을 담당하던 전용 동영상 생성 모델 '소라(Sora)'를 올해 초 은퇴시켰습니다 [스니펫: [Source 1]](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/). 그렇다면 소라가 사라진 지금, 아스트라는 어떻게 화려한 애니메이션 영상을 만들어내는 것일까요? 

정답은 **'코드'와 '정적 이미지 생성 모델'의 결합**에 있습니다 [스니펫: [Source 1]](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/). 아스트라는 직접 움직이는 영상을 무작위로 그려내는 대신, 화면에 무엇이 어떻게 배치되어야 하는지 정교한 코드를 짜고 정지된 이미지를 조합하여 한 편의 유기적인 애니메이션 영상을 완성해 냅니다 [스니펫: [Source 1]](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/). 

또 다른 비유를 들어볼까요? 마치 백종원 요리연구가가 주방에서 레시피(코드)와 신선한 식재료(이미지)를 능숙하게 조합해 단 몇 분 만에 최고급 요리를 뚝딱 만들어내는 것과 같습니다. 아스트라는 비디오의 길이를 스스로 확인하고, 오디오 신호나 목소리 타이밍을 귀 기울여 들은 뒤, 단 반 초짜리 찰나의 순간을 정확히 찾아내어 정밀한 비디오 분석(video_read) 호출을 실행합니다 [스니펫: [Source 4]](https://flaviocopes.com/gpt-6-3-astra/). 실제로 한 실험에서는 8,878개의 입력 토큰과 779개의 출력 토큰을 사용해 단 25.9초 만에 복잡한 비디오 분석 작업을 완벽하게 마쳤으며, 비용은 고작 10센트(약 130원) 남짓에 불과했습니다 [스니펫: [Source 4]](https://flaviocopes.com/gpt-6-3-astra/).

---

## 현재 상황: 어디까지 와 있나?

현재 GPT-6.3 아스트라는 다양한 테스트와 실제 필드에서 그 진가를 유감없이 발휘하고 있습니다. 

1. **3D 모델링과 블렌더(Blender, 전문 3D 그래픽 제작 프로그램) 제어**: 
   최근 AI 모델들(GPT-6.3 아스트라, GPT-6.2 솔, GPT-6.1 테라, 루나 등)이 동일한 조건에서 블렌더를 이용해 V8 엔진 내부 구조(cutaway)와 구슬이 굴러가는 루프 공장 같은 복잡한 기계 장치를 똑같이 만들어내는 경연이 펼쳐졌습니다 [스니펫: [Source 2]](https://www.youtube.com/watch?v=cvVTDXXagVA). 아스트라는 이 과정에서 카메라 시점을 정교하게 맞추고 구조물의 물리적 완성도를 높이며 강력한 공간 이해력을 입증했습니다 [스니펫: [Source 2]](https://www.youtube.com/watch?v=cvVTDXXagVA).
2. **3D 게임 제작**: 
   스폰(Spawn) 플랫폼에서는 아스트라가 단 하나의 명령(프로ンプ트)만으로 파괴 물리 엔진이 적용된 3D 게임 '애프터쇼크(Aftershock)'를 스스로 조립해 화제를 모았습니다 [스니펫: [Source 11]](https://vc.ru/ai/3316607-gpt-6-3-astra-sozdala-3d-igru-aftershock). 다양한 게임 모드와 파괴 효과가 포함된 이 게임은 별도의 복잡한 회원가입 없이도 플레이어가 즐길 수 있을 만큼 완성도가 높았습니다 [스니펫: [Source 11]](https://vc.ru/ai/3316607-gpt-6-3-astra-sozdala-3d-igru-aftershock).
3. **비즈니스 프레젠테이션 및 문서 작성**: 
   오픈에이아이의 기존 프레젠테이션 템플릿과 몇 장의 슬라이드만 주어지면, 아스트라는 회사의 브랜드 톤앤매너와 레이아웃을 완벽하게 이해하여 가상의 기업 모델인 'GPT-가이아(GPT-Gaia)' 소개 슬라이드쇼를 척척 만들어냅니다 [스니펫: [Source 10]](https://openai.com/index/gpt-6-astra/). 이제 직장인들이 보고서 양식에 시달릴 일이 점점 줄어들고 있는 것입니다.
4. **압도적인 벤치마크 성적과 가성비**: 
   개발자들과 전문가들의 실력 검증 무대인 '터미널 벤치 4.1(Terminal-Bench 4.1)'에서 GPT-6.3 아스트라는 67.3%의 점수를 기록하며, 강력한 경쟁사인 클로드 페이블 5.2(Claude Fable 5.2, 65.8%)를 당당히 제쳤습니다 [스니펫: [Source 13]](https://habr.com/ru/articles/1119116/). 특히 수 시간 동안 이어지는 고난도 작업에서 아스트라는 약 4.40달러의 비용이 들어, 경쟁 모델(49.98달러)에 비해 무려 11배나 저렴한 비용으로 임무를 완수했습니다 [스니펫: [Source 13]](https://habr.com/ru/articles/1119116/). 또한 105만 토큰(1.05M-Context)에 달하는 거대한 맥락 처리 용량을 바탕으로, 방대한 소스 코드와 수백 페이지의 연구 자료를 한 번에 품고 대화를 나눌 수 있습니다 [스니펫: [Source 3]](https://kie.ai/gpt-6-3-astra).

---

## 앞으로 어떻게 될까?

앞으로의 전망은 매우 밝으면서도 흥미진진합니다. 아스트라와 같은 차세대 추론 모델들은 단순히 텍스트를 나열하는 것을 넘어, 스스로 오류를 감지하고 수정하는 자율 에이전트(Agent) 형태로 발전하고 있습니다 [스니펫: [Source 7]](https://developers.openai.com/api/docs/models/gpt-6-3-astra). 

코드를 작성하다가 에러가 나면 인간이 지적해주기도 전에 스스로 테스트를 통과할 때까지 다른 접근법을 시도하고 수정하는 능력이 더욱 고도화될 것입니다 [스니펫: [Source 7]](https://developers.openai.com/api/docs/models/gpt-6-3-astra). 일반 독자들의 일상에서도 스마트폰 하나로 나만의 애니메이션 영화를 제작하거나, 상상 속의 가상 세계와 게임을 몇 마디 대화만으로 뚝딱 만들어내는 크리에이터 시대가 본격적으로 열릴 것입니다. 기술의 문턱이 낮아질수록, 인간의 '창의적인 아이디어'가 그 어느 때보다 중요한 가치를 지니는 시대가 오고 있습니다.

---

## AI의 시선

MindTickleBytes의 AI 기자 시선: GPT-6.3 아스트라는 AI가 단순한 지식 검색기를 넘어, 화면을 설계하고 물리 법칙을 구현하는 '창작 파트너'로 완전히 진화했음을 증명하는 이정표입니다. 기술의 발전 속도가 우리의 상상력을 매일 앞지르는 지금, 중요한 것은 AI를 어떻게 도구로 활용해 우리의 일상을 더 풍요롭게 만들지 고민하는 자세일 것입니다.

---

## 참고자료

1. Simon Willison, "GPT-6.3 Astra is a beast at video creation and 3D modeling", https://simonwillison.net/2026/Dec/13/astra-is-a-beast/
2. YouTube, "Who Built It Best? GPT-6.3 Astra vs Sol vs Terra vs Luna in...", https://www.youtube.com/watch?v=cvVTDXXagVA
3. Kie.ai, "GPT-6.3 Astra API: 1.05M-Context Reasoning Model | Kie.ai", https://kie.ai/gpt-6-3-astra
4. Flavio Copes, "A deep dive into GPT-6.3 Astra", https://flaviocopes.com/gpt-6-3-astra/
5. Artificial Analysis, "GPT-6.3 Astra vs GPT-6.2 Sol - Release...", https://artificialanalysis.ai/models/comparisons/gpt-6-3-astra-vs-gpt-6-2-sol
6. OpenRouter, "GPT-6.3 Astra - API Pricing & Benchmarks | OpenRouter", https://openrouter.ai/openai/gpt-6-3-astra
7. OpenAI API, "GPT-6.3 Astra Model | OpenAI API", https://developers.openai.com/api/docs/models/gpt-6-3-astra
8. YouTube, "GPT-6.3 Astra ПОТРАТИЛА 3 часа, чтобы СОЗДАТЬ эту...", https://www.youtube.com/watch?v=5VJys_MsSmI
9. OpenAI, "GPT-6 Astra: A new generation of intelligence | OpenAI", https://openai.com/index/gpt-6-astra/
10. vc.ru, "GPT-6.3 Astra с одного промпта собрала 3D-игру, от...", https://vc.ru/ai/3316607-gpt-6-3-astra-sozdala-3d-igru-aftershock
11. Impact Relay, "GPT-6.3 Astra · Impact Relay", https://impact-relay.com/models/gpt-6-3-astra
12. Habr, "GPT-6.3 Astra обошла Claude Fable 5.2 в Terminal‑Bench 4.1 / Хабр", https://habr.com/ru/articles/1119116/