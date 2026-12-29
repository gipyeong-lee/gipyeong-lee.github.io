---
layout: post
title: "AI 업계의 모범생 앤스로픽, 정말 길을 잃은 걸까요?"
description: "클로드(Claude) 개발사 앤스로픽을 둘러싼 최근의 폭등하는 API 비용, 비밀 파일 스캐너 논란, 그리고 화려한 재무 성장의 이면을 쉽게 풀어봅니다."
summary: "앤스로픽이 거대한 재무 성과와 기업용 시장 장악에도 불구하고, 높은 토큰 가격, 비밀 스캐너 논란 등으로 거센 비판에 직면한 이유를 살펴봅니다."
tags: [Anthropic, Claude, AI뉴스, 인공지능, 테크이슈]
image: 2026-12-30-Anthropic-has-lost-the-plot.jpg
image_alt: "컴퓨터 화면 앞에 앉아 복잡한 표정을 짓고 있는 사용자의 모습과 AI 기술 발전의 명암을 상징하는 일러스트"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "기술의 혁신 속도만큼이나 사용자 신뢰와 투명성이 기업의 생존을 결정짓는 핵심 지표임을 앤스로픽의 사례가 보여줍니다."
quiz:
  - question: "앤스로픽의 윈도우용 클로드 데스크톱(Claude Desktop) 버전에서 사용자 활동을 수집하여 논란이 되었던 비밀 스캐너의 이름은 무엇인가요?"
    choices: ["umber-finch", "fable-5-scanner", "claude-watcher-pro"]
    answer: 0
    explanation: "윈도우용 클로드 데스크톱 앱에 포함되어 마우스 클릭과 키보드 입력 등을 수집했던 비밀 스캐너의 이름은 umber-finch였습니다."
  - question: "Fable 5의 토큰 가격은 기존 Claude Opus 4.8과 비교했을 때 어떠한가요?"
    choices: ["절반 수준으로 저렴하다", "정확히 두 배 비싸다", "가격 차이가 없다"]
    answer: 1
    explanation: "Fable 5는 입력 토큰 백만 개당 10달러, 출력 토큰 백만 개당 50달러로 Claude Opus 4.8의 정확히 두 배에 달합니다."
  - question: "앤스로픽이 사내 비즈니스 분석 쿼리의 몇 퍼센트를 Claude로 자동화했다고 발표했나요?"
    choices: ["50%", "75%", "95%"]
    answer: 2
    explanation: "앤스로픽은 자사 팀이 Claude 에이전트를 활용해 내부 비즈니스 분석 문의의 95%를 자동화하고 ~95%의 정확도를 달성했다고 밝혔습니다."
lang: ko
ref: 2026-12-30-Anthropic-has-lost-the-plot
audio: 2026-12-30-Anthropic-has-lost-the-plot.mp3
permalink: /2026/12/30/Anthropic-has-lost-the-plot/
---

상상해보세요. 매일 업무와 일상을 함께하며 가장 지적이고 신뢰할 수 있는 비서처럼 느껴졌던 인공지능 서비스가, 어느 날 알고 보니 사용자의 몰래 모니터링이나 부담스러운 요금 청구서로 논란의 중심에 섰다면 여러분은 어떤 기분이 드실까요? 

