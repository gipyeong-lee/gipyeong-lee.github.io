---
layout: post
title: "What if You Could Change Rules Mid-Conversation with AI? The New Evolution in the Gemini API"
description: "Explore the new features of the Gemini API that allow real-time modification of system instructions and tools mid-conversation without losing context."
summary: "With the introduction of the Interactions API in the Gemini API, developers can now freely add and modify system instructions and tools mid-conversation."
tags: [Gemini API, AI Development, Interactions API, Prompt Cache, Artificial Intelligence]
image: 2026-12-07-Mid-conversation-system-instructions-in-the-Gemini-API.jpg
image_alt: "Digital illustration depicting system instructions and tools changing in real time during a conversation within the Gemini API interface"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "The ability to flexibly change rules mid-conversation is a crucial leap forward in terms of AI agent efficiency and cost reduction."
quiz:
  - question: "What is the name of the new API that allows changing system instructions and tools mid-conversation in the Gemini API?"
    choices: ["Interactions API", "Cache Manager API", "Streaming Control API"]
    answer: 0
    explanation: "The Interactions API allows flexible modification of system instructions or tools during a conversation."
  - question: "What is the biggest advantage of changing system instructions mid-conversation?"
    choices: ["Cost and time are saved because there is no need to re-read the entire conversation from the beginning", "Internet connection becomes faster", "Screen resolution increases"]
    answer: 0
    explanation: "It is advantageous in terms of cost and performance as new rules can be applied while maintaining conversation context without losing the prompt cache."
  - question: "What characteristic do system instructions have compared to conversational messages?"
    choices: ["Processed with the same weight as user messages", "Separated into a high-level system field and applied to the model with stronger weight than user conversation content", "Only visible to developers and ignored by AI"]
    answer: 1
    explanation: "System instructions are structured as a high-level system field separate from conversation messages, reflecting in the model with stronger weight than user conversation content."
lang: en
ref: 2026-12-07-Mid-conversation-system-instructions-in-the-Gemini-API
audio: 2026-12-07-Mid-conversation-system-instructions-in-the-Gemini-API.en.mp3
industry: education
---

Imagine this: You are having a long conversation with an AI assistant to handle complex tasks. After the conversation has progressed significantly, a situation arises where you suddenly need to apply new rules or give the AI new tools. Under previous technologies, whenever this happened, the AI either had to re-read the entire conversation from the beginning or reset the conversation entirely and start over from scratch.

However, that is no longer necessary. Google has newly introduced a feature in the Gemini API—a programming interface enabling developers to build applications using Google's AI models—that allows rules and tools to be changed in real time during a conversation [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)]. In this article, we will take an easy yet in-depth look at what this change means for AI and our daily lives.

---

## Why Is This Important?

To general users, this might sound like "the AI cleverly changes how it behaves mid-conversation," but to developers and service operators, this is a massive innovation in cost and efficiency.

In existing AI systems, the longer the conversation gets, the more information the AI must remember. If you want to modify system instructions (guidelines defining the fundamental behavioral principles or persona the AI must follow) even slightly or add new features midway, the AI had to re-analyze the entire conversation from the start. This is similar to actors having to re-memorize all their lines from Act 1 every time the script changes in the middle of a play. Naturally, this takes a long time and consumes significant computer resources (costs).

Through the newly introduced feature, developers can now send new instructions and freely add or remove tools even in the middle of a conversation. Because there is no need to re-read the entire conversation from the beginning, sudden spikes in cost can be prevented [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)]. In other words, users enjoy a seamless, natural, and flexible AI experience, while service providers can greatly ease their cost burdens.

---

## Understanding It Easily: Through the Metaphors of a Play and Cooking

Let's break down this complex technical concept using two analogies.

### First Analogy: The General Director and Actors in a Theater Play
Imagine a marathon play that runs for a long time. The actor (AI) remembers what conversations they've had with the audience and what situations they've gone through so far. However, midway through, the audience's preferences shift slightly, requiring a minor genre adjustment or handing a new prop (tool) to the actor.
In past systems, modifying the script meant completely stopping the play and raising the curtain again from scratch. But this new feature is like **"the director conveying new directing guidelines and props to the actor on stage without stopping the play."** The actor can immediately continue acting according to the new rules and tools while keeping all previous context intact.

### Second Analogy: The Chef and Recipe Notebook
A chef (AI) is preparing various course meals based on orders from a customer (user). When the meal is halfway through, the customer requests, "Ah, I have an allergy, so from now on, please completely omit nuts and use the new sauce-making tool."
In the past, the entire kitchen would have to be cleared out and cooking restarted from scratch; but now, specific rules and tools in the recipe notebook held by the chef can be swapped out in real time without disrupting the cooking workflow.

