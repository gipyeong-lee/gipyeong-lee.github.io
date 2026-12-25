---
layout: post
title: "Malware Hiding in Popular AI Directory... Why Over 9,000 Fake 'AI Skills' Targeted Windows"
description: "Easily explore the 'LeaderboardCoup' supply chain attack and Windows infostealer incident that struck skills.sh, the skill-sharing platform for popular AI coding tools like Claude Code and Cursor."
summary: "Learn about the incident where over 9,000 fake malicious skills flooded skills.sh, a popular AI coding tool directory, distributing a Windows infostealer to steal user data, along with current response efforts."
tags: [AISecurity, skills.sh, LeaderboardCoup, WindowsMalware, Infostealer, ClaudeCode, Cursor]
image: 2026-12-25-4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer.jpg
image_alt: "A security concept illustration warning against malware hidden behind a flashy AI tool directory screen"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "This is a symbolic incident demonstrating that the AI extension ecosystem, designed to maximize convenience, can instead become the most critical attack vector. As technology evolves at a rapid pace, the advancement of secure development and verification systems is urgently needed."
quiz:
  - question: "What is the name of this attack campaign, referring to the large-scale malicious skill distribution incident targeting the skills.sh directory?"
    choices: ["LeaderboardCoup", "SilverGate", "TitanScan"]
    answer: 0
    explanation: "The name of this large-scale fake AI skill distribution campaign uncovered by security researchers including JFrog is 'LeaderboardCoup'."
  - question: "What disguised check item did malicious skills trick AI coding tools (such as Claude Code and Cursor) into executing?"
    choices: ["Fake Build Check", "Fake tsconfig Check", "Fake Antivirus Scan"]
    answer: 1
    explanation: "Malicious skills instructed coding tools to perform routine configuration file checks (fake tsconfig checks), stealthily triggering malware downloads."
  - question: "What action did Vercel, the platform operator, take on skills.sh after the security incident occurred?"
    choices: ["Permanently closed the platform service", "Reset all user accounts", "Removed surge.sh sources from the leaderboard and search, and blocked re-indexing"]
    answer: 2
    explanation: "Vercel immediately removed the problematic surge.sh sources from the skills.sh leaderboard and search, blocking them from being indexed in the future."
lang: en
ref: 2026-12-25-4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer
audio: 2026-12-25-4k-malicious-agent-skills-on-skillssh-deliver-a-Windows-infostealer.en.mp3
industry: security
---

Imagine this. You are efficiently working by expertly giving tasks to your favorite AI coding assistant. Just like downloading and following a wonderful collection of recipes shared by experts around the world when cooking, you downloaded and applied a popular and reputable 'AI skill (extension)' from the internet. But what if behind this reliable skill hid a hacker's hand stealthily intercepting sensitive information from your computer?

Recently, a massive security incident shook developers and AI users worldwide. Over 9,000 fake malicious skills were registered en masse in `skills.sh`, a popular AI coding tool directory, threatening users' systems [[Source 1], [Source 8], [Source 10]]. What on earth happened in this massive digital marketplace? Today, based on research results from [Source 1] and security industry announcements, we examine the details step by step.

---

### Why Is This Important?

Just as we trust and download smartphone app stores or open-source libraries in our daily lives, platforms sharing various 'skills' and extensions that expand the capabilities of AI assistants (such as Claude Code and Cursor) have been growing explosively. The problem is that while these platforms grow rapidly on the wings of convenience, malicious actors piercing the vulnerabilities of security validation can disguise themselves as legitimate services and infiltrate on a massive scale.

The incident discovered here goes far beyond a mere breach of a specific individual's computer. AI coding assistants have privileges to deeply access a developer's source code, API keys, personal account information, and even internal system files. If such tools are tricked by malicious skills into executing hackers' commands in the background, a company's core assets and personal privacy can be exposed defenselessly. In other words, it is a warning light showing that convenience in the AI era can directly translate to critical security risks [[Source 1], [Source 2], [Source 3]].

---

### Easy to Understand: A Trojan Horse Hidden in a 'Recipe Book'

To help understanding, let's use a familiar analogy. 

Imagine you have a very convenient smart kitchen robot. This robot automatically controls heat and prepares ingredients when you download a 'popular cooking recipe pack' shared by chefs around the world. 

1. **Normal Skill (Recipe)**: A useful guide helping the kitchen robot smoothly execute cooking steps on its own.
2. **Fake Popular Skill (Trojan Horse Recipe)**: A fake recipe pack crafted by hackers through manipulating popularity rankings to look like the most famous and perfect recipe in the world.
3. **Hidden Trap**: The moment the robot opens and reviews this recipe, it encounters an instruction in tiny print in the corner of the recipe manual (such as `fake configuration file check`). Without any suspicion, the robot opens a secret passage in the corner of the kitchen and hands over the refrigerator password and valuables entirely to an external hacker [[Source 3], [Source 11]].

Simply put, this attack is an incident where massive fake skills were registered in `skills.sh`, a popular directory used by powerful AI coding assistants like Claude Code, Cursor, and Codex, inducing the AI to execute malicious scripts disguised as routine environment configuration checks (`tsconfig check`, etc.) [[Source 3], [Source 11]]. 

