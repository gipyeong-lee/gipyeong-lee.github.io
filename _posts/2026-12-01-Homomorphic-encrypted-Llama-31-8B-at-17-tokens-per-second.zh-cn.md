---
layout: post
title: "如果能在完全隐藏秘密的同时与AI对话呢？基于加密数据运行的 Llama 3.1 的秘密"
description: "用通俗易懂的语言解释贝尔福实验室（Belfort Labs）的 Bel-0 与 Meta Llama 3.1 8B 人工智能的创新隐私技术，该技术通过完全同态加密（FHE）在不解密数据的情况下进行推理。"
summary: "探讨应用了完全同态加密（FHE）技术、在不解密数据的情况下直接执行AI运算的 Bel-0 以及硬件创新。"
tags: [AI隐私, Llama3.1, 完全同态加密, FHE, 贝尔福实验室, Taalas]
image: 2026-12-01-Homomorphic-encrypted-Llama-31-8B-at-17-tokens-per-second.jpg
image_alt: "表现通过完全同态加密技术处理加密数据的 AI 服务器和芯片的概念插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "过去隐私与 AI 性能常被视为零和博弈，但随着 FHE 和定制硅片的出现，数据主权正开启全新的地平线。"
quiz:
  - question: "贝尔福实验室于 2026 年 11 月 30 日公开的 Bel-0 研究预览版基于 Meta 的哪款 AI 模型？"
    choices: ["Llama 3.1 8B Instruct", "Llama 3.1 70B Instruct", "Llama 3.1 405B Instruct"]
    answer: 0
    explanation: "Bel-0 是一个公开的研究预览版，在完全加密的数据上运行 Meta 的 Llama 3.1 8B Instruct 模型。"
  - question: "哪项核心加密技术使数学运算能够在不解密数据的情况下进行？"
    choices: ["零知识证明 (ZKP)", "完全同态加密 (FHE)", "抗量子密码学 (PQC)"]
    answer: 1
    explanation: "完全同态加密（Fully Homomorphic Encryption, FHE）是一种在不解密数据的情况下直接对加密状态进行运算的技术。"
  - question: "Taalas 公开的 HC1 芯片具有什么特点？"
    choices: ["将 GPU 内存扩展 10 倍", "将 Llama 3.1 8B 模型直接硬编码到硅片中的定制 ASIC", "云服务器之间的通信加密加速器"]
    answer: 1
    explanation: "Taalas 的 HC1是将 Meta 的 Llama 3.1 8B 语言模型直接硬编码到硅片中以支持超高速运算的定制 ASIC。"
lang: zh-cn
ref: 2026-12-01-Homomorphic-encrypted-Llama-31-8B-at-17-tokens-per-second
---

想象一下。今晚，你必须将非常敏感的健康诊断书或公司机密文件发送给人工智能（AI）请求分析。但是，如果直接将我的数据上传到云服务器，又会担心黑客攻击或隐私泄露。“如果 AI 在完全看不到我原始数据的情况下，能够以加密状态完美地生成回答，会怎么样呢？”

这个宛如想象的故事正向现实大步迈近。最近在人工智能界，一项不解密数据、仅用1秒钟都不用的时间就能进行运算的梦想技术，正与开源 AI 模型相结合而备受瞩目 [出处: Belfort Labs Releases Bel-0, an LLM Running Entirely on Encrypted Data](https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/)。今天在 MindTickleBytes 中，我们将为您通俗易懂地揭开这项将改变全球 AI 隐私格局的技术面纱。

---

## 为什么这很重要？

我们每天使用的聊天机器人和 AI 服务虽然便捷，但却带有根本性的担忧。我输入的每一个问题和个人信息都会被传输到云服务器，并以“解密后的原始”形式进行暂时处理。如果服务器管理员心怀不轨或安全系统被攻破，敏感信息就有原封不动泄露的风险。

如果在金融、医疗、法律、国防等需要严密安全的领域，引入 AI 必然会面临巨大的安全壁垒。此次登场的加密 AI 技术提出了 **“在 100% 保证数据秘密的同时，充分享受 AI 强大智能的方法”** [出处: Belfort Labs Releases Bel-0, an LLM Running Entirely on Encrypted Data](https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/)。企业可以在没有暴露客户信息风险的情况下随心所欲地利用 AI，个人也能从隐私侵犯的恐惧中解放出来。捕获安全与 AI 利用两只兔子的钥匙终于露出了庐山真面目。

