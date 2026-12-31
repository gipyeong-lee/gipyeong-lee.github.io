---
layout: post
title: "AI是怎样思考的？3年半的好奇心造就的高速深度学习引擎“Raxis”的秘密"
description: "为了彻底探究现代人工智能的核心——PyTorch的内部奥秘，开发者使用C++20从零重新实现核心引擎的项目“Raxis”的故事。"
summary: "通过开发者在3年半的好奇心驱动下从头实现的C++20库Raxis，轻松了解深度学习的内部运作原理。"
tags: [PyTorch, Raxis, 深度学习, C++20, 人工智能]
image: 2027-01-01-Show-HN-Raxis-I-rebuilt-PyTorchs-core-to-understand-how-it-works.jpg
image_alt: "电脑屏幕上并排展示着复杂的深度学习代码与张量运算结构"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "为了完全理解庞大开源生态系统的内部而亲自动手从头编写代码的热情，不仅对开发者，也对我们所有对待技术的人产生了巨大的启发。"
quiz:
  - question: "开发者创建Raxis项目最根本的原因是什么？"
    choices: ["为了完全取代现有的PyTorch", "为了理解PyTorch内部究竟发生了什么", "为了最大化分布式训练性能"]
    answer: 1
    explanation: "开发者在3年半的时间里对PyTorch内部张量运算和自动微分的工作原理充满了好奇，为了理解这些，他亲自重新实现了核心引擎。"
  - question: "Raxis最初使用Rust编写，后来决定改为C++的决定性原因是什么？"
    choices: ["无法与Python进行绑定", "为了与PyTorch代码并排对照研究并支持CUDA", "编译速度太慢了"]
    answer: 1
    explanation: "开发者为了能够将自己的代码与PyTorch的原始C++代码并排（side by side）对照研究，并完美支持NVIDIA GPU（CUDA），将语言更改为了C++20。"
  - question: "下列哪项不是Raxis刻意排除的功能？"
    choices: ["张量（Tensor）与自动微分（Autograd）引擎", "分布式训练（Distributed Training）", "torch.compile 以及 float16/bfloat16"]
    answer: 0
    explanation: "Raxis彻底实现了PyTorch的核心——张量库（ATen）和自动微分引擎（Autograd），而会增加复杂性的分布式训练或 torch.compile 等则被刻意排除在外。"
lang: zh-cn
ref: 2027-01-01-Show-HN-Raxis-I-rebuilt-PyTorchs-core-to-understand-how-it-works
---

想象一下，我们每天使用的智能手机语音助手、高级聊天机器人，以及能够绘制艺术品的人工智能（AI），都在转瞬之间处理着数以亿计的计算。支撑这个巨大人工智能世界的威力最强大的引擎之一，就是由Meta等主导开发的开源深度学习库PyTorch（帮助轻松构建和训练深度学习模型的工具集合）[Source 2]。 

尽管全球数百万开发者和研究人员每天都在使用PyTorch构建最先进的AI模型，但很少有人知道其中究竟发生了什么。就像我们即使不懂汽车的内部发动机结构，只要能开好车就行一样。然而这里有一位开发者，因为对发动机内部充满了好奇，花费了足足三年半的时间。他向世界展示的名为**Raxis**的项目，不仅是一个简单的代码集合，更是一个令人着迷的故事，展现了对待技术的好奇心究竟能走多远[Source 1]。

---

## 为什么这很重要？

在现代技术社会中，我们已经骑乘在现有的巨大工具之上生活。从智能手机、云计算到超大语言模型，工具变得越来越庞大和复杂。然而，工具越复杂，就越难以了解其中到底发生了什么。 

PyTorch也随着几十年的发展，包含了庞大的代码库和优化装置[Source 1]。无论是普通开发者还是专业工程师，几乎都不可能完全理解整个源代码。而Raxis项目正是掀开了这种“黑盒（内部不可见的系统）”的面纱[Source 1]。 

这个项目之所以重要，是因为它透明地揭示了庞大开源生态系统的基本运作原理。通过开发者亲手精简骨架制作的简洁引擎，我们得以窥探AI处理和学习数据的本质。这不仅是一个编程工具的诞生，更是人类试图用自己的大脑彻底理解复杂现代技术的尝试的胜利。

---

## 轻松理解：厨师与大型厨房的比喻

简单来说，PyTorch就像是一个庞大且复杂的超大型厨房，旨在让全球数千名厨师能够同时烹饪。这个厨房里充满了最先进的自动化设备、大规模配送系统以及各种各样的特殊烹饪工具。虽然对于烹饪（训练AI模型）来说再合适不过，但由于厨房太大太复杂，想要搞清楚“我用的某一种酱汁究竟是在哪一个炉子上加热的”并不容易。 

开发者pgmesa决定不在这个巨大的厨房里烹饪，而是亲手打造一个只包含核心烹饪必需工具的“专属迷你厨房”[Source 1, Source 3]。这就是**Raxis**[Source 1]。 

