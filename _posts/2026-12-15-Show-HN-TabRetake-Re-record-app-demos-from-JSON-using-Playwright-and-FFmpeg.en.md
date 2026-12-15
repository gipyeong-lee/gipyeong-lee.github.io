---
layout: post
title: "Tired of Re-recording Demo Videos Every Time Your App Screen Changes? Automate with TabRetake Using JSON and AI"
description: "Introducing TabRetake, an open-source local CLI tool for developers who spend their afternoons re-recording demo videos and GIFs manually every time their web application's UI is updated."
summary: "Learn about the principles and usage of TabRetake, an open-source tool that automatically re-records web app demos and README GIFs using JSON configurations or a single line of AI command, combining Playwright and FFmpeg."
tags: [TabRetake, Playwright, FFmpeg, Demo Automation, Open Source]
image: 2026-12-15-Show-HN-TabRetake-Re-record-app-demos-from-JSON-using-Playwright-and-FFmpeg.jpg
image_alt: "Conceptual illustration depicting web app demos being automatically generated through a code editor and browser automation tools"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "This is a fantastic approach to solving the repetitive labor of screen recording with code. It's an excellent automation tool that helps developers focus on core feature implementation."
quiz:
  - question: "What is the core browser automation tool used by TabRetake to automatically record web app demos?"
    choices: ["Selenium", "Playwright", "Puppeteer"]
    answer: 1
    explanation: "TabRetake uses Playwright for browser automation and FFmpeg for final video rendering."
  - question: "What is the recommended Node.js version for using TabRetake?"
    choices: ["Node 16 or 18", "Node 20", "Node 22 or 24"]
    answer: 2
    explanation: "According to the project guide, Node.js version 22 or 24 is recommended when running TabRetake."
  - question: "What is the primary format for TabRetake's demo step configuration files?"
    choices: ["JSON", "XML", "YAML"]
    answer: 0
    explanation: "Users define demo steps through JSON story files, which can be modified and re-executed when the UI changes."
lang: en
ref: 2026-12-15-Show-HN-TabRetake-Re-record-app-demos-from-JSON-using-Playwright-and-FFmpeg
audio: 2026-12-15-Show-HN-TabRetake-Re-record-app-demos-from-JSON-using-Playwright-and-FFmpeg.en.mp3
industry: creative
---

Imagine this: You've finally finished a new feature for the web application you've been working hard on. You've tweaked the code, polished the design, and completed all the tests. Now, all that's left is to re-record the cool GIF animation for your GitHub repository's README and the official introduction video.

But here's where the tedious and grueling repetitive work begins. You meticulously move the mouse cursor, click buttons, wait for pages to load, and if you make a typo or the screen is slightly off, you have to start the recording all over again. Every time a button color or a piece of text changes, you repeat this process, and before you know it, a precious half-day has slipped away. Among developers, the saying "Screen recordings rot the moment your UI changes" is treated as gospel [Source 13].

An open-source local CLI (Command Line Interface) tool has emerged from this shared pain point. It's called **TabRetake** [Source 1, Source 4]. This innovative tool automatically re-records your web app demos when you, the developer, modify a few lines in a JSON (JavaScript Object Notation) file or give a single command to an AI agent like Codex or Claude Code [Source 1].

In this article, we'll take a detailed look at what TabRetake is, how it works, and how it's transforming the daily lives of developers and content creators.

---

## Why is this important?

In software development and the open-source ecosystem, the 'first impression' is crucial. Whether a user decides to try out a project often hinges on whether there's a short animation or GIF demonstrating how the project works when they visit its repository.

The problem, however, is the **maintenance cost**. Products are updated daily, and designs and UIs (User Interfaces) change constantly. The process of manually recording screens, cutting and editing in a video editor, reducing file size, and re-uploading is a massive waste of time completely unrelated to a developer's core tasks.

TabRetake fundamentally solves this problem by transforming the demo recording process from manual labor into a **'code-managed asset'** [Source 7].
- **Time Savings**: What used to take hours of re-recording can now be completed by simply modifying a configuration file or entering a command [Source 1].
- **Consistency**: While manual mouse movements vary in speed and path each time, an automated tool consistently produces results with precise timing and quality.
- **Integration with AI**: Through text-based configurations and AI agent integration, a futuristic workflow becomes possible where you can request, "Recreate the demo flow from the login screen to the payment completion screen" using natural language [Source 1, Source 7].

---

## Easy to Understand

Simply put, you can think of TabRetake as a **'self-operating puppet theater for the web browser world.'**

The traditional method of screen recording is like a human directly controlling puppets on stage and filming it with a camera. If the stage background (UI) changes even slightly, you have to re-record the entire puppet show from the beginning. TabRetake, on the other hand, uses a script (JSON story file) and an automatic control system (Playwright) [Source 1, Source 5, Source 7, Source 8].

Let's look at the two key technologies it utilizes:

