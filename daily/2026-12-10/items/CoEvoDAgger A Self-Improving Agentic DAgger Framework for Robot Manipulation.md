---
type: update-item
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: body-excerpts
explanation_version: teaching-v1
reading_status: skimmed
needs_fulltext: true
summary_method: codex-abstract-explanatory
source: "arXiv Daily - Frontier Embodied AI Robotics Papers"
url: "https://arxiv.org/abs/2612.13474v1"
published: "2026-12-08T16:33:14Z"
age_days: 1
score: 39
created: 2026-12-10
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA"]
---

# CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> CoEvoDAgger 让仿真教师从学生的失败现场试修，修坏了就回滚，局部修好就交回控制。教师用成败分支积累修复代码，学生用经过重放验证的短纠正和自己的续做片段训练，部署时独立行动。

## 问题

机器人早期一次抓偏，可能把场景推到示范里从未出现的位置，接下来的动作越做越偏。DAgger 可以在学生自己走到的状态上补专家动作，但人工接管难以规模化。用智能体代替人时，教师本身也会修错。若教师干脆接管到结束，程序轨迹又可能离学生原有行为太远，微调会损伤已有技能。[S3](https://arxiv.org/html/2612.13474v1#S1.p1.1) [S4](https://arxiv.org/html/2612.13474v1#S1.p2.1)

### 用一个例子理解

理解用例（非论文实验）：学生要把积木放进插槽，却在槽口持续侧推。教师从快照试着继续推，卡死后回滚，再试抬起、居中、交回控制。若学生随后插入成功且整条路径可重放，短修复与续做进入训练，失败分支则供教师修改修复规则。

## 创新点或方法

每轮先让学生单独执行，监视器为失败局选出可接管的快照。教师从快照出发试修；修复失败或交回后学生再次卡住，探索树保留可恢复节点。教师的语言模型权重冻结，变化的是用同起点成败分支提炼、再拿旧快照验证的规则和代码库。学生每轮从原权重起训，混合原策略成功数据，只从恢复路径学习教师修复与最终续做，并对片段加权、在控制权切换处截断动作监督。新学生再单独执行，暴露下一轮要解决的失败。[S5](https://arxiv.org/html/2612.13474v1#S1.p4.1)[S11](https://arxiv.org/html/2612.13474v1#S3.SS1.p1.1) [S12](https://arxiv.org/html/2612.13474v1#S3.SS1.p1.2) [S13](https://arxiv.org/html/2612.13474v1#S3.SS1.p2.1) [S14](https://arxiv.org/html/2612.13474v1#S3.SS3.p1.1)[S20](https://arxiv.org/html/2612.13474v1#S3.SS5.p1.1) [S21](https://arxiv.org/html/2612.13474v1#S3.SS5.p2.1)

### 方法如何工作

1. 让当前学生独立运行，从失败轨迹中找可恢复的快照，使纠错发生在学生确实会到达的状态。
2. 教师尝试短修复，失败时回滚重试；修好就交回，让后续动作尽量来自学生。
3. 从同一快照比较成败分支，把得到的修复规则写进技能库，并在保存的失败状态上验证。
4. 把可重放的修复与学生续做加入训练，混合原有成功数据，再运行新学生寻找下一轮瓶颈。

### 必要术语

- DAgger：在学习者亲自到达的状态收集纠正并加入训练；这里由仿真教师提供纠正。
- 快照回滚：把仿真恢复到保存的状态；用于在同一起点试不同修复和交回方式。
- 保留任务：刻意不加入新增训练数据的任务；用来测学会纠错后旧技能是否退步。

## 证据

RoboCasa365 两轮后，独立运行的 π₀.₅ 在八项任务上较原策略提升 5.0 个百分点（见过的厨房）和 10.8 个百分点（留出厨房），四项保留任务平均成功率也升高。等新增轨迹预算下，两种厨房的目标任务均值均超过只学自身成功轨迹与 ASPIRE 全程接管。四项未见任务上，更新技能库的教师比静态教师纠错更成功，每次纠错 API 成本低 12.6%。真机抽屉整局为 20% 对 0%，每策略每任务 10 次，摘要另报告叠碗抓取改善。[S1](https://arxiv.org/html/2612.13474v1#abstract1.1)[S6](https://arxiv.org/html/2612.13474v1#S1.p5.1)[S15](https://arxiv.org/html/2612.13474v1#S3.T2) [S16](https://arxiv.org/html/2612.13474v1#S3.T2.8.1)[S30](https://arxiv.org/html/2612.13474v1#S4.SS2.p1.1)[S36](https://arxiv.org/html/2612.13474v1#S4.SS4.p3.1)

## 局限

作者明确指出，教师纠错依赖数字孪生的快照和精确重放，训练很难收集只在真机出现的失败。主实验只覆盖单一学生架构和两轮迭代。真机两组都用真实遥操作数据，小样本对照支持加入仿真纠错数据后的初步收益。我会核查换学生或增加轮数后，保留任务是否仍受益。[S35](https://arxiv.org/html/2612.13474v1#S4.SS4.p2.1) [S36](https://arxiv.org/html/2612.13474v1#S4.SS4.p3.1) [S37](https://arxiv.org/html/2612.13474v1#S5.p2.1)

- **判断**：值得重点读交回控制和片段监督，再看固定数据池消融，判断哪些训练选择对保存旧技能有帮助。

## 研究关联

失败分支适合教教师下一次如何试修，学生则只需要可重放的修复动作及后续行为。当仿真能保存和恢复状态时，同一次搜索就能为两种学习提供不同监督。

### 下一步读哪里

从 [S11](https://arxiv.org/html/2612.13474v1#S3.SS1.p1.1)[S14](https://arxiv.org/html/2612.13474v1#S3.SS3.p1.1) 核查监视器如何选接管点、交回后何时回滚，再对照 [S17](https://arxiv.org/html/2612.13474v1#S3.T3) [S18](https://arxiv.org/html/2612.13474v1#S3.T3.12.1) [S19](https://arxiv.org/html/2612.13474v1#S3.T3.12.2) [S20](https://arxiv.org/html/2612.13474v1#S3.SS5.p1.1) [S21](https://arxiv.org/html/2612.13474v1#S3.SS5.p2.1)[S31](https://arxiv.org/html/2612.13474v1#S4.SS2.p2.1) [S32](https://arxiv.org/html/2612.13474v1#S4.SS2.p3.1) 看恢复组件和微调方法的消融。真机部分结合 [S34](https://arxiv.org/html/2612.13474v1#S4.SS4.p1.1) [S35](https://arxiv.org/html/2612.13474v1#S4.SS4.p2.1) [S36](https://arxiv.org/html/2612.13474v1#S4.SS4.p3.1) [S37](https://arxiv.org/html/2612.13474v1#S5.p2.1) 核查各阶段分母及只在真机出现的错误。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA
- **筛选分数**：39
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.13474v1
- 获取时间：2026-12-10T00:14:44.311178+00:00
- [S1] [CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation · 正文段落 1](https://arxiv.org/html/2612.13474v1#abstract1.1)
- [S2] [I Introduction · 正文段落 2](https://arxiv.org/html/2612.13474v1#S1.F1)
- [S3] [I Introduction · 正文段落 3](https://arxiv.org/html/2612.13474v1#S1.p1.1)
- [S4] [I Introduction · 正文段落 4](https://arxiv.org/html/2612.13474v1#S1.p2.1)
- [S5] [I Introduction · 正文段落 6](https://arxiv.org/html/2612.13474v1#S1.p4.1)
- [S6] [I Introduction · 正文段落 7](https://arxiv.org/html/2612.13474v1#S1.p5.1)
- [S7] [I Introduction · 正文段落 11](https://arxiv.org/html/2612.13474v1#S1.I1.i3)
- [S8] [Interactive and Automated DAgger · 正文段落 12](https://arxiv.org/html/2612.13474v1#S2.SS0.SSS0.Px1.p1.1)
- [S9] [Self-Improving Embodied Agents · 正文段落 13](https://arxiv.org/html/2612.13474v1#S2.SS0.SSS0.Px2.p1.1)
- [S10] [Teacher–Student Co-Evolution and Policy Retention · 正文段落 14](https://arxiv.org/html/2612.13474v1#S2.SS0.SSS0.Px3.p1.1)
- [S11] [III-A Problem Setup and Overview · 正文段落 15](https://arxiv.org/html/2612.13474v1#S3.SS1.p1.1)
- [S12] [III-A Problem Setup and Overview · 正文段落 17](https://arxiv.org/html/2612.13474v1#S3.SS1.p1.2)
- [S13] [III-A Problem Setup and Overview · 正文段落 18](https://arxiv.org/html/2612.13474v1#S3.SS1.p2.1)
- [S14] [III-C Reversible Exploration Tree and Handback · 正文段落 23](https://arxiv.org/html/2612.13474v1#S3.SS3.p1.1)
- [S15] [III-C Reversible Exploration Tree and Handback · 正文段落 28](https://arxiv.org/html/2612.13474v1#S3.T2)
- [S16] [III-C Reversible Exploration Tree and Handback · 正文段落 29](https://arxiv.org/html/2612.13474v1#S3.T2.8.1)
- [S17] [III-C Reversible Exploration Tree and Handback · 正文段落 30](https://arxiv.org/html/2612.13474v1#S3.T3)
- [S18] [III-C Reversible Exploration Tree and Handback · 正文段落 31](https://arxiv.org/html/2612.13474v1#S3.T3.12.1)
- [S19] [III-C Reversible Exploration Tree and Handback · 正文段落 32](https://arxiv.org/html/2612.13474v1#S3.T3.12.2)
- [S20] [III-E Retention-Aware Student Learning · 正文段落 35](https://arxiv.org/html/2612.13474v1#S3.SS5.p1.1)
- [S21] [III-E Retention-Aware Student Learning · 正文段落 38](https://arxiv.org/html/2612.13474v1#S3.SS5.p2.1)
- [S22] [IV Experiments · 正文段落 39](https://arxiv.org/html/2612.13474v1#S4.p1.1)
- [S23] [IV Experiments · 正文段落 40](https://arxiv.org/html/2612.13474v1#S4.I1.i1)
- [S24] [IV Experiments · 正文段落 41](https://arxiv.org/html/2612.13474v1#S4.I1.i2)
- [S25] [IV Experiments · 正文段落 42](https://arxiv.org/html/2612.13474v1#S4.I1.i3)
- [S26] [IV Experiments · 正文段落 43](https://arxiv.org/html/2612.13474v1#S4.I1.i4)
- [S27] [IV-A Experimental Setup · 正文段落 44](https://arxiv.org/html/2612.13474v1#S4.SS1.p1.1)
- [S28] [IV-A Experimental Setup · 正文段落 45](https://arxiv.org/html/2612.13474v1#S4.SS1.p2.1)
- [S29] [IV-A Experimental Setup · 正文段落 46](https://arxiv.org/html/2612.13474v1#S4.SS1.p3.1)
- [S30] [IV-B Main Results and Component Ablations · 正文段落 47](https://arxiv.org/html/2612.13474v1#S4.SS2.p1.1)
- [S31] [IV-B Main Results and Component Ablations · 正文段落 48](https://arxiv.org/html/2612.13474v1#S4.SS2.p2.1)
- [S32] [IV-B Main Results and Component Ablations · 正文段落 49](https://arxiv.org/html/2612.13474v1#S4.SS2.p3.1)
- [S33] [IV-C Teacher Evolution on Transfer Tasks · 正文段落 52](https://arxiv.org/html/2612.13474v1#S4.F3)
- [S34] [IV-D Real-World Evaluation · 正文段落 55](https://arxiv.org/html/2612.13474v1#S4.SS4.p1.1)
- [S35] [IV-D Real-World Evaluation · 正文段落 56](https://arxiv.org/html/2612.13474v1#S4.SS4.p2.1)
- [S36] [IV-D Real-World Evaluation · 正文段落 57](https://arxiv.org/html/2612.13474v1#S4.SS4.p3.1)
- [S37] [V Conclusion · 正文段落 62](https://arxiv.org/html/2612.13474v1#S5.p2.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-10/CoEvoDAgger A Self-Improving Agentic DAgger Framework for Robot Manipulation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Pretrained vision-language-action (VLA) policies often fail to recover once compounding errors push them into out-of-distribution states. DAgger addresses this distribution shift through expert interventions, but online human takeover is hard to scale. Replacing humans with agentic teachers in simulation raises two challenges. Unlike a human expert, an imperfect teacher makes mistakes during recovery and struggles to adapt across failures with static knowledge. Meanwhile, when the teacher takes over the rest of the episode, its programmatic trajectories diverge from the student's pretrained distribution, and fine-tuning on them degrades prior skills. We introduce CoEvoDAgger, an agentic DAgger framework that addresses both challenges in a single loop, co-evolving the teacher and a standalone student without online human supervision. Because recovery involves trial and error, CoEvoDAgger builds a reversible exploration tree where the teacher tries repairs, fails, and backtracks. Contrasting successful and failed branches from the same simulator snapshot turns these errors into reusable skills and code. To minimize intervention and distribution mismatch, the same tree alternates takeover with reversible handback, returning control to the student once a local failure is fixed and stepping in again only at new failures. Successfully recovered trajectories then update the student through agentic, retention-aware fine-tuning. On RoboCasa365, continual teacher evolution achieves higher correction success on transfer tasks at lower API cost than a static teacher, and the standalone pi0.5 student improves out-of-distribution success on eight target tasks while preserving retention-task performance. In real-world drawer and bowl-stacking tasks trained through digital twins, the CoEvoDAgger policy improves end-to-end drawer success and grasp success over a co-trained policy without DAgger.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.13474v1
- Authors: Hangtian Hu, Zhekai Wang, Hongcheng Wang, Yan Shen, Shutian Zheng, Jiafeng Xu, Xiaoqi Li, Nuowei Han, Shui Jie, Ruihai Wu, Hao Dong
- Published: 2026-12-08T16:33:14Z
- Age days: 1

</details>
