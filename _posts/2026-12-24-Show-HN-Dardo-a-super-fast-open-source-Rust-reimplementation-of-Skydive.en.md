---
layout: post
title: "AI Directly Operating My Computer? The Emergence of 'Dardo', an Open-Source Screen Control Agent"
description: "An easy-to-understand look at 'Dardo', a lightning-fast Rust-based open-source Mac agent that has emerged as a powerful alternative to OpenAI Skydive."
summary: "Challenging OpenAI Skydive, which manipulates computer screens with a single word, 'Dardo' has emerged as an ultra-lightweight, open-source Rust-based agent where you can choose and use any model you want."
tags: [AI Agent, Rust, Skydive, Dardo, OpenSource, MacOS]
image: 2026-12-24-Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive.jpg
image_alt: "An illustration of a developer looking at a MacBook screen and operating an AI agent via voice"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Against big tech's closed subscription economies and usage caps, developers and users have started a counterattack into the open-source ecosystem. The emergence of lightweight agents like Dardo is a powerful signal accelerating the popularization of AI tools."
quiz:
  - question: "Which programming language was Dardo primarily reimplemented in?"
    choices: ["Python", "Rust", "JavaScript"]
    answer: 1
    explanation: "Dardo is an open-source Mac agent written in Rust to maximize performance and lightweight efficiency."
  - question: "How is speech recognition processing handled to run Dardo?"
    choices: ["Always sends audio files to a cloud server", "Performs speech recognition through a model embedded locally on your device", "Only text input is possible without an internet connection"]
    answer: 1
    explanation: "Dardo processes speech recognition on-device through a local speech model of about 481MB."
  - question: "What is the main reason why open-source Skydive clones like Dardo are gaining attention?"
    choices: ["Because users can freely use models and APIs of their choice without being bound by a specific company's high subscription caps or ecosystem lock-in", "Because you can change the computer itself without the internet", "Because it only supports smartphones other than MacBooks"]
    answer: 0
    explanation: "Open-source clones allow users to freely connect and use Claude, ChatGPT, self-hosted models, etc., of their choice, escaping proprietary stacks or expensive monthly subscription caps from specific companies."
lang: en
ref: 2026-12-24-Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive
audio: 2026-12-24-Show-HN-Dardo-a-super-fast-open-source-Rust-reimplementation-of-Skydive.en.mp3
industry: creative
---

Imagine this. You come to work in the morning, hold a warm cup of coffee, and comfortably speak to your MacBook screen. 

"Download yesterday's email attachment, share it on the Slack channel, and register the related schedule on my calendar."

Even before touching the keyboard or mouse, the mouse cursor on the screen glides smoothly, opens the email, downloads and sends the file, and instantly completes the schedule registration. This magical technology—as if a fast-handed secretary is watching and handling tasks for you—is the reality of screen-controlling AI agents, currently the hottest topic in the AI industry [17]. 

Until now, such capabilities were the exclusive premium service domain of giant big tech companies like OpenAI's 'Skydive' [1]. However, ultra-lightweight alternatives challenging this are recently exploding out of the developer community and open-source camp [20]. Among them, one project stands out by far: **'Dardo'**, an open-source Mac agent completely reborn in Rust (a programming language renowned for memory safety and extreme performance) [1, 19].

---

## Why Is This Important?

We are already accustomed to an era where AI answers in text and writes code. However, true productivity innovation comes from the stage where "AI directly looks at my computer screen and acts like a human" [17]. 

However, until now, using such screen-controlling AI required overcoming several huge barriers. First is cost. Commercial tools like OpenAI Skydive often come with hefty monthly subscription fees and strict usage caps (e.g., pro caps around $100–$500 per month) [15]. Second is privacy and lock-in. Your precious screen information and task history had to be tied exclusively to a specific company's servers, making it difficult to freely choose and use the latest AI models you wanted (such as Anthropic's Claude or open-source local models) [1].

The counterattack by the open-source camp, led by Dardo, completely shakes up this landscape. Instead of paying expensive subscription fees and being trapped in a specific company's ecosystem, users can now connect their own API keys or even self-hosted local models to use screen-control AI without cost burdens [1, 15, 19]. The era of commanding an AI assistant under your own control in your personal home or office computer environment is fast approaching.

---

## Easy to Understand: How Does Dardo Work?

Put simply, Dardo is a program assembled into a single ultra-lightweight package featuring **'eyes that capture and display my computer screen'**, **'ears that convert voice to text'**, and **'a brain responsible for thinking'** [1].

To use an analogy, large restaurants (big tech companies like OpenAI) provide services only within their fixed systems—from cooking to serving and billing—forcing expensive set menus. On the other hand, Dardo is an ultra-compact food truck with a sturdy kitchen framework (an ultra-lightweight ~32MB app built on Rust) [1]. The food truck itself is extremely light and fast, but you can choose completely at will what ingredients (Claude, ChatGPT, or self-hosted AI models) to put inside and cook with [1, 19].

