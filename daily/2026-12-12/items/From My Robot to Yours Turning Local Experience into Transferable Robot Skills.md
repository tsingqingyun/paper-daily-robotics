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
url: "https://arxiv.org/abs/2612.17072v1"
published: "2026-12-10T16:48:52Z"
age_days: 1
score: 33
created: 2026-12-12
concepts: ["多模态基础模型", "智能体 Agent", "世界模型", "视觉语言动作模型 VLA", "机器人学习", "Sim2Real", "具身智能评测与基准"]
---

# From My Robot to Yours: Turning Local Experience into Transferable Robot Skills

> [!summary] 这篇论文到底做了什么（基于摘要）
> OpenSauce 让编码智能体把调通任务时积累的经验整理成可传递的任务技能。换机器人时，另一个智能体用新平台的操作接口改编这份技能，尽量复用原来的开发经验。

## 问题

机器人任务调通后，开发者已经知道哪些步骤必须先做、哪些状态值得检查。换机械臂、相机或场景时，旧实现往往依赖原设备，而学习式迁移通常要收集新数据并重新训练。本文想知道这些经验能否独立保存，并在另一个平台上节省重新摸索的工夫。

### 用一个例子理解

理解用例（非论文实验）：第一台机器人已能把零件放进料盒。编码智能体从开发经验中提炼出定位盒口、从上方接近、释放后检查是否入盒的流程。第二台机器人的接口采用不同的坐标和夹爪命令，另一个智能体依据新接口改编这套流程，输出能在第二台机器上运行的任务实现。

## 创新点或方法

OpenSauce 把任务技能与平台相关的环境 MCP 分开。编码智能体先从已有实现和调试经验中提炼任务技能，目标平台的智能体再依据该技能和当地接口完成适配。这里的主要工作发生在开发与适配阶段，论文评估中无需新增示范或 GPU 训练。摘要未说明技能文件的具体结构、智能体能读取哪些调试记录，以及适配时可以在目标平台上试跑多少次。

### 方法如何工作

1. 从源平台已有的任务实现和调试过程中提取可重用的经验，使它们能被下一位智能体读取。
2. 用目标平台的环境 MCP 提供本地操作接口，让智能体知道哪些感知与控制能力可调用。
3. 让目标平台的智能体用本地接口改编技能，得到可运行的任务实现。
4. 在目标平台上测试实现，用任务成功率、适配时间和 token 用量衡量复用经验的效果。

### 必要术语

- 显式任务技能：编码智能体可以读取和改编的任务经验；本文用它交接源平台上调试得到的做法。
- 环境 MCP：让智能体操作特定平台的接口；本文用它承接各机器人与环境的操作差异。
- 技能蒸馏：从已有实现和调试记录中提炼可迁移做法；本文的产物是供另一个智能体使用的显式技能。

## 证据

摘要称，评估覆盖八个仿真平台和两种真机。相对从零开发，适配时间减少 33.5%–46.5%，token 用量减少 29.8%–47.7%。仿真到仿真、仿真到真机、真机到真机的平均测试成功率分别从 41.1% 升至 93.3%、30.0% 升至 89.4%、30.0% 升至 94.4%。在与代表性 VLA 和世界动作模型的对比中，跨平台平均成功率为 100% 对最高 61.3%，场景扰动下为 83.3% 对最高 70.7%，报告的适配成本为 0.88 美元对 192 美元。摘要未给出任务明细、试验方差和费用核算范围。

## 局限

作者观察到，何时停止提炼、是否联合处理多个任务、示例顺序都会影响费用与迁移结果。真机证据覆盖两种机器人。我会核查平台接口的编写和维护是否计入费用，以及目标设备缺少关键感知或控制能力时，智能体还能适配到什么程度。

- **判断**：值得细读技能内容、目标平台接口和成本口径，因为复用能否划算，取决于要为每个新平台补多少工作。

## 研究关联

当任务的操作顺序和成功检查能明确写下、目标平台也暴露了所需能力时，可以交接任务经验，把设备差异留给平台接口。这样，一次调试解决的问题有机会在换设备后继续发挥作用。

### 下一步读哪里

先找一份实际技能及其对应的环境 MCP，看两边各负责哪些判断。再核查目标平台允许多少试跑、模型间的适配预算是否可比，以及适配成本是否包括接口开发和原始经验的获取。

- **概念**：多模态基础模型 智能体 Agent 世界模型 视觉语言动作模型 VLA 机器人学习 Sim2Real 具身智能评测与基准
- **筛选分数**：33
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-12/From My Robot to Yours Turning Local Experience into Transferable Robot Skills.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robot developers accumulate valuable experience when implementing and debugging tasks. To transfer this experience to a new embodiment, camera, or scene, learning-based approaches typically require new data and retraining of model weights. Instead, we investigate whether coding agents can distill this experience into explicit task skills, which another agent can adapt to a different robot without new data or retraining. To validate this possibility, we introduce OpenSauce, a framework and sharing platform that separates platform-agnostic task skills from platform-bound environment MCPs (interfaces that tell the agent how to operate each platform). We evaluate OpenSauce on sim-to-sim, sim-to-real, and real-to-real transfer across eight simulation platforms and two real robot embodiments. Relative to developing from scratch, skills reduce adaptation time by 33.5-46.5% and token use by 29.8-47.7%, and raise mean test success from 41.1% to 93.3% in sim-to-sim, from 30.0% to 89.4% in sim-to-real, and from 30.0% to 94.4% in real-to-real transfer. Compared with representative vision-language-action and world action models, OpenSauce transfers better across platforms (100% vs. at most 61.3% mean success) and generalizes better under scene perturbations (83.3% vs. at most 70.7%), without demonstrations or GPU training and at over 100x lower adaptation cost ($0.88 vs. $192). Moreover, a low-cost open-weight model can adapt a distilled skill at 73.9% lower cost while largely maintaining test success. We also observe that choices familiar from model training, such as when to stop, joint learning across tasks, and example order, affect cost and transfer in distillation. These results suggest that explicit skills are a promising complement to model weights. We release OpenSauce as an open-source robot skill platform and encourage the community to explore this shift from weights to skills.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17072v1
- Authors: Peiyan Li, Tianyi Xia, Yunfan Lou, Yutao Wang, Xiyu Zhu, Tianle Jin, Chengdong Xu, Zihan Wang, Zeding Li, Junjian Chi, Qisen Ma, Wenke Xia, Zhi Wang, Wen Ye, Yixiang Chen, Jiabing Yang, Yuan Xu, Yuze Zhu, Yide Guan, Wenxuan Song, Qiwei Li, Jun Guo, Pinxin Liu, Yingdong Hu, Dong An, Keji He, Chenyang Si, Shiyu Huang, Zhibo Pang, Sizhe An, Xiao Ma, Hanwu Liu, Yan Huang, Liang Wang, Tao Kong, Baoqiu Cui, Tieniu Tan
- Published: 2026-12-10T16:48:52Z
- Age days: 1

</details>
