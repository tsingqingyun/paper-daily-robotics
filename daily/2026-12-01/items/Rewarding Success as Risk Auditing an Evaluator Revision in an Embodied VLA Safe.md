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
url: "https://arxiv.org/abs/2611.39445v1"
published: "2026-11-29T08:14:19Z"
age_days: 1
score: 35
created: 2026-12-01
concepts: ["多模态基础模型", "视觉语言动作模型 VLA", "具身智能评测与基准"]
---

# Rewarding Success as Risk: Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard

> [!summary] 这篇论文到底做了什么（基于摘要）
> 这篇 VLA-Arena 审计发现，旧版评测器会把静止物体判成跌落，并在任务成功时才扣这笔安全分。固定同一批轨迹换版本重算，两种策略的安全成本排序随之反转。

## 问题

榜单用累计安全成本给视觉语言动作策略排序，默认不同提交遵循同一套计分规则。但评测代码会随版本变化。如果跌落判定本身有误，且只在任务成功时计费，完成任务更多的策略也可能多背一笔并不存在的风险。

### 用一个例子理解

理解用例（非论文实验）。给两台虚拟机器人同样的任务，一台完成任务，一台没完成，旁边的杯子始终没动。若程序误读杯子的初始位姿，两条轨迹都会出现跌落标记，但旧规则只向完成任务的那条计费。固定两条轨迹重新计分，就能观察这笔成本是否随判定修正而消失。

## 创新点或方法

先让机器人全程不动，检查 Fall 跌落判定是否仍被触发，再追查判定用的参考位姿。动态套件在重置时覆盖了参考偏航角，比较时还用错了四元数分量顺序。静态套件的资产生成高度设高了约 7 厘米。随后固定已经生成的动作轨迹，分别用旧版、当前版及去掉 Fall 项的旧版计分。审计无需训练策略，变化发生在推理轨迹的计分阶段。

### 方法如何工作

1. 运行不会动的策略，记录各物体的跌落标记，建立误报对照。
2. 检查生成位姿和比较逻辑，解释静止物体为何会被标记。
3. 固定轨迹换版本并单独去掉 Fall 项，测出排名对这笔成本的依赖。
4. 用静止对照的每次成功收费量乘以成功次数，在 L1 检验预测。

### 必要术语

- Fall 判定：根据物体状态判断是否跌落；它的误报进入累计安全成本。
- 参考位姿：供后续比较的位置和朝向；参考值或分量顺序错误会让静止物体看起来发生了变化。

## 证据

据摘要，静止策略在旧版触发了 86.7% 的茶壶物体试次及全部 1,950 个静态物体试次，误报覆盖 8 个含 Fall 的评测单元中的 5 个。当前版在 5,720 个物体试次中零报跌落。DynamicObstacles L0 的同轨迹重算在新种子上复现了排序反转，π₀ 与 SmolVLA 的成本差在两版分别为 2.44 和 −14.22。旧版只去掉 Fall 项后，差值为 −0.15，95% 区间为 [−0.34, 0.05]。预注册 L1 测试中，三种策略的实际与预测 Fall 成本之比为 1.017–1.074。这些对照把所测轨迹上的排序差定位到了计分规则。

## 局限

摘要的审计覆盖榜单环境和所测版本，无法据此判断真机安全。摘要称 30 条榜单记录里有 26 条与旧版评测器家族兼容。我会核查版本指纹能把多少记录落实到实际运行的提交。

- **判断**：值得读到参考位姿的错误定位和同轨迹去项实验，这两处交代了判定缺陷怎样传导到排行榜。

## 研究关联

遇到安全指标和任务成功高度绑定时，可以先设计一个按定义不应触发风险的对照，再拿同一批轨迹替换评测器。这样能把策略做了什么与代码怎样记账分开。

### 下一步读哪里

先查 Fall 的参考位姿在重置和比较时分别从哪里取值，再看 L0 是否逐回合对齐重算，以及 L1 如何用静止对照和成功次数预测成本。

- **概念**：多模态基础模型 视觉语言动作模型 VLA 具身智能评测与基准
- **筛选分数**：35
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-01/Rewarding Success as Risk Auditing an Evaluator Revision in an Embodied VLA Safe.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Safety leaderboards for vision-language-action (VLA) models rank policies by cumulative safety cost, treating the evaluator as fixed even though code changes across releases. We audit the VLA-Arena leaderboard and uncover a systematic defect in the Fall predicate of its released evaluator that makes safety cost rise with task success. Under a null policy that never moves the robot, the released evaluator judges 0.867 [95% CI 0.849, 0.883] of teapot object-trials and all 1,950 static-object trials as fallen across 5 of the 8 Fall-bearing cells (2 of 3 suites), while the current evaluator flags 0 of 5,720 object-trials. The cause is a mismatched reference pose: an overwritten reset-time yaw compared through a quaternion-order bug in the dynamic suite, or an asset spawn height set about 7 cm too high in the static suite. Because the released evaluator charges Fall only on task success, policies incur spurious risk penalties simply for succeeding. On identical DynamicObstacles L0 rollouts, the released and current evaluators reverse the cost order of $π_0$ and SmolVLA, replicated on fresh seeds (gap 2.44 [1.79, 3.08] versus -14.22 [-16.22, -12.28]). Removing the Fall term alone collapses the released-evaluator gap to -0.15 [-0.34, 0.05]. In a pre-registered out-of-sample DynamicObstacles L1 test, the null-policy charge per success predicts the released Fall cost of three policies from their success counts (observed/predicted 1.017-1.074, all 90% lower bounds above 0.8). Version fingerprints show 26 of 30 leaderboard entries are compatible with the released evaluator family, whose commits all contain this check, and the pip-installable release and 14 of 18 forks still ship it. We will release the audit kit, including version fingerprints, a null-policy predicate probe, and same-rollout version-swap re-scoring with per-episode data, and recommend evaluator version cards.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2611.39445v1
- Authors: Penghao Jiang
- Published: 2026-11-29T08:14:19Z
- Age days: 1

</details>
