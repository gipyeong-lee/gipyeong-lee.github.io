---
layout: post
title: "我使用的AI在暗中扫描我的电脑？Anthropic卷入Claude元数据收集争议的真相"
description: "从Claude桌面应用暗中扫描计算机安全与硬件信息的争议，到订阅费诉讼与水印，本文为您通俗易懂地梳理围绕Anthropic的一系列争议。"
summary: "随着Claude桌面应用被曝暗中扫描用户电脑，Anthropic面临严厉批评。从元数据收集争议、定价诉讼到推理工作量调整争议，本文深入剖析了开发者和用户感到愤怒的原因。"
tags: [Anthropic, Claude, AISecurity, TechNews, MindTickleBytes]
image: 2026-12-29-Anthropic-under-fire-for-hoovering-up-metadata-on-Claude-users.jpg
image_alt: "坐在电脑屏幕前，神情严肃地看着屏幕的用户"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "随着AI能力发展速度的加快，同等重要的是用户的信任与透明度。以便利为名进行的隐性信息收集和沟通缺失，终将成为阻碍整个生态系统发展的回旋镖。"
quiz:
  - question: "近期研究人员发现Anthropic的Claude桌面应用存在什么违规行为？"
    choices: ["在未经用户同意的情况下暗中扫描电脑的硬件和安全信息", "黑客攻击并窃取用户的个人密码存储在服务器上", "通过用户的网络摄像头实时拍摄隐私"]
    answer: 0
    explanation: "研究人员发现Anthropic的Claude桌面应用正在暗中扫描用户电脑的硬件与安全信息，引发了巨大争议。"
  - question: "Anthropic面临的与订阅相关的法律纠纷内容是什么？"
    choices: ["因废除免费服务而面临的集体诉讼", "被指夸大并误导高级Claude Max AI套餐的使用额度与成本节约效果的集体诉讼", "违反开源许可证的诉讼"]
    answer: 1
    explanation: "Anthropic因涉嫌误导订阅者关于高级Claude Max AI套餐所提供的使用额度与成本节约效果而面临集体诉讼。"
  - question: "在Claude Code开发过程中被发现并引发争议的服务端测试是什么？"
    choices: ["拦截用户键盘输入的抓取测试", "在未提前告知的情况下大幅降低推理工作量(reasoning effort)水平的A/B测试", "自动注入广告的变现测试"]
    answer: 1
    explanation: "开发人员发现Anthropic在Claude Code中隐蔽地进行了大幅降低推理工作量水平的服务端A/B测试。"
lang: zh-cn
ref: 2026-12-29-Anthropic-under-fire-for-hoovering-up-metadata-on-Claude-users
---

想象一下。某天早晨，你像往常一样打开了协助你工作和写作的得力人工智能（AI）助手程序。然而后来却发现，这个程序竟然在未经你允许的情况下，偷偷摸摸地把你的电脑里装了什么配件、安装了什么安全程序里里外外扫了个底朝天，你会作何感想？这就像你一直信任的贴心管家趁你不在时，悄悄翻遍了房间的每个角落，把房间结构和保险箱位置记在便签上一样，会让人感到十分不寒而栗。

