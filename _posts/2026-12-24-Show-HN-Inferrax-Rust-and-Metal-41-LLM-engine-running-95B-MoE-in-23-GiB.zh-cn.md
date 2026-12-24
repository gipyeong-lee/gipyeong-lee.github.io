---
layout: post
title: "在MacBook上运行950亿参数巨型AI？‘Inferrax’展现本地AI的未来"
description: "轻松了解开源引擎 Inferrax 的原理与意义，它能在 Apple Silicon MacBook 上以仅 23GiB 内存运行 95B MoE 巨型大语言模型。"
summary: "Inferrax 基于 Rust 和原生 Metal 4.1 构建，无需 Python 或沉重的运行时，即可在 Apple Silicon MacBook 上仅凭 23GiB 内存驱动 95B MoE 模型，突破了本地 AI 的极限。"
tags: [AI, AppleSilicon, Rust, Metal, LocalLLM, Inferrax, MoE]
image: 2026-12-24-Show-HN-Inferrax-Rust-and-Metal-41-LLM-engine-running-95B-MoE-in-23-GiB.jpg
image_alt: "Apple Silicon MacBook 屏幕上运行高性能 AI 引擎 Inferrax 的概念插图"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Inferrax 是本地 AI 的一个重要转折点，摆脱了对沉重云端基础设施的依赖，释放了个体硬件的潜能。"
quiz:
- question: Inferrax 运行的目标硬件环境是什么？
  choices: [Windows 及 NVIDIA GPU, Apple Silicon 及 macOS, Linux 集群服务器]
  answer: 1
  explanation: Inferrax 是专为 Apple Silicon 和 macOS 环境打造的推理引擎，采用原生 Metal 4.1 等技术构建 [出处 9, 出处 12]。
- question: 与传统 MLX 运行时相比，Inferrax 在运行 95B MoE 模型时展现出的内存使用特点是什么？
  choices: [需要比传统多 2 倍以上的内存, 压缩至标准 MLX 一半左右的约 23GiB, 内存使用量没有变化]
  answer: 1
  explanation: 通过内存块（slab）管理和量化技术，Inferrax 仅需约 23.19GiB 的统一内存即可驱动模型，达到标准 MLX（42.62GiB）的一半左右 [出处 9, 出处 15]。
- question: Inferrax 读取检查点（checkpoint）时，以下哪个组件是它不经过的？
  choices: [Python, 内存映射 (mmap), llama.cpp]
  answer: 1
  explanation: Inferrax 不经过 Python、MLX 运行时、llama.cpp 等，而是通过只读 mmap 直接读取 SafeTensors 检查点 [出处 9, 出处 15]。
lang: zh-cn
ref: 2026-12-24-Show-HN-Inferrax-Rust-and-Metal-41-LLM-engine-running-95B-MoE-in-23-GiB
---

想象一下。你正坐在咖啡馆里用笔记本电脑办公。Wi-Fi 连接已经断开，你无需每月向昂贵的云端 AI 服务支付订阅费，全球顶尖性能的巨型人工智能就在你的笔记本里瞬间给出回答。那些需要严格保密的商业机密文档或个人日记，再也不用发送到云端服务器，一切都在你的 MacBook 中得到安全处理。

随着最近在开发者社区 Hacker News 和技术博客生态系统中引起轰动 **Inferrax（专为 Apple Silicon 打造的高性能 AI 推理引擎）**的诞生，这种想象不再只是电影里的情节 [出处 9, 出处 12]。这个拥有高达 950 亿参数的巨型人工智能，竟然只消耗普通 MacBook 一半左右的内存——仅仅 23GiB（吉字节）——就成功运行了起来，彻底颠覆了本地 AI（在本地设备上直接运行的 AI）的格局 [出处 9, 出处 13]。

究竟什么是 Inferrax？它又是如何将如此庞大的 AI 塞进小型笔记本电脑里的呢？让我们一步步揭开这个秘密。

---

## 1. 为什么这很重要？ (Why It Matters)

