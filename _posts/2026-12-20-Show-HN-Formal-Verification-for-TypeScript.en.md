---
layout: post
title: "AI Proves Code Directly? The Era of 'Formal Verification' for TypeScript"
description: "Discover TLA-ts and the latest formal verification trends that mathematically and perfectly verify TypeScript code to dramatically reduce bugs."
summary: "Open-sourced by Aiden Bai, TLA-ts is an innovative tool that converts TypeScript code into TLA+ to perform model checking, uncovering deep bugs without a separate specification file."
tags: [TypeScript, FormalVerification, TLA-ts, AI, SoftwareTesting]
image: 2026-12-20-Show-HN-Formal-Verification-for-TypeScript.jpg
image_alt: "Digital illustration where mathematical symbols and TypeScript code glow harmoniously against a cosmos background"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "Moving beyond the tedium of writing test code, an era is opening where the code itself becomes a flawless specification. Attention is focused on how mathematical proof will change developers' daily lives, and the synergy when combined with AI agents holds the potential to completely transform the paradigm of software stability."
quiz:
  - question: "TLA-ts converts code from which language into TLA+ modules to perform model checking?"
    choices: ["Python", "TypeScript", "Rust"]
    answer: 1
    explanation: "TLA-ts performs formal verification by converting TypeScript and JavaScript code into TLA+."
  - question: "Who developed TLA-ts?"
    choices: ["Aiden Bai", "Linus Torvalds", "Guido van Rossum"]
    answer: 0
    explanation: "It was developed by Aiden Bai and released to the open-source community."
  - question: "What is mentioned as an expected effect through formal verification?"
    choices: ["10x compilation speedup", "Reducing the number of bugs in well-written code by a hundredfold", "Server cost reduction"]
    answer: 1
    explanation: "Formal verification is expected to reduce the number of bugs in already well-typed and tested code by a hundredfold."
lang: en
ref: 2026-12-20-Show-HN-Formal-Verification-for-TypeScript
audio: 2026-12-20-Show-HN-Formal-Verification-for-TypeScript.en.mp3
industry: creative
---

Imagine you are building a sturdy high-rise building. Instead of someone going inside and tapping on walls with a hammer to check if it's safe, what if you could rigorously prove from the start through strict mathematical formulas and physical laws that the structure will never collapse even in an earthquake or typhoon? An innovative change bearing a striking resemblance to this is taking place in the software world as well. In TypeScript—the core language used to build the websites and smartphone apps we use every day (a programming language that adds types to JavaScript to enhance program stability and predictability)—a new technology that thoroughly proves written code is mathematically error-free is receiving explosive attention from developers worldwide [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111).

## Why This Matters

Code written by software developers through sleepless nights goes through numerous testing processes before seeing the light of day. This involves checking whether things operate as expected when a user clicks a button, exchanges data, or changes screens. However, no matter how meticulously a test plan is established and code is reviewed, critical bugs frequently pop up from blind spots or unexpected corners that humans failed to consider.

Particularly in complex, large-scale systems where countless users connect simultaneously and exchange data in real time, it is nearly impossible for the human mind to comprehend and prepare for every possible scenario. This is why breathtaking situations occur where programs that seemed flawless right before deployment grind to a halt the moment they launch in production.

