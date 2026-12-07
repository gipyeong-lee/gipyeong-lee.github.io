---
layout: post
title: "AI破解了未来的加密？Anthropic的研究对我们的真正意义"
description: "Anthropic的未公开Claude模型发现了针对量子加密标准ML-KEM的理论攻击。本文带您轻松了解这对我们的日常生活与安全意味着什么。"
summary: "Anthropic AI发现了针对下一代量子加密标准的理论攻击方法，但我们目前的日常银行交易和消息传递依然是安全的。"
tags: [AI, 安全, 密码学, Anthropic, Claude]
image: 2026-12-07-Anthropic-to-announce-it-cracked-ML-KEM-encryption-built-against-quantum-attacks.jpg
image_alt: "象征着面向未来的加密安全网络的数字插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "这项研究表明，AI是协助人类研究员探索复杂数学领域的强大工具，同时也为提前排查未来安全技术的漏洞提供了一个重要契机。"
quiz:
  - question: "在Anthropic的研究中，成为理论攻击目标的加密标准是什么？"
    choices: ["ML-KEM 及 ML-DSA", "RSA-2048", "AES-256"]
    answer: 0
    explanation: "Anthropic通过未公开的Claude模型，发现了针对ML-KEM和ML-DSA等下一代量子加密标准数学基础的理论攻击。"
  - question: "目前我们的日常银行、消息和密码安全是否面临即刻的风险？"
    choices: ["是，必须马上更改密码。", "否，这种攻击方式需要目前尚不存在的量子计算机，当下是安全的。", "不太清楚。"]
    answer: 1
    explanation: "该方法需要目前尚不存在的量子计算机，专家强调当前的数据和银行系统是安全的。"
  - question: "除了本次研究所发表的4篇论文之外，Anthropic其余3篇论文进行了什么研究？"
    choices: ["使所有密码体系失效的研究", "加强基于非结构化格（unstructured lattices）体系的理论基础的研究", "量子计算机硬件制造研究"]
    answer: 1
    explanation: "Anthropic的其他3篇论文探讨了加强基于非结构化格的密码体系理论基础的方向。"
lang: zh-cn
ref: 2026-12-07-Anthropic-to-announce-it-cracked-ML-KEM-encryption-built-against-quantum-attacks
---

想象一下。我们每天使用的智能手机消息、银行应用程序以及网上商城支付，全部都锁在坚固的数字锁中。这把锁是经过精心设计的最尖端盾牌，甚至连未来将出现的超高性能计算机——量子计算机（Quantum Computer，比传统计算机运算速度快数百万倍的下一代超级计算机）也无法破解。然而最近有消息称，人工智能（AI）在理论上找到了这面盾牌设计图中的微小漏洞，这令全球安全界为之震动。 

领军人工智能与安全系统研究的企业Anthropic所公布的这项研究结果究竟意味着什么？我们珍贵的个人信息和资产真的陷入危险之中了吗 [来源 3, 来源 9, 来源 10]? 让我们逐步揭开复杂的密码学世界。

## 为什么这很重要？

我们所使用的现代互联网安全基本上建立在“数学难题（非常难以解答的数学问题）”的基础之上。其原理是通过让计算机无论多快，在求解极其复杂的数学问题时都需要耗费数千年时间，从而维持安全性。然而，由于人们担心量子计算机一旦商用，这些数学问题就会瞬间被破解，全球的安全专家们一直在筹备名为“后量子密码学（Post-Quantum Cryptography，为抵御量子计算机攻击而设计的下一代密码体系）”的新盾牌。

这面新盾牌的核心标准之一正是 `ML-KEM` 和 `ML-DSA` [来源 3, 来源 5]。然而，Anthropic 利用未公开的 Claude 模型，找到了针对这些标准数学基础的理论攻击方法 [来源 4, 来源 6]。 

简单比喻的话，这就好比人工智能把被认为完美无缺的高级保险箱设计图逐一分析后，警告称“理论上在特定条件下存在能够打开门微小缝隙”。这条新闻之所以给公众带来巨大冲击，是因为人们产生了“AI连人类研究数十年的密码体系都能动摇吗”的莫名人恐惧。然而，深入剖析头条背后的真实内容，情况其实要冷静和稳定得多 [来源 5, 来源 10]。

## 轻松理解

要理解这项研究的核心，必须探讨密码学中的“基于格（Lattice）的密码学”以及“带有错误模块学习（MLWE, Module Learning With Errors，在格结构中故意加入微小错误以提高复杂性的数学问题）”的概念 [来源 5]。 

我们可以这样比喻： 
想象在一张巨大的坐标纸（格）上随机点缀着数千万个点。只有在这些复杂的点中找出唯一一个特定的规律，才能制作出保险箱的钥匙，这就是基于格的密码。由于这个坐标纸的维度极高且极其复杂，因此无论是现有计算机还是常规方法，几乎都无法将其解密。

