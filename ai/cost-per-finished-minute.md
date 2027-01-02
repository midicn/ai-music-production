---
id: "cost-per-finished-minute"
site: "ai"
cat: "H"
title: "成品分钟成本"
title_en: "Cost per Finished Minute"
summary: "比较 AI 音乐方案不能只看单次生成价格或本地电费，还要算上废片率、人工筛选。"
summary_en: "Comparing AI music options needs more than per-generation price or local power; include rejection rate, human selection, repair and mastering to get cost per"
level: "brief"
tags:
  - "成品分钟成本"
  - "eval"
  - "ai"
tags_en:
  - "Cost per Finished Minute"
  - "eval"
  - "ai"
alias:
  - "成品分钟成本"
  - "Cost per Finished Minute"
order: 834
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
比较 AI 音乐方案不能只看单次生成价格或本地电费，还要算上废片率、人工筛选、修复与母带时间，得到“每成品分钟成本”。

```image
{"src": "assets/images/new-cost-per-finished-minute-zh.svg", "alt": "「成品分钟成本」三个关键点的结构示意：单次成本乘以生成次数只得到尝试成本，不是成品成本等。", "alt_en": "Structure diagram for Cost per Finished Minute: three checkable points on this page.", "caption": "本页结构图：把「成品分钟成本」拆成三个可核对要点。", "caption_en": "Page diagram: Cost per Finished Minute in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

单次成本乘以生成次数只得到尝试成本，不是成品成本；废片率高的模型即使便宜，也可能更贵；人工筛选与修复工时按统一时薪折算，才能跨方案比较。

## 工作流做法

用同一任务记录尝试次数、可用条数、修复分钟数与费用，算出每成品分钟成本。把「成品分钟成本」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

处理「成品分钟成本」时要保留原始生成、提示、种子与修改记录；模型升级或条款变化后，旧结论可能失效。

相关条目：[文本生成音乐模型](../text-to-music-models/) 与 [MusicGen](../model-musicgen/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Comparing AI music options needs more than per-generation price or local power; include rejection rate, human selection, repair and mastering to get cost per finished minute.

```image
{"src": "assets/images/new-cost-per-finished-minute-en.svg", "alt": "Structure diagram for Cost per Finished Minute: three checkable points on this page.", "alt_en": "Structure diagram for Cost per Finished Minute: three checkable points on this page.", "caption": "Page diagram: Cost per Finished Minute in three checkable points.", "caption_en": "Page diagram: Cost per Finished Minute in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Per-run cost times attempts is trial cost, not finished cost. A cheap model with high rejection can be more expensive overall. Convert selection and repair hours at a fixed rate for cross-option comparison.

## Workflow

For one task log attempts, usable clips, repair minutes and spend, then calculate cost per finished minute. Before adding Cost per Finished Minute to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Keep raw generations, prompts, seeds and edit logs for Cost per Finished Minute; a model upgrade or terms change can invalidate old conclusions.

Related entries: [Text-to-Music Models](../text-to-music-models/) and [MusicGen](../model-musicgen/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