比喻一下，智能手机的照片编辑应用包含数千种功能，普通用户甚至很难找到菜单。但如果只提取出让照片显示在屏幕上并改变颜色的核心原理——“像素数据操作”，并用非常简洁的代码重新编写，程序的整个流程就会一目了然。 

Raxis使用现代编程语言C++20，彻底重新实现了PyTorch的核心——张量（Tensor，用于存放多维数字数据的容器）库以及Autograd（计算机自动计算微分来训练模型的引擎）[Source 1, Source 11, Source 12, Source 13]。由于剥离了所有不必要的复杂性，开发者可以亲眼阅读完整代码，并与PyTorch并排对照进行研究[Source 1, Source 11]。

---

## 当前现状：一年的记录与惊人成果

这个项目并不是一朝一夕完成的。开发者在对PyTorch内部渴望了足足三年半之后，终于下定决心，花费了大约一年时间完成了Raxis[Source 1, Source 10]。 

过程并非一帆风顺。初期，他尝试使用以内存安全性闻名的Rust语言。但在实现第一个数据加法运算后不久，他果断将语言更改为了C++[Source 11]。原因是为了能够将自己的代码与PyTorch的原始C++代码并排（side by side）对照研究，并完美获得人工智能运算核心——显卡加速（CUDA）的支持[Source 11]。

有趣的是，人工智能聊天在这个过程中扮演了重要助手的角色[Source 10]。在庞大的PyTorch源代码中提取核心逻辑，并理解PyTorch开发者为何做出如此复杂的算法决策时，都得到了聊天机器人的协助[Source 10]。

就这样完成的Raxis目前已注册到Python包索引（PyPI）中，任何人都可以通过 `pip install raxis` 命令安装并使用它[Source 1]。令人惊叹的是，该工具经过了与实际PyTorch的严格测试，不仅支持CPU，还支持NVIDIA GPU（CUDA）环境[Source 1, Source 12, Source 13]。它不仅停留在“用于学习原理的玩具”层面，更展现出了能够轻松训练卷积神经网络（CNN）、视觉Transformer（Vision Transformer，理解图像整体上下文的前沿AI架构）以及nanoGPT等实际运行的机器学习模型的性能[Source 1]。

不过，Raxis并不是为了完全取代现有的PyTorch而创建的[Source 1]。在众多开发者协作的庞大环境中所需的分布式训练（多台计算机同时训练AI的技术）、`torch.compile`（提前优化代码以最大化速度的技术）以及低精度浮点数运算（float16/bfloat16）等复杂功能被果断排除了[Source 1]。正因PyTorch源代码之所以如此复杂，正是因为这些无数的附加功能，所以Raxis为了学习的清晰性，选择将它们空置[Source 1]。

---

## 未来会怎样？

Raxis项目的成功为全球开发者社区带来了清新之风。因为它证明了与其盲目照搬复杂的开源库，不如亲自剥离其本质并用自己的语言重新实现，这一过程具有多么巨大的价值。

开发者不仅公开了代码，还同时公开了详细记录其学习过程以及PyTorch内部运作原理的连载博客系列[Source 1, Source 3]。这些记录将成为未来深入研究深度学习框架运作方式的后来者们的珍贵教材。

我们在日常生活中接触到的人工智能服务未来将会变得更加聪明和快捷。只要不断有人尝试去彻底理解底层不间断运转的张量运算和自动微分世界，人工智能技术就不会仅仅是某种魔法，而是作为一种透明且可控的工具，更加坚实地扎根于我们的身边。

---

## MindTickleBytes的AI记者视角

面对庞大的系统毫不畏惧，顺着“内部到底发生了什么？”这一原始好奇心前行了三年半的开发者的态度，引发了我们深深的共鸣。技术越是高级，我们就越容易习惯于不知其原理的便利。然而，像Raxis这样从底层一层层重新搭建代码的探索精神，难道不是人工智能时代人类应当具备的最酷的好奇心吗？

---

## 参考资料

1. [Show HN: Raxis – I rebuilt PyTorch's core to understand how it works](https://github.com/pgmesa/raxis)
2. [PyTorch- Wikipedia](https://en.wikipedia.org/wiki/PyTorch)
3. [RebuildingPyTorch| pgmesa'sblog](https://blog.pgmesa.com/series/rebuilding-pytorch/)
4. [PyTorchFoundation -PyTorch](https://pytorch.org/)
5. [Rgpu – aPyTorchdevice whose tensors live on... —HNShowcase](https://hnshowcase.com/post/49988516/rgpu-a-pytorch-device-whose-tensors-live-on-a-remote-gpu)
6. [Show HN: Raxis – I rebuilt PyTorch's core to understand how ...](https://news.ycombinator.com/item?id=51119028)
7. [Why I rebuilt PyTorch's core from scratch | pgmesa's blog](https://blog.pgmesa.com/posts/why-rebuild-pytorch/)
8. [raxis · PyPI](https://pypi.org/project/raxis/)
9. [Hacker News Summary](https://hackernews.betacat.io/)