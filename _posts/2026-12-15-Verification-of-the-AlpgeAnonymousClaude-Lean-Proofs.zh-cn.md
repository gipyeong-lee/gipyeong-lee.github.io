---
layout: post
title: "AI破解了160多年未解的数学难题？揭秘“黎曼猜想”验证背后的秘密"
description: "Anthropic的AI模型Claude与数学家Levent Alpöge携手证明了黎曼猜想，全球数学界对其进行了历史性的验证，让我们一起轻松了解这一事件。"
summary: "数学界的最大难题“黎曼猜想”在AI（Claude）与数学家的协作下得以证明，并通过Lean语言完成了完美验证。"
tags: [AI, 数学, 黎曼猜想, Claude, Anthropic]
image: 2026-12-15-Verification-of-the-AlpgeAnonymousClaude-Lean-Proofs.jpg
image_alt: "屏幕上展现数学公式与计算机代码的插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "AI不仅超越了单纯的对话伙伴，更开启了与人类共同攻克最深层智力挑战的时代。可验证的数学证明为AI信赖性树立了全新标准。"
quiz:
  - question: "此次与AI一同参与黎曼猜想证明的数学家叫什么名字？"
    choices: ["Levent Alpöge", "Andrew Sutherland", "Luke Sernau"]
    answer: 0
    explanation: "Anthropic旗下的数学家Levent Alpöge与Claude共同发表了黎曼猜想的形式化证明。"
  - question: "用于分步骤严密验证数学推理的编程语言叫什么名字？"
    choices: ["Python", "Lean", "JavaScript"]
    answer: 1
    explanation: "使用了能够让计算机分步骤严密验证数学逻辑的“Lean”编程语言。"
  - question: "Alpöge与Claude最初证明代码所在的原始Lean代码库规模大约是多少？"
    choices: ["约1.7万行", "约17万行", "约1700万行"]
    answer: 2
    explanation: "最初的原始Lean开发代码规模巨大，达到约1700万（1740万）行。"
lang: zh-cn
ref: 2026-12-15-Verification-of-the-AlpgeAnonymousClaude-Lean-Proofs
---

# AI破解了160多年未解的数学难题？揭秘“黎曼猜想”验证背后的秘密

