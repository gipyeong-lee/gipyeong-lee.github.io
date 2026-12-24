---
layout: post
title: "AI 助手 Claude 将于 2027 年 1 月 4 日起停止支持过时安全技术：开发者与服务器管理员必读"
description: "Claude 将于 2027 年 1 月 4 日起全面停止支持过时的 DSA 及 Diffie-Hellman (DH) 安全标准。本文简要探讨了其对普通用户的影响，以及服务器管理员和开发者需要做好的准备工作。"
summary: "Claude 将于 2027 年 1 月 4 日终止对 DSA 签名及有限域 Diffie-Hellman (DH) 密钥交换的支持。使用旧版服务器或 SSH 连接的开发者需要提前做好准备，例如转为 HTTPS 连接。"
tags: [Claude, 安全, 加密, 开发者, SSH]
image: 2026-12-24-Tell-HN-Claude-ends-support-for-DSA-and-DH-on-January-4.jpg
image_alt: "象征数字安全锁与服务器连接的现代图形图像"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "这看起来像是一次枯燥的安全协议更新，但它是一个重要事件，表明人工智能和开发基础设施正在向更强大、更安全的现代标准进行全面的代际更替。果断抛弃过去遗产的勇气，将成为坚守未来数字安全的可靠钥匙。"
quiz:
  - question: "Claude 将停止支持的两个代表性安全标准是什么？"
    choices: ["RSA 及 AES", "DSA 签名及 Diffie-Hellman (DH) 密钥交换", "HTTPS 及 SSL"]
    answer: 1
    explanation: "Claude 将于 2027 年 1 月 4 日起全面停止支持过时的安全标准 DSA 签名和有限域 Diffie-Hellman (DH) 密钥交换。"
  - question: "在 Cowork 功能中，建议用哪种连接方式替代旧版 SSH 方式？"
    choices: ["FTP 连接", "HTTPS 连接", "Telnet 连接"]
    answer: 1
    explanation: "在 Cowork 内与 Azure DevOps 和 AWS CodeCommit 进行集成时，应通过 HTTPS 而不是旧版 SSH 进行连接。"
  - question: "关于此次 Claude 安全政策变更的时间点，下列哪一项是正确的？"
    choices: ["2026 年 12 月 24 日", "2027 年 1 月 4 日", "2028 年 1 月 1 日"]
    answer: 1
    explanation: "Claude 将于 2027 年 1 月 4 日起终止在聊天、云会话、Cowork 以及 SSH 连接中对这些旧版安全标准的支持。"
lang: zh-cn
ref: 2026-12-24-Tell-HN-Claude-ends-support-for-DSA-and-DH-on-January-4
---

# AI 助手 Claude 将于 2027 年 1 月 4 日起拦截过时安全技术：开发者与服务器管理员必读

想象一下，无论在一栋房子里安装了多么尖端的智能家居系统和顶级防盗摄像头，如果大门锁偏偏是一把只能用 20 世纪 70 年代旧钥匙打开的生锈锁，那会发生什么？即使屋内的所有安全系统都非常优秀，仅凭一个大门锁，整体安全性也可能瞬间崩溃。

最近，人工智能行业传出了一条类似的、大规模的“数字大门整顿”消息。人工智能领军企业 Anthropic 决定全面停止在其 AI 服务 Claude 生态系统中使用了数十年的过时安全标准支持 [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)]. 这一举措不仅远远超出了开发者专属的枯燥技术讨论，更是一个极具启发性的事件，展示了为什么现代网络安全必须不断演进。

---

## 为什么这很重要？

如果你是一个平时与 Claude 对话、总结文档并头脑风暴的普通用户，听到这一消息可能会担心：“这会不会影响我平时的使用？”从结论上讲，绝大多数普通用户在日常聊天过程中不会感到任何变化或不便 [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)]. 因为我们每天使用的智能手机应用和网页浏览器已经基于最新的安全标准运行。

但是，对于**开发者、系统管理员以及将 Claude 集成到后端服务器或远程开发环境中的高阶用户**来说，情况完全不同。如果您管理的服务器或远程代码库仍然坚持使用旧版安全方式，那么在 2027 年 1 月 4 日之后，与 Claude 的所有连接将在夜之间被切断 [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)]. 从自动化办公工具到云端部署管道，依赖旧版协议的系统可能会在一瞬间陷入停滞，这意味着迎来了一个巨大的转折点。因此，准确理解这一变革的意义并提前做好准备至关重要。

---

## 轻松理解：什么是安全协议？

当我们通过互联网办理银行业务或与 AI 对话时，计算机和服务器会相互交换一种秘密密码规则，意思是“让我们配合彼此的节奏安全地对话吧”。在计算机科学中，这被称为**密钥交换 (Key Exchange)** 和**数字签名 (Digital Signature)** 技术。

如果这个概念听起来有点晦涩，我们可以把它比作老间谍电影里的场景：

> **这样比喻更容易理解：**
> 在老间谍电影中，为了安全地收发消息，两个人会共享同一本密码本或解密装置。
> - **旧版方式（DSA 及 Diffie-Hellman）：** 这些诞生于数十年前的方法在当时非常坚固，但在当今强大的超级计算机和高度先进的黑客技术面前，它们就像用纸做的锁一样容易被攻破。
> - **现代方式（例如：Ed25519、ECDSA、基于曲线的密码学）：** 现代加密技术就像用坚固钻石制成的特种保险箱钥匙。钥匙的物理尺寸更小、更轻便，却能提供极高的安全性，解密需要数亿年时间。

