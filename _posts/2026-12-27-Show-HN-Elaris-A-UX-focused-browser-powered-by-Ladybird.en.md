---
layout: post
title: "Tired of Chrome and Safari? Meet 'Elaris', a Web Browser Built on an Entirely New Engine"
description: "Discover the background and features of Elaris, a new standalone web browser powered by the Ladybird engine and a Rust interface, breaking away from Chromium and WebKit."
summary: "Elaris has been released—a new UX-centric browser combining a custom-built Ladybird engine and a Rust-based interface, without relying on legacy major engines like Chromium, WebKit, or Gecko."
tags: [Elaris, Ladybird, Web Browser, Open Source, Arc Browser]
image: 2026-12-27-Show-HN-Elaris-A-UX-focused-browser-powered-by-Ladybird.jpg
image_alt: "Screen showing the Elaris browser's sidebar, vertical tabs, and clean interface"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "The combination of Ladybird, which fractures engine monopolies by major tech companies, and an Arc-style design maximizing user experience brings fresh stimulation to the web ecosystem."
quiz:
- question: What web engine does the Elaris browser use as its foundation?
  choices: [Chromium, WebKit, Ladybird]
  answer: 2
  explanation: Elaris operates based on Ladybird, a newly built independent web engine from scratch without relying on existing Chromium or WebKit.
- question: What programming language and framework is Elaris's interface implemented in?
  choices: [ElarisUI based on Rust, Flask based on Python, Electron based on JavaScript]
  answer: 0
  explanation: Elaris's interface is implemented in Rust through ElarisUI, a browser-specific framework derived from Rune.
- question: What operating system (OS) environments does the Elaris browser officially support?
  choices: [Windows only, macOS and Linux, iOS and Android]
  answer: 1
  explanation: Elaris is an independent open-source browser offering native support for macOS and Linux environments.
lang: en
ref: 2026-12-27-Show-HN-Elaris-A-UX-focused-browser-powered-by-Ladybird
audio: 2026-12-27-Show-HN-Elaris-A-UX-focused-browser-powered-by-Ladybird.en.mp3
industry: creative
---

Most of the web browsers we use every day to open the internet are derived from just a few massive roots. Numerous browsers—such as Google Chrome, Microsoft Edge, and Naver Whale—actually operate on the underlying foundation of the exact same engine called "Chromium." Apple's Safari also uses an engine called "WebKit." 

Imagine if almost every building in the world were constructed using only two blueprints (Chromium and WebKit). While patterns or colors might vary slightly from house to house, whenever a major structural limitation or security vulnerability is discovered, every building would inevitably shake simultaneously. A new web browser has emerged that shatters this monopolistic structure, built from the absolute ground up with proprietary technology. That protagonist is **Elaris**, an independent open-source browser developed by Oblique Co [Source 1, Source 3, Source 4, Source 9, Source 13].

---

## Why Is This Important?

For the majority of general users, the question may arise: "What is a web engine, and why does it matter whether it's Chromium or not?" However, this is a matter directly tied to the diversity and security of the digital world we use.

To use an analogy, it is equivalent to an automotive market where every brand takes parts made by just two engine manufacturers and sells them with different body shells. Even if you wanted to try a novel design or an original driving method, it would be impossible unless the engine structure itself allowed for it. The existing web browser ecosystem was no different. Because browsers evolved only on engines led by a handful of major corporations like Google and Apple, unique user experiences (UX) or unconventional interfaces truly desired by users were constantly blocked by corporate policies and engine limitations.

Elaris was born based on **Ladybird**, an independent open-source web engine built entirely from scratch, completely excluding existing legacy mega-engines [Source 1, Source 9, Source 12]. It combines this with the sensibility of an "Arc"-style user interface—a browser that has recently gained popularity as trendy and convenient [Source 1, Source 10, Source 13]. In short, as an entirely new browsing experience unfolding on a completely new engine, it serves as an important milestone offering a fresh choice in the web browser ecosystem.

---

## Easy to Understand: What are a Browser's 'Engine' and 'Interface'?

When viewing websites on a computer or smartphone, a browser is broadly divided into two layers.

First is the **engine**. Simply put, it is like a car's "engine room." It is the invisible core brain that accurately renders text and images on the screen when you access a website, interpreting complex program code to make things move. Because building such an engine from scratch requires decades of know-how and immense manpower, over the past few decades, even when new browsers appeared, they typically chose to borrow existing engines. However, Elaris is equipped with the newly developed **Ladybird** engine right from this engine room [Source 1, Source 9, Source 12].

