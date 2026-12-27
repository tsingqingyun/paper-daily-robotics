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
url: "https://arxiv.org/abs/2612.40330v1"
published: "2026-12-24T05:19:15Z"
age_days: 2
score: 44
created: 2026-12-27
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "具身智能评测与基准"]
---

# STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model

> [!summary] 这篇论文到底做了什么（基于摘要与正文节选）
> STARS* 把拆主板分成两段：大模型负责找到零件并把夹爪送到合适的位置，预先写好的程序负责真正拆卸。模型在一块主板上根据实测误差反复修改自己的操作笔记和代码，换主板时直接复用，全程不更新模型权重。

## 问题

拆主板既要认出布局不同的零件，又要把夹爪放到毫米级容差内。训练过的 VLA 换个朝向就可能失效，大模型直接控制又容易在最后几步走偏。纯程序能稳定重复动作，却很难提前覆盖各种主板布局。真正难的是让灵活的视觉判断与精确的接触操作可靠衔接。

### 用一个例子理解

理解用例（非论文实验）：给机器人一块布局陌生的控制板，要求拔下保险丝。模型从侧视图找到保险丝，用腕部图像修正夹爪位置，进入允许范围后调用固定的夹紧、上提和投放程序，最后检查保险丝是否已移除。

## 创新点或方法

