---
type: daily-update
tags: [update, ai, embodied-ai]
format_version: 2
evidence_level: abstract
created: 2026-12-28
---

# 2026-12-28 AI Embodied Intelligence Update

> [!summary] 30 秒结论
> 优先阅读建议：今天优先看一个问题：当 AI 能反复尝试时，怎样让反馈真正指向我们想要的改进？首读 FDFO，弄懂为什么比较两张相似图片，就能指导整条生成轨迹的训练。再读 FrontierCS 2，看看如何用真实代码和隐藏工作负载检验智能体的改进是否可靠。若关注机器人部署，可以留意 Ash，但目前只有标题，值得追查的是仿真技能如何适配真机，以及有限显存下实际运行了哪些模块。
> **趋势**：前五篇的共同线索：FDFO 和 FrontierCS 2 都让系统在尝试过程中获得反馈，也都暴露了单一分数的盲区。前者发现奖励提高时图像多样性仍会下降，后者发现平均性能超过原作者的代码仍可能在个别输入上失效。

- **规模**：1742 个候选 → 7 篇入选；回填 0 篇
- **主题**：具身智能评测与基准 4、AI 核心知识地图 2、世界模型 2、多模态基础模型 2、智能体 Agent 2、机器人学习 1
- **源异常**：1
- **阅读方式**：先看 5 篇必读的结论与启发，点开单篇看方法和依据；需要进一步核查时进入 [L1 / L2 精读](../../deep-reading/README.md)

## 必读 5 篇

### 1. [Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators](items/Finite%20Difference%20Flow%20Optimization%20RL%20Post-Training%20for%20Flow-Based%20Image%20Genera.md)

> FDFO 让图像生成器从同一份噪声出发画两张略有不同的图，再根据哪张得分更高，把各步生成方向往更好的那张拉。这样连人类二选一的偏好都能直接用来训练。

- **能借鉴什么**：当评分器只能给分、无法提供梯度时，可以先想办法让两个候选结果共享大部分生成条件。这样比较出来的差异更集中，也更容易提取可用的学习信号。
- **值得读吗**：值得细读算法和消融，尤其要理解为什么一个有偏但稳定的更新方向，实际训练起来可能胜过精确反传。

<details><summary>实验依据</summary>

摘要中的实验使用 Stable Diffusion 3.5，对比 Flow-GRPO。两者都容易优化 PickScore，但在更难的图文一致性奖励及组合奖励上，FDFO 达到了对手未达到的水平。独立的 OneIG-Bench 和 HPSv2 评测也支持其优势，材料未给具体分差。人工偏好实验用 SD 3.5 Medium 加 LoRA，在单节点上标注 3,200 对图片，训练与标注共约 4 小时、50 轮，展示了个人审美适配的可行性。

</details>

### 2. [Delete the Paper, Beat the Authors: Introducing FrontierCS 2](items/Delete%20the%20Paper%2C%20Beat%20the%20Authors%20Introducing%20FrontierCS%202.md)

> FrontierCS 2 从论文作者的代码库里删掉核心贡献，让智能体自己补回来，再用原作者的实现检验它能否做得更好。最难的一关是改进必须经得住每个隐藏测试的检查。

- **能借鉴什么**：设计智能体评测时，值得把开发反馈、最终选版和隐藏验收分开。尤其对有质量底线的加速任务，应同时报告平均收益和最差输入是否达标，否则很容易把局部退化算成整体进步。
- **值得读吗**：值得精读任务构造和失败案例，尤其是平均表现更好却未通过的补丁，它们比榜首排名更能说明研发评测该怎么设计。

<details><summary>实验依据</summary>

据摘要，公开集有 48 项任务，覆盖 13 个计算机领域，每项限时 5 小时。榜单评测了 20 个模型及其配套工具，每项运行一次。Claude Opus 5.5 通过 28 项（58%），两款 Gemini 4 各通过 26 项。能力指数前三名仅差 0.6 分，落在自助抽样区间内。SVG-EAR 视频注意力任务尤其说明问题，GPT-6 Astra 在所有片段上都更快，平均画质也更好，却只通过 48 项检查中的 43 项，因两个片段的画质未达标而失败。

</details>

### 3. [Ash drives a real robot arm from an 8 GB Jetson, with skills learned in simulation](items/Ash%20drives%20a%20real%20robot%20arm%20from%20an%208%20GB%20Jetson%2C%20with%20skills%20learned%20in%20simulati.md)

> 标题称，Ash 用一台 8 GB 的 Jetson 驱动真实机械臂，所用技能来自仿真学习。最值得弄清的是，仿真里学到的能力如何在这台设备上转化为真实动作。

