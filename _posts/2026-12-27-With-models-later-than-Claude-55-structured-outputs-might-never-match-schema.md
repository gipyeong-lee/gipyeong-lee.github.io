---
layout: post
title: "AI가 약속했던 '정형화된 답변'을 지키지 못하게 된 이유: 클로드 5.6의 변화"
description: "클로드 5.5 이후 모델부터 JSON 스키마 일치 보장이 사라진 이유와 개발자 및 서비스에 미치는 영향을 알기 쉽게 정리합니다."
summary: "클로드 5.6(오푸스·소넷)부터 AI가 정해진 규칙(JSON 스키마)대로 답변을 출력한다는 보장이 사라졌습니다. 새로운 '스키마 집행 실패(schema_enforcement_failed)' 개념과 이것이 서비스에 미치는 영향을 살펴봅니다."
tags: [AI, Claude, Anthropic, StructuredOutputs, JSON]
image: 2026-12-27-With-models-later-than-Claude-55-structured-outputs-might-never-match-schema.jpg
image_alt: "AI 화면에 코드 형태의 출력 오류를 나타내는 경고 아이콘과 문서가 표시된 모습"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "엄격한 규칙보다 유연한 추론을 택한 AI의 변화는 개발 생태계에 큰 숙제를 던져줍니다. 규칙 준수 보장이 사라진 시대에 시스템을 안전하게 지키는 지혜가 필요합니다."
quiz:
  - question: "클로드 5.5 이전 모델과 비교했을 때, 클로드 5.6 이후 모델의 정형화된 출력(Structured Outputs)에서 가장 큰 변화는 무엇인가요?"
    choices: ["JSON 출력이 아예 불가능해졌습니다.", "스키마 일치 보장이 사라지고 규격에 맞지 않을 수 있습니다.", "응답 속도가 10배 빨라졌습니다."]
    answer: 1
    explanation: "클로드 5.6 이후 모델에서는 구조화된 출력이나 엄격한 도구 호출(strict tool use)이 제공된 JSON 스키마와 완벽히 일치할 것이라는 보장이 사라졌습니다."
  - question: "스키마 집행 실패(schema_enforcement_failed)가 발생했을 때 API 응답의 HTTP 상태 코드는 무엇인가요?"
    choices: ["400 Bad Request", "500 Internal Server Error", "200 OK"]
    answer: 2
    explanation: "스키마 일치에 실패하더라도 API 응답은 200 상태 코드를 반환하며, 중단 이유(stop_reason)에 'schema_enforcement_failed'가 담기게 됩니다."
  - question: "스키마 집행 실패로 인해 응답이 규격에 맞지 않게 반환된 경우, 해당 요청에 대한 비용 처리는 어떻게 되나요?"
    choices: ["비용이 청구되지 않습니다.", "실패한 응답이라도 정상적으로 비용이 청구됩니다.", "절반만 청구됩니다."]
    answer: 1
    explanation: "앤스로픽의 정책에 따르면, 스키마 집행에 실패한 응답이라도 여전히 사용량에 대한 비용이 청구됩니다."
lang: ko
ref: 2026-12-27-With-models-later-than-Claude-55-structured-outputs-might-never-match-schema
audio: 2026-12-27-With-models-later-than-Claude-55-structured-outputs-might-never-match-schema.mp3
permalink: /2026/12/27/With-models-later-than-Claude-55-structured-outputs-might-never-match-schema/
---

상상해보세요. 거대한 도서관에서 서류 분류를 완벽하게 해내던 아주 똑똑한 비서를 고용했다고 가정해봅시다. 이 비서는 지금까지 항상 지정해 준 서식(A4 용지 규격, 특정 칸에 이름과 날짜 적기 등)에 맞춰 정확하게 결과물을 가져다주었습니다. 그런데 어느 날부터 이 비서가 뛰어난 통찰력과 창의적인 아이디어를 내놓기 시작하는 대신, 가끔은 정해진 서식을 무시하고 자유로운 형식으로 글을 적어오기 시작합니다. "비서님, 왜 서식대로 안 가져오셨죠?"라고 물어보면 비서는 "내용은 아주 훌륭한데요!"라며 당당하게 대답합니다. 

