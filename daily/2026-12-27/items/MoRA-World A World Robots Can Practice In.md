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
url: "https://arxiv.org/abs/2612.40964v1"
published: "2026-12-24T13:25:18Z"
age_days: 2
score: 38
created: 2026-12-27
concepts: ["智能体 Agent", "世界模型", "机器人学习", "具身智能评测与基准"]
---

# MoRA-World: A World Robots Can Practice In

> [!summary] 这篇论文到底做了什么（基于摘要）
> MoRA-World 用三维信息约束视频生成，让机器人能在模拟环境里看到自己动作带来的变化。它的 OMP 方法还能把一次示范改写成可反复规划的任务程序，为不同布局生成训练数据。

## 问题

真机训练的麻烦在于每次试验都要占用硬件，还得把场景重新摆好，很难并行积累大量经验。要用生成视频替代部分采集工作，画面还得跟随机器人动作变化，头部和腕部相机看到的结果也要彼此一致。

### 用一个例子理解

理解用例（非论文实验）：人示范把杯子放进托盘。程序改变杯子和托盘的位置，重新规划抓放路线，碰撞时再规划。通过仿真验证后，生成每一步的头部和腕部画面，配上动作交给策略学习。

## 创新点或方法

作者把动作和三维场景信息交给基于 MiniMax H3 的视频模型，由它预测物体响应并生成同步视角。训练时先统一不同机器人和人手的动作表达，再用操作视频预训练，通过因果自回归适配和蒸馏加快生成。运行时，策略读取生成画面并输出动作，物理引擎更新场景。另一路 OMP 用编程智能体把示范变成任务程序，为新布局规划并验证轨迹，再配上生成的观察画面训练策略。

### 方法如何工作

1. 统一不同平台的动作表达，让视频模型能从多来源示范中学习动作与物体变化的关系。
2. 输入初始画面和三维引导，生成同步的头部与腕部画面，并借助视点记忆保留回看时的场景细节。
3. 让生成过程按时间向前推进并减少去噪步骤，使策略或操作者能及时看到动作反馈。
4. 将单次示范转成任务程序，在新布局中规划动作，必要时重新规划，得到仿真验证过的轨迹。
5. 为这些轨迹生成对应观察画面，组成观察与动作配对的数据，用于训练或微调策略。

### 必要术语

- 三维引导：告诉生成模型机器人将怎样运动的空间信息；可以简单到夹爪轨迹的图像投影，也可以是完整仿真场景。
- 因果自回归：根据当前及过去的信息逐段生成后续画面；让新动作能够影响接下来看到的结果。
- 蒸馏：让模型用更少的计算步骤近似原来的生成过程；本文用它降低视频生成延迟。
- OMP：从一次示范得到多条轨迹，再配上逼真画面；负责把模拟交互转成策略训练数据。

## 证据

据摘要，预训练数据超过 5,000 小时，覆盖七种机器人平台及人手。每段视频蒸馏至四步去噪后，支持 24 fps 的实时 VR 遥操作。在三个桌面任务和两个移动任务上，基线策略的真机平均成功率为 18%，使用 OMP 数据训练或微调后达到 66%。摘要未列各任务成绩、试验次数及基线训练数据规模。

## 局限

真机结果支持 OMP 整套数据生成流程有效，但还不能分清收益有多少来自布局变化、失败重规划或逼真的画面。实时生成速度也无法说明接触过程有多准确。

- **判断**：值得精读 OMP 的轨迹验证和数据配对流程，这部分最能解释一次示范怎样变成可用于真机学习的经验。

## 研究关联

一次示范中最值得复用的可能是完成任务的操作逻辑。把它写成能重新规划的程序，就可以主动改变物体布局，再为每条可行轨迹生成对应画面，扩大训练数据覆盖的情形。

### 下一步读哪里

先查任务程序从示范中获得哪些信息、成功如何判定，再看物理引擎和视频模型对物体运动的分工，以及相同轨迹配不同渲染方式时的真机对照。

- **概念**：智能体 Agent 世界模型 机器人学习 具身智能评测与基准
- **筛选分数**：38
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-27/MoRA-World A World Robots Can Practice In.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that combines video generation with explicit 3D guidance ranging from projected gripper trajectories to full simulated scenes. Given this guidance and initial images, a video model built on MiniMax H3 predicts how objects in the scene respond to the robot's actions and renders synchronized head and wrist views. A shared action space for cross-embodiment control lets us pretrain MoRA-World on over 5,000 hours of manipulation video spanning seven robot platforms and human hands. A 3D viewpoint memory helps preserve scene details across revisits. We adapt the pretrained model for causal autoregressive generation and distill it to four denoising steps per video chunk, enabling live VR teleoperation at 24 fps. In closed-loop evaluation, a policy acts on the rendered views, and a physics engine updates the scene in response. For policy learning, we introduce One $\rightarrow$ Many $\rightarrow$ Photorealistic (OMP). A coding agent translates a single demonstration into a task program that plans motions for new layouts and replans after failures. OMP pairs each trajectory verified in simulation with observations rendered by MoRA-World. Across three tabletop and two mobile tasks, mean real-robot success rose from 18% for the baseline policies to 66% for policies trained or fine-tuned with OMP data. We hope this hybrid approach paves the way for robot learning at scale, turning limited real-world experience into a rich diversity of simulated interactions for policy learning and evaluation.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.40964v1
- Authors: Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu
- Published: 2026-12-24T13:25:18Z
- Age days: 2

</details>