一直以来，要想使用 AI，我们必须连接大型科技公司的云端服务器。像 ChatGPT 或 Claude 这样的服务就是典型代表。然而，这种云端方式在我们日常生活中带来了三大痛点。首先是**成本与隐私问题**。由于每次都需要向服务器传输数据，处理敏感的个人隐私或企业安全文档变得非常困难，并且 API 调用费用会持续累积。其次是**速度与依赖性**。一旦网络连接不稳定或中断，AI 就会瞬间变成废铁。

第三是**硬件的低效性**。通常拥有几百亿甚至数千亿参数（Parameter，AI 用于学习和判断的可调节数值）的大型模型，比如“70B”或“95B”，一直是 NVIDIA 高端服务器 GPU 或配备大量内存的专业设备才能运行的“空中楼阁” [출처 19, 출처 20]。即便拥有 Apple Silicon（苹果自研的 Mac 处理器芯片）MacBook Pro 的用户，在经历传统笨重的软件层（Python 解释器、复杂的运行时等）时，也常常因为内存不足而导致应用崩溃 [출처 9, 출처 15]。

Inferrax 彻底打破了这一切。它基于 Rust（以内存安全和惊人执行速度著称的编程语言）和苹果的图形 API 原生 Metal 4.1（Native Metal 4.1，直接控制苹果设备内部图形计算硬件以最大化性能的技术）从零开始重新设计 [출처 9, 출처 14]。它彻底剔除了 Python 或复杂的中间件软件桥梁，实现了与设备系统的直接通信 [출처 9]。

简单来说，这就好比驾驶赛车时卸下所有不必要的装置和行李，只保留引擎和轮胎，从而压榨出极致的燃油效率和速度。多亏了这一创新，普通 MacBook 用户也能将巨型模型握在手中。

---

## 2. 轻松理解 (The Explainer)

要深入理解 Inferrax 的技术成就，我们需要把握两个核心概念。首先是 **MoE（Mixture of Experts，混合专家模型）** 架构，其次是**内存优化与直接访问方式**。

### 用比喻理解 MoE：图书馆的专家智囊团

我们通常熟知的巨型 AI 模型，在每次收到提问时都会 100% 启动整个模型（所有脑细胞）。这就像是问一个简单的烹饪问题，却把全世界所有的 100 名厨师全部请来开会。理所当然地，这会消耗巨大的电力和时间。

相比之下，**MoE（混合专家模型）** 将 AI 内部拆分成了多个“专家组” [출처 21]。例如，当出现烹饪问题时，只有几位烹饪专家出动；当出现编程问题时，只有编程专家被激活。这次 Inferrax 运行的 Mistral 5（Mistral 5, 95B-A7B MoE）模型总参数高达 950 亿个，但在实际处理单个 Token 时，真正被激活的规模要小得多，从而能够高效运行 [출처 9, 출처 15]。

### 内存直连与压缩技术：隔着玻璃直接“一眼”看完整本书

那么，它是如何把这个庞大的 95B MoE 模型塞进仅 23GiB 内存里的呢？平时在标准 MLX（专为 Apple Silicon 设计的机器学习框架）环境中运行该模型需要约 42.62GiB 内存 [출처 15]。

Inferrax 在这里拿出了两件强力武器：
1. 它使用了**只读 mmap（Memory-Mapped Files，将文件直接映射到内存中以消除复制过程的技术）**，不经过 Python 或沉重的运行时，直接将存储设备中的模型检查点透明地连接到内存中 [출처 9, 出处 15]。从根本上杜绝了在中间来回复制数据所浪费的内存。
2. 将 **SLRU 内存块（SLRU slabs）** 与 **MXFP4（4位微量化技术）** 结合，大幅缩减了数据的体积 [출처 10]。

