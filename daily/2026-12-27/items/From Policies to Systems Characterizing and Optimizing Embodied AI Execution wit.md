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
url: "https://arxiv.org/abs/2612.40954v1"
published: "2026-12-24T13:13:48Z"
age_days: 2
score: 32
created: 2026-12-27
concepts: ["世界模型", "具身智能评测与基准"]
---

# From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf

> [!summary] 这篇论文到底做了什么（基于摘要）
> EmbodiedPerf 把机器人效率测量从单次模型推理扩展到整项任务，特别检查多个策略共用 GPU 时，底层控制要等多久。作者还开发了 Policy Backbone 来协调执行，让控制器更及时地响应。

## 问题

机器人可能一边运行耗时的高层策略，一边用底层控制器保持平衡。单独测试两个模型都够快，共用 GPU 时底层控制仍可能偶尔被拖慢。现有评测的计时和能耗口径不统一，又常用单次推理代替整项任务的成本，因此难以看清机器人实际花了多少时间、电量，以及延迟会不会影响任务成功。

### 用一个例子理解

理解用例（非论文实验）：一台人形机器人边识别落脚点边维持平衡。记录视觉策略和控制器共享 GPU 时每次请求的等待时间、整段动作耗电和落地结果，再开启协调调度重复测试，检查最慢的控制请求和落地表现是否一起改善。

## 创新点或方法

EmbodiedPerf 统一记录推理和任务两个层面的延迟、能耗与任务结果，并测量高低层策略同时运行时的相互干扰。作者据此做了两项应用。性能模型结合算子和推理成本，以及实测调用次数和动作次数，估算任务时间与能耗。Policy Backbone 则在运行时协调共享 GPU 上的策略执行。这里的重点是测量和部署调度，摘要未说明性能模型如何拟合，也没有展开调度算法。

### 方法如何工作

1. 统一推理和任务的计时、能耗及结果记录方式，让不同平台的测量可以对照。
2. 分别观察策略单独运行和共同运行时的响应时间，找出共享 GPU 带来的额外等待。
3. 结合实测调用次数和动作次数，把底层计算成本换算成整项任务的延迟与能耗。
4. 用 Policy Backbone 协调策略执行，并在相同后端与未经协调的运行方式比较，检查控制响应是否改善。
5. 在闭环仿真中统计落地成功次数，进一步检验调度变化能否影响任务完成。

### 必要术语

- P99 响应时间：约 99% 的请求都能在这段时间内得到响应；本文用它观察偶发的长延迟。
- 并发干扰：多个策略共用计算资源时彼此拖慢的现象；本文关注高层计算给底层控制带来的等待。
- 闭环仿真：控制器根据模拟环境的最新状态持续调整动作；它能让延迟造成的动作偏差影响后续任务结果。

## 证据

摘要报告，评测覆盖操作、全身控制和并发执行，涉及服务器及边缘平台。给定实测调用与动作次数，性能模型对四种优化的任务延迟和能耗预测误差分别在 11.2% 和 3.1% 以内。与同一后端未经协调的并发执行相比，Policy Backbone 使控制 P99 响应时间在 Jetson Thor、H100、Jetson Orin 上最多分别缩短至原来的 1/5.8、1/3.0、1/2.8。人形机器人控制器在闭环仿真中落地成功次数从 50 次中的 28 次增至 47 次。

## 局限

性能模型的误差是在已知实测调用和动作次数的条件下得到的。若优化会改变机器人行为和任务长度，能否事先准确估算成本还需核查。落地成功率来自闭环仿真，真实硬件上的响应时间改善不能直接换算为真机落地成功率。

- **判断**：值得精读测量口径和并发实验，尤其是它如何把控制延迟的长尾与任务成败放在同一组实验里观察。

## 研究关联

判断一项推理优化值不值得部署，可以同步记录任务需要调用策略多少次、执行多少个动作，以及最慢那部分控制请求等了多久。即便平均推理时间变化很小，减少偶发长延迟也可能改善闭环控制。

### 下一步读哪里

先核查计时是否包含排队与同步、能耗测量覆盖哪些设备，再看 Policy Backbone 如何协调不同频率的策略。最后检查各平台的典型收益、最优收益及闭环仿真的控制频率。

- **概念**：世界模型 具身智能评测与基准
- **筛选分数**：32
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/From Policies to Systems Characterizing and Optimizing Embodied AI Execution wit.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Embodied AI policies are increasingly capable, but their growing computational demands strain robots' limited onboard compute and energy budgets. Improving efficiency requires a systematic understanding of execution costs and bottlenecks. Yet existing evaluations (1) lack comparable measurement, (2) overlook co-execution interference between high-level policies and low-level control, and (3) often use inference metrics as a proxy for task-level efficiency. As a result, published efficiency numbers are hard to compare and hide control delays and task costs. We present EmbodiedPerf, a benchmark suite and methodology for comparable, interference-aware, and task-grounded efficiency evaluation. It covers manipulation, whole-body control, and co-execution across diverse task suites, runtimes, and server and edge platforms. Its unified contract standardizes inference- and task-level latency and energy measurements alongside task outcomes. Characterizing these workloads reveals insights that guide two applications: a performance model linking operator- and inference-level costs to task efficiency, and Policy Backbone, a runtime that coordinates policies on a shared GPU. Given measured call and action counts, the model captures the effects of four optimizations with task-latency and energy errors within 11.2% and 3.1%. Relative to uncoordinated co-execution on the same backends, Policy Backbone reduces control P99 response time by up to $5.8\times$ on Jetson Thor, $3.0\times$ on H100, and $2.8\times$ on Jetson Orin, and raises a humanoid controller's landing success in closed-loop simulation from 28 to 47 of 50 trials. Together, EmbodiedPerf and its applications provide a common basis for measuring, understanding, and improving the efficiency of embodied AI systems. Project page: https://wan-research-group.github.io/EmbodiedPerf/.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40954v1
- Authors: Yichong Zhang, Jiayi Qian, Yanxiang Zhu, Zizhuo Wang, Jason Jabbour, Zishen Wan
- Published: 2026-12-24T13:13:48Z
- Age days: 2

</details>
