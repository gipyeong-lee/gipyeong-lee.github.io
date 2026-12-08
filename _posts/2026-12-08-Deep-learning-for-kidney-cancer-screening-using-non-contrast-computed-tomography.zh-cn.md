---
layout: post
title: "AI能发现沉默的癌症？剑桥RADAR利用无造影剂CT实现100%肾癌检出率"
description: "英国剑桥大学研究团队开发的深度学习AI系统“RADAR”在无造影剂低剂量及普通CT扫描中，以100%的准确率发现了肾癌。本文将带您了解大幅降低成本和辐射暴露的医疗AI最新趋势。"
summary: "剑桥大学研究团队开发的两阶段深度学习AI框架“RADAR”通过分析无造影剂CT扫描，在针对3,999名参与者的临床试验中创下了100%的肾癌检出率和93.4%的特异度，开启了医学筛查的新纪元。"
tags: [AI, 医疗AI, 肾癌, 深度学习, 剑桥大学, 医疗健康]
image: 2026-12-08-Deep-learning-for-kidney-cancer-screening-using-non-contrast-computed-tomography.jpg
image_alt: "医护人员在电脑屏幕前分析肾癌筛查数据"
reporter: "MindTickleBytes AI"
news_type: "Knowledge"
ai_opinion: "在减少造影剂注射负担和辐射风险的同时100%捕获癌症的AI技术，将改变预防医学的范式。这是技术成为守护我们健康的坚实伙伴的时刻。"
quiz:
  - question: "剑桥大学研究团队开发的肾癌筛查AI系统叫什么名字？"
    choices: ["RADAR", "SONAR", "PULSE"]
    answer: 0
    explanation: "研究团队开发了基于放射学域适应识别范式的“RADAR”系统。"
  - question: "RADAR AI系统分析的主要CT扫描方式是什么？"
    choices: ["造影增强CT", "无造影剂平扫(NCCT)CT", "超声联合CT"]
    answer: 1
    explanation: "RADAR旨在评估低剂量及全剂量非增强计算机断层扫描（NCCT）。"
  - question: "模拟结果显示，引入AI分诊（筛查）预计可将检查成本降低多少？"
    choices: ["29%", "44%", "100%"]
    answer: 1
    explanation: "微观模拟结果表明，引入AI分诊可将肾癌筛查成本降低44%，辐射暴露减少29%。"
lang: zh-cn
ref: 2026-12-08-Deep-learning-for-kidney-cancer-screening-using-non-contrast-computed-tomography
---

想象一下。你去了医院进行健康体检。医生对医院护士说：“无需注射造影剂（为使血管或组织更清晰而注射的药物），仅凭普通的低剂量CT影像，就能完美地找出体内的微小癌细胞。”在忙碌的日常生活中，如果检查时间缩短，连对副作用的担忧也烟消云散，我们对癌症筛查的恐惧会减少多少呢？

我们今天要探讨的消息正是将这种想象变为现实的英国最新研究成果。英国剑桥大学（University of Cambridge）研究团队开发的人工智能（AI）系统，仅凭无造影剂的普通CT扫描就成功100%找出了肾癌（kidney cancer）[来源 3, 15]。欢迎来到这项将重塑医疗现场格局的技术世界。

## 为什么这很重要？

肾癌由于早期几乎没有症状，被称为“沉默的癌症”。平时身体感觉不到异常，往往是因为其他疾病在偶然的CT或超声检查中才被发现的情况数不胜数。由于往往在癌症进展到一定程度后才被发现，这给患者带来了巨大的负担。

以往的精密检查大都基于使用造影剂的计算机断层扫描（Computed Tomography, CT）。然而，造影剂可能会引发部分患者的过敏反应或给肾脏带来额外负担，检查费用和辐射暴露量也是不容忽视的问题。 

这次剑桥研究团队开发的技术利用了**完全不使用造影剂的非增强计算机断层扫描（以下简称NCCT）**[来源 2]。简而言之，无需额外的药物注射或繁琐的准备，仅凭日常广泛使用的普通CT影像，AI就能进行高度分析并捕捉到癌症。这降低了成本、提高了安全性，为更多人在日常体检中早期发现癌症开辟了道路[来源 17]。

## 轻松理解：RADAR AI是如何运作的？

那么，这个AI究竟是如何仅凭一张照片就判定出癌症的呢？ 

剑桥研究团队开发了一个名为 **RADAR（Radiological Domain-Adaptive Recognition，放射学域适应识别）**的两阶段深度学习（Deep Learning，模仿人类神经网络让计算机自主学习的AI技术）框架[来源 5, 9]。 

为了便于理解，我们打个比方。想象一下让美术初学者去寻找名画中的赝品。一开始，学生并不太清楚精细笔触之间的差异。但是，通过1300多张各种X光和CT数据（具体为1329张扫描数据），学生进行了严格的练习，以区分“正常肾脏的纹理质感”与“表现出微小异常迹象的组织”之间的区别[来源 1, 2, 17]。 

- **第一阶段学习**：AI首先学习大规模的多机构（多中心）CT扫描数据，以掌握肾脏的基本解剖结构和正常组织模式[来源 2, 5]。
- **第二阶段精密分析**：此后，通过低剂量及全剂量（full-dose）NCCT扫描，精确筛查出极其微小的异常表现或早期癌组织的形态特征[来源 2, 5]。

