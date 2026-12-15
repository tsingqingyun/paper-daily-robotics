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
url: "https://arxiv.org/abs/2612.18396v1"
published: "2026-12-11T12:01:04Z"
age_days: 3
score: 28
created: 2026-12-15
concepts: ["机器人学习"]
---

# $Σ$-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration

> [!summary] 这篇论文到底做了什么（基于摘要）
> Σ-0 把不同设备采集的示范统一成身体各部位实际到达的位置和姿态，让机器人可以混合学习人类动作、不同遥操作系统和公开数据。执行时再由同一个全身控制器把预测动作落到机器人身上。

## 问题

同一个拿杯动作，在不同系统里可能记录成完全不同的控制指令。UMI 一类几何接口要求机器人复现采集端的夹爪和腕部相机配置，SONIC 的动作 token 又依赖特定机器人与控制器组合。硬件或控制器一变，已有数据就难以直接合并，尤其是需要手指、手腕和躯干协调的操作。

### 用一个例子理解

理解用例（非论文实验）输入一段人类拿杯视频的动作追踪记录和一段机器人遥操作记录，分别提取手腕姿态、指尖位置及身体运动。策略据此学习如何伸手并合拢手指，执行时由统一控制器协调躯干和双手完成拿杯。

## 创新点或方法

Σ-0 改用示范者实际做出的动作作为学习目标。机器人数据从实测状态计算头部、身体根部、手腕的位姿和十个指尖的位置，人类数据则从动作追踪中取得对应信息。训练时强调指尖在场景中实际操作的位置，弥补简化身体描述带来的信息损失。推理时策略分段预测动作，系统在存在推理和跟踪延迟的情况下连续执行这些片段，所有任务和数据来源共用一个固定的全身控制器。摘要没有说明片段如何衔接。

### 方法如何工作

1. 从实测机器人状态或人体运动记录提取对应身体部位的几何信息，使不同来源有共同的学习目标。
2. 把指尖放回实际操作场景中进行监督，让策略学到接触位置，减少只模仿整体姿势造成的偏差。
3. 用合并后的示范训练策略，使它能够预测一段连续的身体与手部运动。
4. 部署时将预测片段交给固定的全身控制器连续跟踪，处理推理和执行之间的时间差。

### 必要术语

- 正向运动学：根据关节状态和身体结构计算各部位的位置与朝向，本文用它从机器人记录生成几何标签。
- 根部位姿：描述身体整体所在位置和朝向的参考量，用来表达全身运动。
- 动作片段：一次预测接下来一段时间的运动，本文需要让相邻片段在延迟下仍能连续执行。
- 分布内评测：测试条件与已有训练数据覆盖的条件相近，用来与初始数据未见物体上的表现区分。

## 证据

据摘要，在 3 项本地 G1 任务上，加入人类示范和第二种遥操作数据后，分布内平均成功率从 53.3% 升至 83.3%，在初始遥操作数据未见过的物体上从 8.3% 升至 61.7%。只用公开示范训练的策略，在 5 项评测任务上成功率为 65%—100%，其中一项只评测较长分拣流程的第一阶段。摘要未逐项说明真机与仿真设置。

## 局限

作者明确承认这种几何描述会丢失信息。我会特别核查需要精细控制接触力的任务是否仍然适用。另外，两种新增数据同时加入，现有数字无法区分数据量、来源多样性和表示方式各自的贡献。初始数据未见过的物体，也可能出现在新增示范中。

- **判断**：值得精读示范标签的构造和执行细节，尤其要看作者怎样让简化后的指尖与身体轨迹足以驱动真实操作。

## 研究关联

合并异构示范前，可以先找出不同采集系统都能可靠测量、又直接决定任务成败的量。抓取时，指尖最终落在物体哪里往往比采集设备发送了什么指令更容易跨系统比较。

### 下一步读哪里

先查不同来源的坐标系怎样对齐、指尖位置如何监督，再看连续执行怎样补偿延迟。实验部分优先核查等数据量对照，以及新增示范是否覆盖测试物体。

- **概念**：机器人学习
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-15/$Σ$-0 Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Humanoid demonstrations now come from diverse sources, including teleoperation through different whole-body controllers, wearable human motion capture, and public online datasets. However, existing interfaces tie each demonstration to how it was collected: hardware-matched geometric interfaces such as UMI transfer across robots only when the capture gripper and wrist camera are replicated on the robot, while controller-native interfaces such as SONIC's motion tokens are tied to their source robot-controller configuration and require frequent re-adaptation as that configuration changes. This limits direct pooling of demonstrations across systems. To address this limitation, we present $Σ$-0, which learns from achieved geometry: head, root, and wrist poses and ten fingertip positions, computed from measured states by forward kinematics or from human motion tracking. Each source provides these labels without matching hardware or converting data into a controller's action space. To make such lossy labels sufficient, $Σ$-0 supervises fingertips where they act in the scene and executes predicted chunks continuously under inference and tracking delays, using one whole-body controller fixed across all tasks and sources. On three local G1 tasks, adding human demonstrations and a second teleoperation source raises mean success from 53.3% to 83.3% in distribution and from 8.3% to 61.7% on objects unseen in the initial teleoperation pool. Policies trained entirely on public demonstrations achieve 65-100% success across five evaluated tasks, including the first stage of a longer sorting sequence. These results show that dexterous whole-body demonstrations can be reused across collection systems without matching hardware or controllers.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.18396v1
- Authors: Sheng Yin, Rui Li, Jiabao Tang, Yingzhu Wang, Hanfang Liang, Qingyao Xu, Zibo Zhou, Jiayue Du, Weixin Li, Yue Hu, Yunhong Wang, Siheng Chen
- Published: 2026-12-11T12:01:04Z
- Age days: 3

</details>
