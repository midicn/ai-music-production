---
id: "reference-melody-avoidance"
site: "ai"
cat: "B"
title: "参考旋律规避"
title_en: "Reference Melody Avoidance"
summary: "用参考曲提示生成时，要避免模型直接复制受版权保护的旋律；"
summary_en: "When using a reference, avoid copying protected melody; describe range, rhythm, mode and mood, then alter motif order to lower similarity."
level: "brief"
tags:
  - "参考旋律规避"
  - "prompt"
  - "ai"
tags_en:
  - "Reference Melody Avoidance"
  - "prompt"
  - "ai"
alias:
  - "参考旋律规避"
  - "Reference Melody Avoidance"
order: 820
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
用参考曲提示生成时，要避免模型直接复制受版权保护的旋律；可通过描述音域、节奏、调式与情绪并改动机序降低相似度。

```image
{"src": "assets/images/new-reference-melody-avoidance-zh.svg", "alt": "「参考旋律规避」三个关键点的结构示意：不要上传完整商业歌曲作为风格参考并要求“一模一样”等。", "alt_en": "Structure diagram for Reference Melody Avoidance: three checkable points on this page.", "caption": "本页结构图：把「参考旋律规避」拆成三个可核对要点。", "caption_en": "Page diagram: Reference Melody Avoidance in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

不要上传完整商业歌曲作为风格参考并要求“一模一样”；把参考拆成速度、音色、节奏与情绪四类描述；生成后与原曲做旋律轮廓与音程比较，发现相似片段就重写。

## 工作流做法

用一段参考曲写“非旋律”描述，再对比生成结果与原曲的前 8 小节音程走向。把「参考旋律规避」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

「参考旋律规避」的自动化只能减少重复劳动，不能替代权利核查、听审与对最终交付负责的人。

相关条目：[旋律控制](../melody-control/) 与 [第 6 课 · 风格、配器与参考](../course-l06-reference-division/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
When using a reference, avoid copying protected melody; describe range, rhythm, mode and mood, then alter motif order to lower similarity.

```image
{"src": "assets/images/new-reference-melody-avoidance-en.svg", "alt": "Structure diagram for Reference Melody Avoidance: three checkable points on this page.", "alt_en": "Structure diagram for Reference Melody Avoidance: three checkable points on this page.", "caption": "Page diagram: Reference Melody Avoidance in three checkable points.", "caption_en": "Page diagram: Reference Melody Avoidance in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Do not upload a full commercial track demanding an exact copy. Split references into tempo, timbre, rhythm and mood descriptors. Compare melodic contour and intervals afterwards and rewrite close passages.

## Workflow

Write a non-melodic description from a reference, then compare the first eight bars' interval contour against it. Before adding Reference Melody Avoidance to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Reference Melody Avoidance can reduce repetitive work but cannot replace rights checks, listening tests or the person accountable for delivery.

Related entries: [Controlling Melody](../melody-control/) and [Lesson 6 · Style, Instrumentation and Reference](../course-l06-reference-division/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