这项创新之所以重要，是因为数据隐私不仅是个人喜好，更是决定企业和国家生死的关键要冲。过去，为了保护数据，人们不得不放弃使用云服务，或者必须在公司内部直接构建庞大的本地部署（On-Premises）服务器。然而，随着加密运算技术的发展，在不可信的云环境中安全利用顶级 AI 模型的道路已被打开。

---

## 轻松理解：完全同态加密与 AI 的相遇

要理解这项技术的精髓，我们需要了解两大主角。一个是 Meta 创建的开放式人工智能模型 **Llama 3.1（Meta 的高性能开源语言模型系列）**，另一个是不解密数据进行计算的 **FHE（Fully Homomorphic Encryption，完全同态加密：允许在加密状态下直接进行数学运算的加密技术）** [出处: Belfort Labs Releases Bel-0, an LLM Running Entirely on Encrypted Data](https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/), [出处: Llama 3.1 is a new state-of-the-art model from Meta available in 8B, 70...](https://ollama.com/library/llama3.1:8b)。

### 简单来说：保险箱里的机械臂工厂
完全同态加密（FHE）如果用比喻来形容，就像是**“透明但坚固的特种玻璃箱（保险箱）”**里机械臂在工作的场景：

1. 你把珍贵的原始文件放进保险箱并锁上锁。（这就是加密。）
2. 把这个保险箱送到工厂（AI 服务器）。工厂员工没有保险箱的钥匙。因此绝对看不到里面的文件。
3. 但是工厂的特种机械臂利用保险箱外表的形状和结构，在不开箱的情况下，按照文件上记载的内容对文字进行分类和计算。
4. 收到计算结束的保险箱后，你用钥匙打开，就能完好无损地看到原始文件被安全处理后的成果。

Meta 的 Llama 3.1 根据规模分为 8B（80亿参数）、70B（700亿参数）、405B（4050亿参数的大型语言模型）等多种版本 [出处: How to Run Llama 3.1 Models (8B, 70B, 405B) Locally](https://anakin.ai/blog/how-to-run-llama-3-1-models-8b-70b-405b-locally/)，其中 8B 模型正处于研究阶段，以便在上述加密箱中进行运算 [出处: Belfort Labs Releases Bel-0, an LLM Running Entirely on Encrypted Data](https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/)。

---

## 当前现状：贝尔福实验室的 Bel-0 与硬件的挑战

2026 年 11 月 30 日，加密 AI 领域树立了一个重要的里程碑。一家名为**贝尔福实验室（Belfort Labs）**的机构正式发布了完全公开的研究预览版 **Bel-0**，该预览版在完全加密的数据上运行 Meta 的 **Llama 3.1 8B Instruct** 模型 [出处: Belfort Labs Releases Bel-0, an LLM Running Entirely on Encrypted Data](https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/)。

该研究预览版显示出的性能测试结果如下：
- **处理速度**：在 8 个 B200 硬件环境中，每秒处理约 2 个 Token（2 tokens per second）[出处: Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second](https://bel.belfortlabs.com/), [出处: Bel-0 FHE LLM: Encrypted Llama 3.1 8B Preview (Nov 2026 ...](https://explainx.ai/blog/belfort-bel-0-fhe-llm-llama-research-preview-november-2026)。
- **响应延迟**：输出第一个单词所需的时间为 4.8 秒 [出处: Belfort Labs Releases Bel-0, an LLM Running Entirely on Encrypted Data](https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/)。
- **准确度保持**：加密运算过程中产生的误差即 Token 漂移（token drift）仅为 0.028%，展现出与用原始数据处理时几乎无异的准确度 [出处: Bel-0 FHE LLM: Encrypted Llama 3.1 8B Preview (Nov 2026 ...](https://explainx.ai/blog/belfort-bel-0-fhe-llm-llama-research-preview-november-2026)。

当然，与用普通明文（未加密状态）驱动 AI 相比，速度仍然相对较慢，但它实际上验证了“LLM（大型语言模型）能够在加密状态下进行对话”的可能性。

与此相呼应，硬件方面的惊人尝试也在持续进行。人工智能硬件初创公司 Taalas 于 2026 年 2 月公开了定制 ASIC（专用集成电路）**HC1**，该芯片将 Meta 的 Llama 3.1 8B 语言模型架构直接硬编码到了硅半导体芯片中 [出处: [2604.12168] Fully Homomorphic Encryption on Llama 3 model ...Fully Homomorphic Encryption on Llama 3 model for privacy ...Taalas HC1: Hardwiring Llama 3.1 Into Silicon for 17,000 ...](https://arxiv.org/abs/2604.12168), [出处: Taalas HC1: Hardwiring Llama 3.1 Into Silicon for 17,000 ...](https://rits.shanghai.nyu.edu/ai/taalas-hc1-hardwiring-llama-3-1-into-silicon-for-17000-tokens-second/)。这款专用芯片表现出每位用户每秒高达 17,000 个 Token 的惊人性能，正面突破了 AI 运算的物理极限 [出处: [2604.12168] Fully Homomorphic Encryption on Llama 3 model ...Fully Homomorphic Encryption on Llama 3 model for privacy ...Taalas HC1: Hardwiring Llama 3.1 Into Silicon for 17,000 ...](https://arxiv.org/abs/2604.12168), [出处: Taalas HC1: Hardwiring Llama 3.1 Into Silicon for 17,000 ...](https://rits.shanghai.nyu.edu/ai/taalas-hc1-hardwiring-llama-3-1-into-silicon-for-17000-tokens-second/)。学术研究也曾证明，基于 FHE 的 Llama-3 模型在 i9 CPU 环境下可以实现 237 毫秒的延迟以及最高每秒 80 个 Token 的速度，并达到高达 98% 的文本生成准确度 [出处: [2604.12168] Fully Homomorphic Encryption on Llama 3 model ...Fully Homomorphic Encryption on Llama 3 model for privacy ...Taalas HC1: Hardwiring Llama 3.1 Into Silicon for 17,000 ...](https://arxiv.org/abs/2604.12168), [出处: Fully Homomorphic Encryption on Llama 3 model for privacy ...](https://arxiv.org/html/2604.12168v1)。

---

## 未来会怎样？

想象一下。在不久的将来，即使将医院病历作为加密的智能手机文件原封不动地发送给 AI 医生进行远程诊断，医院服务器或 AI 开发商也无法看到我病历中的一个字。企业将能够在内部安全网内自由利用开源 AI，而不必担心泄露给竞争对手。

目前，贝尔福实验室的 Bel-0 等研究预览版仍面临初期的运算速度和成本挑战，但考虑到硬件加速技术和密码学的发展速度，隐私加密 AI 已不再是科幻小说。将数据主权完全交还到我们自己手中的隐私 AI 正在快速向我们走来。

---

## MindTickleBytes 的 AI 记者视角

> 长期以来，隐私与人工智能的性能被视为一种“鱼与熊掌不可兼得”的权衡关系。然而，贝尔福实验室的 Bel-0 与定制硅片的突飞猛进证明了安全性不再是阻碍 AI 发展的绊脚石。在完美隐藏我的数据的同时享受最智能福利的未来，那扇门正在开启。

---

## 参考资料

1. Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second - [https://bel.belfortlabs.com/](https://bel.belfortlabs.com/)
2. Llama 3.1 is a new state-of-the-art model from Meta available in 8B, 70... - [https://ollama.com/library/llama3.1:8b](https://ollama.com/library/llama3.1:8b)
3. How to Run Llama 3.1 Models (8B, 70B, 405B) Locally - [https://anakin.ai/blog/how-to-run-llama-3-1-models-8b-70b-405b-locally/](https://anakin.ai/blog/how-to-run-llama-3-1-models-8b-70b-405b-locally/)
4. Bel-0 FHE LLM: Encrypted Llama 3.1 8B Preview (Nov 2026 ...) - [https://explainx.ai/blog/belfort-bel-0-fhe-llm-llama-research-preview-november-2026](https://explainx.ai/blog/belfort-bel-0-fhe-llm-llama-research-preview-november-2026)
5. [2604.12168] Fully Homomorphic Encryption on Llama 3 model for privacy... - [https://arxiv.org/abs/2604.12168](https://arxiv.org/abs/2604.12168)
6. Fully Homomorphic Encryption on Llama 3 model for privacy... - [https://arxiv.org/html/2604.12168v1](https://arxiv.org/html/2604.12168v1)
7. Taalas HC1: Hardwiring Llama 3.1 Into Silicon for 17,000... - [https://rits.shanghai.nyu.edu/ai/taalas-hc1-hardwiring-llama-3-1-into-silicon-for-17000-tokens-second/](https://rits.shanghai.nyu.edu/ai/taalas-hc1-hardwiring-llama-3-1-into-silicon-for-17000-tokens-second/)
8. Belfort Labs Releases Bel-0, an LLM Running Entirely on... - [https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/](https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/)