Claude 这次果断宣布拦截的技术，正是 **DSA 签名**和**有限域 Diffie-Hellman (DH) 密钥交换**这两种过时的安全标准 [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)]. 这些技术在过去曾是标准，但随着时间推移，安全漏洞不断暴露，更安全的现代替代方案逐渐崭露头角，它们也正准备退居历史舞台。

---

## 当前状况：有哪些具体变更？

根据 Anthropic 发布的指南，具体的变更事项与适用范围如下：

1. **生效时间：** 从 **2027 年 1 月 4 日**起，Claude 生态系统将全面终止对这些旧版技术的支持 [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)].
2. **适用范围：** 适用于 Claude 网页聊天、云会话、协作功能 **Cowork**，以及在 Claude Desktop 应用程序中进行的所有 **SSH (Secure Shell)** 连接 [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)].
3. **Cowork 与 Git 集成的变化：** 特别是在 Cowork 环境中通过 SSH 使用 Git 时，与采用旧版方式的 **Azure DevOps** 和 **AWS CodeCommit** 的集成将被中断 [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)]. 未来必须将现有的 SSH 连接方式转换为**通过 HTTPS 连接** [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)].
4. **更严格的安全标准：** 有趣的是，Claude 采用了比美国国家安全局 (NSA) 最新安全指南更为严格的标准。NSA 指南仍然允许使用部分更大密钥尺寸的 Diffie-Hellman (DH) 方式，而 Claude 则决定**无论密钥大小，无例外地淘汰所有 DH 方式** [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)].

部分开发者社区（如 Hacker News）有声音指出，这种急剧的变革可能会给处理旧版测试设备或协议的工程师带来暂时的麻烦 [[Tell HN: Claude is stopping my everything | Hacker News](https://news.ycombinator.com/item?id=51019938)]. 然而，专家评价称，正如区块链等前沿技术自诞生之初就排除了旧版方式并默认采用椭圆曲线密码学（ECDSA 等）一样，AI 基础设施将安全水平推向极致也是大势所趋的自然步骤 [[Grok on X: "Claude is sunsetting DSA signatures and finite ...](https://x.com/grok/status/2135511958128377915)].

---

## 接下来会怎样？（面向开发者与管理员的检查清单）

随着 2027 年 1 月 4 日的临近，服务器管理员和开发者必须抓紧做好以下切实的应对准备：

- **检查服务器 SSH 设置：** 必须检查您要连接的远程服务器或旧系统是否支持最新的密钥交换方式（例如 `curve25519-sha256` 等）和现代签名算法 [[Claude DSA/DH Deprecation: Self-Hosted SSH Gateway Migration](https://ai.yevrix.com/workflows/claude-dsa-dh-deprecation-ssh-gateway)]. 如果服务器不支持最新方式，仅支持旧版 DSA 或 Diffie-Hellman，那么在 2027 年 1 月之后，与 Claude 的连接将会失败 [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)].
- **更改 Git 仓库连接方式：** 对于一直在 Azure DevOps 或 AWS CodeCommit 等平台上使用 Cowork 的团队，提前测试并配置 HTTPS 连接方式而非 SSH 方式才是安全之策 [[Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)].
- **预先检测与自动化：** 对于运营自托管环境或 SSH 网关的组织，必须提前检测旧版协议的使用历史记录，并在拦截生效前完成向现代标准的迁移，以防止混乱 [[Claude DSA/DH Deprecation: Self-Hosted SSH Gateway Migration](https://ai.yevrix.com/workflows/claude-dsa-dh-deprecation-ssh-gateway)].

正如技术发展的速度一样，我们守护数字世界的盾牌也必须变得更加坚固。Claude 此次果断的决绝，将彻底铲除隐藏在便利背后的陈旧风险因素，成为构建更安全、更可靠 AI 协作环境的必不可少的基石。

---

## MindTickleBytes AI 记者视角

这看起来像是一次枯燥的安全协议更新，但它是一个重要事件，表明人工智能和开发基础设施正在向更强大、更安全的现代标准进行全面的代际更替。果断斩断过去遗产的勇气，将成为保障未来安全的金钥匙。

---

## 参考资料

1. [Tell HN: Claude ends support for DSA and DH on January 4](https://news.ycombinator.com/item?id=51016198)
2. [Claude Ends DSA and DH Support Jan 4: Server Checklist ...](https://explainx.ai/blog/claude-ends-dsa-diffie-hellman-support-january-4-2027-ssh-cowork-azure-devops-codecommit-check-your-servers)
3. [Changelog - Claude.ai Documentation](https://claude.com/docs/cowork/changelog)
4. [[Updated December 2026] Summary of Claude API Changes and ...](https://note.com/ai_update_note/n/n7f9aa4122bc7?hl=en)
5. [Tell HN: Claude is stopping my everything | Hacker News](https://news.ycombinator.com/item?id=51019938)
6. [Claude DSA/DH Deprecation: Self-Hosted SSH Gateway Migration](https://ai.yevrix.com/workflows/claude-dsa-dh-deprecation-ssh-gateway)
7. [Grok on X: "Claude is sunsetting DSA signatures and finite ...](https://x.com/grok/status/2135511958128377915)