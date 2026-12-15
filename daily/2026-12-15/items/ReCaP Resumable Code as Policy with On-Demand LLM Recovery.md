---
type: update-item
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: abstract
explanation_version: teaching-v1
reading_status: skimmed
needs_fulltext: true
summary_method: codex-abstract-explanatory
source: "arXiv Daily - Frontier Embodied AI Robotics Papers"
url: "https://arxiv.org/abs/2612.17848v1"
published: "2026-12-11T01:45:41Z"
age_days: 3
score: 32
created: 2026-12-15
concepts: ["智能体 Agent", "世界模型", "具身智能评测与基准"]
---

# ReCaP: Resumable Code as Policy with On-Demand LLM Recovery

> [!summary] 这篇论文到底做了什么（基于摘要）
> ReCaP 让机器人平时按写好的程序干活，遇到异常才请大语言模型救场。关键在于程序记得自己做到了哪一步，模型处理完异常就能交还控制权，机器人不用从头再来。

## 问题

假设一台机械臂每天重复同一套操作。让大模型逐步决定动作，遇到物体被挪动时容易调整，但每次正常操作也要付推理成本。提前把操作写成程序可以省掉这笔开销，可一旦执行中途发生意外，后续代码依赖的条件就可能不再成立。即使有人把现场恢复了，程序也未必知道该从哪里继续。

### 用一个例子理解

理解用例（非论文实验）：机械臂把零件放进夹具后，零件被碰歪了。监控代码发现装配条件不满足，恢复代理根据已保存的进度重新摆正零件，再把控制权交回装配阶段，省去重新取料的动作。

## 创新点或方法

ReCaP 把正常执行、发现异常和处理异常分开。部署前，按 RCS 编程规范把执行进度保存在程序外部，并为各阶段写清继续执行需要满足的条件。作者还扩展了 ASPIRE，让执行、监控和恢复分别有可用的专门技能。运行时，由普通代码检查执行情况，只有异常威胁任务时才调用大模型。恢复代理无需改写原程序，并收到明确的交还控制权指令。摘要描述的是程序合成和运行机制，未说明是否另行训练模型。

### 方法如何工作

1. 把任务写成分阶段程序，显式保存执行进度，使中途接手者能判断哪些工作已经完成。
2. 运行程序时用代码检查现场条件，正常情况下无需调用大模型。
3. 发现威胁执行的异常后，调用恢复代理，利用当前进度和恢复技能处理问题。
4. 恢复代理按指令交还控制权，让原程序从可继续的阶段接着执行。

### 必要术语

- CaP：把机器人操作策略写成可执行代码；负责重复执行常规任务。
- 阶段契约：规定某个阶段需要满足哪些条件；帮助判断异常处理后能否继续。
- CaM：用代码实现的运行监控器；检查异常时不消耗大模型 token。

## 证据

摘要报告，roboSEUBench 覆盖多个仿真器中的 38 种单次扰动。ReCaP Hybrid 在单次扰动下的任务成功率达到 62%，高于编译式 CaP 基线，具体差值未给出。正常运行时，其输出 token 消耗约为 Direct Agent 的 1/11.5。作者还在七自由度 xArm7 真机上验证了恢复能力，但摘要未单列真机成功率。两项数字分别回答抗扰能力和正常运行开销，不能合并理解成同一条件下的收益。

## 局限

成本优势取决于异常频率、误报率和每次恢复需要的推理量。若每轮都有固定概率出错，累计调用量仍可能随重复次数线性增长。我会核查作者如何定义成本增长，以及连续出现多次异常时能否顺利交还控制权。

- **判断**：值得细读编程规范和恢复交接机制，尤其是如何判断现场已经恢复到原程序可以安全继续的状态。

## 研究关联

写机器人程序时，可以提前考虑一个常被忽略的问题：如果执行在这里中断，接手者需要知道什么才能继续？把进度和恢复条件写清楚，才有可能让昂贵的推理只处理例外。

### 下一步读哪里

先找 RCS 如何表示阶段进度和恢复条件，再看监控漏报、恢复失败与交还失败各占多少。成本部分重点核查是否计入前期合成、输入 token 和异常处理开销。

- **概念**：智能体 Agent 世界模型 具身智能评测与基准
- **筛选分数**：32
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/ReCaP Resumable Code as Policy with On-Demand LLM Recovery.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Current paradigms for robotic manipulation impose a fundamental scaling bottleneck: embedding large language models (LLMs) directly in the control loop provides strong fault resilience, yet ties inference cost linearly to routine steps and task repetitions, whereas compiled Code-as-Policy (CaP) eliminates runtime inference overhead at the cost of fragility under unexpected mid-episode disturbances. We present ReCaP (Resumable Code as Policy), a hybrid control architecture that fundamentally changes the scaling law of agentic robot control, shifting runtime inference from growing linearly with task repetitions to scaling with the fault dynamics of the environment. ReCaP executes compiled CaP under a zero-token coded monitor (CaM) and summons an on-demand LLM recovery agent only when an upset threatens execution. Reliable, code-edit-free recovery is enabled by three complementary mechanisms: (i) the ReCaP Coding Standard (RCS), which externalizes program state and defines phase contracts for mid-episode resumption, (ii) multilevel specialized skill discovery extending ASPIRE across execution, monitoring, and recovery, and (iii) an explicit hand-back instruction that prevents full-episode agent takeover. We evaluate ReCaP on roboSEUBench, a multi-simulator benchmark of 38 physically plausible single-event upsets, and validate real-world recovery on a physical 7-DoF xArm7 testbed. Under single-event upsets, ReCaP Hybrid lifts task success to 62%, substantially outperforming compiled CaP baselines while cutting nominal runtime output token consumption by 11.5x relative to a Direct Agent and keeping cost growth shallow under rising upset rates to rapidly amortize upfront synthesis across repeated deployments.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17848v1
- Authors: Sreevatsank Kadaveru, Ushasi Ghosh, Dinesh Bharadia
- Published: 2026-12-11T01:45:41Z
- Age days: 3

</details>