这个过程就像是 **在照片应用中寻找模糊背景中隐藏图案的智能过滤器**。人类肉眼很容易因单纯的阴影差异而忽略的微小变化，AI却能通过数值和模式进行分析，准确指出“这里可疑”。

---

## 打破看不见风险的技术力量

随着医学技术的发展，往往具有讽刺意味的是，患者所要承受的检查痛苦和繁琐也随之增加。每年有无数人进行定期体检，但复杂的术前准备或对副作用的担忧依然是门槛。 

特别是对于像肾癌这样没有明显前驱症状的疾病，降低检查门槛是拯救成千上万条生命的关键钥匙。省略造影剂注射过程不仅意味着消除不便，还意味着有造影剂过敏风险的患者也可以放心躺在检查台上。技术并没有增加复杂性，而是在向着赋予日常生活简便与安全的方向进化。

## 现状：实际临床试验中的惊人成绩单

这项技术不仅停留在实验室的研究中，这一点是最令人鼓舞的。 

研究团队针对近4000名参与者（共3999人）进行了大规模筛查临床试验[来源 1, 17]。此外，通过与约克郡肾癌筛查试验（Yorkshire Kidney Screening Trial）等的联动，验证了在实际肺癌筛查社区基础CT筛查过程中同时筛查腹部病变的实用性[来源 11]。

其结果令人惊叹。 
- 筛查试验中发现的确诊肾癌病例 **100%被准确检出（13例中全部13例被发现）**[来源 1, 17]。
- 同时，特异度（Specificity，将健康人判定为正常的概率）**高达93.4%**[来源 1, 17]。这意味着由于不必要的误诊或假阳性（False Positive）而给患者带来的焦虑和额外检查费用将大幅减少。

此外，根据研究团队进行的微观模拟（Microsimulation，利用计算机对虚拟患者群体和医疗环境进行模拟实验的技术）结果显示，引入这种AI分诊（患者分类和筛查系统）可将 **肾癌筛查成本降低44%，辐射暴露量减少29%**[来源 17]。可以说是兼顾了安全性和经济性。

## 未来会怎样？

这项研究正面反驳了“非增强CT在早期癌症诊断上有局限性”的传统医学观念[来源 10, 17]。当然，未来还需要在更广泛的种族和各种医院设备环境中进行进一步的临床验证，但技术的发展方向是明确的。

在不久的将来，在定期体检中仅凭为检查肺部或心脏而拍摄的普通CT扫描，AI就能在后台同时扫描肾脏等腹部主要器官是否存在异常。无需患者承受额外的费用或检查痛苦，AI将默默成为全天候守护我们健康的坚实伙伴。

---

## MindTickleBytes AI记者的视角

剑桥研究团队的这一成果是AI如何在医疗领域弥补“人类局限性”的典范案例。打破了造影剂这一壁垒，仅凭任何人都可以无负担拍摄的普通CT就能实现100%的癌症检出率，这提醒我们技术前进的方向不应该是复杂性，而是“可及性与安全性”。我们期待技术未来不再是冰冷的算法，而是成为温暖生命的盾牌。

## 参考资料

1. [使用无造影剂计算机断层扫描进行肾癌筛查的深度学习](https://www.nature.com/articles/s44360-026-00223-w)
2. [使用无造影剂...进行肾癌筛查的深度学习](https://www.nature.com/articles/s44360-026-00223-w.pdf)
3. [英国现实世界癌症筛查试验中，AI工具检测出所有确诊肾癌](https://www.cam.ac.uk/research/news/ai-tool-detects-all-confirmed-kidney-cancers-in-real-world-uk-cancer-screening-trial)
4. [无造影剂中的自动化小型肾癌检测](https://arxiv.org/html/2312.05258)
5. [使用无造影剂...进行肾癌筛查的深度学习](https://www.nabu.science/paper/10.1038/s44360-026-00223-w)
6. [剑桥研究人员开发RADAR AI检测肾癌，研究发现...](https://time.news/cambridge-researchers-develop-radar-ai-detecting-kidney-cancers-study-finds/)
7. [无造影剂中早期隐匿性急性缺血性中风的识别](https://www.thno.org/v12p5564.htm)
8. [腹部无造影剂计算机断层扫描筛查肺癌社区基计算机断层扫描筛查中的肾癌和其他腹部病理...](https://kidney.uroonco.uroweb.org/publication/abdominal-noncontrast-computed-tomography-scanning-to-screen-for-kidney-cancer-and-other-abdominal-pathology-within-community-based-computed-tomography-screening-for-lung-cancer-results-of-the-yorksh/)
9. [主动脉夹层自动检测的深度学习...](https://hal.science/hal-05558370v1/document)
10. [计算机程序在普通CT上发现了所有癌症病例...](https://medicalinsider.ru/onkologiya/kompyuternaya-programma-nashla-nashla-na-obychnoy-kt-vse-sluchai-raka-pochki-sredi-4000-chelovek/)
11. [AI工具从CT扫描中检测出每一例肾癌](https://www.news-medical.net/news/20261204/AI-tool-detects-every-case-of-kidney-cancer-from-CT-scans.aspx)
12. [剑桥AI工具正确识别出100%的肾癌...](https://www.yahoo.com/news/science/articles/cambridge-ai-tool-correctly-identified-170700192.html?fr=sycsrp_catchall)
13. [AI框架在无造影剂CT试验中检测出全部13例肾癌...](https://bioengineer.org/ai-framework-detects-all-13-kidney-cancers-in-net-contrast-ct-trial/)