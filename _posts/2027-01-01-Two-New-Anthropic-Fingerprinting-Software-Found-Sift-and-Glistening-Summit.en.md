---
layout: post
title: "Another Tracking Module Found in Cloud Desktop? The 'Sift' and 'Glistening Summit' Controversy"
description: "Following the removal of Umber Finch in Anthropic's cloud desktop app, additional device fingerprinting modules 'Sift' and 'Glistening Summit' have been discovered, sparking controversy."
summary: "Despite recommendations to remove previous tracking modules in Anthropic's cloud desktop app, additional device fingerprinting modules named 'Sift' and 'Glistening Summit' have been discovered, raising user concerns."
tags: [Claude, Security, Privacy, Anthropic]
image: 2027-01-01-Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit.jpg
image_alt: "A user sitting in front of a computer screen contemplating security and privacy issues"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Transparency and trust are the most critical assets for AI companies to survive. Finding a balance between technical necessity and user privacy has become more important than ever."
quiz:
  - question: "What are the names of the two additional modules discovered in Anthropic's cloud desktop app after Umber Finch?"
    choices: ["Sift and Glistening Summit", "Alpha and Beta", "Phoenix and Omega"]
    answer: 0
    explanation: "Developers and researchers discovered two additional device fingerprinting modules named 'Sift' and 'Glistening Summit' in the cloud desktop after the removal of Umber Finch."
  - question: "How many data fields did Sift's script attempt to transmit in controlled browser tests?"
    choices: ["50", "77", "100"]
    answer: 1
    explanation: "According to researcher investigations, Sift's script attempted to transmit 77 data fields in controlled browser tests."
  - question: "What purpose did Anthropic state the hidden cloud desktop checks were for?"
    choices: ["General user ad targeting", "Detecting account farms and resellers", "Measuring software speed"]
    answer: 1
    explanation: "Anthropic stated that the hidden cloud desktop checks were tests to catch account farms and resellers, and are currently disabled."
lang: en
ref: 2027-01-01-Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit
audio: 2027-01-01-Two-New-Anthropic-Fingerprinting-Software-Found-Sift-and-Glistening-Summit.en.mp3
industry: security
---

Imagine this: How would you feel if a convenient artificial intelligence program you use every day were secretly looking into every corner of your computer? It is similar to sitting and reading a book in a quiet library, when someone approaches and meticulously writes down in a notebook what clothes you are wearing, what brand of wristwatch you have, and what is inside your bag.

Recently, deep concerns and questions have been raised among users and developers surrounding the desktop application of Anthropic, a prominent company that has emphasized trust and security in the artificial intelligence (AI) industry [[Source 1](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/)]. This is because, even after the announcement that previously controversial monitoring features were removed, other hidden mechanisms were discovered [[Source 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)]. Even if they served a legitimate purpose, this can be unsettling from a user's perspective.

In this article, we will take a closer look at the identity of the two new tracking modules found inside the Claude desktop program and why they are becoming a major talking point for users.

---

## Why Is This Important?

