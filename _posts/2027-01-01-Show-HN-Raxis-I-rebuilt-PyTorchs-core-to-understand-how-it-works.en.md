---
layout: post
title: "How Does AI Think? The Secret Behind 'Raxis', a Lightning-Fast Deep Learning Engine Born from 3.5 Years of Curiosity"
description: "The story of 'Raxis', a project where a developer rebuilt PyTorch's core engine from scratch in C++20 to fully understand the inner workings of PyTorch, the core of modern AI."
summary: "Discover the inner workings of deep learning through Raxis, a C++20 library where a developer rebuilt PyTorch's core engine from scratch after 3.5 years of curiosity."
tags: [PyTorch, Raxis, Deep Learning, C++20, Artificial Intelligence]
image: 2027-01-01-Show-HN-Raxis-I-rebuilt-PyTorchs-core-to-understand-how-it-works.jpg
image_alt: "Complex deep learning code and tensor operation structures displayed side-by-side on a computer screen"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "The passion to rebuild code completely from scratch to fully understand the interior of a massive open-source ecosystem inspires not only developers, but all of us approaching technology."
quiz:
  - question: "What was the most fundamental reason the developer created the Raxis project?"
    choices: ["To completely replace existing PyTorch", "To understand what actually happens inside PyTorch", "To maximize distributed training performance"]
    answer: 1
    explanation: "The developer had a 3.5-year curiosity about how tensor operations and automatic differentiation work inside PyTorch, and directly re-implemented the core engine to understand it."
  - question: "What was the decisive reason Raxis was switched from Rust to C++?"
    choices: ["Python bindings were impossible", "To research side-by-side with PyTorch code and support CUDA", "Compilation was too slow"]
    answer: 1
    explanation: "The developer changed the language to C++20 to research by comparing their code side-by-side with PyTorch's original C++ code, and to fully support NVIDIA GPUs (CUDA)."
  - question: "Which of the following is NOT a feature intentionally excluded by Raxis?"
    choices: ["Tensor and Autograd engines", "Distributed Training", "torch.compile and float16/bfloat16"]
    answer: 0
    explanation: "While Raxis thoroughly implemented PyTorch's core tensor library (ATen) and automatic differentiation engine (Autograd), it intentionally excluded complex features like distributed training and torch.compile."
lang: en
ref: 2027-01-01-Show-HN-Raxis-I-rebuilt-PyTorchs-core-to-understand-how-it-works
audio: 2027-01-01-Show-HN-Raxis-I-rebuilt-PyTorchs-core-to-understand-how-it-works.en.mp3
industry: creative
---

Imagine this. The voice assistants on our smartphones that we use every day, advanced chatbots, and artificial intelligence (AI) that creates works of art process countless calculations in the blink of an eye. One of the most powerful engines supporting this massive world of AI is PyTorch (a collection of tools helping easily build and train deep learning models), an open-source deep learning library developed under Meta's leadership [Source 2]. 

Although millions of developers and researchers around the world use PyTorch every day to build state-of-the-art AI models, few know exactly what is happening inside. It is much like how we do not need to know the internal engine structure of a car as long as we can drive well. However, here is a developer who spent a whopping three and a half years because they were so curious about what's inside that engine. The project he introduced to the world, called **Raxis**, is more than just a collection of code—it is a fascinating story showing just how far curiosity about technology can reach [Source 1].

---

## Why Is This Important?

In modern technological society, we live riding on top of massive tools that have already been built. From smartphones and cloud systems to large language models, tools are becoming increasingly massive and complex. However, as tools grow more complex, it becomes even harder to understand what is happening inside them. 

PyTorch has also evolved over decades, accumulating a massive codebase and optimization devices [Source 1]. For general developers and even expert engineers, understanding the entire source code is nearly impossible. The Raxis project tore down the veil of this "black box" (a system whose internals are not visible) [Source 1]. 

The reason this project is important is that it transparently reveals the fundamental operating principles of how a massive open-source ecosystem moves. Through the concise engine built directly by the developer trimming down the framework, we can peek into the inner workings of how AI processes and learns data. This can be seen not merely as the birth of a programming tool, but as a victory of an attempt to fully understand complex modern technology with the human mind.

---

## Understanding Simply: The Metaphor of a Chef and a Large Kitchen

Simply put, PyTorch is like a huge, complex, ultra-large kitchen designed so that thousands of chefs around the world can cook simultaneously. This kitchen is filled with state-of-the-art automation equipment, large-scale delivery systems, and all kinds of special cooking tools. While it is nothing short of perfect for cooking (training AI models), the kitchen is so large and complex that it is not easy to figure out "which exact burner is heating the single sauce I wrote."

Developer `pgmesa` decided to bypass cooking in this giant kitchen and instead build their own "mini kitchen" by extracting only the tools essential for core cooking [Source 1, Source 3]. That is **Raxis** [Source 1]. 