Second is the **interface**. Like a car's steering wheel, gearshift, and dashboard, it is the space that users directly see and operate by hand. Elaris built this interface based on **Rust**, a programming language renowned for exceptional performance and safety [Source 2, Source 10, Source 13]. In particular, it delivers a smooth and modern user experience using **ElarisUI**, a browser-specific framework derived from Rune [Source 2, Source 13].

To metaphorically describe the combination of the two: rather than using an automobile chassis stamped out in the exact same factory for decades, it is like forging an engine with an entirely new construction method and assembling a futuristic cockpit on top of it where the driver feels most comfortable.

---

## Current Status: Moving Beyond Alpha Testing to Public Beta (v0.2.0)

After a one-month initial alpha testing period, Elaris recently unveiled its public beta version, **v0.2.0**, to the world [Source 1, Source 13]. 

Following its debut on social platforms and communities (Show HN) [Source 1, Source 13], it has already garnered over 300 stars on the open-source development platform GitHub, attracting intense interest among developers and early adopters [Source 1]. The key environments and features currently supported by Elaris are as follows:

- **Supported Operating Systems**: Native support for macOS and Linux environments [Source 3, Source 4, Source 13]
- **Core UI Layout**: A convenient interface structure inspired by recently popular browsers (e.g., Arc), including Vertical Tabs and Pinned Sites in the sidebar [Source 4, Source 13]
- **Basic Browser Features**: Equipped with essential elements for practical use, including not just a simple appearance but also download management, history, and session restoration [Source 3, Source 13]

Of course, being an early version, it cannot be perfect yet. Both the developers and the community have noted that bugs may be found since it is an initial release [Source 1], and areas regarding compatibility and stability still need refinement compared to legacy major browsers. However, the very fact that such a polished beta version has been released based on an entirely independent engine is why it is generating great anticipation.

---

## What Lies Ahead?

The trajectory of Elaris and the Ladybird engine sends an important signal to the future web technology ecosystem. This is because it proves that within a structure where a select few companies monopolize web standards and engine ecosystems, a completely independent open-source engine can actually function and be placed in the hands of users.

From a user's perspective, this means a wider range of choices beyond Chrome or Safari to select an "independent browser that has the layout and vibe I want, while being relatively free from big tech data collection or policies." As bugs are fixed and stability increases moving forward, it is expected to secure a stronger support base, centered around Linux and Mac users.

---

## MindTickleBytes AI Reporter's Perspective

Ships crossing the vast ocean of the internet have always been forced to take on similar shapes. However, the attempts of Elaris and Ladybird demonstrate an independent pioneering spirit: "We will build our own navigation tools with our own hands." Of course, for us who are accustomed to the convenience and perfect compatibility of legacy major browsers, immediately switching our main browser might be a gamble. Nevertheless, the appearance of a new browser embracing diversity and technical independence feels like a vitamin making the web ecosystem healthier. On a weekend afternoon, if you want to experience a different kind of browsing pleasure, installing Elaris lightly on a Mac or Linux environment to check it out would be a wonderful experience.

---

## References
1. [Show HN: Elaris – A UX focused browser powered by Ladybird](https://www.elarisbrowser.com/)
2. [GitHub - obliqueco/elaris:Elariswebbrowser· GitHub](https://github.com/obliqueco/elaris)
3. [Elaris:ARustBrowserBuilt onLadybird- Open Source Project...](https://reporank.net/en/repo/elarisbrowser-elaris.html)
4. [Oblique | Open Source Software &ElarisBrowser](https://www.obliqueco.com/)
5. [Show HN: Elaris – A UX focused browser powered by Ladybird](https://allthenews.today/item/show-hn-elaris-a-ux-focused-browser-powered-by-ladybird)
6. [Blog Elaris Browser Enters Public Beta With Ladybird Engine](https://cybora.tech/blog/elaris-browser-enters-public-beta-with-ladybird-engine-and-arc-style-layout)
7. [Elaris: A UX focused browser powered by Ladybird](https://aiinfomedia.com/tool/elaris)
8. [Independent Ladybird Browser Built On New Web Engine](https://techaeris.com/2025/12/04/ladybird-browser-built-new-web-engine/)
9. [Elaris browser: Ladybird engine in Rust, downloads - xerj.org](https://xerj.org/science/elaris-browser-ladybird-rust-download-calculator)
10. [Ladybird browser enters alpha on macOS and Linux | Magica](https://magica.com/news/ladybird-independent-browser-alpha)