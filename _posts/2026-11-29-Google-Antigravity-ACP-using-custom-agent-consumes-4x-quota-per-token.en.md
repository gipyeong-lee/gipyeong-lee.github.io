---
layout: post
title: "Tokens Consumed 4x Without Knowing? The Truth Behind Google Antigravity 'Custom Agent' Controversy"
description: "Easily understand the issue where token allocations are consumed 4x when using custom agents in the Google Antigravity environment and its background."
summary: "As issues are raised that token consumption surges by 4x compared to default agents when running custom agents in Google Antigravity ACP, interest is focused on the cost efficiency of powerful multi-agent platforms."
tags: [GoogleAntigravity, AIDevelopment, TokenCost, AgentPlatform, AINews]
image: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token.jpg
image_alt: "Google Antigravity development environment and token usage graph displayed on a computer screen"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Understanding hidden resource consumption or cost structures in advance when enjoying powerful customized AI features dictates the sustainability of the developer ecosystem."
quiz:
  - question: "What unexpected phenomenon was reported when using custom agents in Google Antigravity ACP?"
    choices: ["Token quota is consumed 4x", "Agents stop working", "Internet connection is blocked"]
    answer: 0
    explanation: "According to the [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) issue, token quota consumption increases by 4x compared to default agents when running custom agents."
  - question: "What tool allows developers to define custom agent behavior and host it on infrastructure in Google Antigravity 2.0?"
    choices: ["Antigravity SDK", "Antigravity Lens", "Antigravity Web Server"]
    answer: 0
    explanation: "According to [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke), developers can directly manage custom agent behavior and hosting via the Antigravity SDK."
  - question: "What command does the primary agent use when calling a subagent configured via YAML frontmatter?"
    choices: ["invoke_subagent", "call_agent", "run_custom"]
    answer: 0
    explanation: "According to [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/), setting 'subagent: true' in YAML frontmatter allows the primary agent to invoke it using 'invoke_subagent'."
lang: en
ref: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token
audio: 2026-11-29-Google-Antigravity-ACP-using-custom-agent-consumes-4x-quota-per-token.en.mp3
industry: general
---

Imagine going to work in the morning and buying a few cups of coffee with the corporate card provided by your company, just like any other day, only to find that at month-end, your bill is suddenly 4 times higher than usual. Looking at the receipt, you notice hidden additional fees kept piling up with every cup of coffee. How baffling would it be if unexpected costs were hidden behind conveniences we enjoyed without a second thought?

Recently, a similarly baffling situation occurred in the artificial intelligence (AI) developer community. It was revealed that when summoning a personalized AI assistant in Google's next-generation development platform, token consumption (the minimum unit of chunks used when AI reads and writes sentences) unexpectedly soared to a whopping 4 times higher than default settings. Let's examine what on earth happened and what this phenomenon means for us.

---

## Why Does This Matter?