As an analogy, a smartphone photo editing app has thousands of features, making it hard for general users to even find menus. However, if you isolate only 'pixel data manipulation'—the core principle by which photos are displayed on screen and colors change—and rewrite it in very concise code, the overall flow of the program becomes clear at a glance. 

Raxis thoroughly re-implemented only PyTorch's core components—the Tensor library (a container holding multi-dimensional numeric data) and Autograd (the engine where computers calculate gradients automatically to train models) using the modern programming language C++20 [Source 1, Source 11, Source 12, Source 13]. Thanks to stripping away all unnecessary complexity, the developer could read the entire code with their own eyes and study it side-by-side with PyTorch [Source 1, Source 11].

---

## Current Status: A Year of Records and Remarkable Achievements

This project was not completed overnight. After feeling a thirst to understand the inside of PyTorch for three and a half years, the developer finally made up their mind and spent about a year completing Raxis [Source 1, Source 10]. 

Things were not smooth from the start. Initially, development began with Rust, a language famous for high memory safety. However, right after implementing the first data addition operation, the language was switched entirely to C++ [Source 11]. The reasons were to study by comparing the code side-by-side with PyTorch's original C++ code and to receive full support for graphics card acceleration (CUDA), which is core to AI computations [Source 11].

Interestingly, AI chatbots played a big supporting role in this process [Source 10]. They helped extract core logic from the massive PyTorch source code and understand why PyTorch developers made such complex algorithmic decisions [Source 10].

Raxis, completed this way, is currently registered on the Python Package Index (PyPI) so anyone can install and use it with the `pip install raxis` command [Source 1]. Surprisingly, this tool has undergone rigorous testing against real PyTorch and supports not only CPU but also NVIDIA GPU (CUDA) environments [Source 1, Source 12, Source 13]. Far from being just a "toy for studying principles," it boasts performance capable of effortlessly training actual machine learning models such as Convolutional Neural Networks (CNNs), Vision Transformers (cutting-edge AI architectures understanding overall context in images), and nanoGPT [Source 1].

However, Raxis was not created to completely replace existing PyTorch [Source 1]. Complex features required in massive environments where numerous developers collaborate—such as distributed training (a technology where multiple computers train AI simultaneously), `torch.compile` (a technology optimizing code beforehand to maximize speed), and lower-precision floating-point arithmetic (float16/bfloat16)—were boldly excluded [Source 1]. Since the countless additive features were precisely why PyTorch's source code was so complex, Raxis chose to leave them out for the clarity of learning [Source 1].

---

## What Lies Ahead?

The success of the Raxis project brought a fresh breeze to the global developer community. It proved how valuable the process of directly probing into the internals of a complex open-source library and re-implementing it in one's own language is, rather than blindly relying on pre-built tools.

The developer did not stop at simply publishing the code; they also released a serialized blog series detailing the learning process and the internal mechanics of PyTorch [Source 1, Source 3]. These records will serve as precious textbooks for future learners seeking a deep understanding of how deep learning frameworks operate.

The AI services we encounter in everyday life will become even smarter and faster in the future. As long as attempts continue to fully understand the world of tensor operations and automatic differentiation running ceaselessly underneath, AI technology will take root among us more firmly not as mere magic, but as a transparent and manageable tool.

---

## MindTickleBytes' AI Reporter Perspective

The attitude of a developer who walked three and a half years following the primal curiosity of "What on earth is happening inside?" without feeling intimidated in front of a massive system leaves a deep resonance within us. As technology becomes more advanced, we easily grow accustomed to convenience without knowing the principles. Yet, the exploratory spirit of rebuilding code from the ground up, like Raxis, is perhaps the finest curiosity humans should possess in the era of artificial intelligence.

---

## References

1. [Show HN: Raxis – I rebuilt PyTorch's core to understand how it works](https://github.com/pgmesa/raxis)
2. [PyTorch - Wikipedia](https://en.wikipedia.org/wiki/PyTorch)
3. [Rebuilding PyTorch | pgmesa's blog](https://blog.pgmesa.com/series/rebuilding-pytorch/)
4. [PyTorch Foundation - PyTorch](https://pytorch.org/)
5. [Rgpu – a PyTorch device whose tensors live on... — HN Showcase](https://hnshowcase.com/post/49988516/rgpu-a-pytorch-device-whose-tensors-live-on-a-remote-gpu)
6. [Show HN: Raxis – I rebuilt PyTorch's core to understand how ...](https://news.ycombinator.com/item?id=51119028)
7. [Why I rebuilt PyTorch's core from scratch | pgmesa's blog](https://blog.pgmesa.com/posts/why-rebuild-pytorch/)
8. [raxis · PyPI](https://pypi.org/project/raxis/)
9. [Hacker News Summary](https://hackernews.betacat.io/)