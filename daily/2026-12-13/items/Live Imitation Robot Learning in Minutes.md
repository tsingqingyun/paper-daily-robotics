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
url: "https://arxiv.org/abs/2612.16126v1"
published: "2026-12-10T04:54:16Z"
age_days: 2
score: 27
created: 2026-12-13
concepts: ["机器人学习"]
---

# Live Imitation: Robot Learning in Minutes

> [!summary] 这篇论文到底做了什么（基于摘要）
> Live Imitation 让机器人一边接受人类纠正，一边训练，从随机策略直接开始。每次查询策略都用最新权重，所以刚采到的纠正有机会在同一回合影响后续动作。

## 问题

给双臂机器人教一个新操作时，从开机到策略能用往往要几小时甚至几天。以往不少方法重视减少在线样本，先录离线示范并预训练，再让人在机器人执行时接管。这样即使在线阶段用的数据很少，机器人开始在线练习前也已经花了不少时间。

### 用一个例子理解

理解用例（非论文实验）。双臂把软袋两侧拉开，输入是运行中的观测和人接管时给出的纠正动作。机器人夹得太靠外时，人重新选夹点。后台用这次纠正更新策略，执行端下一次请求动作时读取最新权重，输出下一步夹爪动作。纠正生效的时间可以早于这次拉袋结束。

## 创新点或方法

把原先分段做的采集、训练和部署重叠起来。策略随机初始化后就进入有人纠正的运行过程，训练端在收集干预的同时做梯度更新，执行端每次请求动作时读取最新权重，同一回合内也可以换权重。这样能缩短从人指出一个错误到机器人有机会用上这条纠正的时间。如果人很难给出精确动作，还可用现场积累的数据启动残差强化学习。摘要未说明更新频率和干预样本的组织方式。

### 方法如何工作

1. 随机初始化策略并开始运行，以便直接收集当前策略最容易出错的状态。
2. 人在需要时接管，留下机器人遇到该状态时可以学习的纠正动作。
3. 在采集继续进行时用已有纠正做梯度更新，缩短新数据等待训练的时间。
4. 每次动作查询都读取最新权重，使正在执行的回合也有机会用上更新。
5. 如果精确纠正难以给出，可把现场数据交给残差强化学习补充优化。

### 必要术语

- 人在环干预：人发现机器人需要纠正时接管动作；本文用这些纠正训练正在运行的策略。
- 在线学习：在机器人与环境交互期间用新数据更新策略；本文让更新与采集并行。
- 残差强化学习：通过奖励学习对已有行为的补充修正；本文可用现场数据启动这一步。

## 证据

摘要报告了 9 项真机双臂任务。Live Imitation 配合可选的强化学习，在 7 项上从开机算起用 17–40 分钟达到 88%–100% 成功率，最难的两项在 1 小时内达到 63%–69%。在 4 项有对照的任务里，有 3 项在旧方法开始在线学习前就已达到高成功率。在线学习时间相同，成功率比先前的人在环模仿和强化学习方法高 12–25 个百分点，在线样本相当或更少。摘要未给逐任务试验次数和误差范围。这些比较支持整套流程的时间收益，单个改动的贡献仍待核查。

## 局限

作者指出，精确的人类纠正有时很难提供，这也是引入可选强化学习的动机。我会核查旧权重与新权重在同一回合交替时如何控制动作突变，以及各任务用了多少人工接管。摘要汇总的是真机结果，但成功率增益中有多少来自回合内更新，仍需看消融。

- **判断**：值得读到训练与部署的时序，以及逐任务学习曲线，因为这两处决定了省下的时间能否在别的机器人系统上复现。

## 研究关联

衡量现场教学效率时，可以同时记录开机到首次可用的时间，以及一条纠正到部署生效的延迟。若人的介入及时、训练又能在后台跟上，频繁部署就值得和减少样本一起考虑。

### 下一步读哪里

先查从开机计时具体包含哪些环节，再看回合内更新和回合间更新是否有单独对照。最后核对哪些任务启用了残差强化学习，以及各方法的人工接管成本如何统计。

- **概念**：机器人学习
- **筛选分数**：27
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/Live Imitation Robot Learning in Minutes.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Learning a reliable policy for a new manipulation task still takes hours or days of wall-clock time. Prior research has made significant progress optimizing for sample-efficient rather than time-efficient learning, often by collecting offline demonstrations and then using online human interventions and experience to improve the policy with imitation or reinforcement learning (RL). We find that a strikingly simple algorithm, which we call live imitation, can improve both the time and sample efficiency of learning over more complex prior approaches. Its core principle is to update the policy as quickly as possible: performing gradient steps concurrently with intervention collection and deploying the latest weights at every policy query, even mid-episode. We start this process from a randomly initialized policy, bypassing offline demonstration collection and pretraining. When precise human corrections are hard to provide, the data collected during live imitation can also seed residual RL, again without offline data. Across nine real-world bimanual tasks, live imitation, with optional RL, reaches 88 to 100% success on seven tasks in 17 to 40 minutes from robot power-on, and 63 to 69% on the two hardest tasks within an hour. On three of the four tasks where we compare against prior methods, it reaches high success before they even begin online learning. With the same online learning time, live imitation, with optional RL, outperforms prior human-in-the-loop imitation and RL methods by 12 to 25 percentage points with comparable or fewer online samples, even though these past methods use significant offline data and training.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16126v1
- Authors: Aneesh Muppidi, Lars Ankile, John Hua Yao, Ajay Sridhar, Brian Kim, Chelsea Finn
- Published: 2026-12-10T04:54:16Z
- Age days: 2

</details>
