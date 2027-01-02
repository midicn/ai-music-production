---
id: "training-data-provenance-card"
site: "ai"
cat: "G"
title: "训练数据来源卡"
title_en: "Training Data Provenance Card"
summary: "记录一个 AI 模型训练数据的来源、规模、授权与处理方式。"
summary_en: "A training data provenance card records source, scale, licensing and processing of a model's training data, helping assess copyright risk and style bias"
level: "brief"
tags:
  - "训练数据来源卡"
  - "rights"
  - "ai"
tags_en:
  - "Training Data Provenance Card"
  - "rights"
  - "ai"
alias:
  - "训练数据来源卡"
  - "Training Data Provenance Card"
order: 807
links:
  - "[[glossary:latency]]"
  - "[[glossary:headroom]]"
  - "[[glossary:midi-protocol]]"
sources:
  - "相关模型、平台与工具的官方文档及许可页（截至 2027-01-02 核对）"
  - "midicn AI 音乐工坊实测、评估与核对记录（2027-01-02）"
updated: 2027-01-02
reviewed_on: 2027-01-02
next_review: 2027-04-02
freshness: current
source_level: B
content_type: "reference"
---

::: zh
记录一个 AI 模型训练数据的来源、规模、授权与处理方式，有助于评估版权风险与风格偏差，但多数模型披露有限。

```image
{"src": "assets/images/new-training-data-provenance-card-zh.svg", "alt": "「训练数据来源卡」三个关键点的结构示意：来源卡应区分公开网页、授权曲库、合成数据与用户上传等。", "alt_en": "Structure diagram for Training Data Provenance Card: three checkable points on this page.", "caption": "本页结构图：把「训练数据来源卡」拆成三个可核对要点。", "caption_en": "Page diagram: Training Data Provenance Card in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

来源卡应区分公开网页、授权曲库、合成数据与用户上传；缺失或模糊说明时，应把风险标为未知，而不是默认安全；模型卡中的“授权数据”需看是否允许模型训练与商业输出。

## 工作流做法

为候选模型做一页来源卡，至少写明数据来源、是否含受版权保护录音、许可依据与未知项。把「训练数据来源卡」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

处理「训练数据来源卡」时要保留原始生成、提示、种子与修改记录；模型升级或条款变化后，旧结论可能失效。

相关条目：[模型卡怎么读](../model-cards/) 与 [第 13 课 · 授权地图：模型权重、训练数据、输出权属与平台条款](../lab-l13-licence-map/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
A training data provenance card records source, scale, licensing and processing of a model's training data, helping assess copyright risk and style bias, though disclosure is often limited.

```image
{"src": "assets/images/new-training-data-provenance-card-en.svg", "alt": "Structure diagram for Training Data Provenance Card: three checkable points on this page.", "alt_en": "Structure diagram for Training Data Provenance Card: three checkable points on this page.", "caption": "Page diagram: Training Data Provenance Card in three checkable points.", "caption_en": "Page diagram: Training Data Provenance Card in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

A card should separate web data, licensed libraries, synthetic data and user uploads. When disclosure is vague, mark risk as unknown rather than safe. “Licensed data” in a model card must cover training and commercial output.

## Workflow

Make a one-page provenance card for each candidate listing sources, copyrighted recordings, licence basis and unknowns. Before adding Training Data Provenance Card to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Keep raw generations, prompts, seeds and edit logs for Training Data Provenance Card; a model upgrade or terms change can invalidate old conclusions.

Related entries: [Reading a Model Card](../model-cards/) and [Lesson 13 · Licence Map: Model Weights, Training Data, Output Ownership and Platform Terms](../lab-l13-licence-map/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