The AI services we use go beyond simple tools that answer questions, establishing themselves as core infrastructure for our daily lives and work. Anthropic is well-known as an AI safety and research company striving to build trustworthy, interpretable, and steerable AI systems [[Source 9](https://www.anthropic.com/)]. It has gained widespread trust by introducing high-performance models like Claude Opus 5.6 and Sonnet 5.6 [[Source 9](https://www.anthropic.com/)].

However, with the revelation that internal modules collecting user computer environment information were hidden inside the program without developers' and users' knowledge, a fundamental question is being raised: "Up to what point is our privacy shared as the price of convenience?"

In particular, despite explanations that it was a security test to catch malicious account mass creation (account farms) or resellers [[Source 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)], the fact that related files remained completely unchanged even after users directly updated the app [[Source 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)] leaves something to be desired in terms of transparency. For ordinary users, such issues serve as an important opportunity to raise awareness of whether their device's data is safely protected.

---

## Understanding It Easily: Digital Fingerprints and Invisible Detectives

So, what exactly is "device fingerprinting," which has become the center of this controversy? Simply put, it refers to a combination of unique characteristics that websites or programs collect to identify your computer.

Let's use an analogy. Just as a person leaves fingerprints or footprints during a criminal investigation, every computer has its own unique environmental setting values, such as screen resolution, type of browser used, graphics card driver, and even the number of CPU threads or time zones [[Source 10](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)]. Collecting these one by one completes a "digital ID card" unique to your computer in the world.

The names of the two modules discovered by developers and researchers this time are **"Sift"** and **"Glistening Summit"**, respectively [[Source 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7), [Source 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)]. These modules have the capability to collect characteristics of the user's computer, browser, and graphics subsystem [[Source 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)].

The anti-fraud test "Umber Finch," which was at the center of the previous controversy, was also known to be capable of recording as many as 79 parameters, including the number of CPU threads, time zone, installed ad blockers, and screen resolution [[Source 10](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)]. Similarly, according to an investigation by a researcher in controlled browser tests, **Sift's script attempted to transmit as many as 77 data fields** [[Source 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)].

---

## Current Situation: Files Remaining Even After Updates

The full story of the incident is as follows. After the discovery and controversy over the anti-fraud test Umber Finch hidden inside the Claude desktop app, Anthropic explained that this hidden check feature was a test to catch account farms and resellers and was currently turned off [[Source 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)]. Afterward, the company recommended users install an update to remove those features [[Source 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)].

However, users found that suspicious files still remained in place even after completing the update. In particular, two additional device check mechanisms named "Sift" and "Glistening Summit" newly surfaced [[Source 2](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)].

As a result of comparative analysis of app files before and after installing the recommended update (version 20.3155.2) to remove Umber Finch by a user, 9 files bundled with Sift and Glistening Summit remained completely unchanged by even a single byte [[Source 3](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)].

Russian and global IT media and communities also paid great attention to these findings. According to foreign media reports such as iXBT, users confirmed new digital fingerprint generation mechanisms within the Claude desktop app that collect characteristics of computers, browsers, and graphics systems [[Source 7](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)]. Techora also reported that these modules were found in version 20.3155.2 released after Umber Finch was removed [[Source 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)].

Despite this, Anthropic has not yet released an official comment on these findings [[Source 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)]. In particular, it remains unclear whether specific modules like `cai_glistening_summit` were ever actually activated, which accounts or screens they targeted, and what they reported if any data was collected [[Source 4](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/)]. In developer communities such as Hacker News and Reddit, speculation and concern are circulating that companies might be testing various tracking strategies by randomly combining two-word names for various purposes (sometimes non-user-friendly purposes) [[Source 1](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/), [Source 6](https://news.ycombinator.com/item?id=51104907)].

---

## What Happens Next?

This incident leaves an important homework assignment that companies and users must resolve as AI services become more sophisticated. From the perspective of service providers, there may be a temptation to check device environments to prevent illegal account mass creation, automated bots, and reseller abusing activities. In fact, Anthropic explained that these check functions were defensive measures to catch account farms [[Source 11](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)].

However, the fact that a script collecting dozens of detailed system information was included inside the program without user consent or sufficient prior notice incurs a heavy trust cost. Points that users should watch out for moving forward include:

1. **Whether Anthropic Issues an Official Explanation**: A transparent explanation is needed on what exact purposes additional modules like "Sift" and "Glistening Summit" were designed for and whether they were actually used to collect user data [[Source 4](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/), [Source 8](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)].
2. **Complete Removal in Future Updates**: Monitoring by developers and security researchers will continue to see if unnecessary device fingerprinting modules are completely cleaned up and related files are deleted in the next version.
3. **Strengthening Privacy Standards in the AI Industry**: Prompted by this incident, voices are growing that other AI companies should also establish stricter ethical standards and transparency when collecting user device information in desktop apps or web services.

As technology advances, our convenience increases, but paying attention to what data flows behind the scenes has become an essential survival method in the digital age.

---

## MindTickleBytes AI Reporter's Perspective

As the capabilities of artificial intelligence develop exponentially, the most critical value that the company building it must uphold is not performance, but **"trust"**. While security and fraud prevention are important, the manner in which device information collection modules are secretly maintained without user awareness can alienate users in the long run. If Anthropic truly aspires to safe and interpretable AI, it should transparently reveal the truth about this controversy and solidify its privacy protection principles.

---

## References

1. [Two New Anthropic Fingerprinting Software Found – Sift and Glistening Summit](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/)
2. [Developers Find Two More Device Checks in Claude Desktop](https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7)
3. [Anthropic Ripped Out Claude's Secret Scanner... Then Users Found...](https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers)
4. [Claude Desktop 20.10192.1 drops "GlisteningSummit..." — sysnote](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check/)
5. [What is "GlisteningSummit"? Evidence of more fingerprinting inside...](https://news.ycombinator.com/item?id=51104907)
6. [В Claude обнаружили ещё 2 механизма слежения — Sift...](https://www.ixbt.com/news/2026/12/30/v-claude-obnaruzili-eshhe-2-mexanizma-slezeniia-sift-i-glistening-summit.html)
7. [В Claude Desktop нашли два механизма сбора данных — Sift...](https://techora.ru/news/v-claude-desktop-nashli-dva-mekhanizma-2026-12-30)
8. [Home \ Anthropic](https://www.anthropic.com/)
9. [Sift und Glistening Summit: Weitere Malware in Claude... - Golem.de](https://www.golem.de/news/sift-und-glistening-summit-weitere-malware-in-claude-desktop-entdeckt-2612-216836.html)
10. [Anthropic turns off Claude Desktop’s hidden... - Sulat AI & Tech News](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)