打个比方：如果原始书籍是一部 1,000 页的大型百科全书，普通程序会用复印机复印这本书，并在桌上堆叠好几本阅读，空间自然捉襟见肘。而 Inferrax 不复制书籍，而是让它插在书架上，隔着透明玻璃（mmap）直接用眼睛瞬间阅读页面，并将文字本身以高度压缩的密码（MXFP4 量化）极其紧密地记录下来，只占用极小的空间。

结果是，在搭载最新 M5 Pro 芯片的 Apple Silicon 环境下，当标准 MLX 方式消耗 42.62GiB 时，Inferrax 仅消耗了 **23.19GiB**，同时在温暖的缓存条件下创下了每秒 160.1 个 Token（160.1 tok/s）的惊人处理速度 [출처 15]。

---

## 3. 当前现状 (Where We Stand)

Inferrax 目前是以开源项目形式发布的初始版本（v0.1.0），遵循 MIT 许可证 [출처 14]。不过它已经受到全球开发者的爆发式关注，并呈快速增长态势。目前 Inferrax 的鲜明特征与局限性如下：

- **支持的模型范围**：目前尚未支持世上所有的 AI 模型。现阶段仅实现了 **Mistral Large 5、Qwen4 MoE、Qwen3.5/Qwen3-Next** 等三个主要模型系列 [출처 12]。
- **硬件限制**：严格局限于 **Apple Silicon 和 macOS 环境** [출처 12]。在最新的 M5 芯片上会激活原生 Metal 4.1（Metal 4.1 NAX）功能，而对于 M1 至 M4 芯片则以 Metal 3 兜底（降级运行）的形式支持 [출처 12]。开发者本人是以 M5 Max（40核 GPU，64GiB 统一内存，macOS 27.3）环境为基准进行的基准测试，目前正处于收集其他 M1~M4 Pro/Max 设备用户反馈的阶段 [출처 9, 출처 12]。
- **内置服务器功能**：Inferrax 不仅是一个简单的推理引擎，它还从零开始用 Rust 直接实现了 **OpenAI 和 Anthropic 兼容的 HTTP/SSE 服务器** 功能 [출처 9, 출처 14]。也就是说，如果有原本按照 OpenAI API 规范编写的应用或客户端，几乎无需修改代码就能直接与本地运行的 Inferrax 服务器进行对接。

---

## 4. 未来走向 (What's Next)

Inferrax 的出现对本地 AI 生态系统具有深远意义。未来我们值得关注的变化主要有两个。

首先是**重新定义硬件升级的门槛**。此前，要想在本地运行巨型模型，必须购买价值数万元的高端工作站或服务器级 MacBook。但如果像 Inferrax 这样将内存效率发挥到极致的引擎普及开来，即便是相对普及型的 24GiB~36GiB 档位的 MacBook Pro，也能容纳 95B 级别的巨型模型 [출처 12]。这意味着个人用户的硬件选择范围将变得更加宽广。

其次是**为以 Python 为中心的生态系统提供替代方案**。虽然 AI 研究和原型设计仍然由 Python 主导，但在实际生产环境或端侧（On-Device）部署中，基于 Rust 的轻量快节奏原生引擎将逐步扩大其领域。摆脱了 Python 运行时笨重外衣的纯 Rust 与 Metal 组合未来能扩展到多少种模型，将是关键所在 [출처 9]。

对用户而言，摆脱云端费用负担和数据泄露担忧，在口袋里的 MacBook 内完整拥有一份巨大智能的信号正变得愈发清晰。

---

## AI 的视角 (MindTickleBytes 的 AI 记者视角)

Inferrax 的到来表明，AI 产业的范式正在从“我们要租用多么巨大的云端服务器”转移到“如何榨干手头硬件的每一滴潜力”。剥离沉重的抽象层、深入设备底层的工程美学总是令人惊叹。非常期待在不依赖云端的情况下，真正意义上的“掌上智能”能以多快的速度走向大众普及。

---

## 参考资料

1. [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex) [出处 1]
2. [Inferrax: Native Rust & Metal 4.1 LLM Engine for Apple Silicon](https://github.com/erfanzar/inferrax) [出处 9]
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