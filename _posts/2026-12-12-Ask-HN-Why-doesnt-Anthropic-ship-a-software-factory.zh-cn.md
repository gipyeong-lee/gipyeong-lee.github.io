---
layout: post
title: "为什么Anthropic不直接整体出售完整的‘软件工厂’？"
description: "带您轻松了解为什么Anthropic不以订阅形式向公众整体推出基于Claude Code的AI软件工厂系统，以及隐藏在其背后的自主工程学实质。"
summary: "探讨社区对Anthropic内部使用的AI软件工厂及基于Claude Code的自主开发系统的疑问，以及它对软件行业所带来的意义。"
tags: [Anthropic, ClaudeCode, SoftwareFactory, AI开发, 技术趋势]
image: 2026-12-12-Ask-HN-Why-doesnt-Anthropic-ship-a-software-factory.jpg
image_alt: "坐在电脑屏幕前，看着AI代理自动编写和审查代码的开发者的背影"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "软件工厂的本质并非单纯的代码自动生成，而是协调整个开发流程瓶颈的治理机制。这也是为什么组织整合比工具销售更为核心的原因。"
quiz:
  - question: "在Anthropic软件工厂的Harness（驱动装置）结构中，将实际生产环境中的数据错误反馈回去的循环是什么？"
    choices: ["内循环 (Inner loop)", "外循环 (Outer loop)", "记忆循环 (Memory loop)"]
    answer: 1
    explanation: "外循环负责检测实际生产数据的不一致和错误，并将其重新反馈给代理。"
  - question: "根据2026年当前Anthropic内部员工的评价，Claude编写的代码质量与人类编写的代码相比如何？"
    choices: ["明显逊色于人类", "完全超越了人类水平", "达到了大致相当的水平 (Parity)"]
    answer: 2
    explanation: "截至2026年，Anthropic的大多数员工认为，Claude编写的代码质量较过去（2025年底）有所提升，目前已达到与人类大致相当的水平。"
  - question: "Anthropic为了系统化处理PR（Pull Request）流程而推出测试版的服务的名称是什么？"
    choices: ["Ship", "Factory", "Ultracode"]
    answer: 0
    explanation: "Anthropic推出了名为‘Ship’的测试版服务，旨在系统化提升PR处理吞吐量。"
lang: zh-cn
ref: 2026-12-12-Ask-HN-Why-doesnt-Anthropic-ship-a-software-factory
---

想象一下，早晨来到公司打开电脑，随口说一句“帮我做一个新的支付功能”，人工智能（AI）便自主审查方案、编写代码、经过测试，完美地将功能构建到接近部署的状态。而人类只需要轻轻浏览一下成果并点击批准按钮即可。 