이것이 바로 최근 인공지능(AI) 업계에서 뜨거운 화두로 떠오른 앤스로픽(Anthropic) 클로드(Claude) 모델의 최신 변화입니다. 2026년 12월 21일 출시된 클로드 오푸스 5.6(Claude Opus 5.6)과 클로드 소넷 5.6(Claude Sonnet 5.6)을 포함해, 클로드 5.5 이후 모델들에서 **정형화된 출력(Structured Outputs)**과 관련된 중대한 변화가 발생했습니다 [출처 5]. 

이번 글에서는 도대체 무엇이 바뀌었으며, 왜 이런 일이 일어났는지, 그리고 우리의 일상과 서비스 생태계에는 어떤 의미를 갖는지 커피 한 잔을 마시며 이야기하듯 쉽고 명쾌하게 풀어보겠습니다.

---

## 이게 왜 중요한가요?

우리가 스마트폰 앱이나 웹사이트를 이용할 때, 화면 뒤편에서는 보이지 않게 프로그램끼리 끊임없이 대화를 나눕니다. 이때 컴퓨터 세계에서 가장 널리 쓰이는 공통 언어가 바로 **JSON(JavaScript Object Notation, 프로그램 간에 데이터를 주고받기 위해 사용하는 표준화된 텍스트 형식)**입니다. 

예를 들어, 쇼핑 앱에서 AI에게 "오늘 날씨에 맞는 옷 추천해줘"라고 요청하면, AI는 사용자 화면에 예쁜 문장으로 답할 뿐만 아니라 컴퓨터가 곧바로 이해하고 처리할 수 있도록 `{"item": "jacket", "color": "blue"}` 같은 엄격한 JSON 형식으로 데이터를 건네주어야 합니다. 만약 AI가 이 형식을 조금이라도 틀리면(예를 들어 괄호를 빠뜨리거나 따옴표를 빼먹으면) 앱 전체가 에러를 내며 멈춰버리게 됩니다.

클로드 5.5 이전의 모델들은 개발자가 지정해준 규칙(스키마, Schema, 데이터의 구조와 형식을 정의한 규칙)을 철저하게 준수하여, 약속된 JSON 규격 그대로 답변을 내놓는 것을 철저히 **보장**해주었습니다 [출처 7]. 하지만 클로드 5.6부터는 이 보장이 사라졌습니다 [출처 4]. 즉, AI가 한층 더 똑똑해지고 추론 능력이 극대화되는 과정에서 형식이라는 감옥에 갇히는 대신 더 유연하게 답변을 생성하다 보니, 정해진 규칙을 간혹 벗어날 수 있는 가능성이 열리게 된 것입니다 [출처 1, 출처 5].

개발자와 기업 입장에서는 앱이 갑자기 엉뚱한 형태의 데이터를 받아 처리하지 못하고 뻗어버릴 수 있는 리스크가 생긴 것이며, 심지어 규칙 준수에 실패한 응답에 대해서도 비용이 고스란히 청구되기 때문에 큰 충격과 과제로 다가오고 있습니다 [출처 9].

---

## 쉽게 이해하기: 완벽한 양식의 제빵사와 창의적인 요리사

이해를 돕기 위해 두 가지 비유를 들어보겠습니다.

### 비유 1: 로봇 공장과 맞춤형 수공예 공방
클로드 5.5 이전 모델들이 정해진 금형 틀에 맞춰 정확히 붕어빵을 찍어내는 **자동화 로봇 공장**이었다면, 클로드 5.6 이후의 모델들은 숙련된 **예술가 공방**에 가깝습니다. 로봇 공장은 100개 중 100개 모두 똑같은 크기와 모양의 붕어빵(엄격한 JSON 스키마)을 만들어냅니다. 반면 예술가 공방은 대다수 완벽한 걸작을 만들지만, 때로는 창의적인 영감이 넘쳐흘러 주문서의 칸을 조금 넘어가거나 자신만의 독창적인 형태로 결과물을 빚어낼 수 있습니다. 결과물 자체의 깊이나 가치는 엄청나게 뛰어날 수 있으나, "지정한 칸에만 글을 쓰라"는 기계적인 규칙은 가끔 어기게 되는 것입니다.

