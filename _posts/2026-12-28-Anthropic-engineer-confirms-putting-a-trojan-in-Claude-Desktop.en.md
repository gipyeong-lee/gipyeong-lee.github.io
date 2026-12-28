---
layout: post
title: "The 'Trojan Horse' Controversy in Claude Desktop: How Far Should AI Companies' Security Experiments Go?"
description: "As Anthropic engineers explain why they embedded tracking code in Claude Desktop and Claude Code, we take a close look at the privacy controversy and technical background that sparked user backlash."
summary: "When it was discovered that Anthropic silently installed browser manifests in Claude Desktop and Claude Code, sparking Trojan and spyware controversies, developers explained it was an anti-abuse experiment to block account farms and unauthorized resale, and have since halted the test."
tags: [Anthropic, Claude, Security, Privacy, AI]
image: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop.jpg
image_alt: "An illustration showing the back of a developer sitting in front of a computer screen, pondering security and privacy issues"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Even if a company's purpose is to prevent unauthorized resale or account abuse, automatic installation and broad browser access without user consent incurs a heavy trust cost. Transparent communication and clear guidelines are essential."
quiz:
  - question: "What was the superficial purpose of the tracking code embedded by Anthropic engineers in Claude Desktop and Claude Code?"
    choices: ["To collect user conversations and use them for advertising", "To block abusive practices such as account farms and unauthorized resale", "To measure user computer performance"]
    answer: 1
    explanation: "Anthropic engineers stated that they added the code as part of an anti-abuse experiment to catch account farms and unauthorized resale of access."
  - question: "What was a representative covert operation of Claude Desktop discovered by security researchers?"
    choices: ["Transmitting all user web browsing history to servers in real time", "Automatically installing Native Messaging manifests across multiple browser paths", "Running cryptocurrency mining in the background"]
    answer: 1
    explanation: "Claude Desktop sparked controversy by automatically dropping Native Messaging-related manifest files into multiple browser paths."
  - question: "What action did Anthropic take regarding the test after controversy grew?"
    choices: ["Expanded the test nationwide and notified paid members only", "Clarified that conversation contents were not read and turned off the test", "Converted all source code to open source"]
    answer: 1
    explanation: "Anthropic engineers clarified that the test did not read conversation contents and that the test is currently turned off."
lang: en
ref: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop
audio: 2026-12-28-Anthropic-engineer-confirms-putting-a-trojan-in-Claude-Desktop.en.mp3
industry: security
---

Imagine this: How would you feel if an artificial intelligence (AI) program that you usually trust and find useful secretly created its own secret passageway inside your computer? As an analogy, it's like a landlord secretly placing spare keys not only for the apartment's front door, but also for the veranda, utility room, and even the door of the next-door neighbor's apartment that you've never entered—a startling and unsettling situation. Recently, the global AI industry has been thrown into shock by news of an unexpected "security experiment" by Anthropic, the developer of the popular AI model Claude [Source 6, Source 11]. 

With tracking code and automatic browser settings secretly installed on users' computers, criticisms that a "Trojan horse or spyware was planted" have poured out, and the developer's engineers have stepped up to explain and sweat to contain the backlash [Source 2, Source 4, Source 6]. What on earth happened inside Anthropic's desktop program? Setting aside complex technical jargon, let's examine the full story step by step.

---

## Why Does This Matter?

When we use AI services on our smartphones or computers, the core values we trust first and foremost are undoubtedly "security" and "privacy." We assume that our conversations with AI and our computer's file system will be thoroughly protected. However, the situation changes completely if a major AI enterprise installs access tools deep inside the system without user consent for service operational needs (e.g., preventing pirated distribution or account theft).

Going beyond a mere technical mishap, this raises a fundamental question: **"How far into our computer's territory are AI companies allowed to trespass under the name of security?"** Because background installations without user consent share similar behavioral patterns with malicious software like spyware or Trojan horses—even if intended with good intentions—they are sparking widespread alarm across digital civil society and the developer community [Source 4, Source 6, Source 7].

---

## Easy to Understand: 'Native Messaging' and Secret Passageways

