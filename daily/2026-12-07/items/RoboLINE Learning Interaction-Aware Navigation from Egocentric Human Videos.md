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
url: "https://arxiv.org/abs/2612.06297v1"
published: "2026-12-03T18:57:03Z"
age_days: 3
score: 28
created: 2026-12-07
concepts: ["多模态基础模型", "世界模型", "机器人学习", "具身智能评测与基准"]
---

# RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos

> [!summary] 这篇论文到底做了什么（基于摘要）
> RoboLINE 让人形机器人一边走向目的地，一边及时朝向说话的人，即使声源与目的地无关。它从人类第一视角视频学习什么时候看向说话者，把这条指令和导航分开，再将学到的动作适配给机器人。

## 问题

在多人场景里，机器人可能需要向前走，同时回应侧面突然开口的人。单独研究社交导航或对话交互，覆盖不了这两个目标同时出现时的动作需求。人类视频里，为了转弯而改变朝向和听见声音后主动转头混在一起。多人音视频变化难模拟，而人和机器人的身体与安全约束不同，直接照搬示范也有问题。

### 用一个例子理解

理解用例（非论文实验）。机器人正沿走廊去前台，右侧有人开口。相机与空间音频提供人物位置和声源线索，系统输出一条及时朝右的 Look 指令，同时保留前台作为导航目标，最后由人形控制器生成兼顾行走和朝向的动作。

## 创新点或方法

直接模仿人类朝向变化，会把导航转向和看说话者学进同一动作。RoboLINE 将三维场景实体感知与空间音频结合，预测何时朝向当前说话者，并以带时序的 Look 控制表达，让导航继续围绕目的地进行。学习阶段，人类第一视角多人视频提供视听示范，随后通过从真实数据到仿真的强化学习和动作重定向适配人形身体。运行时，系统流式感知并预测 Look，同时执行导航和身体动作。摘要未交代 Look 的监督标签如何取得，或两路目标冲突时控制器如何取舍。

### 方法如何工作

1. 从第一视角多人视频学习视觉实体和空间声音之间的关系，给定位当前说话者提供线索。
2. 将朝向说话者的需求表达成带时序的 Look 控制，为导航保留独立的目的地目标。
3. 通过仿真中的强化学习和重定向适配人形机器人动作，处理人与机器人约束不同的问题。
4. 运行时持续接收视听输入，更新 Look 并执行身体动作，使行进中也能回应说话者。

### 必要术语

- 第一视角视频：从示范者自身视角记录场景；在本文中提供行进期间自然发生的多人视听互动。
- Look 控制：带时序的朝向指令；在本文中单独表达何时朝向说话者。
- 动作重定向：把一种身体的动作映射到另一种身体；在本文中用于适配人类运动和人形机器人。

## 证据

摘要报告，在未见过和零样本场景中，RoboLINE 在无碰撞到达、路径效率和及时朝向说话者方面达到作者所称的最先进水平。摘要还报告单 GPU 上感知速度为 10 FPS，视线预测耗时低于 100 毫秒，生成每段 2 秒动作耗时 0.45 秒。摘要未列对比方法、各任务指标数值、及时朝向的判定窗口和测试场景配置，也没说明各结果来自仿真还是真机。模块耗时只能说明所列计算环节的速度。

## 局限

我会核查总体比较能否归因于 Look 解耦，还是同时受感知和动作适配改进影响。多人重叠说话或转头与避障相冲突时的真机表现，也需要结合测试条件判断。

- **判断**：值得读到 Look 与导航的接口及其消融实验，这决定了方法能否在行进目标和注意方向冲突时仍兼顾两者。

## 研究关联

当两个目标作用于同一身体却有不同时间尺度，可以分别表达它们，再交给控制层协调。这里目的地通常贯穿一段路程，说话者出现则触发短时朝向需求。把短时需求单独表达，也便于分别测到达和反应。

### 下一步读哪里

先查 Look 控制怎样编码目标和时机，接着查控制器何时允许头部或身体响应。读实验时核对反应窗口定义、零样本范围、仿真与真机的划分，以及去掉 Look 解耦后的到达与朝向指标。

- **概念**：多模态基础模型 世界模型 机器人学习 具身智能评测与基准
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-07/RoboLINE Learning Interaction-Aware Navigation from Egocentric Human Videos.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task. While existing works study social navigation or conversational interaction in isolation, we address both together and formulate this fundamental capability as interaction-aware navigation, pursuing a destination while orienting toward live speakers within a natural reaction window even when the speaker is independent of the destination. We present RoboLINE, the first multimodal framework for learning this task. Learning this capability presents three key challenges: (1) multi-person audiovisual dynamics are hard to simulate, motivating learning from egocentric multi-human videos; (2) raw human demonstrations entangle orientation changes due to navigation with spontaneous head turns; and (3) human-robot differences in physical and safety constraints prevent naive retargeting from humans to robots. RoboLINE addresses these challenges by grounding 3D entity-aware visual perception with spatial audio to forecast gaze toward active speakers as timed Look controls, decoupling speaker orientation from navigation, and adapting learned human motion into safe humanoid actions via real-to-sim reinforcement learning and retargeting. Across unseen and zero-shot scenes, RoboLINE achieves state-of-the-art collision-free arrival, path efficiency, and timely orientation toward active speakers, streaming 10 FPS perception with <100 ms gaze forecasting and 0.45 s per 2 s action chunk on a single GPU.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.06297v1
- Authors: Mingfei Chen, Amrita Mazumdar, Elie Aljalbout, Alperen Degirmenci, Shengze Wang, Claudia D'Arpino, Christian Jacobsen, Yashraj Narang, Eli Shlizerman, Shalini De Mello, Koki Nagano
- Published: 2026-12-03T18:57:03Z
- Age days: 3

</details>
