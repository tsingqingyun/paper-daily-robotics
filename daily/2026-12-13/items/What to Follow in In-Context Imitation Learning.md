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
url: "https://arxiv.org/abs/2612.16879v1"
published: "2026-12-10T14:58:49Z"
age_days: 2
score: 28
created: 2026-12-13
concepts: ["世界模型", "机器人学习", "具身智能评测与基准"]
---

# What to Follow in In-Context Imitation Learning

> [!summary] 这篇论文到底做了什么（基于摘要）
> OPTIC 把机器人示范里的物体线索和位置线索故意拆开，检查模仿策略到底跟哪一个。所测策略在两种线索共同出现的训练设定下更倾向跟位置，改变训练配对会改变这种倾向。

## 问题

机器人看了一次操作示范，再到新场景执行时，必须判断示范里什么值得照搬。若训练和测试里，示范物体一向出现在示范位置，选对物体和选对位置都会成功。这样的测试能看出任务是否完成，却分不出策略用的是哪条规则。

### 用一个例子理解

理解用例（非论文实验）。示范把左侧蓝杯倒进碗里。新场景把蓝杯移到右边，左侧换成红杯。对同一输入，策略若输出拿右边蓝杯的动作，就符合物体跟随规则，若拿左边红杯，就符合位置跟随规则。

## 创新点或方法

OPTIC 把模仿任务改成两种受控测试。Object-follow 只保留物体匹配，Spatial-follow 只保留位置匹配。测试时给策略看示范与新场景，按当前测试要求判定执行是否成功。训练侧则比较两种配对方式，一种让示范和任务同时共享物体和位置，另一种只共享物体。这样可以观察改变训练关系之后，测试中的跟随倾向是否随之变化。

### 方法如何工作

1. 建立物体和位置都匹配的测试，取得常规执行成功率作为参照。
2. 布置两种线索冲突的任务，让按物体和按位置行动对应不同成功条件。
3. 比较两种测试下保留的成功率，识别同一训练设定下策略更常用哪条线索。
4. 改变训练配对中的共享线索，再做同类测试，观察偏好能否被训练数据改变。

### 必要术语

- 上下文模仿学习：策略在执行时根据给到的示范决定动作；本文检查策略从示范读出了哪条规则。
- 成功保留率：某项测试成功率相对共同匹配设定的比例；本文用它衡量线索拆开后还剩多少成功。

## 证据

摘要报告在放置、倾倒、插入任务各三个泛化等级上，评估了六种端到端或基于优化的策略。两条线索共同匹配训练时，以两者都匹配的测试成功率为参照，Spatial-follow 保留 93.7%，Object-follow 仅保留 1.7%。训练配对改成只共享物体后，摘要称策略不再跟随位置，Object-follow 的相对表现升至 34.2%。另有一个模型收到明确提示后能任选一条线索。

## 局限

改变训练配对属于干预，因而比单次测试中的位置偏好更能说明训练关联的影响。这个判断限于所测策略和设定。摘要未给出各策略的绝对成功率，也未交代真机验证。特别需要结合原始分数看相对保留率，判断底层操作能力有多强。

- **判断**：值得精读场景构造和评分规则。它最容易迁移的贡献是怎样安排冲突线索，使一次成功能说明策略跟了什么。

## 研究关联

评测模仿学习时，可以让两条平时总是一起出现的线索分别指向不同答案。这样既能检查模型采用了哪条规则，也能反过来诊断训练配对是否让某条本应可变的线索成了捷径。

### 下一步读哪里

先核查三个泛化等级改变了什么，以及所谓位置匹配使用哪个参考系。再找各模型各任务的绝对成功率，并检查明确的线索提示在训练时怎样提供、测试时怎样使用。

- **概念**：世界模型 机器人学习 具身智能评测与基准
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/What to Follow in In-Context Imitation Learning.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

In-context imitation learning (ICIL) allows a robot policy to perform tasks in a new scene following demonstrations. A demonstration, however, shows many cues that the task may depend on, such as the object the robot handles and its position. When these cues diverge, a policy must decide what to follow: for example, whether to act on the demonstrated object or at the demonstrated position. In common simulation benchmarks, object and position cues are mostly aligned between demonstrations and new scenes, so a success does not show which one the policy followed. To tell the two cues apart, we introduce OPTIC, a benchmark with two tests: in Object-follow, only the object matches the demonstration; in Spatial-follow, only the position does. With OPTIC, we evaluate six ICIL manipulation policies, both end-to-end and optimization-based, on placement, pouring, and insertion tasks, each at three generalization levels. Experimental results show that, when trained on pairs that share both cues, the policies we test tend to follow the position: in the Spatial-follow test they keep 93.7% of their success when both cues match, but in the Object-follow test only 1.7%. This preference comes from the training pairs: when they share only the object, the policies stop following the position, and the 1.7% rises to 34.2%. One model can follow either cue when a signal tells it what to follow. Analysis on OPTIC diagnoses diverse behaviors of different ICIL policies with controlled experimental settings, providing evidence and insights for building the next generation of ICIL policies and benchmarks.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.16879v1
- Authors: Xianjie Dai, Li Mi, Ahmad Mouri Zadeh Khaki, Kyunghwan Choi, Mohamed Elhoseiny, Heye Huang, Jian Ding
- Published: 2026-12-10T14:58:49Z
- Age days: 2

</details>
