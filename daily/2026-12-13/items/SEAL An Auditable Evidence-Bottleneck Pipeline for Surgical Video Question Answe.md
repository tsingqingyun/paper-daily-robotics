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
url: "https://arxiv.org/abs/2612.17180v1"
published: "2026-12-10T17:41:55Z"
age_days: 2
score: 28
created: 2026-12-13
concepts: ["多模态基础模型"]
---

# SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering

> [!summary] 这篇论文到底做了什么（基于摘要）
> SEAL 在回答手术视频问题之前，先把与问题有关的证据整理成可检查的提示。回答模型同时看原视频和这份提示。

## 问题

手术视频问答的输入是片段和问题，例如某器械是否完成了某个动作。直接从视频和问题生成答案时，即使答案正确，也难看出模型依据了哪一处画面。事后解释可以列出听起来合理的依据，但它产生得太晚，无法参与原先那次回答。

### 用一个例子理解

理解用例（非论文实验）。输入是一段眼科手术视频和“镊子是否已经夹住组织”。系统把器械接近、组织接触等候选线索交给审查模块。若张开的镊子只能说明接近，提示就应保留这个区别，回答模型再结合原片段输出判断。

## 创新点或方法

SEAL 先把片段的视觉表示整理成结构化语义证据和面向任务的特征组。审查模块结合当前问题，在语义和特征两层判断证据是否相关、可靠、对回答有用，并输出可检查的结构化提示。生成答案时，视觉语言模型同时接收原片段和这份提示。摘要未说明证据字段、审查评分的监督来源，以及各级模块是分别训练还是一起训练。

### 方法如何工作

1. 从视频视觉表示得到语义证据和特征组，让候选依据能被分项检查。
2. 结合当前问题审查候选依据，判断哪些观察与所问事件有关、哪些有足够支持。
3. 把审查结果整理成结构化提示，让这份可查看的产物先于回答出现。
4. 用原片段和提示引导回答生成，再用数据集的问答指标评估输出。

### 必要术语

- 证据瓶颈：在输入与回答之间设置一个可检查的证据环节；本文还保留了原视频通路。
- 问题感知审查：根据具体问题判断证据用途；同一个画面细节对不同问题的分量会不同。

## 证据

摘要报告，SEAL 在 CataractVQA 和 PSI-AVA 上相对表现最强的微调基线，总体准确率最高多 7.74 个百分点，总体 F1 最高多 11.48 个百分点。摘要称收益可见于不同回答模型和输入模态，但未给出各数据集的绝对分数或两项最大增益分别出现在哪一设定。这些结果支持数据集上的答题收益。证据忠实度与临床使用效果需要各自的验证。

## 局限

回答模型仍能直接看视频，所以提示在生成前出现，只说明它有机会影响答案。我的待核查问题是，删除关键提示、加入错误提示或让提示与画面冲突时，回答分别怎么变。这关系到提示能否用来追溯某次回答的实际依据。

- **判断**：值得读到证据审查模块和证据干预实验，答题分数能说明它是否有帮助，改变提示后的答案才能检验模型怎样使用它。

## 研究关联

把可审查的提示放进生成过程，就能在固定视频和问题时改动某条证据，观察答案是否随之变化。对于既要答对、又想知道系统依据什么的任务，这比单看一份事后解释多了一个可检验的入口。

### 下一步读哪里

先查结构化提示具体可见到什么粒度，以及可靠性判断由何种标签或规则支持。再找仅看视频、仅看提示、两者一起看的对比，并核查有没有通过改动提示来测答案变化。

- **概念**：多模态基础模型
- **筛选分数**：28
- **阅读状态**：摘要讲解；仍需完整精读核查证据与局限
- **精度升级**：[选择 L1 定向核查或 L2 完整精读](../../../deep-reading/README.md)


`python3 scripts/start_ai_deep_read.py --vault "." --note "30_Updates/2026-12-13/SEAL An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answe.md" --level full`

<details>
<summary>原始摘要与来源</summary>

### 原始摘要

Surgical scene understanding is essential for training junior surgeons and supporting decision-making in surgical robotics. Advances in multimodal large language models (MLLMs) have driven the development of surgical video question answering (VQA). However, existing methods typically map a video-question pair directly to an answer through a single black-box forward pass, leaving visual evidence selection, evidence auditing, and reasoning hidden within opaque internal representations. Post-hoc explanations may expose plausible evidence after prediction, but they neither verify whether a correct answer is grounded in faithful evidence nor allow audited evidence to guide answer generation. To address this problem, we propose SEAL (Surgical Evidence Auditing pipeLine), an explicit evidence-bottleneck pipeline that decomposes the video-to-answer process into three auditable stages. First, we transform the original visual representations of surgical video clips into structured semantic evidence and task-specialized feature groups. Next, a question-aware evidence auditing module audits this evidence at both the semantic and feature levels, assessing the relevance, reliability, and feature utility of each piece of evidence for the current question and generating an inspectable structure cue. Finally, the VLM generates answers under the joint guidance of the visual clip and the audited structure cue. The structure cue is produced before the answer and directly participates in answer generation. Experiments on CataractVQA and PSI-AVA show that SEAL consistently improves overall performance, outperforming the strongest fine-tuned baselines by up to 7.74 percentage points in Overall Accuracy and 11.48 percentage points in Overall F1, while remaining effective across different answer models and input modalities, demonstrating its applicability to different surgical datasets and question taxonomies.

### 来源

- Source: arXiv Daily - Frontier Embodied AI Robotics Papers
- URL: https://arxiv.org/abs/2612.17180v1
- Authors: Naixuan Huang, Huihui Fang, Ziyuan Yang, Si Yong Yeo, Zhiqi Shen
- Published: 2026-12-10T17:41:55Z
- Age days: 2

</details>