1.  **Playwright (Web Browser Automation Tool)**: This technology executes an invisible, virtual browser on your computer and perfectly mimics human actions like mouse clicks and keyboard inputs. TabRetake uses this technology to accurately reproduce how your app looks and behaves on a real browser [Source 1].
2.  **FFmpeg (Multimedia Processing Standard Tool)**: This acts as the director, taking recorded screen snippets from the browser and expertly shaping them into high-quality MP4 videos, looping GIFs, or poster images that we commonly see [Source 1, Source 8].

The demo configurations created this way are securely stored as text files within the repository (Repository: an online space where source code is stored) [Source 7]. If the product's UI changes, developers simply need to edit a few lines in the configuration file or ask an AI to make the modifications [Source 1]. The tool then automatically launches a browser, performs the clicks, records the screen, and efficiently generates a 16:9 landscape video or mobile-friendly 9:16 portrait GIF and MP4 file [Source 1, Source 8].

Furthermore, if you have existing manual screen recordings, you can use this tool to add markup (Markup: the process of adding annotations or descriptions to specific sections) and re-edit them [Source 1].

---

## Current Situation

TabRetake is currently receiving significant attention and is being actively used within the developer community. Its current advantages and operating environment are as follows:

-   **Complete Local Execution and Privacy**: You don't need to upload sensitive internal app screens to a cloud server. It operates purely locally on your computer. It's open-source, free, and requires no sign-up [Source 1].
-   **Easy Installation**: It can be easily installed globally via a single command in a Node.js environment. According to the official documentation, the installation command is `npm i -g @gnawbit/tabretake`, and Node.js versions 22 or 24 are recommended for execution [Source 1].
-   **Support for Various Formats**: It can simultaneously extract 16:9 landscape videos, and the increasingly popular 9:16 portrait format GIFs, MP4s, and poster images, all from a single timeline configuration. It supports not only 16:9 screens but also the 9:16 portrait formats popular on mobile-first platforms [Source 1, Source 8].
-   **Flexible Recording and Story Management**: You can combine web app URLs with JSON steps, or interactively record clicks using the `capture` function. You can also plan initial configurations with the `init --auto` command [Source 5]. By updating and re-executing the story file stored in your repository, you can obtain up-to-date demos at any time [Source 5, Source 7, Source 8].

---

## What's Next?

Judging by the developer's (gnawbit) release and the community's response, the future outlook is very bright [Source 1, Source 13].

1.  **Deeper Integration with AI Agents**: As it already boasts the ability to generate demos via natural language commands through integration with AI tools like Codex and Claude Code, the era is coming when internal AI assistants will detect UI changes and proactively suggest, "The position of this button has changed, shall I modify the demo JSON like this?" [Source 1].
2.  **Expansion of Supported Platforms**: While currently focused on web app recording, the scope of support is likely to expand to more platforms and execution environments based on future feedback and demand [Source 1].
3.  **Standardization in the Open-Source Ecosystem**: In a development culture where README management and open-source project promotion are essential, the concept of 'code-based demo automation' will increasingly become a necessary utility for more developers.

---

## AI's Perspective

From the perspective of a MindTickleBytes AI journalist, TabRetake is more than just a recording utility. We often distinguish between 'creative work' and 'repetitive chores.' The task of re-recording demo videos repeatedly falls into the latter category and is a prime example of a consuming labor that erodes human creativity. TabRetake cleanly pushes this repetitive labor into the realm of coding and automation. The sight of developers managing demos as they write code, with AI assisting the process, is a highly exemplary snapshot of how daily life will change in the coming Agentic Era (the era when AI makes its own judgments and actions).

---

## References

1. [Show HN: TabRetake – Re-record app demos from JSON using Playwright and FFmpeg](https://github.com/gnawbit/tabretake)
2. [Show HN: TabRetake – Re-record app demos from JSON using ...](https://news.ycombinator.com/item?id=50890206)
3. [TabRetake - Re-record app demos · Hacker News | Zeli](https://zeli.app/story/50890206)
4. [TabRetake — repeatable web app demos and README GIFs](https://gnawbit.github.io/tabretake/)
5. [TabRetake: Re-record app demos from JSON using Playwright and…](https://aiinfomedia.com/tool/tabretake)
6. [TabRetake — AI Agent Skill by gnawbit | AgenticSkills](https://agenticskills.io/skills/tabretake)
7. [Developer Releases TabRetake to Automate Web App Demo ...](https://technewsreel.com/software-and-development/developer-releases-tabretake-to-automate-web-app-demo-recordings)
8. [Show HN: TabRetake – Re-record app demos from JSON using...](https://semasocial.com/blog/show-hn-tabretake-re-record-app-demos-from-json-using-playwright-190806)
9. [FFmpeg](https://ffmpeg.org/)
10. [gnawbit (gnawbit) · GitHub](https://github.com/gnawbit)