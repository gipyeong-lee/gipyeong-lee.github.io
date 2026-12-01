---
layout: post
title: "AI破解了密码？Anthropic的“后量子密码”研究对我们的意义"
description: "AI企业Anthropic发现了下一代量子密码体系的数学漏洞。让我们轻松了解这对我们的日常生活和加密意味着什么。"
summary: "Anthropic发现了针对为应对量子计算机而制定的下一代密码标准的理论攻击方法。虽然对目前使用的密码没有直接威胁，但这是一项对未来安全具有重要里程碑意义的研究。"
tags: [AI, 安全, 密码学, Anthropic, 量子计算机]
image: 2026-12-01-Anthropic-plans-announcement-around-the-security-of-post-quantum-encryption.jpg
image_alt: "象征数字加密网络与量子安全的未来感蓝色调图形"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "这项研究是一个具有象征意义的事件，表明AI不仅能进行简单的文本生成，还能在高度的数学领域开启新的范式。"
quiz:
  - question: "Anthropic此次发表的研究影响的对象是什么？"
    choices: ["当前日常广泛使用的所有密码", "能够驱动未来后量子密码系统的潜在系统", "整个比特币区块链网络"]
    answer: 1
    explanation: "Anthropic的研究内容影响未来的后量子密码系统，对当今广泛使用的密码没有即时威胁。"
  - question: "Anthropic发现的数学攻击对象相关的主要问题是什么？"
    choices: ["质因数分解问题", "模块格（Module-lattice）问题及 ML-KEM", "对称密钥加密位数缩减问题"]
    answer: 1
    explanation: "Anthropic发现了攻击特定模块格问题（包括 ML-KEM 以及 Ring- 和 Module-LWE 版本）的量子准多项式时间算法等。"
  - question: "目前普通用户或企业面临的即时安全威胁处于什么水平？"
    choices: ["所有网上银行账户都很危险", "没有即时威胁，这是针对未来系统的研究阶段", "暂时不要使用互联网"]
    answer: 1
    explanation: "专家强调，目前使用的密码没有即时威胁，影响仅限于未来的后量子密码体系。"
lang: zh-cn
ref: 2026-12-01-Anthropic-plans-announcement-around-the-security-of-post-quantum-encryption
---

想象一下。我们每天使用的智能手机消息、网上银行交易以及保存在云端的珍贵照片，都通过坚固的“数字锁”锁着。这把锁受到世界顶尖数学家齐心协力构建的密码体系保护。然而某一天，如果有一家人工智能（AI）企业登场并宣布“这种未来锁也存在理论上的漏洞”，会怎么样呢？这就好比发现了能够打开世上所有大门的钥匙设计图，让我们一起来探究这条消息背后的真相。

