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
url: "https://arxiv.org/abs/2612.12567v1"
published: "2026-12-08T06:45:49Z"
age_days: 1
score: 33
created: 2026-12-10
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study

> [!summary] 这篇论文到底做了什么（基于摘要）
> 这项异步 VLA 研究用同一个 π₀.₅ 策略比较两种执行方式：停下来等下一段动作，或边动边算。双方都一次完成时，异步执行平均更省计算能耗；把超时也算进去，总能耗优势仍有不确定性。

## 问题

VLA 策略一次输出一串动作。阻塞执行在机器人需要下一串动作时可能让它停下来等待，异步执行可以把这段计算和已有动作重叠。真正的问题是从开始到完成或超时，计算平台一共用了多少能量。省掉等待会缩短部分尝试，但超时中的额外请求也会消耗能量。

### 用一个例子理解

理解用例（非论文实验）。机械臂正在把积木抬离桌面，策略已收到相机画面。异步执行时，计算平台趁抬升动作仍在进行就计算接下来的移动指令。实验记录从开始到放置成功或超时的计算能耗。若中途掉块却继续发起推理请求，这些请求的能耗也记入该次尝试。

## 创新点或方法

实验固定同一个已经微调的 π₀.₅，改变的是推理和执行的调度。阻塞方式等到下一段动作算好才继续，固定网格异步方式让机器人执行已有动作时计算下一段。实验在 Jetson Thor 驱动的 SO101 机械臂上做抓取放置，以计算平台输入端在整次尝试中的能量为指标，并自动判断任务完成。摘要未说明微调过程、固定网格的具体请求时点或动作衔接规则。

### 方法如何工作

1. 让同一个微调策略用两种调度执行同一抓放任务，形成可比较的配对尝试。
2. 异步执行把已有动作与下一段计算重叠，减少因等待推理而停住的时间。
3. 持续测量计算平台的输入能量，直到自动判定完成或到达超时边界，让失败也进入账本。
4. 分别估计配对差和总能耗比，再看一次完成与超时对总量各贡献多少。

### 必要术语

- 动作块：一次推理输出的一串控制指令；文中比较机器人何时开始计算下一块。
- Hodges–Lehmann 配对差：根据配对差值估计典型变化的统计量；文中用它衡量每次尝试能耗的配对变化。
- 总能耗比：两种调度的总能耗之比；文中用它衡量计入失败后整体是否省能。

## 证据

据摘要，预注册真机实验有 246 个配对区组，动作周期为 50 ms。异步减阻塞的 Hodges–Lehmann 配对差为每次 −144 J（95% 区间 −174 至 −112 J）。两种方式均一次完成时，异步平均低 20%。计入全部尝试后，总能耗比为 0.92（区间 0.82 至 1.04，跨过 1）。两种方式的超时均占 17%，却消耗各自约一半能量。配对差和总量比回答不同的问题，后者仍容许总能耗持平。

## 局限

作者用描述性模型把正常完成时的大部分节省归于少等待，把异步超时更贵归于额外请求。这给出了机制线索，摘要未提供能单独识别两种原因的干预。摘要给出的盈亏平衡点是异步超时率高出 3.9 个百分点，依赖这台真机和该任务测得的成本。测量范围是计算平台输入能量。

- **判断**：值得读到配对设计和超时分析，尤其要核查总能耗比怎样估计，以及超时规则怎样影响统计结果。

## 研究关联

选执行调度时，可以把整次尝试作为能耗记账单位，再单独看完成与超时各花了多少。失败占比不高时，失败成本也可能左右总量。只测正常完成的轨迹，很容易高估部署后能省下的能量。

### 下一步读哪里

查固定网格何时提交请求、如何处理迟到的动作，以及配对区组内如何安排两种执行方式。再查自动完成检测和超时阈值，并核对总能耗比与配对差各自如何计算区间。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：33
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-10/Task-Level Compute Energy of Asynchronous VLA Execution A Preregistered Real-Rob.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Asynchronous execution lets a vision-language-action (VLA) policy compute its next action chunk while the robot keeps moving, removing the waits of blocking execution. Whether this lowers compute energy on a real robot, with failed attempts counted, is an open question. We compare blocking with fixed-grid asynchronous execution of a fine-tuned $π_{0.5}$ policy on a Jetson Thor driving an SO101 arm in a pick-and-place task at a 50 ms action period, measuring compute-platform input energy over whole attempts. In a preregistered study with automatic completion detection and 246 paired blocks, the Hodges-Lehmann paired difference was -144 J per attempt (95% interval -174 to -112), and mean energy was 20% lower where both attempts completed on the first pass. The total-energy ratio was 0.92 (0.82 to 1.04, including one). Timeouts made up 17% of attempts under each contract but accounted for about half the energy. A descriptive model attributes most of the first-pass saving to the removed wait and the higher cost of asynchronous timeouts to additional requests. At the measured costs, mean energy breaks even if asynchronous execution times out 3.9 percentage points more often.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.12567v1
- Authors: Ruiyang Zhang, Tinghua Zhang, Wu Yuan
- Published: 2026-12-08T06:45:49Z
- Age days: 1

</details>