作者从拆卸动作倒推定位要求。每类零件由人示范一次，模型把示范写成固定动作序列，再从允许误差的边界反复实测和修改。这样，大模型只需把夹爪送进程序能可靠接手的区域。练习阶段，Astra 根据实际落点误差修订 CALIPER，交替进行真机练习和历史记录复查。另一模型逐轮检查是否泄露零件坐标。部署时冻结资料库，每个零件交给新的 Astra 实例，最多做三次接近决策，之后由程序独立完成拆卸和分拣。[S8](https://arxiv.org/html/2612.40330v1#S1.p5.1)[S19](https://arxiv.org/html/2612.40330v1#S3.SS2.p1.1) [S20](https://arxiv.org/html/2612.40330v1#S3.SS2.p2.1) [S21](https://arxiv.org/html/2612.40330v1#S3.SS4.p3.1)

### 方法如何工作

1. 从遥操作示范提取关键位姿，让拔取动作跟随零件位置变化，投放位置则固定在机器人坐标系中。
2. 从容差边界启动程序并反复实测，确定夹爪落在哪里才能可靠完成拆卸。
3. 在源板上观察侧面和腕部 RGB 图像及夹爪状态，根据最终落点误差修改测量与移动方法。
4. 用历史试验检查新改动是否破坏已有能力，经过泄露审查后冻结资料库。
5. 面对新主板，模型读取资料库完成接近，程序接手拆卸，主模型检查结果并安排下一个零件。

### 必要术语

- CALIPER：模型自己编写的文字笔记和可执行程序；记录怎样利用相机观察来测量和移动。
- 递归自我改进（RSI）：根据执行结果反复修改已有经验；本文修改的是外部资料库，模型参数保持固定。
- 成功区域：程序能够可靠启动的夹爪位姿范围；它决定接近阶段需要达到多高的精度。

## 证据

UR5e 真机上，STARS* 在重新摆放的源主板上接近成功 51/51，在五块陌生主板上成功率为 64.6%，由微调后的 π₀.₅ 完成最后一段接近的方案为 3.2%[S18](https://arxiv.org/html/2612.40330v1#S3.T1.2)[S25](https://arxiv.org/html/2612.40330v1#S4.SS3.p1.1)。最有说服力的是主板 E 的同模型对照，使用 CALIPER 后成功率从 7.6% 升至 66.2%，平均最终距离从 20.6 毫米降至 5.9 毫米，每次成功任务耗时减少 94%、token 减少 50%[S23](https://arxiv.org/html/2612.40330v1#S4.SS1.p1.1)[S26](https://arxiv.org/html/2612.40330v1#S4.SS3.p2.1)。

## 局限

作者指出，腕部相机近距离观察时很难辨认薄内存条，额外利用其他测试板记录更新后，主板 E 的内存条接近成功率仍只有 30%[S24](https://arxiv.org/html/2612.40330v1#S4.SS2.p2.1)[S27](https://arxiv.org/html/2612.40330v1#S4.SS3.p3.1)。64.6% 衡量的是单次接近，不能当作整板拆完的概率。还需核查建立资料库消耗了多少真机时间。

- **判断**：值得精读方法和主板 E 的对照实验，尤其是作者怎样把一次示范变成有明确容差、可以独立验证的操作程序。

## 研究关联

值得借鉴的是先实测下游动作能容忍多大的定位误差，再把这个范围当作上游控制的成功标准。对于接触流程相对固定、零件布局经常变化的任务，这能明确区分失败究竟发生在定位还是执行。

### 下一步读哪里

先看 [S13](https://arxiv.org/html/2612.40330v1#S3.SS1.p2.1)[S18](https://arxiv.org/html/2612.40330v1#S3.T1.2) [S19](https://arxiv.org/html/2612.40330v1#S3.SS2.p1.1) [S20](https://arxiv.org/html/2612.40330v1#S3.SS2.p2.1)，弄清每类零件允许的误差和程序如何验证。再对照 [S23](https://arxiv.org/html/2612.40330v1#S4.SS1.p1.1) [S24](https://arxiv.org/html/2612.40330v1#S4.SS2.p2.1) [S25](https://arxiv.org/html/2612.40330v1#S4.SS3.p1.1) [S26](https://arxiv.org/html/2612.40330v1#S4.SS3.p2.1) [S27](https://arxiv.org/html/2612.40330v1#S4.SS3.p3.1)，区分只用源板练习的版本与额外使用其他主板记录的版本。复现前还要查实测位姿误差如何获得。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 具身智能评测与基准
- **筛选分数**：44
- **阅读状态**：摘要与正文节选讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


<details>
<summary>正文依据索引（节选，非完整精读）</summary>

- 来源：https://arxiv.org/html/2612.40330v1
- 获取时间：2026-12-27T02:30:21.448716+00:00
- [S1] [STARS∗: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier ModelThanks: This work was partially supported by the U.S. National Science Foundation under Grant Nos. 2422826 and 2527316. Portions of this research were conducted with the advanced computing resources provided by Texas A&M High Performance Research Computing. · 正文段落 1](https://arxiv.org/html/2612.40330v1#abstract1.1)
- [S2] [STARS∗: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier ModelThanks: This work was partially supported by the U.S. National Science Foundation under Grant Nos. 2422826 and 2527316. Portions of this research were conducted with the advanced computing resources provided by Texas A&M High Performance Research Computing. · 正文段落 2](https://arxiv.org/html/2612.40330v1#fig1.1)
- [S3] [STARS∗: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier ModelThanks: This work was partially supported by the U.S. National Science Foundation under Grant Nos. 2422826 and 2527316. Portions of this research were conducted with the advanced computing resources provided by Texas A&M High Performance Research Computing. · 正文段落 3](https://arxiv.org/html/2612.40330v1#fig1)
- [S4] [STARS∗: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier ModelThanks: This work was partially supported by the U.S. National Science Foundation under Grant Nos. 2422826 and 2527316. Portions of this research were conducted with the advanced computing resources provided by Texas A&M High Performance Research Computing. · 正文段落 4](https://arxiv.org/html/2612.40330v1#S0.F2)
- [S5] [I Introduction · 正文段落 6](https://arxiv.org/html/2612.40330v1#S1.p2.1)
- [S6] [I Introduction · 正文段落 7](https://arxiv.org/html/2612.40330v1#S1.p3.1)
- [S7] [I Introduction · 正文段落 8](https://arxiv.org/html/2612.40330v1#S1.p4.1)
- [S8] [I Introduction · 正文段落 9](https://arxiv.org/html/2612.40330v1#S1.p5.1)
- [S9] [I Introduction · 正文段落 13](https://arxiv.org/html/2612.40330v1#S1.I1.i3)
- [S10] [I Introduction · 正文段落 14](https://arxiv.org/html/2612.40330v1#S1.p7.1)
- [S11] [II Related Work · 正文段落 16](https://arxiv.org/html/2612.40330v1#S2.p2.1)
- [S12] [II Related Work · 正文段落 17](https://arxiv.org/html/2612.40330v1#S2.p3.1)
- [S13] [III-A Problem statement · 正文段落 19](https://arxiv.org/html/2612.40330v1#S3.SS1.p2.1)
- [S14] [III-A Problem statement · 正文段落 24](https://arxiv.org/html/2612.40330v1#S3.SS1.p3.1)
- [S15] [III-A Problem statement · 正文段落 29](https://arxiv.org/html/2612.40330v1#S3.SS1.p4.2)
- [S16] [III-A Problem statement · 正文段落 33](https://arxiv.org/html/2612.40330v1#alg1)
- [S17] [III-A Problem statement · 正文段落 35](https://arxiv.org/html/2612.40330v1#S3.T1)
- [S18] [III-A Problem statement · 正文段落 36](https://arxiv.org/html/2612.40330v1#S3.T1.2)
- [S19] [III-B Code-based skills from one demonstration · 正文段落 37](https://arxiv.org/html/2612.40330v1#S3.SS2.p1.1)
- [S20] [III-B Code-based skills from one demonstration · 正文段落 38](https://arxiv.org/html/2612.40330v1#S3.SS2.p2.1)
- [S21] [III-D Building CALIPER by RSI · 正文段落 44](https://arxiv.org/html/2612.40330v1#S3.SS4.p3.1)
- [S22] [III-D Building CALIPER by RSI · 正文段落 46](https://arxiv.org/html/2612.40330v1#S3.F5)
- [S23] [IV-A Setup and baselines · 正文段落 49](https://arxiv.org/html/2612.40330v1#S4.SS1.p1.1)
- [S24] [IV-B Protocol and metrics · 正文段落 51](https://arxiv.org/html/2612.40330v1#S4.SS2.p2.1)
- [S25] [IV-C Results · 正文段落 53](https://arxiv.org/html/2612.40330v1#S4.SS3.p1.1)
- [S26] [IV-C Results · 正文段落 54](https://arxiv.org/html/2612.40330v1#S4.SS3.p2.1)
- [S27] [IV-C Results · 正文段落 55](https://arxiv.org/html/2612.40330v1#S4.SS3.p3.1)
- [S28] [V Conclusion · 正文段落 56](https://arxiv.org/html/2612.40330v1#S5.p1.1)

</details>

`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/STARS Staged Agentic Robotic Disassembly System with a Self-Improving Frontier M.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robotic manipulation in industrial practice, such as disassembly of end-of-life (EoL) products, must handle product variation and perform precise, contact-rich operations. Vision-language-action (VLA) policies perform well in familiar scenes, but they generalize poorly to unseen products and configurations. While frontier models such as GPT-6.2 Astra can generalize and control robots directly, they are slow, costly, and inaccurate for high-precision tasks. Recent work uses frontier models to harness other post-trained policies or applies recursive self-improvement (RSI) to advance direct control, but mainly on daily-life tasks in simulation and with multimodal information, such as depth and force sensing. We introduce STARS*, a staged agentic system that brings this self-improvement directly to precise manipulation in an industrial task, motherboard disassembly on a real robot, without simulation. Practicing on one source board, STARS* uses GPT-6.2 Astra to progressively write and recursively revise a library of notes in words and routines in code. The library builds spatial understanding from only RGB views and the robot state, guided by measured pose errors, while the contact-rich code-based skill for each component kind is generated from one human demonstration. Claude Fable 5.2 audits the whole RSI process for information leakage before the library is frozen. A new Astra with the frozen library then brings the gripper to the start pose of the code-based skill within millimeter tolerances. STARS* reaches the start pose in 100% of approaches on the source board and in 64.6% on five unseen boards, while spending 50% fewer tokens per successful task than direct control by the same model.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40330v1
- Authors: Chang Liu, Sibo Tian, Jiuzhou Lei, Xiao Liang, Minghui Zheng
- Published: 2026-12-24T05:19:15Z
- Age days: 2

</details>
