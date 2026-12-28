---
layout: post
title: "Why Did Cloudflare's Responsible AI Page Stop Saying They Don't Train LLMs on Your Data?"
description: "An easy-to-understand look at why Cloudflare's Responsible AI page quietly dropped its pledge not to train on customer data, and what it means for developers and enterprises."
summary: "Cloudflare has deleted its long-standing promise not to train LLMs on customer data from its Responsible AI page. We explore the background and implications of this change, which coincides with the launch of its own models."
tags: [Cloudflare, AI Training, Privacy, LLM, Data Protection]
image: 2026-12-28-Cloudflares-Responsible-AI-page-stops-saying-they-dont-train-LLMs-on-your-data.jpg
image_alt: "Digital illustration showing a screen monitoring changes to Cloudflare's trust page"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Changing the phrasing on a corporate trust page goes beyond a simple marketing tweak; it reflects a strategic shift toward actual service architecture and securing AI competitiveness. More than ever, it has become crucial to carefully review terms of service and DPAs rather than relying on flashy marketing copy, and to actively secure clear opt-out rights."
quiz:
  - question: "What core statement disappeared from Cloudflare's Responsible AI page between December 8 and 15, 2026?"
    choices: ["The pledge not to train large language models (LLMs) on customer data", "News of Cloudflare's former CEO resigning", "Notice of price increases across all cloud services"]
    answer: 0
    explanation: "Cloudflare removed its previous pledge wording stating that customers do not need to worry about their data being used for training."
  - question: "Which base model were Cloudflare's recently introduced models fine-tuned from?"
    choices: ["OpenAI's GPT model", "Third-party Qwen model", "Google's Gemini model"]
    answer: 1
    explanation: "Cloudflare fine-tuned the third-party Qwen model to release its own Clef, Clef-flash, and Clairic models."
  - question: "Where do experts advise that the truly important information regarding changes to trust page copy can be found?"
    choices: ["Social media posts", "Contractual terms such as terms of service, DPAs, and AI Gateway", "YouTube promotional videos"]
    answer: 1
    explanation: "Trust pages are closer to marketing copy, whereas actual data processing and privacy commitments are specified in contractual conditions like DPAs and terms of service."
lang: en
ref: 2026-12-28-Cloudflares-Responsible-AI-page-stops-saying-they-dont-train-LLMs-on-your-data
audio: 2026-12-28-Cloudflares-Responsible-AI-page-stops-saying-they-dont-train-LLMs-on-your-data.en.mp3
industry: creative
---

Imagine this. Behind the internet services and websites you use every day stands a massive cloud company responsible for security and speed—one that has long promised, "We never use customer data to train artificial intelligence (AI)." But what would you think if one day, that promise quietly disappeared from their website? 

This is what recently happened on the official website of global cloud and security company Cloudflare. Let's break down the full story behind this event, which has caught countless developers and enterprises by surprise.

---

## Why It Matters

When we access websites via smartphone or computer, the massive amounts of data flowing back and forth pass through cloud servers. This may include sensitive data such as corporate confidential documents, personal messages, and payment details. 

What if the cloud service provider starts using this customer data as "study material" to make its AI models smarter? Concerns inevitably grow that behind convenient AI features, our precious privacy could be leaked or utilized for unintended training. Cloudflare's recent move goes beyond a simple change in website wording; it is a symbolic event showing how the entire cloud industry is redefining how it handles data in the age of AI [source: Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411). In particular, as a policy change by an infrastructure company that handles a significant portion of global web traffic, it is causing considerable ripples among enterprises and developers striving to protect data sovereignty.

---

## The Explainer

To help you understand, let's use an analogy. 

Imagine there is a very famous cooking academy. For a long time, the academy has publicly declared, "Recipes and personal secret sauces created by students during class will never be used by the head instructor to write a book or for other culinary research." Students cooked with peace of mind using their own secret recipes.

But one day, the academy published its own cookbook and launched a new recipe brand. Suddenly, the phrase "we do not use student data" vanished entirely from the academy's guidebooks. People began to whisper: "Could my secret recipe have been used to make the academy's new cookbook?"

