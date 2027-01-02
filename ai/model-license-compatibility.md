---
id: "model-license-compatibility"
site: "ai"
cat: "G"
title: "模型许可兼容矩阵"
title_en: "Model License Compatibility Matrix"
summary: "AI 音乐管线常串联多个模型与音源资产，每个组件的许可条款不同。"
summary_en: "AI music pipelines chain models and sound assets under different licences; check commercial use, attribution, derivatives and redistribution for each component."
level: "brief"
tags:
  - "模型许可兼容矩阵"
  - "rights"
  - "ai"
tags_en:
  - "Model License Compatibility Matrix"
  - "rights"
  - "ai"
alias:
  - "模型许可兼容矩阵"
  - "Model License Compatibility Matrix"
order: 805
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
AI 音乐管线常串联多个模型与音源资产，每个组件的许可条款不同，需要逐项检查商用、署名、衍生与再分发条件。

```image
{"src": "assets/images/new-model-license-compatibility-zh.svg", "alt": "「模型许可兼容矩阵」三个关键点的结构示意：“开源代码”与“开放权重”是两套许可，代码许可不自动覆盖等。", "alt_en": "Structure diagram for Model License Compatibility Matrix: three checkable points on this page.", "caption": "本页结构图：把「模型许可兼容矩阵」拆成三个可核对要点。", "caption_en": "Page diagram: Model License Compatibility Matrix in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

“开源代码”与“开放权重”是两套许可，代码许可不自动覆盖模型权重；禁止商用、只限研究或需单独授权的模型，不能进入商业交付链；数据集与训练音频的许可可能额外限制输出用途。

## 工作流做法

为管线画一张表，列出每个模型、权重、音源与插件的许可、商用条件、署名要求与核对日期。把「模型许可兼容矩阵」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

「模型许可兼容矩阵」的自动化只能减少重复劳动，不能替代权利核查、听审与对最终交付负责的人。

相关条目：[第 13 课 · 授权地图：模型权重、训练数据、输出权属与平台条款](../lab-l13-licence-map/) 与 [MusicGen](../model-musicgen/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
AI music pipelines chain models and sound assets under different licences; check commercial use, attribution, derivatives and redistribution for each component.

```image
{"src": "assets/images/new-model-license-compatibility-en.svg", "alt": "Structure diagram for Model License Compatibility Matrix: three checkable points on this page.", "alt_en": "Structure diagram for Model License Compatibility Matrix: three checkable points on this page.", "caption": "Page diagram: Model License Compatibility Matrix in three checkable points.", "caption_en": "Page diagram: Model License Compatibility Matrix in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Open-source code and open-weight licences differ; code terms do not automatically cover weights. Models restricted to research or non-commercial use cannot enter a commercial delivery chain. Dataset and training-audio licences may add limits on outputs.

## Workflow

Draw a pipeline table listing each model, weight file, asset and plugin with licence, commercial terms, credit and review date. Before adding Model License Compatibility Matrix to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Model License Compatibility Matrix can reduce repetitive work but cannot replace rights checks, listening tests or the person accountable for delivery.

Related entries: [Lesson 13 · Licence Map: Model Weights, Training Data, Output Ownership and Platform Terms](../lab-l13-licence-map/) and [MusicGen](../model-musicgen/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
