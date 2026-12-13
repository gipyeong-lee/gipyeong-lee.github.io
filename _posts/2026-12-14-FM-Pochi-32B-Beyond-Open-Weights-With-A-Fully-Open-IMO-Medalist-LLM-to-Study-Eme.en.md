---
layout: post
title: "AI Won an International Mathematical Olympiad Silver Medal? But This Time, Even Its 'Inner Thoughts' Are Fully Revealed!"
description: "Discover the emergence and significance of 'FM-Pochi-32B,' the first fully open AI model to achieve medal-level performance at the International Mathematical Olympiad."
summary: "FM-Pochi-32B is a 32-billion parameter artificial intelligence model that has released not only model weights but also training data, code, and intermediate checkpoints, proving silver-medal-level mathematical reasoning capabilities at the International Mathematical Olympiad."
tags: [AI, Mathematical Reasoning, Open Source, FM-Pochi-32B, Artificial Intelligence]
image: 2026-12-14-FM-Pochi-32B-Beyond-Open-Weights-With-A-Fully-Open-IMO-Medalist-LLM-to-Study-Eme.jpg
image_alt: "An illustration visualizing the structure of an open-source artificial intelligence model glowing against a background of mathematical formulas"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Moving away from past AI models that only showed final results, an era of transparent research has opened, sharing the entire learning process and trajectory of thought. This will be a massive turning point in understanding how AI learns logic."
quiz:
  - question: "What is the base model that FM-Pochi-32B was built upon?"
    choices: ["Olmo-3.1-32B-Think", "DeepSeek-R1-32B", "Inkling 2 Mini"]
    answer: 0
    explanation: "FM-Pochi-32B was built based on the Olmo-3.1-32B-Think model [Source 1]."
  - question: "What is the main reason FM-Pochi-32B is called 'fully open'?"
    choices: ["Because it can be used for free without internet connection", "Because it released not only weights but also training data, code, and intermediate checkpoints", "Because anyone can modify the source code and sell it commercially"]
    answer: 1
    explanation: "Because it is the first language model to release training data, code, and intermediate checkpoints along with model weights [Source 1]."
  - question: "What score did FM-Pochi-32B record in the IMO 2025 evaluation?"
    choices: ["16 points (bronze medal level)", "21 points (exceeding bronze medal threshold)", "28 points (silver medal level)"]
    answer: 2
    explanation: "Verified by human experts, it scored 28 points at IMO 2025, achieving a result equivalent to a silver medal [Source 1]."
lang: en
ref: 2026-12-14-FM-Pochi-32B-Beyond-Open-Weights-With-A-Fully-Open-IMO-Medalist-LLM-to-Study-Eme
audio: 2026-12-14-FM-Pochi-32B-Beyond-Open-Weights-With-A-Fully-Open-IMO-Medalist-LLM-to-Study-Eme.en.mp3
industry: education
---

Imagine this: On the stage of the International Mathematical Olympiad (IMO), where the world's best high school math students gather to put their heads together, an artificial intelligence achieved a score equivalent to a silver medal. After looking at difficult problems and smoothly writing down the solution process, it earned a score that shocked even human experts. However, there is a special reason why this news stands out. Usually, companies building AI quietly reveal only the correct answers and final results while proudly declaring, "Look how smart our AI is," keeping the core secrets inside tightly concealed. 

However, the AI that appeared this time is completely different. This AI has thoroughly revealed to the world how it studied, what wrong-answer notes it went through, and even its entire internal thinking process. It is akin to a top-ranking student sharing not just reference books and problem sets, but every single scribble and stream of thought jotted down while studying. The name of the model that has opened a new horizon in this exciting world of artificial intelligence is **FM-Pochi-32B** [Source 1].

---

## Why Is This Important?

The smartphone assistants and chatbots we use every day look very smart on the surface, but in reality, they are close to 'black boxes' whose inner workings are difficult to inspect. This is because major tech companies only slightly reveal the model's 'weights' (the numerous internal values adjusted by the AI to get the right answer) or conceal them entirely, providing them only in the form of paid APIs. 

