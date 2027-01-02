---
id: "model-retirement-migration"
site: "ai"
cat: "B"
title: "模型下线迁移"
title_en: "Model Retirement Migration"
summary: "模型或 API 下线会让旧项目无法复现；需要提前导出结果、Prompt。"
summary_en: "Model or API retirement breaks reproducibility; export results, prompts, seeds and parameters early and evaluate replacement models for differences."
level: "brief"
tags:
  - "模型下线迁移"
  - "workflow"
  - "ai"
tags_en:
  - "Model Retirement Migration"
  - "workflow"
  - "ai"
alias:
  - "模型下线迁移"
  - "Model Retirement Migration"
order: 830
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
content_type: "howto"
---

::: zh
模型或 API 下线会让旧项目无法复现；需要提前导出结果、Prompt、种子与参数，并准备替代模型做差异评估。

```image
{"src": "assets/images/new-model-retirement-migration-zh.svg", "alt": "「模型下线迁移」三个关键点的结构示意：在服务条款或公告中关注 deprecation 与 su等。", "alt_en": "Structure diagram for Model Retirement Migration: three checkable points on this page.", "caption": "本页结构图：把「模型下线迁移」拆成三个可核对要点。", "caption_en": "Page diagram: Model Retirement Migration in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

在服务条款或公告中关注 deprecation 与 sunset 日期；保存原始音频、MIDI、分轨与元数据，而不只是平台链接；替代模型要重跑基准片段，记录音色、结构与许可差异。

## 工作流做法

为一个旧项目做迁移包：原始生成、提示、种子、参数与 3 条基准片，再用新模型重跑比较。把「模型下线迁移」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

「模型下线迁移」涉及模型版本、平台条款与人工判断；任何一次成功输出都不能替代下一次核验。

相关条目：[种子复现实测](../lab-seed-repeatability/) 与 [MIDI 生成模型](../model-midi-ai/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Model or API retirement breaks reproducibility; export results, prompts, seeds and parameters early and evaluate replacement models for differences.

```image
{"src": "assets/images/new-model-retirement-migration-en.svg", "alt": "Structure diagram for Model Retirement Migration: three checkable points on this page.", "alt_en": "Structure diagram for Model Retirement Migration: three checkable points on this page.", "caption": "Page diagram: Model Retirement Migration in three checkable points.", "caption_en": "Page diagram: Model Retirement Migration in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Watch terms and announcements for deprecation and sunset dates. Keep original audio, MIDI, stems and metadata, not just platform links. Rerun benchmark clips on replacements and log tone, structure and licence differences.

## Workflow

Build a migration pack with originals, prompts, seeds, parameters and three benchmarks, then rerun with a replacement. Before adding Model Retirement Migration to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Model Retirement Migration depends on model version, platform terms and human judgement; one good output never replaces the next verification.

Related entries: [Seed Reproducibility Test](../lab-seed-repeatability/) and [Symbolic MIDI Generation](../model-midi-ai/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