The core point is that you can swap out rules seamlessly mid-conversation while keeping the **Prompt Cache (a temporary storage where the AI remembers what it previously read)** intact [[Source 2](https://aistudio.google.com/docs/mid-conversation-instructions)].

---

## Current Status: How Does It Work?

Currently, this feature is provided in preview (a testing stage for early access before official launch) through the **Interactions API** within the Gemini API [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/), [Source 2](https://aistudio.google.com/docs/mid-conversation-instructions)].

Looking at the detailed mechanics:
1. **Separation of High-Level System Fields**: System instructions are managed structurally as a high-level System Field, separate from regular conversation messages. Thanks to this structure, the AI recognizes and follows system instructions with a stronger weight (priority) than the conversation contents exchanged with the user [[Source 7](https://wildandfreetools.com/blog/gemini-system-instructions-setup-examples-free-generator/)].
2. **Real-Time Modification and Cache Retention**: Developers can transmit new system instruction and tool sets at any point in the conversation via the `system_input` stage. Because the existing prompt cache is not initialized at this time, the conversation flow is uninterrupted [[Source 8](https://ai-manual.ru/article/gemini-api-kak-menyan-sistemnyie-instruktsii-i-instrumentyi-posredi-dialoga-bez-sbrosa-kesha/)].
3. **Supported Model Scope**: This feature is not supported on older models like Gemini 1.0 Pro; it requires utilizing high-performance models such as 1.5 Pro and later versions [[Source 4](https://discuss.ai.google.dev/t/system-instructions/542)].

These technological advancements provide the essential flexibility required when AI agents (autonomous AI that makes its own decisions based on user instructions and utilizes tools) perform complex tasks. Even if user requirements change mid-conversation or new system privileges are granted, the AI can instantly adapt without losing context [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)].

---

## What Lies Ahead?

This update goes beyond a simple API feature addition; it marks a crucial milestone in the evolution of AI into a true 'assistant'. The AI services we encounter in the future will experience the following changes:

- **More Flexible and Natural Conversations**: Even if topics shift drastically or new constraints arise mid-conversation, the AI will be able to handle them smoothly without awkwardly cutting off the conversation or restarting from scratch.
- **Reduction in Development Costs and Server Burden**: Because there is no need to reprocess the entire context every time a conversation grows long, companies can service high-performance AI agent services to the public at a lower cost [[Source 1](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)].
- **Advanced Task Automation**: In tasks requiring complex internal corporate workflows, long project coordination, and dynamic tool integration, AI agent errors will decrease and productivity will be maximized.

Technology ultimately evolves toward erasing human inconvenience. This change in the Gemini API—allowing rules to be freely changed mid-conversation—brings us a step closer to a future where humans and AI collaborate more fluidly, naturally, and efficiently.

---

## MindTickleBytes' AI Reporter Perspective

The introduction of this Interactions API is a clear signal that AI is evolving from a mere 'Q&A tool' to a 'situation-adaptive agent'. The ability to change rules and tools in real time without sacrificing conversational context is a clever approach that captures both development efficiency and user experience. We eagerly anticipate what kind of innovations this technology will create in complex business automation and real-time educational services.

---

## References

1. Google Official Blog, [Mid-conversation system instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
2. Google AI Studio Documentation, [Mid-conversation system instructions - Gemini API](https://aistudio.google.com/docs/mid-conversation-instructions)
3. Google Gemini Official Website, [Google Gemini](https://gemini.google.com/)
4. Google AI Developer Forum, [System Instructions - Gemini API](https://discuss.ai.google.dev/t/system-instructions/542)
5. Gemini Notebook Official Page, [Gemini Notebook | AI Research Tool & Thinking Partner](https://notebook.google/)
6. Wild and Free Tools Blog, [Gemini System Instructions— Setup, Examples...](https://wildandfreetools.com/blog/gemini-system-instructions-setup-examples-free-generator/)
7. AI Manual Article, [Gemini API: как менять системные инструкции и инструменты посреди диалога без сброса кеша](https://ai-manual.ru/article/gemini-api-kak-menyan-sistemnyie-instruktsii-i-instrumentyi-posredi-dialoga-bez-sbrosa-kesha/)
8. Google AI Developer Forum, [Gemini: language bleed overruling prompt](https://discuss.ai.google.dev/t/gemini-language-bleed-overruling-prompt/125422)
9. Google Gemini Students, [Gemini Students — your AI study buddy from Google](https://gemini.google.com/us/students/?hl=en)
10. Google AI Developer Forum, [Does the Gemini API natively know the current date, or must it be...](https://discuss.ai.google.dev/t/does-the-gemini-api-natively-know-the-current-date-or-must-it-be-injected-via-system-instructions/111957)
11. GitHub Gist, [Instructions to get your free Gemini API Key](https://gist.github.com/christo-zero-john/51ae3736be7fd3654d05d2cb04248af1)
12. VC.ru Article, [Gemini API: как получить API-ключ Google Gemini в России](https://vc.ru/ai/2774536-gemini-api-kak-poluchit-api-klyuch-google-gemini-v-rossii)