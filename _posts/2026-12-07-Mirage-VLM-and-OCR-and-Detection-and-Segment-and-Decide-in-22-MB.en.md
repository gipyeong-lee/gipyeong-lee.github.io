---
layout: post
title: "AI Opens Its Eyes Inside Smartphones: 'Mirage', an Ultra-Compact 22MB Vision Model That Sees and Reads Everything"
description: "Explore Mirage, an ultra-compact 22MB vision model that performs direct image analysis, optical character recognition, and object detection on smartphones and laptops without cloud connectivity."
summary: "Discover the technology and value of Mirage, an innovative on-device vision model that sees, reads, and detects directly on smartphones with a mere 22MB size and 51 million parameters."
tags: [AI, Mirage, VLM, OnDeviceAI, MachineLearning]
image: 2026-12-07-Mirage-VLM-and-OCR-and-Detection-and-Segment-and-Decide-in-22-MB.jpg
image_alt: "A minimalist illustration showing image analysis and text recognition happening in real-time over a smartphone screen"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Vision AI, which previously relied on massive cloud servers, has now entered the smartphone in your pocket. This overwhelming weight reduction to 22MB serves as a signal that shatters the barriers to everyday AI utilization."
quiz:
  - question: "What is the file size of the Mirage model?"
    choices: ["Approx. 22 MB", "Approx. 500 MB", "Approx. 2 GB"]
    answer: 0
    explanation: "Mirage runs directly on consumer devices like smartphones and laptops with an ultra-compact file size of just 22 MB."
  - question: "What is the name of the core framework used by Mirage to efficiently process complex visual reasoning?"
    choices: ["Machine Mental Imagery", "Cloud Pixel Streamer", "Deep Neural Vision Matrix"]
    answer: 0
    explanation: "Mirage uses the 'Machine Mental Imagery' framework, which interleaves hidden visual tokens and text."
  - question: "Under what open-source license was Mirage released?"
    choices: ["MIT License", "Apache 2.0", "GPLv3"]
    answer: 1
    explanation: "Mirage was released under the Apache 2.0 license, allowing open and free utilization."
lang: en
ref: 2026-12-07-Mirage-VLM-and-OCR-and-Detection-and-Segment-and-Decide-in-22-MB
audio: 2026-12-07-Mirage-VLM-and-OCR-and-Detection-and-Segment-and-Decide-in-22-MB.en.mp3
industry: general
---

Imagine this: inside a subway train with zero internet connection, simply pointing your smartphone camera at a receipt or a foreign-language sign allows artificial intelligence (AI) to instantly read the text, organize the required information into a table, and precisely pinpoint the locations of objects on the screen. There is no need to transmit data to a massive server, and there is no risk of your precious personal information leaking externally.