最近，人工智能领域的领先企业 Anthropic 计划发布一项可能动摇下一代密码安全的重大数学发现和研究的消息，让全世界为之震动 [参考路透社报道：[Anthropic plans announcement around the security of...](https://www.tradingview.com/news/reuters.com,2026:newsml_L6N47B0U0:0-anthropic-plans-announcement-around-the-security-of-post-quantum-encryption-sources-say/)].这究竟是怎么回事？

## 为什么这很重要？

我们所生活的数字世界建立在名为“密码”的无形盾牌之上。在网上商城刷卡时、用聊天软件交流秘密时，都会使用密码。然而，不断有警告称，一旦量子计算机（预计将拥有比现有计算机快数万倍以上运算能力的未来超级计算机）实现商业化，今天我们使用的大多数密码就会像巧克力融化在热水里一样，在瞬间被瓦解。

为了解决这个问题，科学家们一直在开发基于量子计算机也难以破解的新数学问题的“后量子密码（Post-Quantum Cryptography，旨在量子计算机时代也能保持安全的下一代密码技术）” [参考卫报报道：[Anthropic Reportedly Set to Reveal Attack on ML-KEM Encryption...](https://clashreport.com/world/articles/anthropic-post-quantum-encryption-ml-kem-c1stqwmyp1/)；参考CNN报道：[Anthropic’s AI finds theoretical ways to attack data-protecting...](https://edition.cnn.com/2026/11/30/tech/anthropic-ai-internet-cybersecurity)]. 

然而，Anthropic 的这项研究恰恰找到了能够击穿这一“下一代盾牌”的理论漏洞，从而引发了巨大的轰动。如果盾牌并不完美，我们可能需要从头开始重新绘制即将到来的量子时代的安全设计蓝图。随着这则消息的传出，市场也给出了热烈的反应，Anthropic (ANT) 股价自 IPO（首次公开募股）当天以来首次突破 115 美元，备受关注 [参考雅虎财经报道：[Anthropic Finds Cryptography Weaknesses With No Immediate Threat](https://finance.yahoo.com/technology/ai/articles/anthropic-finds-cryptography-weaknesses-no-002436891.html)].

---

## 轻松理解：格密码与 AI 的解谜

那么，Anthropic 发现的漏洞究竟是什么？让我们用简单的话来解释一下。

我们锁家门时使用的钥匙是有凹槽的形状。然而，现代数字密码使用的是将极大的质因数（能把某个数整除的素数）相乘的方式。“3乘以5等于15”很容易，但反过来“把数字15拆成两个素数的乘积”时，由于情况变多，即便是计算机也需要花费很长时间，这就是它的原理。

打个比方，这就像是在巨大的迷宫中寻找最快出口的游戏。许多后量子密码方式都基于名为**“格（Lattice）问题”**的高维几何谜题。

* **格密码的比喻：** 想象一下，在一个数千维的巨大多维空间中插着数十万根针，寻找这些针之间最短距离的寻路游戏。无论是人类还是现有计算机，想要逃出这个迷宫都需要花费相当于宇宙年龄的时间。

然而，这一次 Anthropic 的 AI 和研究人员实现了数学上的突破，找到了能够攻击这些复杂格问题中的 **ML-KEM**（后量子密码标准之一）或 **Ring- 和 Module-LWE**（Learning With Errors）问题特定版本的理论方法，即“量子准多项式时间算法（quantum, quasi-polynomial-time algorithm）” [参考 Clash Report 报道：[Anthropic Reportedly Set to Reveal Attack on ML-KEM Encryption...](https://clashreport.com/world/articles/anthropic-post-quantum-encryption-ml-kem-c1stqwmyp1/)；参考 CIRG 发布：[Initial Assessment of Anthropic’s Findings on Lattice... — CIRG](https://cirg.org/statements/1/)].

简单来说，这就好比不是一条一条地走遍迷宫的所有道路，而是找到了直击迷宫结构漏洞的捷径线索。著名密码学家纳迪姆·科贝伊西（Nadim Kobeissi）也通过社交媒体 X 证实，他获取了 Anthropic 正在准备的密码分析结果副本，并确认“该结果确实存在” [参考 Decrypt 报道：[Anthropic’s Rumored Crypto Breakthrough Is Real, But... - Decrypt](https://decrypt.co/384254/anthropic-crypto-breakthrough-real-bitcoin-safe-cryptography)].

---

## 当前状况：我的账户马上会被盗吗？

听到这些，你可能会感到不安：“啊？那今天我的银行账户或密码不是很危险吗？”但**从结论上来说，完全不是这样。**

根据安全专家和外媒报道，这项研究**并不是直接瓦解我们今天在互联网上广泛使用的标准加密体系 [参考 WIRED 报道：[Relax, Anthropic Probably Didn’t Break Encryption. | WIRED](https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/)；参考雅虎财经报道：[Anthropic Finds Cryptography Weaknesses With No Immediate Threat](https://finance.yahoo.com/technology/ai/articles/anthropic-finds-cryptography-weaknesses-no-002436891.html)].** 

受影响的对象仅仅是为了应对未来量子计算机时代而正在深入研究的“后量子密码系统”的潜在基础。也就是说，这相当于为了让未来的盾牌更加坚固而提前进行彩排时发现了漏洞。由于对日常的网上购物或金融交易没有即时的直接威胁，大家可以放心 [参考雅虎财经报道：[Anthropic Finds Cryptography Weaknesses With No Immediate Threat](https://finance.yahoo.com/technology/ai/articles/anthropic-finds-cryptography-weaknesses-no-002436891.html)；参考 CNN 报道：[Anthropic’s AI finds theoretical ways to attack data-protecting...](https://edition.cnn.com/2026/11/30/tech/anthropic-ai-internet-cybersecurity)].

有趣的是，Anthropic 在准备向世人公布这一重大的安全相关研究成果的过程中，曾短暂延迟了下一代 AI 模型的训练日程 [参考 Coindesk 报道：[Cointelegraph Bitcoin & Ethereum Blockchain News](https://cointelegraph.com/)].这充分展现了 AI 自行打破科学与数学极限并发现新知识的速度是何等惊人。

---

## 接下来会如何？

Anthropic 的这一发现表明，人工智能已经超越了单纯的写作或编码辅助工具，发展到了敲击现代数学与密码学最深处城墙的水平。

未来的前景十分明朗：
1. **安全标准的演进：** 学术界和安全行业将根据 Anthropic 即将发布的具体数学论文，着手制定弥补格密码漏洞的对策。
2. **AI 与安全的共存：** 在未来，试图利用量子计算机进行攻击的势力，与为阻止攻击而调动 AI 加强盾牌的安全系统之间，激烈的头脑风暴将成为常态。

我们需要记住的是，这项研究并不意味着技术的毁灭，而是**为了更安全未来的预防针**。多亏了 AI 发现的漏洞，我们才得以在真正的量子计算机时代到来之前，提前建造更加坚固的数字金库。

---

## 参考资料

1. [知情人士称 Anthropic 计划发布关于后量子加密安全性的公告](https://www.tradingview.com/news/reuters.com,2026:newsml_L6N47B0U0:0-anthropic-plans-announcement-around-the-security-of-post-quantum-encryption-sources-say/) - 路透社通过 TradingView
2. [据《卫报》报道，Anthropic 据悉将公布对 ML-KEM 加密标准的攻击](https://clashreport.com/world/articles/anthropic-post-quantum-encryption-ml-kem-c1stqwmyp1/) - Clash Report
3. [Anthropic 传闻中的密码学突破属实，但比特币和互联网是安全的](https://decrypt.co/384254/anthropic-crypto-breakthrough-real-bitcoin-safe-cryptography) - Decrypt
4. [Anthropic 发现密码学漏洞，暂无即时威胁](https://finance.yahoo.com/technology/ai/articles/anthropic-finds-cryptography-weaknesses-no-002436891.html) - 雅虎财经
5. [Anthropic 的 AI 发现了攻击数据保护数学的理论方法](https://edition.cnn.com/2026/11/30/tech/anthropic-ai-internet-cybersecurity) - CNN
6. [Cointelegraph 比特币与以太坊区块链新闻](https://cointelegraph.com/) - Cointelegraph
7. [别慌，Anthropic 大概率没有破解加密](https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/) - WIRED
8. [对 Anthropic 关于基于格的密码学研究发现的初步评估](https://cirg.org/statements/1/) - CIRG