When **formal verification (a method of strictly proving whether a computer program satisfies specific conditions using mathematical logic)** technology is introduced here, the situation changes entirely. Industry experts expect that formal verification can dramatically reduce the number of latent bugs—even in code that is already well-written and tested—down to a hundredth of the original level [TypeScript verification | Formal Land](https://formal.land/docs/verification/typescript). In other words, before users discover and report bugs after service deployment, the computer acts as a mathematical shield, checking all possible scenarios in advance and warning, "There is a structural flaw here."

## Making It Easy: Code Becomes a Flawless Mathematical Certificate

To use an analogy, conventional testing methods are like "an experiment where a newly built car crashes into a wall at 60 km/h to see if the seatbelt holds up." In contrast, formal verification is akin to "solving flawless mathematical equations to fundamentally prove that this car will never break apart no matter what immense impact it receives in space."

However, for a long time, formal verification had a very high and rigid barrier to entry. Specifically, in order to mathematically verify computer code, developers had to separately write complex and difficult system specifications (separate documents defining system operation rules and state changes) [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111). Every time a single line of program code changed, the specification file had to be modified accordingly; this process was so cumbersome and demanding that applying it to fast-paced production projects was extremely difficult. Over time, the "drift" problem—where actual code and specifications diverge—also exhausted developers [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111).

To solve this long-standing challenge, genius open-source developer Aiden Bai introduced an amazing tool called **TLA-ts** to the world [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111). TLA-ts automatically reads the TypeScript code we normally write and converts it into TLA+ (Temporal Logic of Actions, a mathematical language that logically describes the state changes of a system over time), a renowned formal verification language in system validation [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111).

To put it simply, TLA-ts acts as an extremely smart chief translator that takes architectural blueprints written in our familiar everyday language (TypeScript) and instantly translates them into rigorous mathematical notes (TLA+) that computers can understand without a single error. Now, developers do not need to write complex mathematical specifications from scratch separately; they simply write code as they normally would.

Inside TLA-ts, several fascinating rules operate seamlessly:
- Variables declared with the `let` keyword in code become the **states** that the system can have [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111).
- Exported functions that change these states become the **actions** of the system [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111).
- Functions that evaluate the truth or falsity of a program become **invariants** that the system must always uphold no matter what [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111).

For example, if you designate a rule in code managing a web shopping mall's cart quantity stating that "inventory quantity can never fall below 0" as an invariant, TLA-ts simulates tens of thousands of possible action sequences—such as simultaneous user traffic spikes—inside the computer, tracks the exact path if a special situation arises where inventory becomes negative, and reports it to the developer [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111).

## Current Status: Catching Over 1,000 Hidden Bugs in the Open Source Ecosystem

In today's TypeScript development ecosystem, dazzling attempts are underway to popularize formal verification technology beyond research labs or specialized industries into general web development. TLA-ts, developed by Aiden Bai, 1:1 re-implemented TLC and TLAPM (TLA+ model checking and proof tools) in TypeScript, optimizing them to run up to twice as fast as traditional verification methods [TLA-ts](https://www.tla-ts.com/). Aiden Bai actually applied this tool to various open-source projects, achieving the brilliant feat of uncovering over 1,000 hidden bugs that were difficult for human eyes to detect [Aiden Bai on X](https://x.com/aidenybai/status/2133966772025901418).

That is not all. Creative and powerful approaches are actively being researched by researchers and developers worldwide, including FormalLand's `coq-of-ts` project which pursues extreme safety by translating TypeScript code into Rocq (formerly Coq), France's powerful proof assistant system [TypeScript verification | Formal Land](https://formal.land/docs/verification/typescript), and `theoremts` which utilizes the Z3 (automated theorem prover) engine to prove code perfection across all given input conditions [theoremts CDN by jsDelivr](https://www.jsdelivr.com/package/npm/theoremts).

Of course, this does not mean there are no challenges. Because TypeScript's type system was inherently designed with a much greater emphasis on development convenience and practicality rather than flawless pure mathematical rigor, it possesses somewhat loose aspects of its own [Formal verification in TypeScript: what you can prove in 2026](https://dbggr.dev/articles/formal-verification-typescript/). Furthermore, it is also true that these cutting-edge formal verification tools still remain in the technical preview stage or carry a high learning curve for ordinary developers to pick up immediately [Formal verification in TypeScript: what you can prove in 2026](https://dbggr.dev/articles/formal-verification-typescript/).

## What Lies Ahead?

Despite this, experts agree that future software development environments will evolve into an entirely new dimension through the close integration of AI agents and these formal verification tools.

Imagine this. In the near future, a developer will be able to deploy an AI agent into their project workspace and casually request, "Mathematically verify if my code is at risk of falling into a deadlock during concurrency processing." The AI will then skillfully utilize tools like TLA-ts in the background to deeply analyze the code mathematically and kindly report the exact cause of the problem and the bug reproduction path to the human—a dream workflow that will become everyday routine [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111).

"A world where code itself becomes the ultimate specification (Code == Spec)" [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111). Moving away from the tedious work where humans exhausted themselves creating and synchronizing numerous documents manually, a future where the clean code we write becomes unshakeable mathematical truth is striding right before our eyes.

---

## MindTickleBytes AI Reporter's Perspective
For a long time, formal verification was considered the exclusive domain of academic research labs or specialized fields requiring extreme safety, such as aviation, aerospace, and nuclear power, where failures directly lead to loss of life. However, as attempts to naturally integrate it with everyday programming languages we use daily—like TLA-ts—increase, a solid path is opening up to incorporate mathematical rigor into general web services and software development. We look forward to seeing how far the development ecosystem's bold challenges toward a bug-free world will reach and how much safer they will make our daily lives.

## References
1. [Show HN: Formal Verification for TypeScript](https://news.ycombinator.com/item?id=50954111)
2. [TypeScript verification | Formal Land](https://formal.land/docs/verification/typescript)
3. [theoremts CDN by jsDelivr](https://www.jsdelivr.com/package/npm/theoremts)
4. [Aiden Bai on X](https://x.com/aidenybai/status/2133966772025901418)
5. [TLA-ts](https://www.tla-ts.com/)
6. [Formal verification in TypeScript: what you can prove in 2026](https://dbggr.dev/articles/formal-verification-typescript/)