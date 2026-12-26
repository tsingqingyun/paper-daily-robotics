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
url: "https://arxiv.org/abs/2610.32459"
published: "Fri, 25 Dec 2026 00:00:00 -0500"
age_days: 0
score: 27
created: 2026-12-26
concepts: ["具身智能评测与基准"]
---

# MDMR-Bench: A Multi-Dimensional Benchmark for Multi-Reference Image Generation

> [!summary] 这篇论文到底做了什么（基于摘要）
> MDMR-Bench 检查图像生成模型能否按文字要求，从多张参考图中选对元素、转移指定属性，并保留正确关系。它把成图要求拆成整体问题和逐项可核对的小问题，让人看出模型具体漏了哪条指令。

## 问题

多参考图生成经常要求模型同时处理多个来源，例如保留一张图里的主体，只借用另一张图里的材质。成图即使整体自然，也可能把属性给错对象，或漏掉参考图中的某个元素。已有评测覆盖的能力维度有限，只给整体分数也很难区分模型究竟是提取失败、组合错误，还是没理解指令里的关系。

### 用一个例子理解

理解用例（非论文实验）：输入一张自行车照片、一张格纹布照片，要求保留车架造型，只把格纹用在车座上。模型生成新图后，先检查整车是否符合要求，再逐项核对车架是否保留、车座是否出现指定格纹、格纹有没有蔓延到车轮。

## 创新点或方法

作者先按完成任务需要的能力划分测试子集，覆盖常见的实体融合与属性迁移、从单图提取多个元素、信息图修改，以及需要较多视觉推理的生成。接着为成图设置两层检查项，整体问题判断任务是否完成，细项逐条检查具体要求。论文主要改变评测方式，摘要没有介绍新的生成模型训练方法，也未说明由谁回答检查项。

### 方法如何工作

1. 按任务需要的能力组织测试子集，让元素提取、属性迁移和视觉推理等难点可以分别观察。
2. 把参考图和文字指令交给待测模型，取得成图，作为后续各项判断的共同对象。
3. 用整体问题检查成图是否完成主要任务，再用原子问题逐条核对局部要求，留下具体错误记录。
4. 按任务维度比较不同模型的表现，查看失败集中在哪里。各项权重与汇总公式摘要未说明。

### 必要术语

- 实体融合：把不同参考图中的对象组合到同一张成图里；用来考查模型能否保留指定对象并正确组合。
- 属性迁移：把来源图中的颜色、材质等特征应用到指定目标；用来检查模型是否分清属性来源和接收对象。
- 原子级问题：一次只核对一项具体要求的问题；用来定位整体评分难以揭示的遗漏或误改。

## 证据

摘要称，作者用 MDMR-Bench 测试了开源和闭源模型，能按不同维度分析表现与失败模式。未提供模型名称、分项得分、排名或与人工评价的一致性数据。因此可以了解这套评测能问哪些问题，还无法判断哪类模型更强，或清单评分比整体评分可靠多少。

## 局限

我会特别核查细项之间的依赖关系。若主体根本没有生成，颜色、纹理、位置可能一起失分，同一个错误就会被重复计入。摘要没有说明这种情况如何处理。

- **判断**：如果要设计多条件生成评测，值得细读清单实例和计分规则。仅凭摘要还不适合据此选择生成模型。

## 研究关联

对于包含多项约束的生成任务，值得把“该改变什么”和“必须保留什么”分别写进评分清单。这样就能区分没有完成编辑和编辑时误改了其他内容，后续改进方向也更明确。

### 下一步读哪里

先找同一道题的文字指令、参考图与完整清单，检查每一项能否从成图独立判定。再核查整体项和细项如何合分、谁来评分，以及是否用人工判断检验可靠性。

- **概念**：具身智能评测与基准
- **筛选分数**：27
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-26/MDMR-Bench A Multi-Dimensional Benchmark for Multi-Reference Image Generation.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

arXiv:2610.32459v2 Announce Type: replace Abstract: Image generation models have rapidly advanced, with many models now supporting generation conditioned on multiple reference images and textual instructions. Such models enable a wide range of applications, including entity fusion and attribute transfer across images. However, existing benchmarks for multi-reference image generation rely on limited evaluation dimensions and fail to capture the diverse challenges of the task. To address this limitation, we propose MDMR-Bench, a Multi-Dimensional benchmark for Multi-Reference image generation. MDMR-Bench is organized around representative capability settings and consists of multiple evaluation subsets spanning diverse dimensions of multi-reference image generation, including (1) common entity fusion and attribute transfer, (2) multi-element extraction from a single image, (3) infographic manipulation, and (4) visual reasoning-intensive generation. This design enables systematic analysis of model capabilities and failure modes across different challenge dimensions. Furthermore, to achieve more reliable and interpretable evaluation, we introduce a checklist-based evaluation protocol that decomposes generation quality into fine-grained evaluation aspects. Instead of relying solely on holistic scoring, our framework uses structured checklists composed of both global-level and atomic-level queries, enabling more diagnostic assessment of model performance. By benchmarking both open-source and proprietary models, we demonstrate that MDMR-Bench provides fine-grained insights into model performance across different dimensions. The dataset and code are publicly available.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2610.32459
- Authors: Bowen Zheng, Jintao Lin, Changheng Yi, Haoran Yang, Binxiao Huang, Chenyang Lei, Rui Liu, Xihui Liu
- Published: Fri, 25 Dec 2026 00:00:00 -0500
- Age days: 0

</details>
