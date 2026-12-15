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
url: "https://arxiv.org/abs/2612.17806v1"
published: "2026-12-11T00:37:31Z"
age_days: 3
score: 31
created: 2026-12-15
concepts: ["世界模型", "机器人学习", "Sim2Real"]
---

# Sim-to-Real Policy Repair using Weight-Space Programming

> [!summary] 这篇论文到底做了什么（基于摘要）
> WSP 尝试用少量仿真训练记录和部署记录，让大语言模型推断机器人为什么到了现实中就做不好，再直接修改策略网络的权重。整个修复过程无需用梯度重新训练策略。

## 问题

在仿真里稳定工作的策略，到了真机上可能因为观测偏差或同一动作产生了不同效果而反复失败。通常要回头调整模拟器物理参数并重训，或者直接在真机上微调。前者需要大量工程工作，后者既耗费真机试验机会，也可能带来安全风险。作者关心的是，能否只凭已有运行记录找到有针对性的改法。

### 用一个例子理解

理解用例（非论文实验）：仿真机械臂每次都能对准目标，部署记录却显示持续向右偏。大模型比较两组观测和动作，推测横向输入与控制输出的对应关系需要校正，给出权重修改方案。修改后的策略再接受独立测试，检查偏差是否缩小。

## 创新点或方法

作者的假设是，环境变化会让策略以某种有规律的方式出错，影响可能集中在部分输入到输出的通路上。于是他们让大模型比较训练和部署时的运行轨迹，推断哪些关系发生了变化，再直接编辑相关权重。修复发生在部署记录收集之后，执行时使用改过的策略。摘要没有交代大模型如何读取权重、确定修改幅度，或是否需要多轮试验筛选修改方案。

### 方法如何工作

1. 收集训练环境和部署环境中的少量运行记录，为比较观测和动作效果提供依据。
2. 让大模型从两组记录中推断系统性变化，提出可能受影响的输入输出关系。
3. 根据推断直接修改策略权重，得到无需梯度更新的修复版本。摘要只说明到此，未给出具体编辑算法。
4. 在目标环境评估修改后的策略，并检查改动涉及哪些权重和通路，作为进一步排查故障的线索。

### 必要术语

- 仿真到现实差距：同一策略在模拟器和真机上接收到的信息或产生的动作效果不同；是本文要修复的偏差来源。
- 运行轨迹：机器人执行任务时留下的一段连续记录；供大模型比较训练与部署时的行为。
- 权重空间编程（WSP）：直接指定网络参数如何修改；本文用它替代基于梯度的策略微调。

## 证据

摘要报告，在 16 种仿真操作环境变化设置中，给定相同数量的运行轨迹，大模型编辑后的策略在每种设置下都优于微调策略。在 Boston Dynamics Spot 真机上，任务成功率最多提高 79%。摘要未说明该数字是相对增幅还是百分点，也未给出真机基线、平均收益和具体任务，因此不能把最高增幅当成通常效果。

## 局限

作者把故障具有局部结构作为研究假设。改动某组权重后性能恢复，说明这组改动能补偿偏差，尚不足以证明它就是原始故障的唯一原因。我还会核查修复后策略在原环境和其他环境里是否退化。

- **判断**：值得深入核查从运行记录到实际权重改动的全过程，因为这决定了方法能否复现，也决定了所谓故障定位能解释到什么程度。

## 研究关联

如果部署失败总是沿同一个方向发生，值得先检查哪些观测与动作之间的对应关系变了。即使最终仍要微调，能把怀疑范围缩小到某些输入和输出，也有助于设计更有针对性的诊断实验。

### 下一步读哪里

先找大模型实际看到的记录、网络表示和可执行的编辑操作，再核查比较预算是否包含候选筛选和验证所用的运行次数。真机结果重点看 79% 的计算口径，以及恢复原权重后的对照。

- **概念**：世界模型 机器人学习 Sim2Real
- **筛选分数**：31
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/Sim-to-Real Policy Repair using Weight-Space Programming.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Sim-to-real transfer remains a critical challenge in reinforcement learning for robotics. When policies that perform reliably in simulation fail in the real world, practitioners typically must retrain with modified simulator physics or finetune directly on the robot. Both paths demand heavy engineering effort, and real-world finetuning is often impractical or unsafe. Our hypothesis is that these deployment failures are not random: the sim-to-real gap systematically alters policy observations and action effects, causing the network to fail in structured, localized ways. Given only a small set of logged training and deployment rollouts, we prompt Large Language Models (LLMs) to infer what changed and repair the policy by directly editing its weights without gradient updates, a paradigm known as Weight-Space Programming (WSP). Beyond restoring task success, the resulting edits localize which policy weights and input-output pathways broke under the dynamics shift, offering an interpretable tool for debugging deployed policies. LLM-edited policies outperform finetuned policies under the same rollout budget across all 16 simulated manipulation shift settings and increase real-world task success on a Boston Dynamics Spot by up to 79%.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17806v1
- Authors: Minahil Raza, Yunsen Xing, Muhammed Gohar Javed, Joni Pajarinen
- Published: 2026-12-11T00:37:31Z
- Age days: 3

</details>