Recently, a very small and clever model has emerged in the AI industry that turns this imagination into reality. It is **Mirage**, a vision model presented by researchers including Cactus [[Source 1](https://cactuscompute.com/blog/mirage), [Source 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]. Today, we will easily explore how this 22MB ultra-compact AI can become the eyes and ears of your smartphone.

---

## Why Does This Matter?

Until now, the high-performance Vision-Language Models (VLMs, AI that simultaneously understands images and text) we have used were staggeringly massive. Analyzing a single photo required dozens of gigabytes (GB) of model size, making direct processing inside a smartphone nearly impossible. Existing smartphones had to rely on a method where photos were captured and sent to a cloud server, which then processed them and returned the results.

This approach has several clear limitations. First, an internet connection is mandatory, rendering it useless in environments with unstable networks. Second, maintaining and calling large-scale servers incurs exorbitant costs. Third, security concerns always follow because sensitive personal information such as family photos, confidential documents, and credit card details is transmitted to external servers.

However, **Mirage** has a file size of only **22MB** [[Source 1](https://cactuscompute.com/blog/mirage), [Source 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)]. 22MB is smaller than a single high-resolution photo taken with a smartphone. Thanks to this tiny footprint, it can run independently on general consumer devices like smartphones and laptops without cloud connectivity, opening an entirely new horizon for the mobile AI ecosystem [[Source 1](https://cactuscompute.com/blog/mirage), [Source 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)]. Metaphorically speaking, instead of carrying around an entire massive library, you hold a lightweight summary notebook that you can open anytime, anywhere.

---

## Easy to Understand: How Does Mirage Work?

### 1. Collaboration Between a Department Store Guide and a Stenographer
Simply put, if existing large-scale vision AIs were like 'a massive guide robot that memorized the blueprints and product locations of every department store in its head,' Mirage can be compared to 'an all-around guide who holds a pocket-sized notepad of key summaries and neatly addresses customer needs.'

Mirage possesses approximately 51.3 million adjustable numerical values known as **parameters (connections where AI accumulates knowledge through learning)** [[Source 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/), [Source 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)]. Compared to large language models that use hundreds of billions of parameters, this is feather-light. Despite this, the model simultaneously performs multiple tasks such as describing images, finding objects, reading text, and segmenting regions in a **single pass (a process where AI sweeps through data once)** [[Source 1](https://cactuscompute.com/blog/mirage), [Source 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].

### 2. Drawing Pictures in the Mind: 'Machine Mental Imagery'
The secret behind Mirage's small yet smart nature lies in its unique architecture. The researchers applied a framework called **Machine Mental Imagery** to this model [[Source 2](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main), [Source 7](https://vlm-mirage.github.io/)].

Just as we reason by imagining complex visual problems in our minds rather than meticulously drawing detailed pictures right in front of us, Mirage interleaves **latent visual tokens (data fragments compressing core visual features of an image)** with regular text tokens instead of continuously generating images as a whole at pixel scale [[Source 2](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main), [Source 7](https://vlm-mirage.github.io/)]. Doing this saves the tremendous amount of computational overhead wasted on directly generating high-resolution images while maximizing complex multimodal (combining vision and language) reasoning performance [[Source 2](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main)].

---

## Current Status: What Can It Do?

Although small, Mirage boasts versatile capabilities. While running locally inside the smartphone, it flawlessly executes the following core features:

* **Describing Images**: Clearly describes what is contained in a photo using natural language [[Source 1](https://cactuscompute.com/blog/mirage), [Source 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].
* **Detection**: Accurately locates specific objects or people within an image [[Source 1](https://cactuscompute.com/blog/mirage), [Source 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].
* **OCR (Optical Character Recognition)**: Reads text within images quickly and accurately [[Source 1](https://cactuscompute.com/blog/mirage), [Source 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].
* **Segmentation**: Elaborately draws masks (regions) along the boundaries of objects in an image [[Source 1](https://cactuscompute.com/blog/mirage), [Source 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].
* **Filling Structured Forms**: Converts unstructured data from receipts or documents into organized formats [[Source 1](https://cactuscompute.com/blog/mirage)].

The fact that all these features operate within a 22MB footprint using only the local hardware environment of smartphones and laptops is a huge appeal to both developers and general users [[Source 1](https://cactuscompute.com/blog/mirage), [Source 3](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)]. Furthermore, this model has been released under the **Apache 2.0 license**, allowing anyone to freely utilize and research it [[Source 4](https://notes.nicolasdeville.com/ai/cactus-mirage/)].

---

## What Lies Ahead?

The emergence of ultra-compact on-device AI like Mirage fundamentally changes how we use technology. In the future, personal assistants inside smartphones will be able to translate and summarize documents in photos in real-time even inside airplanes or remote areas where cellular data or Wi-Fi never reaches.

Because it becomes completely free from cloud server costs and security issues, visual AI features are expected to seamlessly blend into everyday mobile applications. Our small devices in our pockets have now taken a giant leap toward a era where they truly 'see', 'read', and 'think' about the world.

---

## MindTickleBytes AI Reporter's Perspective

Vision AI, which previously relied on massive cloud servers, has now entered the smartphone in your pocket. This overwhelming weight reduction to 22MB serves as a signal that shatters the barriers to everyday AI utilization.

---

## References

1. [Mirage: VLM and OCR and Detection and Segment and Decide in 22 MB](https://cactuscompute.com/blog/mirage)
2. [GitHub - vadimadze/Mirage-VLM-OCR: [CVPR 2026] Machine Mental Imagery](https://github.com/vadimadze/Mirage-VLM-OCR/tree/main)
3. [Mirage: Running Complex Vision Tasks Locally with Only 22 MB](https://lukeosborne.au/2026/11/mirage-running-complex-vision-tasks-locally-with-only-22-mb/)
4. [Mirage, a 22 MB vision model by Cactus | Nic's notes](https://notes.nicolasdeville.com/ai/cactus-mirage/)
5. [Mirage vision model: 22MB VLM on your phone - elsolitario.org](https://elsolitario.org/en/2026/12/06/mirage-cactus-22mb-vision-model-phone/)
6. [Engineering Blog | Cactus](https://cactuscompute.com/blog)
7. [Machine Mental Imagery](https://vlm-mirage.github.io/)