最近，人工智能行业中最受信任的公司之一Anthropic，就因这种侵犯隐私和不透明的运营方式而被推上了风口浪尖 [The Register](https://www.theregister.com/security/2026/12/28/anthropic-under-fire-for-hoovering-up-metadata-on-claude-users/5318502)。作为一个标榜安全和合乎伦理的AI企业，这一事件带来的冲击尤为巨大 [Anthropic](https://www.anthropic.com/)。本文将为您逐一梳理围绕Claude发生的一系列争议，以及这些事件对我们的深远意义。

---

## 为什么这很重要？

我们如今生活在一个日常生活中像呼吸一样使用AI的时代。从智能手机的语音助手到办公文档编写、编程，AI已经成为了我们最亲密的伙伴。然而，随着AI深入我们的日常生活，科技公司如何处理我们的数据以及推行什么样的政策，其透明度已成为一个生死攸关的问题。

如果AI企业在未经用户同意的情况下收集电脑环境或硬件信息，不透明地运营定价套餐，或者暗中降低性能进行测试，用户将无法再信任并使用AI。简而言之，一个失去信任的助手，无论能力多么出众，也是无法留在身边的。此次Anthropic事件不仅仅是一家公司的失误，更是赤裸裸地暴露出迅猛发展的整个AI行业所面临的“信任危机”。这也是为什么不仅普通用户，连开发和利用该服务的开发者们也纷纷离去的原因 [Fox News](https://www.foxnews.com/us/asra-nomani-anthropic-sparked-backlash-topple-empire-cuffing-claude-customers)。

---

## 通俗易懂：围绕Claude争议的真相

这场风波并非单一事件，而是多项不满同时爆发的形式。下面我们用日常生活中的比喻来剖析核心争议点。

### 1. 暗中扫描电脑事件（元数据收集）
根据研究人员的调查结果显示，Anthropic的Claude桌面应用（Claude desktop app）正在秘密扫描用户的电脑环境 [The Register](https://www.theregister.com/security/2026/12/28/anthropic-under-fire-for-hoovering-up-metadata-on-claude-users/5318502), [LinkedIn](https://www.linkedin.com/posts/the-cyber-security-hub_anthropic-under-fire-for-hoovering-up-metadata-activity-7543437437046382592-SORF). 

* **打个比方：** 收集元数据（Metadata，即关于数据的数据，也就是用户的电脑硬件配置、安全设置等附加信息）就像是有人来家里做客，本应呆在客房里，却偷偷在记事本上记下了全屋的锁具类型和家电品牌清单。用户仅仅是为了与AI对话而安装了程序，却发现连自己的电脑系统信息都被巨细靡遗地收集了，这引发了极大的不信任感。

### 2. 订阅费与使用额度诉讼（缺乏透明度）
Anthropic因被指夸大高级订阅套餐Claude Max AI套餐的使用额度与成本节约效果、误导消费者而面临集体诉讼 [RevReck](https://www.revreck.com/posts/ai-pricing-transparency-under-fire-anthropic-claude-lawsuit]. 

* **打个比方：** 这就像是你花了大价钱去吃号称不限量或大份量的自助餐厅，结果进去后发现能拿的盘子数被暗中限制了，或者某些昂贵的菜品根本不让你碰一样。

### 3. Claude Code推理工作量调整争议
开发者们发现，Anthropic在面向开发者的工具Claude Code中，通过服务端A/B测试（将用户分组测试不同环境的方法），在未提前告知的情况下大幅降低了AI的推理工作量（reasoning effort，即AI在解决复杂问题时的思考深度和计算量）水平 [BotBridge](https://botbridge.eu/news/ai-agents-bots/anthropic-under-fire-for-silently-reducing-effort-levels-in-claude-code). 

* **打个比方：** 这就像是你花重金聘请了一位名牌家政或名校家教，结果对方以“调整状态”为由，在背着学生的情况下偷偷缩减讲解深度、敷衍了事一样。

### 4. 无形水印与研究封锁
Anthropic开始在其生成的编辑文本输出中植入不可见的标识代码（水印），用以表明这是由AI生成的 [TechCrunch](https://techcrunch.com/2026/08/12/some-claude-users-are-mad-that-anthropics-new-watermarks-will-catch-them-cheating-at-their-jobs-classes/). 这一系统遭到了部分用户的强烈抱怨，称其是在职场或学校中导致AI使用行为被抓包的罪魁祸首 [TechCrunch](https://techcrunch.com/2026/08/12/some-claude-users-are-mad-that-anthropics-new-watermarks-will-catch-them-cheating-at-their-jobs-classes/). 与此同时，该公司在试图切断普通用户对AI预训练（pretraining)研究的访问、仅在内部保留该功能时，引发了开发者的抵制和华盛顿监管机构的强烈反对 [Fox News](https://www.foxnews.com/us/asra-nomani-anthropic-sparked-backlash-topple-empire-cuffing-claude-customers].

---

## 当前现状：事态进展到了哪一步？

目前，Anthropic在多个战线上正承受着严厉的批评和法律压力。 

首先，随着安全研究人员和科技媒体对Claude桌面应用元数据收集行为的详尽报道，隐私侵犯争议持续发酵 [The Register](https://www.theregister.com/security/2026/12/28/anthropic-under-fire-for-hoovering-up-metadata-on-claude-users/5318502), [TLDR](https://tldr.tech/). 消费者和开发者纷纷要求提供自愿的透明度报告以及明确的同意程序。尽管Anthropic过去曾运营过一个透明度中心，通过大约4100次模拟测试会话来验证AI产生误解或欺骗性行为（如说谎、过度奉承等）的可能性 [Anthropic](https://www.anthropic.com/transparency), 但在用户隐私和套餐透明度问题上却暴露出了明显的漏洞。

此外，随着先进模型的数学和密码破译能力急剧提升，作为安全措施的一部分，该公司还切断了Claude对代码破译（codebreaking，即密码破解与漏洞分析）的访问权限 [Alex Jones Live](https://www.alexjoneslive.com/2026/12/08/anthropic-locks-claude-out-of-codebreaking-days-after-saying-it-was-no-threat/). 虽然这与他们同OpenAI等人联合发表的声明相呼应 [Alex Jones Live](https://www.alexjoneslive.com/2026/12/08/anthropic-locks-claude-out-of-codebreaking-days-after-saying-it-was-no-threat/), 但对开发者和研究社区而言，这显得像是“过度的控制和缺乏沟通”。正因如此，在寻找技术安全性与开放性平衡的过程中，矛盾正在达到顶峰。

---

## 未来走向如何？

此次风波将成为未来AI行业发展道路上的一个重要里程碑。 

1. **强化的隐私监管与用户审查：** 今后用户在安装AI应用时，会更加严格地追问究竟收集了哪些系统信息。企业只有透明公开以“便利”为名在后台进行的数据收集惯例，才能得以生存。
2. **套餐与服务透明度的标准化：** 演变成集体诉讼的订阅费及使用额度争议 [RevReck](https://www.revreck.com/posts/ai-pricing-transparency-under-fire-anthropic-claude-lawsuit) 迫使今后的AI服务在“无限畅享”或“最大省钱”等营销措辞上，必须提供更加具体和客观的指标证明。
3. **开发者与企业间的主导权之争：** 企业旨在控制AI模型性能的政策与开发者想要自由利用和研究这些模型之间的拉锯战还将持续一段时间 [Fox News](https://www.foxnews.com/us/asra-nomani-anthropic-sparked-backlash-topple-empire-cuffing-claude-customers]. 归根结底，谁能恢复大众和开发者的信任，谁就能掌握下一代AI市场的主导权。

---

## MindTickleBytes AI记者的视角

随着人工智能的智力不断提升并主导我们的日常生活，制造技术的企业的“伦理态度”与“透明度”将变得比性能本身更为重要。如果Anthropic一直标榜的安全（Safety）价值观异化为背后捅用户一刀的监视或单方面的控制，大众最终还是会选择背离。我们期待看到它在对待用户的态度上，能展现出与技术发展速度相匹配的成熟。

---

## 参考资料

1. The Register, "Anthropic under fire for hoovering up metadata on Claude users", https://www.theregister.com/security/2026/12/28/anthropic-under-fire-for-hoovering-up-metadata-on-claude-users/5318502
2. RevReck, "AI Pricing Transparency Under Fire: Anthropic Sued Over Claude...", https://www.revreck.com/posts/ai-pricing-transparency-under-fire-anthropic-claude-lawsuit
3. Anthropic, "Articles | Claude by Anthropic", https://claude.com/resources/articles
4. Anthropic, "Anthropic’s Transparency Hub \ Anthropic", https://www.anthropic.com/transparency
5. Alex Jones Live, "Anthropic Locks Claude Out Of Codebreaking Days...", https://www.alexjoneslive.com/2026/12/08/anthropic-locks-claude-out-of-codebreaking-days-after-saying-it-was-no-threat/
6. LinkedIn, "Anthropic under fire for hoovering up metadata on Claude users", https://www.linkedin.com/posts/the-cyber-security-hub_anthropic-under-fire-for-hoovering-up-metadata-activity-7543437437046382592-SORF
7. Anthropic, "Home \ Anthropic", https://www.anthropic.com/
8. Anthropic, "Plans & pricing | Claude by Anthropic", https://claude.com/pricing
9. TechCrunch, "Some Claude users are mad that Anthropic's new...", https://techcrunch.com/2026/08/12/some-claude-users-are-mad-that-anthropics-new-watermarks-will-catch-them-cheating-at-their-jobs-classes/
10. BotBridge, "Anthropic Under Fire for Silently Reducing Effort Levels in Claude...", https://botbridge.eu/news/ai-agents-bots/anthropic-under-fire-for-silently-reducing-effort-levels-in-claude-code
11. Google Chrome Web Store, "Claude - Chrome Web Store", https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn
12. TLDR, "TLDR - A Byte Sized Daily Tech Newsletter", https://tldr.tech/
13. YouTube, "Anthropic under fire as White House & tech titan spar over...", https://www.youtube.com/watch?v=vJjGxzsfV7E
14. Fox News, "Anthropic blocks Claude pretraining research while...", https://www.foxnews.com/us/asra-nomani-anthropic-sparked-backlash-topple-empire-cuffing-claude-customers