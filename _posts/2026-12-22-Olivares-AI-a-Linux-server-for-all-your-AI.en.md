---
layout: post
title: "Even When You Close Your Laptop, Your AI Coding Assistant Stays Awake: How Olivares AI is Transforming the Development Environment"
description: "Everything about Olivares AI, which allows you to run AI coding tools securely and persistently on your personal Linux server"
summary: "Developed by a Spanish Linux sysadmin, Olivares AI is a personal server AI hub powered by a single Go binary that maintains AI sessions even when closing your laptop lid and securely protects your API keys."
tags: [AI, Linux, Server, DeveloperTools, Go]
image: 2026-12-22-Olivares-AI-a-Linux-server-for-all-your-AI.jpg
image_alt: "A digital illustration showing a personal Linux server screen and AI coding tool interface"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "A practical approach that consolidates developers' fragmented working environments into a single secure server."
quiz:
  - question: "What language is Olivares AI written in as a single binary program?"
    choices: ["Python", "Go", "Rust"]
    answer: 1
    explanation: "Olivares AI operates with a single Go binary and a built-in web console [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552)."
  - question: "What method does Olivares AI use to secure API keys?"
    choices: ["Store directly in environment variables", "Store encrypted on the server and exchange for temporary tokens via host proxy", "Backup to public cloud"]
    answer: 1
    explanation: "Provider API keys are stored encrypted on the server, each session is assigned a random placeholder token, and the host proxy exchanges them for the actual keys only upon actual requests [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552)."
  - question: "Which Linux feature is Olivares AI not using to isolate sessions?"
    choices: ["Namespaces", "Landlock folder boundaries", "Windows Registry"]
    answer: 2
    explanation: "Since it runs on a Linux server, it does not use the Windows Registry, but instead uses Linux namespaces and Landlock, etc. [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552)."
lang: en
ref: 2026-12-22-Olivares-AI-a-Linux-server-for-all-your-AI
audio: 2026-12-22-Olivares-AI-a-Linux-server-for-all-your-AI.en.mp3
industry: general
---

Imagine this: You turn on an AI coding tool on your laptop, give it a long task, and close your laptop lid to go out. When you return, your laptop entered sleep mode, causing your hard-working AI task to be completely wiped out or disconnected. To solve this frustrating situation that every developer has likely experienced at least once, Fran, a Spanish Linux sysadmin, rolled up his sleeves and created a new tool. That is **Olivares AI**, which we are discussing today [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552).

---

## Why Does This Matter?

The AI coding tools we use are usually scattered across individual laptops or cloud environments. API keys are hidden throughout `.env` (environment configuration files) inside computers, and sessions disconnecting the moment you close your laptop screen is an everyday occurrence. 

What if you could stably gather your AI tools on a home or personal server and access them from any browser to use them however you like? Olivares AI dives right into this point [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552). While simple package execution tools might be fast for short testing purposes by briefly connecting to a laptop, an entirely new option has opened up for those who want to set up their own server and run AI tasks continuously [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552).

---

## Understanding It Easily: What is Olivares AI?

Simply put, Olivares AI is **your own dedicated AI control tower set up inside your computer (Linux server)** [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552). 

As an analogy, if multiple remotes and batteries are scattered all over the house, they are hard to manage. Olivares AI is like an integrated hub that neatly organizes all these remotes onto a single sturdy central control room desk. Technically, it operates in the form of a **single Go binary (an executable file that computers can understand directly)** and a built-in web console, allowing access via a browser anywhere there is a Linux server [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552).

Another analogy is **a thoroughly isolated safety deposit box**. Instead of handing your real password (API key) directly to AI tools, Olivares AI securely stores the key encrypted inside the server. Then, it gives each session only a randomly created fake placeholder token (temporary ticket), and only when a request goes outward does the host proxy covertly swap it for the real key and transmit it. This fundamentally blocks the risk of your password leaking to malicious code or the outside [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552).

---

## Current Status: What Can It Do and How Does It Work?

Currently, Olivares AI supports the following powerful and practical features [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552):

1. **Integration of Official AI Tools and Local Models**: You can run official AI coding tools like Claude Code, Codex, Antigravity, OpenCode, Grok Build, Cursor CLI, and ACP Registry Agents, as well as local models like Ollama, vLLM, and llama.cpp, all on a single server [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552).
2. **Rigorous Security Isolation**: Sessions run within privileged-restricted Linux namespaces. Landlock folder boundaries and seccomp socket filters are applied here to strictly block access to host loopback, host addresses, and cloud metadata IPs [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552).
3. **Uninterrupted Persistence**: Sessions remain alive on the server even when the laptop lid is closed, providing actual host terminals, file browsers, inline diffs (code change comparisons), Git commits and PRs (pull requests), and an emergency stop function [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552).
4. **Secure Backups and Audit Logs**: Encrypted backups are performed daily, restoration tests are conducted weekly, and signed logs can be safely verified through verification commands [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552).

---

## What's Next?

As the boundaries between personal devices and cloud services become increasingly loose, the demand to build AI development environments centered around one's own Linux server will steadily grow. An environment where you are free from the physical constraints of a laptop and can open a browser anytime, anywhere to find your desired AI tools and models waiting for you—Olivares AI is leading the way individuals handle AI into a more organized and secure realm [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552).

---

## AI's Perspective

MindTickleBytes AI Reporter's Perspective: It is very impressive that instead of passing over the minor inconveniences developers experience (sessions disconnecting when closing the laptop lid, scattered API keys), it addressed them with a solid architecture from a Linux sysadmin's perspective. If you want to control your AI infrastructure with a single server you own instead of complex cloud subscriptions, this is a tool worth watching [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552).

---

## References

1. [Olivares AI, a Linux server for all your AI](https://news.ycombinator.com/item?id=50991552)