- **能借鉴什么**：这条线索提醒我们，评估机器人端侧部署时要同时追踪两件事。策略在真实环境中能否完成任务，以及从传感器输入到动作输出是否赶得上控制周期。即使模型能装进设备，后一项也需要单独测量。
- **值得读吗**：先作为真机部署案例收藏，拿到系统架构和实测数据后再决定是否深入，现有标题不足以判断方法创新。

<details><summary>实验依据</summary>

唯一依据是标题中的 8 GB Jetson、真实机械臂和仿真学习经历。这能支持作者报告过真机运行，但没有具体任务、试验次数、成功率、控制频率、内存峰值或对照方案。8 GB 是设备规格，不能当作模型实测内存占用，也无法据此判断是否完全离线运行。

</details>

### 4. [AI in science: 5 existential questions, answered](items/AI%20in%20science%205%20existential%20questions%2C%20answered.md)

> 文章以科研机器人 Adam 研究酵母遗传学的经历开场，想讨论 AI 能独立承担多少科学工作。现有摘要在介绍 Adam 产生了什么成果之前就截断了，标题所说的五个问题也没有展开。

- **能借鉴什么**：判断 AI 科学家是否真的能独立工作，可以追问一个具体问题：如果实验结果与预期相反，接下来做什么由谁决定？把这一步的决策记录找出来，通常比罗列它能操作多少种设备更有助于判断自主程度。
- **值得读吗**：适合把开头当作理解科研自动化的引子，若要学习自主实验系统的工作机制，应先补齐 Adam 案例及其原始研究依据。

<details><summary>实验依据</summary>

据摘要，Adam 在 2000 年代中期接受了酵母遗传学研究任务。作者对其表现给出正面评价，但材料恰好在介绍产出时中断。没有可核查的发现内容、验证方式、人工参与程度、对照组或效率指标。能确定的是文中介绍了实体科研机器人，无法据此量化它的自主研究能力。

</details>

### 5. [How teams across MIXI build software with Codex](items/How%20teams%20across%20MIXI%20build%20software%20with%20Codex.md)

> MIXI 把 Codex 用在手游测试和团队工具开发上。摘要中最具体的案例是一位没有编程经历的员工，花了约一周把机器人和传感器接起来用于试验。

- **能借鉴什么**：值得尝试的做法是把早期需求缩小到一个可以当场验证的行为。例如先验证系统能否收到传感器事件，再决定是否投入资源做完整工具。这样需求提出者可以更早发现自己的设想哪里不成立。
- **值得读吗**：适合快速浏览案例，重点找普通员工如何验证代码和获得工程支持的细节，现有信息不足以作为团队生产率的量化依据。

<details><summary>实验依据</summary>

据摘要，MIXI 有多个团队使用 Codex，应用包括移动游戏测试和工具构建。唯一具体的时间信息是，一名此前没有写过代码的员工在约一周内完成了用于试验的机器人与传感器连接。没有传统开发耗时、参与人数、测试覆盖率、缺陷检出率或上线后的可靠性数据，因而不能计算效率提升幅度。

</details>

## 扫读 2 篇

- [AI taught robots to think. Now they need to learn to move.](items/AI%20taught%20robots%20to%20think.%20Now%20they%20need%20to%20learn%20to%20move..md) — 《Learn to Move》讨论机器人为什么能想出正确的操作步骤，却经常做得慢、做不稳。作者主张让机器人用自己的身体反复练习具体任务，补上仅靠理解指令和观看人类示范难以获得的执行经验。
- [Open, Standardized Reporting for the EU AI Office’s Harmful Manipulation Evaluations](items/Open%2C%20Standardized%20Reporting%20for%20the%20EU%20AI%20Office%E2%80%99s%20Harmful%20Manipulation%20Evaluat.md) — 《Open, Standardized Reporting》关注欧盟 AI 办公室如何公开、统一地报告 AI 有害操纵评测结果。标题指明了报告方式这个切入点，但没有透露具体方案。

## 其余存档 0 篇

无。

<details>
<summary>运行信息与信息源状态</summary>

- 候选数量：1742
- 入选条目：7
- 回填已见条目：0
- 最高分论文：Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators
- 最高分论文发布时间：Sun, 13 Dec 2026 01:00:00 -0800
- 主要技术对象分类：具身智能评测与基准 4、AI 核心知识地图 2、世界模型 2、多模态基础模型 2、智能体 Agent 2、机器人学习 1
- 信息源错误：0
- 自动恢复信息源：1

### 自动恢复信息源

- arXiv Daily - Frontier Embodied AI Robotics Papers: primary failed: HTTP Error 429: Unknown Error (after 1 attempts); recovered via 4/4 configured fallback feeds

</details>