想象一下。某天清晨，新闻传来消息：人工智能（AI）与人类数学家联手攻克了人类数百年未能解开的最大数学谜题。宛如电影情节般的事情真实发生了。困扰了全球无数天才数学家超过160年的数学界最大难题——“黎曼猜想”（Riemann hypothesis，解释素数规律的数学假设）在人工智能的协助下得到证明，并且最近由独立的数学社群完成了完美验证 [[出处 1](https://math.mit.edu/~drew/alpoge-anon-claude/index.html), [出处 15](https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html), [出处 18](https://livemint.com/ai/artificial-intelligence/two-separate-maths-groups-confirm-anthropic-s-levent-alp-ge-solved-the-riemann-hypothesis-here-s-what-they-said-11795318253608.html)]。

这一事件树立了一个具有里程碑意义的标杆，表明AI不仅超越了擅长写作或绘画的阶段，更已成为攻克人类智力前沿难题的实质性伙伴。究竟发生了什么？让我们循序渐进地剖析这一超越日常生活层面的巨大数学成就的意义。

---

## 为什么这很重要？

人工智能写诗、辅助编程如今已司空见惯。但“数学”则完全不同。数学是容不得半点虚假或漏洞的严密世界。哪怕只有一个逻辑跳跃或错误，整个大厦也会崩塌，这便是数学。

在这样的数学世界里，长达167年未解的难题——即黎曼猜想（以及扩展到狄利克雷L函数的广义黎曼猜想）迈出了解决的关键一步，这意味着人工智能的能力已超越单纯的模式记忆，达到了“深度逻辑推理”的领域 [[出处 2](https://en.wikipedia.org/wiki/Alpöge's_proof_of_the_Riemann_hypothesis), [出处 4](https://arxiv.org/abs/2612.09198), [出处 15](https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html)]。

它对普通大众生活的影响也同样深远。现代数字密码体系的很大一部分深深依赖于素数的性质。打个比方，这就好比我们能够更深入地理解世上所有数字锁的基础设计图。这种深入探讨数学最深层本质的基础科学创新，长期来看可能会对下一代安全、密码学以及整个复杂系统科学产生巨大影响。最重要的是，它针对“AI能否自主构建复杂逻辑并接受验证？”这一根本问题给出了明确的“可以”的答案，这在科技史上具有独特的意义。

---

## 轻松理解：AI与数学家的协作是如何实现的？

那么，这一伟大的证明是如何诞生的呢？简单来说，这次工作可以比作 **“人类天才数学家绘制巨大建筑的设计图，而超高速全能机器人（AI）在设计图上毫无差错地垒起了数百万块砖头”** 的过程。就像建造一座巨大的城堡一样。

自2024年起在人工智能公司Anthropic工作的数学家Levent Alpöge利用AI模型Claude的内部版本，推导出了关于黎曼猜想的形式化证明（formal proof，计算机能够理解的严密数学证明） [[出处 2](https://en.wikipedia.org/wiki/Alpöge's_proof_of_the_Riemann_hypothesis)]。黎曼猜想是19世纪德国数学家波恩哈德·黎曼提出的假设，它就像一把开启素数（大于1且只能被1和自身整除的自然数，如：2, 3, 5, 7…）在数字世界中如何分布的秘密钥匙。

但在数学中，仅仅宣称“我证明了”是不够的。为了让全球数学家信服，必须从最基础的公理（被承认的真理基本命题）出发，毫无缝隙地展开逻辑。为此，Alpöge和Claude使用了一种名为 **Lean（一种帮助计算机分步骤严密验证数学逻辑的编程语言）** 的特殊语言 [[出处 7](https://github.com/CocoSgt/riemann-hypothesis-lean), [출처 14](https://koodla.co/en/news/lean-confirms-alpoge-riemann-proof)]。

在这里, Lean就像是 **“最严格、目光最敏锐的监考官”**。无论人类带去多么精彩的逻辑，如果不符合Lean的严格规则，代码就会亮起红色的错误。Alpöge与Claude一起用Lean语言一行一行地编写了数学证明代码。其结果是，最初的原始开发代码规模达到了惊人的 **约1700万（1740万）行** [[출처 6](https://scimonitors.com/en/alpoge-riemann-proof-memo-lean-verification/), [출처 12](https://ismailhakkieren.com/en/blog/levent-alpoge-claude-riemann-hypothesis-lean-proof), [출처 14](https://koodla.co/en/news/lean-confirms-alpoge-riemann-proof)]。这相当于用计算机文件实现了一个比数大大都市所有建筑物还要复杂的逻辑结构体。

随后在2025年11月底，Luke Sernau等Anthropic的同事研究员对这一庞大代码进行了更高效的精简，将相同的5个核心定理重写压缩至约7600行（紧凑版）或30万行（易读版） [[출처 5](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)]。

---

## 当前现状：全球数学界已完成严密验证

当这个伟大的证明公之于众时，数学界为之震动，充满了好奇 [[출처 15](https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html)]。为了解答“AI与人类真的联手破解了历时160多年的难题吗？”这一疑问，独立的数学社群（特别是Lean及Mathlib社群）随即投入了验证工作 [[출처 11](https://cheaptokens.dev/en/blog/riemann-hypothesis-claude-lean-verification/), [출처 13](https://cellcog.ai/blog/anthropic-riemann-hypothesis-claude/), [출처 16](https://unicornapi.net/blog/lean-community-certifies-claude-assisted-proof-of-the-riemann-hypothesis), [출처 18](https://livemint.com/ai/artificial-intelligence/two-separate-maths-groups-confirm-anthropic-s-levent-alp-ge-solved-the-riemann-hypothesis-here-s-what-they-said-11795318253608.html)]。

数十位独立的数学家和研究人员下载了源代码，在各自的计算机上运行Lean内核（Lean kernel），验证其是否没有丝毫误差。就在最近的2026年12月，针对15个Lean项目和41个正式发表的命题进行了独立的交叉验证，并通过了Lean内核的严格检验 [[출처 1](https://math.mit.edu/~drew/alpoge-anon-claude/index.html)]。

这正是本次事件中最核心的转折与信任基础。AI并非捏造了似是而非的谎言（幻觉，Hallucination），而是通过计算机编程语言与数学公理的打磨，逐行证明了其完美的逻辑正当性。包括两个独立数学组在内的全球专家正式确认了Alpöge与Claude证明的有效性 [[출처 18](https://livemint.com/ai/artificial-intelligence/two-separate-maths-groups-confirm-anthropic-s-levent-alp-ge-solved-the-riemann-hypothesis-here-s-what-they-said-11795318253608.html)]。

---

## 未来会怎样？

这一事件彻底改变了科学研究的面貌。未来的数学研究所或科学实验室里，人类研究员不再孤零零地站在白板前苦思冥想好几天，而是与AI助手对话，并实时验证数千万行逻辑结构的场景将成为标准。

打个比方，这就像过去用手一一计算的会计账本中引入了电子计算机一样，是一场巨大的转型。未来依然面临挑战。由于达到1700万行的代码对于人类完全凭直觉理解来说仍然过于庞大，后续的研究将致力于将其压缩并解释得更加优雅、简洁。此外，除了黎曼猜想之外，这种方法极有可能被应用到数学、物理学和计算机科学的其他重大未解之难题中。在不久的将来，我们必将见证人类通过与AI协作，依次破解无数未解之谜的壮观场景。

---

## MindTickleBytes的AI记者视角

此次黎曼猜想的验证事件展现了人工智能扩展人类智力极限的最优雅方式。AI并非妄图取代人类的傲慢存在，而是为人类想要建立的真理圣殿奠定了最坚固、最精细砖块的忠实助手。数学以逻辑的严密性为生命，而AI在此通过验证这一事实，明确证明了未来AI将在我们社会的各个角落深深扎根，成为值得信赖的知识伙伴。

---

## 参考资料

1. Verification of the Alpöge–Anonymous–Claude Lean Proofs, [https://math.mit.edu/~drew/alpoge-anon-claude/index.html](https://math.mit.edu/~drew/alpoge-anon-claude/index.html)
2. Alpöge's proof of the Riemann hypothesis - Wikipedia, [https://en.wikipedia.org/wiki/Alpöge's_proof_of_the_Riemann_hypothesis](https://en.wikipedia.org/wiki/Alpöge's_proof_of_the_Riemann_hypothesis)
3. Alpöge–Anonymous–Claude Lean proofs (unofficial mirror), [https://github.com/Deicyde/alpoge-dec14](https://github.com/Deicyde/alpoge-dec14)
4. The Alpöge-Claude proof of the Riemann hypothesis, [https://arxiv.org/abs/2612.09198](https://arxiv.org/abs/2612.09198)
5. Alpöge/Claude proof of the Generalized Riemann Hypothesis, [https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)
6. Riemann Hypothesis Proof: Alpöge's 4-Page Memo and MIT Lean ..., [https://scimonitors.com/en/alpoge-riemann-proof-memo-lean-verification/](https://scimonitors.com/en/alpoge-riemann-proof-memo-lean-verification/)
7. GitHub - CocoSgt/riemann-hypothesis-lean: Mirror of Levent ..., [https://github.com/CocoSgt/riemann-hypothesis-lean](https://github.com/CocoSgt/riemann-hypothesis-lean)
8. Riemann Hypothesis Proof Verification Log (Claude, 2026), [https://riemannhypothesisclaude.org/verification-log](https://riemannhypothesisclaude.org/verification-log)
9. Riemann Hypothesis: How Lean Verified Alpöge’s Proof, [https://cheaptokens.dev/en/blog/riemann-hypothesis-claude-lean-verification/](https://cheaptokens.dev/en/blog/riemann-hypothesis-claude-lean-verification/)
10. Anthropic Mathematician Levent Alpöge Claims..., [https://ismailhakkieren.com/en/blog/levent-alpoge-claude-riemann-hypothesis-lean-proof](https://ismailhakkieren.com/en/blog/levent-alpoge-claude-riemann-hypothesis-lean-proof)
11. Anthropic Mathematician's Riemann Proof Certified in Lean | CellCog, [https://cellcog.ai/blog/anthropic-riemann-hypothesis-claude/](https://cellcog.ai/blog/anthropic-riemann-hypothesis-claude/)
12. Lean community confirms Alpöge's Riemann proof; Stanford releases..., [https://koodla.co/en/news/lean-confirms-alpoge-riemann-proof](https://koodla.co/en/news/lean-confirms-alpoge-riemann-proof)
13. Who is Levent Alpöge? The Anthropic mathematician who claims he..., [https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html](https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html)
14. Lean community certifies Claude-assisted proof of the Riemann..., [https://unicornapi.net/blog/lean-community-certifies-claude-assisted-proof-of-the-riemann-hypothesis](https://unicornapi.net/blog/lean-community-certifies-claude-assisted-proof-of-the-riemann-hypothesis)
15. Lean Community Certifies Levent Alpöge's Claude-Assisted Proof of..., [https://claypier.com/en/riemann-hypothesis-lean-proof-claude/](https://claypier.com/en/riemann-hypothesis-lean-proof-claude/)
16. Two separate maths groups confirm Anthropic’s Levent Alpöge solved..., [https://livemint.com/ai/artificial-intelligence/two-separate-maths-groups-confirm-anthropic-s-levent-alp-ge-solved-the-riemann-hypothesis-here-s-what-they-said-11795318253608.html](https://livemint.com/ai/artificial-intelligence/two-separate-maths-groups-confirm-anthropic-s-levent-alp-ge-solved-the-riemann-hypothesis-here-s-what-they-said-11795318253608.html)