For researchers, this has been a major source of frustration. They could not clearly figure out, "Through what process does artificial intelligence master mathematical logic? What on earth is happening inside its head?" 

This is precisely where **FM-Pochi-32B** holds immense value. This model goes beyond merely boasting a smart report card; it has fully released model weights, training data, code, and even intermediate checkpoints (saved intermediate files of progress) during the training process [Source 1]. The AI academic and developer community has finally opened its first path to meticulously analyze the growth process of AI as if looking through a microscope.

---

## Easy to Understand: AI's 'Study Journal' and 'Discussion Group'

Then how on earth did this AI study to be able to solve difficult math problems? Let's look at it through easy and intuitive analogies.

### First Analogy: A Pianist Sharing 'Practice Videos'
To put it in perspective, if a famous pianist simply releases a flawless performance album without anything else, junior musicians cannot know how they moved their fingers or where they stumbled during practice. However, **FM-Pochi-32B** has released not only the performance album but also thousands of hours of practice room footage, notes written on sheet music, and even recordings of conversations with the teacher. Thanks to this, other researchers can for the first time take a detailed look into what led the AI to acquire mathematical intuition [Source 1].

### Second Analogy: A 'Study Group' Where Multiple Minds Meet
The way this model solves math problems is also fascinating. It does not just spit out an answer in a single thought. It goes through supervised fine-tuning (a process of refining AI in the right direction using data containing correct answers), multi-agent on-policy distillation (an advanced learning method where multiple AI agents cooperate to compress and transmit knowledge), and a complex **proof-search procedure** of creating, verifying, and refining candidate solutions [Source 1]. 

Simply put, it is a method where multiple AI friends participating in a study group gather, fiercely debate and verify by saying, "There's a trap in this solution process," or "No, if we approach it that way, the logic becomes cleaner," and ultimately find the most flawless correct answer.

---

## Current Status: Report Card on the Olympiad Stage

**FM-Pochi-32B** is a model with 32 billion (32B) parameters, born based on the existing high-performing model `Olmo-3.1-32B-Think` [Source 1]. 

To verify this model's capabilities, the researchers tested it with actual International Mathematical Olympiad (IMO) problems.
- **IMO 2026 Evaluation:** It scored **21 out of 42 points** in the full exam consisting of 6 problems [Source 1]. This far exceeds the bronze medal threshold of 16 points [Source 1]. In particular, it achieved a perfect score on problems 1, 4, and 5 [Source 1].
- **IMO 2025 Evaluation:** Verified directly by human experts, it achieved an astonishing score of **28 out of 42 points** [Source 1]. This is an incredible proficiency equivalent to an official competition **silver medal** [Source 1].

One might wonder here: "Could the AI have secretly cheated by looking up last year's math exam questions and answers floating around on the internet?" 
The research team completely blocked this issue. They **publicly released all evaluation weights and training completion results even before the IMO 2026 exam began** [Source 1]. They fairly proved their capability by establishing a verifiable cutoff so that no tricks could be used based on questions presented later [Source 1].

---

## What's Next?

The advent of this model holds meaning far beyond the news that "there is one more math-savvy AI." 

Until now, the development of artificial intelligence has taken place in secret behind the high walls of major corporations. However, when open research like **FM-Pochi-32B**, where both training data and intermediate processes are fully disclosed, becomes active, scientists and general developers will be able to directly research why AI makes mistakes and how to help it think more logically and safely.

Moving forward, we will transparently witness the process of AI evolving from a simple 'obedient parrot' into a true 'research partner' that proves logic on its own and explores mathematical and scientific principles.

---

## References

1. [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](https://arxiv.org/abs/2612.17241)
2. [LMC Feed - LLM & AI News (December 2026) | LM Market Cap](https://lmmarketcap.com/news)
3. [Artificial Intelligence](https://arxiv.org/list/cs.AI/recent)