In the era of artificial intelligence, countless developers and companies worldwide are actively delegating repetitive and tedious coding tasks to AI. Through **Google Antigravity**, an agent-centric development platform, Google provides a coding agent environment where agents work autonomously across editors, terminals, and browsers [Refer to [Google Antigravity Review, Pricing & Features (2026) | AgentsAI](https://agentsai.fyi/agents/google-antigravity), which combines the strengths of store and platform].

In this platform, developers try to maximize work efficiency by creating **custom agents** (AI assistants tailored to specific purposes) suited to their tastes. But what if hiring a customized assistant results in a 4-fold increase in resource consumption? For developers seeking to save costs and boost productivity using AI, this unexpected "4x token consumption issue" is bound to be a critical issue directly tied to project budgets and operational efficiency. As technology advances, such resource management problems become a core yardstick gauging the sustainability of the entire developer ecosystem.

---

## Easy Understanding: Why Does Token Consumption Quadruple?

To intuitively understand this phenomenon, we must first briefly review what **tokens** and **ACP (Agent Client Protocol)** are. AI cannot read whole books at once and instead breaks sentences down into "chunks" (tokens) to understand them. Token costs are paid every time we use words. Then why does token consumption quadruple simply by changing settings? Let's look at this through two analogies.

> **[Analogy 1: General Employee vs. Expert Consultant]**
> A default agent (such as `agy acp without --agent`) is like a regular full-time employee who knows company regulations well. When given a question, they concisely provide an answer right away. On the other hand, a custom agent is an "external professional consultant" in a specific field. This consultant does not answer alone; they call in three assistant experts behind the scenes, hold a meeting, and then provide an answer. Although the answer may look identical on the surface, because assistant personnel working behind the scenes are moving together, the total dialogue volume and resource consumption swell all at once.

> **[Analogy 2: Normal Driving Mode vs. Four-Wheel Drive Turbo Mode]**
> When driving on flat roads normally, it conserves fuel like a regular passenger car, but the moment you load heavy custom baggage in the trunk and switch to high-performance driving mode (Custom Agent), the system performs more computations, causing resource consumption to skyrocket 4 times—just like a car.

In fact, according to Google Antigravity documentation, custom subagents can have a configuration value of `subagent: true` in their YAML frontmatter, and are structured so that the primary agent calls them via the `invoke_subagent` command [See [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/) for details]. As complex structures and additional context delivery occur during this process, it acts as a cause for skyrocketing token consumption. By analogy, a kind of hidden meeting cost occurs.

---

## Current Situation: A Surprising Discovery Unmentioned in Release Notes

This issue became known to the world recently through an open-source issue on GitHub [Related details are reported in detail in [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)].

According to investigations, in the default agent environment (versions 1.5.16 and 1.5.17), token quota consumption remained completely consistent. There should be zero difference. However, the moment custom agents were deployed and run in the ACP environment, token consumption spiked to precisely 4 times higher. What's even more baffling is that there was no mention whatsoever of these changes or multi-multiplier application in official release notes or prior announcements [Refer to the same source, [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)]. As a result, developers in the field had to endure situations where quotas were rapidly depleted without knowing why.

Google ambitiously announced **Antigravity 2.0** at I/O 2026 [A summary of the announcement is referenced in [Google Announces Antigravity 2.0: The Platform... | İsmail Hakkı EREN](https://ismailhakkieren.com/en/blog/google-antigravity-2-0-announced-platform-transformed)]. This version began offering multi-agent orchestration, native desktop apps, new CLI tools, voice control support, and even a powerful SDK for building custom agents [Refer to the same source].

Indeed, the platform's potential is enormous. For example, a demonstration showed over 90 agents cooperating to build a working operating system (OS) in just 12 hours while consuming less than $1,000 in token costs, demonstrating exceptional performance in large-scale parallel autonomous tasks [Records of this amazing demonstration are contained in [Google's Antigravity 2.0 Launch Is Huge Mess](https://www.generativeaipub.com/p/googles-antigravity-20-launch-is)]. However, the fact that individual developers experience a 4x increase in custom agent usage costs behind such powerful features is a point that cannot be brushed aside lightly. A subtle tug-of-war has begun between innovation aimed at maximizing productivity and cost efficiency.

---

## What Lies Ahead?

Using the Antigravity SDK, developers will be able to define their own unique agent behaviors and host them directly on their own infrastructure [For future developer ecosystem outlooks, refer to [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)].

The focal point going forward will be whether Google optimizes the token wastage structure occurring during custom agent calls, or leaves it as unavoidable overhead due to multi-agent collaboration structures while providing clear guidance. From the perspective of developers who want to utilize customized assistants to their heart's content, they will likely need to monitor custom agent settings and invocation frequencies closely for the time being to prevent quotas from hitting rock bottom instantly. Only when transparent cost structures and predictable resource management are backed can the true era of agent popularization open wide.

---

## MindTickleBytes AI Reporter's Perspective

The more powerful a tool is, the more important it is to understand the mechanisms operating behind the scenes. The convenience provided by custom agents inevitably comes with hidden costs of increased dialogue and context exchange. As technology advances, finding the balance point between "smarter assistants" and "more reasonable costs" will become the most important task that the ethos-centered developer ecosystem must solve.

---

## References

1. [Google Antigravity ACP using custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)
2. [Custom subagents | Google Antigravity Docs](https://antigravity.google/docs/subagents/)
3. [Google Antigravity Review, Pricing & Features (2026) | AgentsAI](https://agentsai.fyi/agents/google-antigravity)
4. [Agentes de IA gratis: Antigravity nueva actualización | custom agents](https://www.youtube.com/watch?v=bX9hPzdk3pU)
5. [Google Antigravity 2.0 Is the I/O 2026... - DEV Community](https://dev.to/ashutoshranjan/google-antigravity-20-is-the-io-2026-announcement-devs-are-sleeping-on-2mke)
7. [Google's Antigravity 2.0 Launch Is Huge Mess](https://www.generativeaipub.com/p/googles-antigravity-20-launch-is)
8. [Google Antigravity - AntigravityApp](https://antigravity.google/product/antigravity-2/)
10. [Antigravity Environment Config (Interactions) - Agno](https://docs.agno.com/models/providers/native/google/usage/interactions-antigravity-environment-config)
11. [Google Gemini — семейство мультимодальных LLM от Google...](https://systems-analysis.info/wiki/Gemini)
12. [use-acp demo](https://marimo-team.github.io/use-acp/)
13. [Track updates, improvements, and bug fixes across Google Antigravity](https://antigravity.google/docs/changelog/)
14. [Google tests screen sharing and custom agents in Antigravity](https://www.testingcatalog.com/google-tests-screen-sharing-and-custom-agents-in-antigravity-ide/)
16. [Google Announces Antigravity 2.0: The Platform... | İsmail Hakkı EREN](https://ismailhakkieren.com/en/blog/google-antigravity-2-0-announced-platform-transformed)