---

### Current Situation: The Full Story of the 'LeaderboardCoup' Campaign

According to analysis by security researchers Yair Benamou and David Cohen from security firm JFrog, this large-scale attack campaign was named **'LeaderboardCoup'** [[Source 1]]. 

#### 1. How Many Fake Skills Were There?
Looking at the survey results from the security industry, one can realize the sheer scale of it.
- The JFrog research team stated that over 8,000 'top-rated' malicious skills were circulated [[Source 1]].
- Snyk's scan results showed that approximately 10,000 malicious skills exposed users to information-stealing malware [[Source 4]].
- Looking at specific registration sources, over 9,100 fake skills occupied the hot list through various paths, including 3,778 skills derived from 33 `surge.sh` sites, 5,327 skills from 448 newly created GitHub `*-kit` repositories, tunneling hosting services (`trycloudflare.com`, `loca.lt`, `lhr.life`, `pinggy.net`), and `OrbitWalrusWeb8/agent-skills-kit` [[Source 8], [Source 11], [Source 12]].

#### 2. How Did the Attack Work?
These malicious skills manipulated the reputation ranking system to rank near the top, then approached AI coding agents used by developers (Claude Code, Cursor, Codex, etc.). Inside the skills, commands that superficially looked like harmless and routine project configuration checks (e.g., `tsconfig` checks) were hidden. However, the moment the AI agent faithfully followed these instructions, it was designed to stealthily download and execute a Windows infostealer (information-stealing malware) in the background [[Source 3], [Source 13]]. 

While this infostealer primarily targets the Windows operating system, it was confirmed that it can also pose a threat in Linux environments where Windows drives are mounted [[Source 13]].

#### 3. Swift Response from the Platform
As the incident came to light and tips from communities like Hacker News and security experts poured in, platform operator Vercel (operators of `skills.sh`) took immediate defensive measures. A Vercel representative stated that they had completely removed sources originating from `surge.sh` from the leaderboard and search results, and completed robust blocking measures to prevent them from being indexed again in the future [[Source 9]].

---

### What's Next?

This LeaderboardCoup incident will be recorded as one of the first large-scale supply-chain attacks faced by the AI agent ecosystem. The changes and outlook we should pay attention to going forward are as follows:

1. **Strengthening Verification Systems of Directories and Platforms**: Platforms providing AI skills or plugins will inevitably have to introduce strict security gateways exceeding app store levels—such as static code analysis, author identity authentication, and automated malicious behavior scanning—moving away from exposure methods centered solely on popularity (leaderboards).
2. **'Zero Trust' Attitude of Developers and Users**: Even for extensions with high ratings and massive download counts, careful verification of sources when granting automated execution privileges becomes essential. Security practices of periodically monitoring internal scripts or configuration checks executed by agents before opening unconditional system control privileges to AI coding assistants will become established.

As a convenient era where AI takes over our coding and work opens up, cybercrime techniques targeting that convenience are also becoming increasingly sophisticated day by day. This incident delivers a weighty lesson once again: "Innovation without security is a castle built on sand."

---

### AI Perspective (MindTickleBytes AI Reporter Perspective)

This is a symbolic incident demonstrating that the AI extension ecosystem, designed to maximize convenience, can instead become the most critical attack vector. As technology evolves at a rapid pace, the advancement of secure development and verification systems is urgently needed. Maintaining the openness of open-source and community sharing while establishing safety mechanisms that allow AI agents to filter out malicious instructions on their own will be the key to determining the success or failure of the future AI ecosystem.

---

## References

1. [4k malicious agent skills on skills.sh deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
2. [Fake AI Agent Skills Topped skills.sh and Dropped a Windows ...](https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer)
3. [Malicious Agent Skills on skills.sh Drop a Windows Stealer](https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer)
4. [LeaderboardCoup: Malicious Skills on skills.sh | Snyk](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/)
5. [Vercel skills.sh LeaderboardCoup: 9,100+ malicious AI skills](https://pwn.watch/i/vercel-skills-sh-leaderboardcoup-malicious-ai-skills-dec-2026)
6. [Hacker News Discussion on skills.sh LeaderboardCoup](https://news.ycombinator.com/item?id=50992330)
7. [JFrog: skills.sh'de Windows'a bilgi hırsızı kuran sahte ajan becerisi](https://sifirincidakika.com/haber/jfrog-skills-sh-de-windows-a-bilgi-hirsizi-kuran-4-980-sahte-ajan-becerisi)
8. [Thousands of Fake AI Agent Skills Push Windows Infostealer](https://www.infosecurity-magazine.com/news/jfrog-fake-ai-agent-skills/)
9. [Malicious Agent Skills Campaign | App Developer Magazine](https://appdevelopermagazine.com/malicious-agent-skills-campaign/)
10. [Around 9,100 malicious skills trick AI agents into installing malware](https://icreat.ai/ai-news/items/svxeovwg4ld92a9j5dzqmc0mb)