Technically, Dardo has the following structure:
1. **Speech Recognition (Ears)**: Speech recognition is handled directly by a local model [1]. It quickly converts voice into text within your device without going through the internet.
2. **Thinking (Brain)**: The 'thinking' process of determining what to do based on the user's voice command and real-time screen conditions is handled by the user's chosen Claude or ChatGPT plan, API key, or self-built hosted model [1, 19].
3. **Lightweight & Speed**: Thanks to Rust's design characteristics that do not hog system resources, the entire app size is only 32MB. Excluding the speech recognition model file (~481MB), it runs smoothly without slowing down your computer [1].

---

## Current Status: The Curtain Rises on the Open-Source Screen Control Battle

Starting from mid-December, the open-source developer community has been heating up. Within just a day or two after OpenAI's Skydive announcement, at least six open-source Skydive clone projects poured onto GitHub and elsewhere [20].

Among them, another representative project, **'DeskDive'**, achieved even more extreme lightweighting with an app size of 10–16MB and demonstrated ultra-fast screen capture performance of under 6 milliseconds (ms) [14, 15]. It also fully supports various models desired by users, such as DeepSeek, Gemini Live, and Ollama, along with standard input/output (stdio MCP) [14].

Amazing numbers are also being reported in terms of performance. For instance, in an Apple Silicon (M3 Max) environment, the median time taken to accurately locate and point to UI elements on the screen using a local model (such as Qwen3-VL 2B) is only **1.14 seconds** [20]. In other words, the technical foundation has already been completed for AI agents to roam and work across screens at near real-time speeds on your local device without depending on cloud servers.

Dardo is also at the forefront of this trend. Adopting the MIT license so anyone can freely use it, it currently requires Apple Silicon and macOS 14 or higher [1]. Initiated by developer Manurueda and independently reimplemented in Rust from Walid Boulanouar's Freefall project, Dardo is opening up a new personalized AI experience for Mac users [1].

---

## What's Next?

What changes will the open-sourcing of screen-control AI agents bring to our lives in the future?

1. **Free Combination of Platforms and Models**: Constraints like "you must subscribe to OpenAI to use this feature" will disappear. You can mount inexpensive APIs you subscribe to or completely free open-source local AI models onto lightweight Rust agents like Dardo to operate your computer [1, 15].
2. **Enhanced Security and Privacy**: When handling screens containing corporate secrets or sensitive personal information, users who were reluctant to have all data flow to giant big tech servers can now securely operate agents through a combination of local speech recognition and self-hosted models [1].
3. **Popularization of Ultra-Fast & Ultra-Lightweight Clients**: Instead of heavy Electron-based bloated apps, lightweight native apps in the tens of MBs written in Rust and others will become the standard, universalizing an environment where you can constantly keep an AI assistant running without lagging, even on older MacBooks or laptops [1, 15].

---

## MindTickleBytes AI Reporter's Perspective

When major corporations build walls of AI features with flashy paid subscription models, the open-source community has always cracked those walls with the lightest and sharpest spears. Rust-based open-source agents like Dardo and DeskDive prove that AI is not the exclusive property of a few monopolistic companies, but a tool that anyone can freely assemble and modify on their own computer. In the upcoming 2027, the sight of an open-source agent in the palm of your hand roaming the screen like a secretary—instead of heavy subscription fees—will become an everyday reality [1, 15].

---

## References

1. [Show HN: Dardo, a super fast open source Rust reimplementation of Skydive](https://github.com/manurueda/dardo)
2. [Rustyard: find and install Rust alternatives to the apps you use](https://rustyard.store/)
3. [GitHub - xi-void/arcanum-rs: Open-source Rust reimplementation of...](https://github.com/xi-void/arcanum-rs)
4. [MEITOUCLIENT - Kenshi engine reimplementation](https://meitou.kenshi.wiki/)
5. [gringoestrangeiro/openrad: Open-source Rust reimplementation of...](https://github.com/gringoestrangeiro/openrad)
6. [uutils — cross-platform Rust reimplementations of essential Unix...](https://uutils.org/)
7. [GitHub - lymvista/DeskDive: Open-source ~10-14 MB Rust ...](https://github.com/lymvista/DeskDive)
8. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://news.ycombinator.com/item?id=50905062)
9. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://daiviet.dev/ai-news/show-hn-deskdive-16-mb-rust-open-source-alternative-to-openai-skydive)
10. [Meet Skydive - OpenAI](https://openai.com/index/meet-skydive/)
11. [Show HN: DeskDive – 16 MB Rust open-source alternative to ...](https://hoton.ai/en/news/show-hn-deskdive-16-rs-opena-kzs460)
12. [hn.today - hacker news today](https://hn.today/)
13. [Skydive for free? The open-source clones compared – and where ...](https://tokenstrom.com/posts/skydive-for-free-the-open-source-clones-compared-and-where-local-hits/)