### 비유 2: 건축 도면과 자유로운 인테리어 디자이너
이렇게 생각해보셔도 좋습니다. 엄격한 JSON 스키마는 '콘크리트를 정확히 어느 위치에 부어야 하는지' 치밀하게 규정한 건축 도면입니다. 5.5 버전까지의 AI는 설계 도면의 치수를 1밀리미터도 틀리지 않고 시공하는 반듯한 로봇 같았습니다. 하지만 클로드 5.6 이후 모델들은 뛰어난 인테리어 디자이너처럼 공간을 새롭게 재해석합니다. 대다수의 경우 도면대로 예쁘게 방을 꾸며오지만, 가끔은 "이 공간은 벽을 터놓는 게 훨씬 멋있어요!"라며 도면과 다른 구조의 결과물을 내놓을 수 있습니다 [출처 1, 출처 5].

이렇게 비유해보면 앤스로픽이 왜 이러한 결정을 내렸는지 자연스럽게 짐작할 수 있습니다. AI의 추론 능력이 한 차원 높이 진화하면서, 형식의 제약 때문에 AI의 잠재력이나 창의성이 억눌리는 현상을 해소하기 위한 고육지책인 셈입니다.

---

## 현재 상황: '구조화된 출력 v2'와 새로운 에러 규격

앤스로픽은 이 변경 사항을 **'구조화된 출력 v2(Structured Outputs v2)'**라는 이름의 **치명적인 변경(Breaking Change, 기존 시스템과 호환성이 깨질 수 있는 대규모 업데이트)**으로 공식 발표했습니다 [출처 4, 출처 6]. 

현재 상황을 명확한 사실들을 바탕으로 정리해 보면 다음과 같습니다:

1. **보장의 소멸**: 클로드 5.5 및 이전 모델들과 달리, 클로드 오푸스 5.6과 클로드 소넷 5.6 같은 최신 모델에서는 정형화된 출력이나 엄격한 도구 호출(strict tool use)이 사용자가 제공한 JSON 스키마와 완벽히 일치할 것이라는 보장이 사라졌습니다 [출처 1, 출처 4, 출처 5].
2. **새로운 중단 이유(Stop Reason)**: 만약 AI가 스키마 규칙을 지키지 못하고 빗나가게 되면, API는 에러를 내며 서버가 죽는(예: 500 에러) 대신 **HTTP 상태 코드 200 OK**를 반환합니다 [출처 1]. 대신 응답 내부에 `stop_reason: "schema_enforcement_failed"`라는 새로운 중단 이유가 담겨 오게 됩니다 [출처 1, 출처 5]. 실시간 스트리밍 방식의 응답에서도 `message_delta` 이벤트를 통해 이 중단 이유가 전달됩니다 [출처 1].
3. **비용 청구 문제**: 개발자들 사이에서 가장 논란이 뜨거운 부분 중 하나는, 이렇게 스키마 집행에 실패하여 규격에 맞지 않는 응답을 받았더라도 **해당 실패한 응답에 대한 사용량 비용이 고스란히 청구된다**는 점입니다 [출처 9]. 예를 들어 클로드 오푸스 5.6 API의 경우 백만 입력 토큰당 상당한 비용이 소요되는 고성능 모델인데 [출처 10], 규칙을 지키지 못한 답변을 받았음에도 비용을 지불해야 하므로 개발자들의 철저한 방어 로직 설계가 요구됩니다 [출처 9].
4. **발생 빈도**: 앤스로픽의 공식 출시 노트와 개발자 문서에 따르면, 이러한 스키마 집행 실패 현상은 **드물게(rare)** 발생한다고 설명하고 있습니다 [출처 6]. 즉, 평소에는 대개 잘 작동하지만, 복잡하고 까다로운 조건이 얽힐 때 간헐적으로 발생할 수 있다는 뜻입니다.

---

## 앞으로 어떻게 될까?

이러한 변화는 AI를 활용해 서비스를 구축하고 운영하는 전 세계 개발 생태계에 큰 파장을 불러일으키고 있습니다. 앞으로 우리가 주목해야 할 변화의 방향은 다음과 같습니다.