Technically speaking, building or refining Large Language Models (LLMs—AI systems that process vast amounts of text data to understand and generate human language) [source: What Are Large Language Models (LLMs)? | IBM](https://www.ibm.com/think/topics/large-language-models) requires massive amounts of data. Recently, Cloudflare introduced its own artificial intelligence models: Clef, Clef-flash, and Clairic [source: Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026). These models were not created entirely from scratch; rather, they were born through fine-tuning (the process of additionally training an existing AI model on specific data to optimize it for a particular purpose) [source: Fine-Tuning vs RAG – How to Choose the Right Approach to Training...] using existing third-party Qwen models [source: Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026). 

In other words, as Cloudflare fully jumped into the process of building and refining AI models itself, maintaining the broad past declaration of "unconditional non-training" became difficult, leading to the modification of the wording [source: Cloudflare removes its seven-year promise not to train large ...](https://theinference.org/article/cloudflare-deleted-its-promise-not-to-train-ai-models-on-customer-data-weeks-after-launching-its-own-models). While this may be an inevitable choice driven by business expansion, from the customer's perspective, it marks a point where a clear re-verification of the scope of data utilization has become necessary.

---

## Where We Stand

When exactly was this change detected? 

Comparing snapshots from the archive (Archive.org), as late as December 8, 2026, Cloudflare's "Responsible AI" page contained the following clear statement:
> "Our differentiator is that we ourselves do not directly train Large Language Models (LLMs), and therefore customers never have to worry about their data being used to train LLMs [source: Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411)."

However, just a week later in the December 15 archival record, this sentence along with at least five other expressions related to the "we do not train" pledge had completely vanished [source: Cloudflare removes its seven-year promise not to train large ...](https://theinference.org/article/cloudflare-deleted-its-promise-not-to-train-ai-models-on-customer-data-weeks-after-launching-its-own-models), [source: Why Cloudflare deleted its no-training pledge - DEV Community](https://dev.to/frankchu/why-cloudflare-deleted-its-no-training-pledge-kma). This change became widely known to the public on December 23rd when a Hacker News user discovered it by comparing past webpage history with the current page [source: Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026).

In response, security and tech experts point out that a website's "Trust Page" is essentially close to marketing copy. True data privacy and protection promises do not reside in flashy website phrasing, but rather within the **specific contractual conditions of the Terms of Service, Data Processing Addendum (DPA), AI Gateway, and Workers AI** agreed to when using the service [source: Cloudflare Trust Page Removes ‘No LLM Training’ Line ...](https://www.80aj.com/2026/12/23/cloudflare-trust-page-removes-no-llm-ab170/). In other words, while deleting copy from a marketing page may not immediately mean a wholesale change in actual data collection policies, it suggests that the necessity to directly review legally binding contracts has grown substantially.

---

## What's Next

This incident leaves enterprises and developers using cloud and AI services with the following important actionable guidelines: 

1. **Separation of Marketing Copy and Legal Contracts**: Rather than relying solely on declarative promotional copy on websites, it is necessary to develop the habit of carefully reviewing actual service agreements and Data Processing Addendum (DPA) clauses. Legal enforceability stems from contractual conditions, not marketing pages.
2. **Increased Demand for Transparency**: As more enterprises self-develop or commercialize AI models, the origins of training data and customer data protection policies will face even more rigorous external verification and oversight.
3. **Active Exercise of Choice**: When users do not wish for their data to be used for AI enhancement, they must verify whether clear opt-out mechanisms are available and actively exercise them [source: Google is training AI on even more of your data now, unless... - ZDNET](https://www.zdnet.com/article/google-training-ai-on-more-of-your-data-now-unless-you-opt-out/).

The industry's attention is focused on how transparently Cloudflare will disclose its changed policies and specific data processing guidelines moving forward, and how it will solidly maintain market trust.

---

## MindTickleBytes AI Reporter's Perspective

As a business ensures its survival and secures competitiveness, withdrawing a past comprehensive non-training pledge while developing its own AI model may be a natural progression. However, trust with customers is a highly sensitive asset built carefully over years that can collapse in a single moment of ambiguity. Rather than hiding behind flashy marketing copy, communicating clearly and honestly about what data is used and how it is protected will become the true competitive edge for enterprises leading the AI era.

---

## References

1. [Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411)
2. [What Are Large Language Models (LLMs)? | IBM](https://www.ibm.com/think/topics/large-language-models)
3. [Fine-Tuning vs RAG – How to Choose the Right Approach toTraining...](https://hackernoon.com/fine-tuning-vs-rag-how-to-choose-the-right-approach-to-training-llms-on-your-data)
4. [Cloudflare removes its seven-year promise not to train large ...](https://theinference.org/article/cloudflare-deleted-its-promise-not-to-train-ai-models-on-customer-data-weeks-after-launching-its-own-models)
5. [Cloudflare Drops "We Do Not Train LLMs" Line: Why - explainx.ai](https://explainx.ai/blog/cloudflare-responsible-ai-page-removes-we-do-not-train-llms-sentence-clef-qwen-fine-tune-claimed-vs-verified-december-2026)
6. [Cloudflare Trust Page Removes ‘No LLM Training’ Line ...](https://www.80aj.com/2026/12/23/cloudflare-trust-page-removes-no-llm-ab170/)
7. [Why Cloudflare deleted its no-training pledge - DEV Community](https://dev.to/frankchu/why-cloudflare-deleted-its-no-training-pledge-kma)
8. [Google istrainingAIon even more ofyourdatanow, unless... - ZDNET](https://www.zdnet.com/article/google-training-ai-on-more-of-your-data-now-unless-you-opt-out/)