The core technical element of this incident is the automatic installation of manifest files (configuration files) related to **Native Messaging (the browser's official communication bridge that allows programs to converse securely with each other)**, the method by which browsers and external programs communicate [Source 4, Source 7].

Simply put, it is as if—in addition to the regular app icon on your smartphone's home screen—a "wiretapping device and mailbox" capable of secretly conversing with countless other apps was installed deep within your smartphone's operating system (OS) system folders without your knowledge. According to analyses by security researchers and privacy experts, the Claude Desktop program automatically dropped related manifest files into as many as 7 Chromium-based browser paths, including browsers that users did not explicitly install or browsers officially stated in documentation as unsupported [Source 4, Source 7]. 

From a developer's perspective, the intention may have been to smooth out inter-program integration, but it inevitably drew fierce backlash because files were generated in every corner of the system without user permission or transparent notification.

---

## The Full Story of the Controversy: What Was Discovered?

This incident began when security researchers and developers caught suspicious code and file creation traces while reverse engineering (analyzing the internal structure by tearing apart the program) how the product works [Source 4, Source 13].

- **Automatic Browser Manifest Installation**: During the execution or installation process of Claude Desktop and Claude Code programs, related native messaging bridge settings were automatically added to multiple Chromium browser paths without user explicit consent [Source 4, Source 7].
- **Targeting Unsupported or Uninstalled Browsers**: Suspicions escalated as files were placed even in the paths of browsers that Anthropic's official documentation did not state as supported, as well as browsers that users had not actually installed [Source 7].
- **Spread on Social Media and Communities**: Platforms like X (formerly Twitter) and Hacker News saw fierce criticism and debate over this, calling it a "planted Trojan" or "no different from spyware" [Source 1, Source 6, Source 7]. In some cases, as official programs exhibited this behavior amid developer devices facing threats coinciding with separate supply chain attack issues, concerns reached their peak [Source 8].

---

## Anthropic's Explanation and Background: "It Was an Anti-Abuse Experiment"

As the controversy spread, Anthropic engineers took to social media to do damage control. The explanations from key personnel can be summarized as follows:

1. **Purpose of Blocking Abuse and Resale**: Anthropic engineer Addy Osmani explained on X, "This was a test on some Claude Desktop accounts to help us catch account farms and malicious users illicitly reselling Claude access rights that violate our policies" [Source 2].
2. **No Collection of Conversation Contents**: He explicitly stated that the test did not read or collect user conversation contents, adding that the controversial test is currently turned off [Source 2].
3. **Additional Security Experiments**: Regarding Claude Code, engineers like Thariq Shihipar confirmed that similar tracking code had been added for experimental purposes starting in March [Source 11]. They explained that this was a defensive measure to protect against unauthorized account theft and distillation (attempts to illegally extract knowledge from AI models) rather than for malicious purposes [Source 11].

Nevertheless, security experts and general users strongly pointed out that "the name of security and defense cannot justify modifying system files behind users' backs," and that if such features are introduced in the future, transparent prior notice and an opt-in method are essential.

---

## What Happens Next?

This incident vividly illustrates a new form of friction arising as AI services evolve beyond simple web-based chatbots into desktop apps and developer command-line tools (such as Claude Code) that burrow deep into users' local computer environments.

Users have developed deep distrust toward AI companies carrying out arbitrary system manipulations in the background under the pretext of technical convenience or enhanced security. Moving forward, major AI companies including Anthropic must accomplish the following tasks to regain trust:
- **Securing Thorough Transparency**: Transparently disclose what changes occur in system registries, browser extensions, manifest files, etc., when desktop applications are installed or updated.
- **Explicit Consent Procedures**: When introducing background diagnostics or anti-abuse tracking code, establish a structure where users can be aware in advance and choose directly.
- **Communication for Trust Recovery**: To regain the trust lost under the stigma of a "Trojan horse," it is urgent to maintain transparent and open communication channels with the open-source community and security experts.

---

## MindTickleBytes AI Reporter's Perspective

When the speed of technological advancement narrowly crosses the ethical baseline of security and privacy, the betrayal and disappointment felt by the public are much greater than expected. We do not misunderstand Anthropic's intent to protect its service from malicious hackers and unauthorized resellers. However, if a program that should be a sentinel guarding the user's computer behaves in a way reminiscent of a backdoor (a passageway bypassing system security for secret access) without the user's knowledge, this is a clear case of putting the cart before the horse. For AI to truly permeate our daily lives and earn trust, overwhelming technological prowess must be backed by a transparent and honest attitude.

---

## References

1. [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657)
2. [Addy Osmani on X: "This was a test on some Claude Desktop accounts to help us catch account farms..."](https://x.com/addyosmani/status/2137276318526148657)
3. [Anthropic Engineer Admits to Embedding Trojan in Claude](https://www.youtube.com/watch?v=dKTDtDhROh0)
4. [Researcher claims Claude Desktop installs “spyware” on macOS](https://www.malwarebytes.com/blog/news/2026/04/researcher-claims-claude-desktop-installs-spyware-on-macos)
5. [Fake Claude site installs malware that gives attackers access to your computer](https://www.malwarebytes.com/blog/scams/2026/04/fake-claude-site-installs-malware-that-gives-attackers-access-to-your-computer)
6. [Anthropic engineer confirms putting a trojan in Claude Desktop - Hacker News](https://news.ycombinator.com/item?id=51080837)
7. [Anthropic secretly installs spyware when you install Claude...](https://www.thatprivacyguy.com/blog/anthropic-spyware/)
8. [A Supply Chain Attack Put Malicious Anthropic Claude... - WIRED](https://www.wired.com/story/trojan-malware-targets-thousands-of-anthropic-claude-developer-systems/)
9. [Download Claude | Claude by Anthropic](https://claude.com/download)
10. [Secret Claude tracker shocks users after Anthropic’s anti-surveillance... - Ars Technica](https://arstechnica.com/tech-policy/2026/07/anthropic-outed-for-claude-tracker-that-secretly-monitored-chinese-users/)
11. [Newsroom \ Anthropic](https://www.anthropic.com/news)
12. [Anthropic Secretly Embedded Spyware in Claude Code to Target...](https://freedium-mirror.cfd/https://medium.com/p/35f1442e4278)
13. [A trojanized Claude Code 2.1.313 in Cursor's marketplace...](https://aitamer.news/posts/claude-code-open-vsx-2-1-313-trojan-ssh-backdoor/)