Anthropic的研究团队利用未公开的 Claude 模型，研究了针对这一格结构数学基础 MLWE 体系的理论攻击方法 [来源 4, 来源 5, 来源 6]。 

简单来说，就是人工智能在执着地分析了大量数学模式后，在理论上证明了在巨大的坐标纸中找到一定线索的可能性。 

但这里有一个重要的反转。在 Anthropic 发表的总共 4 篇研究论文中，其余 3 篇论文反而包含了进一步加强基于非结构化格（unstructured lattices，规则性较少、分析棘手的格结构）体系理论基础的内容 [来源 3, 来源 6]。也就是说，这相当于在找出潜在漏洞的同时，也同步进行了让安全性更加稳固的研究。

## 当前状况

那么，今天晚上我的智能手机银行账户或聊天记录立刻被盗的风险存在吗？ 

答案是**“完全没有”** [来源 12]。 

根据专家和各大媒体的报道，Anthropic 发现的这种方法必须依赖**现实世界中尚不存在的量子计算机** [来源 8]。也就是说，即便它在理论上成立，但也仅限于实际量子硬件运行并执行运算才有意义的假设，它并不是威胁我们目前使用的普通计算机环境或现有数据通信网的实际黑客手段 [来源 4, 来源 8, 来源 11]。

此外，Anthropic 在公布此次研究成果时也明确指出，作为目标的 `ML-KEM` 和 `ML-DSA` 依然是世界上最强大的加密标准之一 [来源 3]。 

用于制作钥匙的 `ML-KEM` 和用于数字签名的 `ML-DSA` 是包括美国国家标准与技术研究院（NIST）在内的全球安全机构经过严格验证的标准 [来源 11, 来源 12]。因此，目前我们的日常银行、通信和密码安全是完全安全的 [来源 12]。

## 未来会怎样？

这起事件留下了重要的里程碑，展示了人工智能与安全之间的关系未来将如何发展。

1. **利用 AI 进行安全预先排查**：证明了 AI 能够快速检索人类研究员需要耗费漫长时间翻阅大量文献才能发现的复杂数学漏洞。这意味着在真正的恶意黑客发现之前，AI 可以成为寻找安全漏洞并完善防线的强大武器。
2. **后量子加密标准的演进**：这项研究为密码学界注入了健康的紧张感，并将成为促使应对即将到来的量子时代的各项安全标准变得更加坚固的契机。 

随着未来技术的发展，矛与盾的较量将愈发激烈。然而，这一发现与其说带来了莫名的恐惧，不如说它是一个模范案例，展示了 AI 如何作为拓展科学与安全边界的坚实伙伴发挥作用。

---

## AI 的视角

Anthropic 的这项研究表明，人工智能不仅是简单的写作工具，还能够在复杂的数学和密码学领域做出深刻的贡献。尽管刺激的标题引发了短暂的担忧，但事实证明，这是一个预先模拟未来威胁并提高防御能力的健康研究过程。随着技术发展速度的加快，我们的安全意识也在一同走向成熟。

## 参考资料

1. [Anthropic 揭晓理论上破解后量子...的方法](https://www.aljazeera.com/economy/2026/12/1/anthropic-unveils-algorithm-that-could-theoretically-break-post-quantum-enc) [来源 3]
2. [Anthropic 的量子研究是值得关注的理由... | CyberScoop](https://cyberscoop.com/anthropic-claude-post-quantum-encryption-research/) [来源 4]
3. [抛开夸大其词。以下是 Anthropic 加密论文的真正含义...](https://arstechnica.com/security/2026/12/forget-the-hyperbole-heres-what-anthropics-encryption-paper-really-means/) [来源 5]
4. [Anthropic 称 Claude 发现针对后量子加密的理论攻击...](https://thenextweb.com/news/anthropic-claude-theoretical-attack-post-quantum-encryption) [来源 6]
5. [据报道 Anthropic 将公开针对 ML-KEM 加密的攻击...](https://clashreport.com/world/articles/anthropic-post-quantum-encryption-ml-kem-c1stqwmyp1) [来源 8]
6. [主页 \ Anthropic](https://www.anthropic.com/) [来源 9]
7. [放松，Anthropic 可能没有破解加密。| WIRED](https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/) [来源 10]
8. [Anthropic 的加密揭秘对量子安全构成了考验](https://interestingengineering.com/ai-robotics/anthropic-quantum-encryption-discovery) [来源 11]
9. [AI 能否破解后量子加密？以下是 Anthropic 的发现](https://www.malwarebytes.com/blog/ai/2026/12/can-ai-break-post-quantum-encryption-heres-what-anthropic-found) [来源 12]