最近，以Hacker News为首的开发者社区围绕这种想象究竟离现实有多近展开了激烈的讨论。许多企业、初创公司以及独立开发者已经以各自的方式构建了属于自己的“Ticket-to-code（工单转代码）”系统或软件工厂 [[Ask HN: Why doesn't Anthropic ship a software factory?](https://news.ycombinator.com/item?id=50859956)]. 此时自然会产生一个疑问：**“为什么已经通过Claude Code接触到庞大企业数据的Anthropic，不把完整的‘软件工厂’订阅产品整体推向市场呢？”** [[Ask HN: Why doesn't Anthropic ship a software factory?](https://news.ycombinator.com/item?id=50859956)]

在本文中，我们将逐步探讨Anthropic构建的内部软件工厂的真面目、他们为什么不盲目将其推向开放市场，以及当今的软件开发方式正在发生怎样的变化。

---

## 为什么这很重要？

软件开发的格局正在被从根本上撼动。过去，将创意实现为代码需要大量工程师的打字速度和漫长的时间。然而今天，随着AI取代了大部分编码工作，开发现场真正的瓶颈不再是“敲代码的速度”，而是**“处理Pull Request（代码变更审查请求）的吞吐量（Throughput）”** [Claude Ship: Anthropic's Lightweight Software Factory](https://www.vibecoding.cz/en/claude-ship-anthropics-lightweight-software-factory/). 

有一种观点认为，如果AI模型带来的生产效率提升效果如此显著，那么与其简单地将其作为外部订阅产品出售，不如利用这30%的压倒性优势直接与现有的软件公司竞争，以1%的成本打造出高盈利的软件，这在商业上才是门更赚的买卖 [[Ask HN: Why doesn't Anthropic ship a software factory? | alt.hn](https://alt-hn.vercel.app/item/50859956)]. 

尽管如此，Anthropic仍在推出诸如**Factory**的产品，以帮助企业在受监管的自主工程（Governed autonomous engineering）方式下持续构建和运维生产软件 [[Factory | Claude by Anthropic](https://claude.com/marketplace/agents-products/factory)], 并以测试版推出了系统化处理PR的**Ship**服务，展现出渐进的步伐 [Claude Ship: Anthropic's Lightweight Software Factory](https://www.vibecoding.cz/en/claude-ship-anthropics-lightweight-software-factory/). 我们需要深入探究这些技术是如何改变像我们这样的普通用户或企业的日常生活的。

---

## 轻松理解：Anthropic的AI软件工厂是如何运作的？

Anthropic在内部使用的软件工厂并不是在简单的聊天窗口中输入指令那种水平。它是一个精致的Harness（驱动/封装）系统，专为处理那些对于AI模型来说单次输入（Pass）无法解决的庞大且棘手的编码问题而设计 [[How Anthropic Built an AI Software Factory With Claude Code](https://www.mindstudio.ai/blog/anthropic-ai-software-factory-claude-code)]. 

简单来说，该系统是由三个核心环节紧密扣合运转的巨大自动化循环线 [[How Anthropic Built an AI Software Factory With Claude Code](https://www.mindstudio.ai/blog/anthropic-ai-software-factory-claude-code)].

1. **内循环 (Inner Loop)**：代理自主制定工作计划、构建代码并独立执行测试的内部工作工序 [[How Anthropic Built an AI Software Factory With Claude Code](https://www.mindstudio.ai/blog/anthropic-ai-software-factory-claude-code)].
2. **外循环 (Outer Loop)**：检测实际生产（运维）环境中收集到的真实数据与意料之外的错误（Mismatch），并将其重新注入到代理的学习与修改反馈中的外部循环线 [[How Anthropic Built an AI Software Factory With Claude Code](https://www.mindstudio.ai/blog/anthropic-ai-software-factory-claude-code)].
3. **记忆循环 (Memory Loop)**：不断更新整个系统的知识与规则，协助工厂不断进化的记忆装置 [[How Anthropic Built an AI Software Factory With Claude Code](https://www.mindstudio.ai/blog/anthropic-ai-software-factory-claude-code)].

**这个比喻非常贴切。** 试想一下大规模生产汽车的智能工厂。机械臂并不仅仅是安装车门和拧紧螺丝。工厂生产出来的汽车在实际道路上行驶时收集到的事故数据、故障数据和行驶噪音信息会实时传输到工厂的中央服务器。服务器根据这些反馈，自主矫正下一条生产线上组装机械臂的动作。Anthropic的软件工厂与之类似，它不是编写完代码就结束了，而是靠实际运营环境的反馈不断生长的活体系统。

此外，Claude Code还支持名为Ultracode的特殊设置。当用户将努力程度（Effort menu）设置为xhigh时，Claude会自行判断情势并决定何时启动动态工作流（Dynamic workflows） [[Introducing dynamic workflows | Claude byAnthropic](https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code)].

---

## 当前现状：Anthropic内部的开发风貌如何？

那么，在Anthropic内部，这个软件工厂究竟是如何运作的呢？令人惊叹的是，技术的发展速度首先考验了内部基础设施的极限。随着Anthropic内部的代码合并（Merges）次数在一天之内暴增10倍以上，原有的源码管理系统开始成为巨大的开发瓶颈 [[Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control)]. 为了解决这个问题，Anthropic在短短5个月内进行了大规模迁移，换用了内部自主研发的版本控制系统 [[Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control)].

对AI编写代码质量的看法也发生了彻底的改变。直到2025年底，Anthropic内部员工中仍有不少人认为Claude编写的代码在质量上逊色于人类编写的代码。然而到了2026年的今天，主流观点认为它已经达到了与人类编写的代码大致**相当的水平（Parity）** [When AI builds itself \Anthropic](https://www.anthropic.com/institute/recursive-self-improvement). 

事实上，Anthropic正将传统的编码面试替换为基于代理的任务，并且出现了产品经理（PM）直接利用AI工具实现新功能并将其部署到生产环境的案例 [How Anthropic builds software in 2026 with Katelyn Lesse](https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in). 令人惊讶的是，即便在如此剧烈的变革中，根据IPO文件显示，最近12个月的自愿离职率（Regrettable attrition）也仅为1%，展现出独特而强大的内部凝聚力 [Revealed:Anthropic's "Weird" Billionaire Boss Once Had... | Zero...](https://www.zerohedge.com/ai/revealed-anthropics-weird-billionaire-boss-once-had-plan-pacify-masses-ai-puts-out-work).

根据NN/G（尼尔森诺曼集团，Nielsen Norman Group）的分析，在这种AI原生的软件开发生命周期中，传统UX（用户体验）的作用与过去截然不同。UX不再仅仅是装饰界面的视觉元素，而是被重新定义为一项中枢作用：发现AI能够理解的上下文、构思应该构建什么，并在发布前后评估其成效 [The Role of UX in Agentic Software Factories - NN/G](https://www.nngroup.com/articles/ux-agentic-software-factories/).

**再举一个比喻吧？** 如果说过去的软件开发就像是一群熟练的厨师聚在一起，从头到尾切菜、调火、完成料理的高级餐厅，那么现在它就像是一个由AI这一尖端烹饪机器人瞬间完成数十道工序的中央厨房。人类开发人员和策划人员不再亲自握着菜刀，而是转变为品尝机器人制作出的成果味道、并设计整个菜单方向的“总厨（Executive Chef）”角色。

---

## 未来会怎样？

人们感到疑惑，为什么Anthropic不把完整的软件工厂直接整体商品化，这是理所当然的 [[Ask HN: Why doesn't Anthropic ship a software factory?](https://news.ycombinator.com/item?id=50859956)]. 但Anthropic正通过Factory或Ship等服务采取搭桥铺路的方式，使企业能够在具备治理机制（Governance）的状态下引入自主工程 [Factory | Claude by Anthropic](https://claude.com/marketplace/agents-products/factory) [Claude Ship: Anthropic's Lightweight Software Factory](https://www.vibecoding.cz/en/claude-ship-anthropics-lightweight-software-factory/). 

在不久的将来，个体开发者将不再仅仅是编写代码的人，而是完全确立为监督和协调数十个AI代理工厂的“软件总监（Software Director）”。在一个技术编写代码的时代，我们正迎来一个需要更加专注于“我们要构建什么、为谁构建”这一根本问题的时代。

---

## 参考资料

1. [Ask HN: Why doesn't Anthropic ship a software factory?](https://news.ycombinator.com/item?id=50859956)
2. [Ask HN: Why doesn't Anthropic ship a software factory? | alt.hn](https://alt-hn.vercel.app/item/50859956)
3. [How Anthropic Built an AI Software Factory With Claude Code](https://www.mindstudio.ai/blog/anthropic-ai-software-factory-claude-code)
4. [The Role of UX in Agentic Software Factories - NN/G](https://www.nngroup.com/articles/ux-agentic-software-factories/)
5. [Factory | Claude by Anthropic](https://claude.com/marketplace/agents-products/factory)
6. [How Anthropic builds software in 2026 with Katelyn Lesse](https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in)
7. [Claude Ship: Anthropic's Lightweight Software Factory](https://www.vibecoding.cz/en/claude-ship-anthropics-lightweight-software-factory/)
8. [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control)
9. [When AI builds itself \Anthropic](https://www.anthropic.com/institute/recursive-self-improvement)
10. [Introducing dynamic workflows | Claude byAnthropic](https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code)
11. [Revealed:Anthropic's "Weird" Billionaire Boss Once Had... | Zero...](https://www.zerohedge.com/ai/revealed-anthropics-weird-billionaire-boss-once-had-plan-pacify-masses-ai-puts-out-work)