첫째, **개발 방식의 전면적인 전환**이 불가피합니다. 예전에는 "AI가 준 답변은 당연히 정해진 JSON 포맷일 테니까 곧바로 데이터베이스에 저장해야지"라고 안심할 수 있었지만 [출처 7], 이제는 응답을 받자마자 `schema_enforcement_failed`가 발생했는지 확인하는 안전장치(검증 및 예외 처리 로직)를 코드로 반드시 추가해야 합니다 [출처 5]. 

둘째, **모델 선택의 고민**이 더욱 깊어질 것입니다. 초고성능과 복잡한 고차원 추론이 필수적일 때는 클로드 5.6 계열(오푸스 5.6, 소넷 5.6)을 쓰되 형식 오류에 대비한 튼튼한 예외 처리를 구축해야 하며 [출처 5, 출처 9], 데이터 포맷의 엄격함이 절대적으로 중요한 단순 자동화 파이프라인에서는 클로드 5.5 등 이전 모델을 유지하거나 신중하게 저울질해야 할 것입니다. 

셋째, AI 서비스들은 앞으로 '완벽한 기계적 규칙 준수'와 '자연스러운 고차원 추론' 사이의 균형을 잡기 위해 다양한 방어적 프로그래밍 기법과 에러 복구 알고리즘을 한층 더 발전시킬 것으로 전망됩니다.

---

## MindTickleBytes의 AI 기자 시선

AI가 똑똑해진다는 것은 때로는 인간이 만들어 둔 좁은 규칙의 우리를 벗어난다는 것을 의미합니다. 클로드 5.6의 이번 변화는 인공지능이 단순한 '명령 수행 기계'에서 '유연한 사고 체계'로 진화하는 과도기에서 발생한 자연스러운 진통이라고 볼 수 있습니다. 개발자와 서비스 운영자 모두에게 불편함과 추가적인 수고를 안겨주지만, 엄격한 형식의 제약을 넘어 더 넓은 지적 지평으로 나아가기 위한 불가피한 발걸음이기도 합니다. 편리함 뒤에 숨겨진 시스템의 구조적 변화를 깊이 이해하고 대비하는 자만이 다가오는 AI 시대를 현명하게 항해할 수 있을 것입니다.

---

## 참고자료

1. [With models later than Claude 5.5, structured outputs might never match schema](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches)
2. [Structured outputs - Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/later-models)
3. [Anthropic announces Claude 5.6 kills guaranteed JSON outputs ...](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html)
4. [Structured outputs change on Claude Opus 5.6 and Claude ...](https://claude.com/changelog/structured-outputs-v2)
5. [Claude 5.6 Structured Outputs Can Now Fail Your Schema: Check ...](https://dev.to/paullovelace/claude-56-structured-outputs-can-now-fail-your-schema-check-stopreason-before-you-parse-154h)
6. [Claude 5.6 drops guarantee that outputs will match a JSON schema](https://ai.info/news/anthropic-claude-5-6-structured-output-guarantee)
7. [Developers push back after Claude 5.6 drops guaranteed JSON ...](https://www.techcityauthority.com/2026/12/claude-5-6-drops-json-sche.html)
8. [Claude 5.6 JSON Outputs Can Now Miss Your Schema, and You Pay...](https://www.prompthackers.co/ai-news/claude-5-6-structured-outputs-schema-failed)
9. [Claude Opus 5.6 API: цена 233,92 ₽ за 1 млн входных токенов](https://bettertoken.ai/ru/claude-opus-5-6-api/)
10. [Claude Sonnet 5.5 reaches #2 on the Artificial... | Artificial Analysis](https://artificialanalysis.ai/articles/claude-sonnet-5-5)
11. [Claude Haiku 5.5 vs GPT-6 Luna: Benchmarks, Pricing... - CometAPI](https://www.cometapi.com/claude-haiku-5-5-vs-gpt-6-luna/)
12. [Claude Sonnet 5.5 vs GPT-5.6 Sol: Benchmarks, Pricing & Which Is...](https://llm-stats.com/models/compare/claude-sonnet-5-5-vs-gpt-5-6-sol)