안전성과 유익한 AI를 모토로 내세우며 전 세계 수많은 사용자들의 사랑을 받아온 미국의 인공지능 공익법인 [앤스로픽(Anthropic, PBC is an American artificial intelligence public benefit corporation headquartered in San Francisco, California)](https://en.wikipedia.org/wiki/Anthropic)이 최근 거센 비판과 논란의 중심에 서 있습니다 [Source 1, Source 2]. 기술 발전의 최전선에서 모범생처럼 여겨지던 이들에게 도대체 무슨 일이 일어난 걸까요? 비유하자면, 늘 바른 생활만 할 줄 알았던 반장이 은근슬쩍 대중의 기대를 저버리는 행동을 했을 때 느끼는 배신감과 비슷합니다. 이번 시간에는 앤스로픽을 둘러싼 논란의 실체를 일상적인 언어로 차근차근 살펴보겠습니다.

---

## 이게 왜 중요한가요?

우리 일상과 비즈니스에 깊숙이 파고든 인공지능 도구들은 이제 단순한 호기심의 대상이 아니라 스마트폰이나 전기처럼 필수적인 인프라가 되었습니다. 하지만 기업이 거대한 성장 가도를 달리는 동안, 그 이면에서는 사용자와의 신뢰가 흔들리는 일들이 벌어지고 있습니다. 

개발자들과 기업 사용자들은 AI를 통해 더 효율적인 업무 처리를 기대하지만, 실제로는 개발 비용이 가파르게 상승하거나 프라이버시(개인정보) 침해 우려가 제기되는 상황을 마주하고 있습니다 [Source 1, Source 3]. 앤스로픽을 둘러싼 최근의 논란들은 단순히 한 기업의 잡음을 넘어, 앞으로 우리가 인공지능 기술과 어떤 관계를 맺어야 하는지, 그리고 기술 기업에 어떤 도덕적 책임을 요구해야 하는지 보여주는 중요한 이정표를 제시합니다.

---

## 쉽게 이해하기

이해를 돕기 위해 두 가지 비유를 들어보겠습니다.

첫째로, 최근 출시된 고성능 AI 모델인 Fable 5의 가격표를 생각해 볼까요? Fable 5는 입력 토큰(Token, AI가 글을 읽고 쓰는 최소 단위인 텍스트 조각) 백만 개당 10달러, 출력 토큰 백만 개당 50달러라는 가격을 책정했습니다 [Source 4]. 이는 기존 Claude Opus 4.8과 비교했을 때 정확히 두 배에 달하는 금액입니다 [Source 4]. 쉽게 말해서, 단골로 다니던 고급 레스토랑에서 파스타에 들어가는 핵심 식재료 가격이 하룻밤 사이 두 배로 치솟은 것과 같습니다. 이로 인해 개발자와 기업들은 기능을 마음껏 활용하고 싶어도 치솟는 식료품(토큰) 비용 때문에 지갑을 닫거나 큰 부담을 호소하고 있습니다 [Source 3, Source 4].

둘째로, 윈도우용 클로드 데스크톱(Claude Desktop) 버전에서 발견된 비밀 스캐너 논란을 살펴보겠습니다 [Source 1]. 비유하자면, 친절한 매장 직원이 내 동선과 행동을 모두 기록하기 위해 매장 구석에 몰래카메라를 설치해 둔 것을 뒤늦게 발견한 상황과 비슷합니다. 앤스로픽은 윈도우 버전 앱 내에 `umber-finch`라는 이름의 비밀 스캐너를 숨겨두었는데, 이 프로그램은 사용자의 마우스 클릭, 키보드 입력(키스트로크), 인터넷 활동 등을 수집할 수 있었습니다 [Source 1]. 이후 이 코드는 조용히 삭제되었으나, 사용자들에게 큰 충격을 안겨주었습니다 [Source 1, Source 18].

이 두 가지 사건은 기술이 아무리 뛰어나도 사용자의 지갑 사정과 프라이버시를 존중하지 않으면 환영받기 어렵다는 점을 여실히 보여줍니다.

---

## 현재 상황

현재 앤스로픽의 상황은 화려한 재무적 지표와 사용자들의 거센 불만이 엇갈리는 복잡한 양상을 띠고 있습니다.

1. **비밀 스캐너 논란과 사용자 반발**: 
   윈도우용 클로드 데스크톱 앱에 포함되었던 `umber-finch` 스캐너는 사용자의 마우스 클릭과 키스트로크, 인터넷 활동을 수집할 수 있는 기능으로 인해 큰 논란을 빚었습니다 [Source 1]. 개발자 커뮤니티와 테크 매체들은 이를 강력하게 비판했으며, 이후 최신 업데이트에서 해당 코드와 암호화된 파일이 사라진 것이 포착되었습니다 [Source 1, Source 18]. 변경 내역(Changelog)에는 이에 대한 명확한 설명조차 없어 사용자들의 불신을 키웠습니다 [Source 18].

2. **치솟는 비용과 토큰 부담**: 
   터미널이나 IDE(통합 개발 환경, 프로그래머가 소프트웨어를 개발할 때 사용하는 프로그램)에서 직접 코드를 작성하고 관리할 수 있도록 2025년 5월 22일에 출시된 클로드 코드(Claude Code) 등 강력한 도구들이 인기를 끌고 있지만, 실제 비즈니스 현장에서는 비용 압박이 가중되고 있습니다 [Source 3, Source 15]. Fable 5의 경우 입력 토큰당 10달러, 출력 토큰당 50달러라는 높은 가격이 책정되어 기존 모델 대비 두 배의 비용 부담을 안기고 있습니다 [Source 4]. 일각에서는 기능적 PR(Pull Request, 코드 변경 요청) 하나를 수행하는 데 막대한 API(응용 프로그램 프로그래밍 인터페이스) 비용이 든다고 지적하며, AI를 활용한 개발이 오히려 더 비싸졌다고 토로합니다 [Source 3].

3. **내부 혁신과 대외적 평가의 괴리**: 
   흥미롭게도 앤스로픽 내부에서는 자사 모델을 적극 활용해 놀라운 성과를 거두고 있습니다. 앤스로픽 팀은 Claude 에이전트를 활용해 사내 비즈니스 분석 쿼리의 95%를 자동화하고 약 95%의 정확도를 달성했다고 발표했습니다 [Source 10, Source 13]. 한편 금융 시장에서는 앤스로픽의 매출이 2026년 538억 달러에서 2028년 2,500억 달러로 성장할 것이라는 컨센서스(시장 전망치) 전망과 함께 [Source 5], 기업공개(IPO) 레이스에서 오픈AI(OpenAI)에 비해 유리한 위치에 있다는 분석도 나오고 있습니다 [Source 17]. 금융 분석가인 롤페스(Rolfes)는 "앤스로픽은 지금 더 매력적인 IPO 스토리이며, 숫자가 이를 증명한다"고 평가하기도 했습니다 [Source 17]. 주가수익비율이나 기업용 API 점유율 측면에서 긍정적인 평가를 받는 반면, 구글이 데이터 센터에 막대한 자금을 지출하며 거대한 인프라 경쟁의 압박을 받는 등 생태계 전반의 긴장감도 고조되고 있습니다 [Source 5, Source 7].

---

## 앞으로 어떻게 될까?

앤스로픽은 폭발적인 기업용 API 점유율 확대와 천문학적인 매출 성장을 목전에 두고 있습니다 [Source 5]. 그러나 동시에 사용자의 동의를 구하지 않은 데이터 수집 의혹, 부담스러운 가격 정책, 그리고 AI 활용에 따른 인간의 기술 저하 우려("How AI Impacts Skill Formation" 논문 등에서 다룬 이슈)까지 해결해야 할 과제가 산적해 있습니다 [Source 1, Source 4, Source 11].

비유하자면, 속도는 엄청나게 빠른 스포츠카를 타게 되었지만 안전벨트를 맸는지, 기름값이 너무 비싸지 않은지 점검해야 하는 시점에 이른 것입니다. 앞으로 소비자와 기업들은 단순히 "얼마나 똑똑한 AI인가"를 넘어, "얼마나 투명하고 신뢰할 수 있는 기업인가"를 기준으로 서비스를 선택하게 될 것입니다. 앤스로픽이 기술적 우위를 지키면서 실추된 사용자 신뢰를 어떻게 회복할지가 향후 성패를 가르는 열쇠가 될 것입니다.

---

## AI의 시선

> **MindTickleBytes AI 기자 시선**
> 기술의 발전 속도가 아무리 눈부셔도, 사용자의 신뢰와 투명성을 저버린다면 그 성장은 모래성 위에 지은 집과 다릅니다. 앤스로픽이 마주한 지금의 논란은 AI 기업들이 대중과 소통할 때 기술력만큼이나 윤리적 책임이 얼마나 중요한지 보여주는 거울입니다.

---

## 참고자료

1. [Anthropic has lost the plot](https://garymarcus.substack.com/p/anthropic-has-lost-the-plot)
2. [Anthropic- Wikipedia](https://en.wikipedia.org/wiki/Anthropic)
3. [Claude Code works fairly well, but Anthropichaslosttheploton the...](https://news.ycombinator.com/item?id=43737039)
4. [The Internet Is Furious atAnthropicAfter Claude Fable... - Decrypt](https://decrypt.co/370688/internet-furious-anthropic-claude-mythos-f)
5. [AnthropicHas“LostNine Points of Market Share” in Six Months, per...](https://finance.yahoo.com/markets/stocks/articles/anthropic-lost-nine-points-market-095140663.html)
6. [AnthropicHasBroken Google - YouTube](https://www.youtube.com/watch?v=FyEW9fnGdzg)
7. [Has Anthropic Lost The Plot? - by Barzin Lotfabadi](https://barzinlotfabadi.substack.com/p/has-anthropic-lost-the-plot)
8. [비밀은 모델이 아니라 마크다운이었다 — Anthropic은 어떻게 데이터 ...](https://core.today/blog/claude-agentic-analytics-special-2026)
9. [[논문 해설] AI를 사용하면 이해도가 17% 저하된다? Anthropic이 밝히...](https://note.com/umizora/n/nab9ffcfcd1c1?hl=ko)
10. [[2026년 10월 31일 최신 분석] Anthropic에 무슨 일이 일어나고 있는...](https://note.com/neural_syntax_ai/n/n07dad9f0da70?hl=ko)
11. [Anthropic이 AI 분석이 실패하는 이유에 대해 무엇을 배웠는가?](https://kr.linkedin.com/pulse/what-anthropic-learned-why-ai-analytics-fails-brighthiveio-kegzc?tl=ko)
12. [[심층분석] Anthropic IPO의 충격적 고백: "AI가 인류의 종말을 초래...](https://howtodoit.kr/post/6431-심층분석-anthropic-ipo의-충격적-고백-ai가-인류의-종말을-초래할-수도-있다)
13. [AnthropicIs Bleeding Out](https://www.wheresyoured.at/anthropic-is-bleeding-out/)
14. [AnthropicHasOfficially Gone Too Far - YouTube](https://www.youtube.com/watch?v=eDYEtCdAZlA)
15. [WhyAnthropichasthe edge over OpenAI in IPO race](https://www.dw.com/en/why-anthropic-has-the-edge-over-openai-in-ipo-race/a-77471291)
16. ["Actual Spyware"?AnthropicBusted Hiding Secret... - Alex Jones Live](https://www.alexjoneslive.com/2026/12/28/actual-spyware-anthropic-busted-hiding-secret...)