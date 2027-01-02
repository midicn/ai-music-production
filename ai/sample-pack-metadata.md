---
id: "sample-pack-metadata"
site: "ai"
cat: "D"
title: "采样包元数据整理"
title_en: "Sample Pack Metadata Cleanup"
summary: "采样包要让人快速找到可用的声音，BPM、调性、时长、类型。"
summary_en: "Sample packs need consistent BPM, key, duration, category, licence and loop flags so users can find sounds quickly."
level: "brief"
tags:
  - "采样包元数据整理"
  - "post"
  - "ai"
tags_en:
  - "Sample Pack Metadata Cleanup"
  - "post"
  - "ai"
alias:
  - "采样包元数据整理"
  - "Sample Pack Metadata Cleanup"
order: 815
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
采样包要让人快速找到可用的声音，BPM、调性、时长、类型、许可与循环标记需要统一命名和表格说明。

```image
{"src": "assets/images/new-sample-pack-metadata-zh.svg", "alt": "「采样包元数据整理」三个关键点的结构示意：文件名用统一前缀与数值，避免空格与特殊字符导致跨平台失败等。", "alt_en": "Structure diagram for Sample Pack Metadata Cleanup: three checkable points on this page.", "caption": "本页结构图：把「采样包元数据整理」拆成三个可核对要点。", "caption_en": "Page diagram: Sample Pack Metadata Cleanup in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

文件名用统一前缀与数值，避免空格与特殊字符导致跨平台失败；调性同时写大调小调，无调性素材明确标“无调性”；每包附一份 CSV 清单，列出文件名、BPM、调性、许可与是否已标速。

## 工作流做法

随机抽 10 个采样重命名并补全元数据表，请同事在 30 秒内按“BPM 与调性”找到目标。把「采样包元数据整理」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

「采样包元数据整理」涉及模型版本、平台条款与人工判断；任何一次成功输出都不能替代下一次核验。

相关条目：[采样包选型](../choose-for-sample-pack/) 与 [MIDI 交付检查单：让数据能被重新演奏](../midi-delivery-checklist/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Sample packs need consistent BPM, key, duration, category, licence and loop flags so users can find sounds quickly.

```image
{"src": "assets/images/new-sample-pack-metadata-en.svg", "alt": "Structure diagram for Sample Pack Metadata Cleanup: three checkable points on this page.", "alt_en": "Structure diagram for Sample Pack Metadata Cleanup: three checkable points on this page.", "caption": "Page diagram: Sample Pack Metadata Cleanup in three checkable points.", "caption_en": "Page diagram: Sample Pack Metadata Cleanup in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Use consistent prefixes and numbers, avoiding spaces and symbols that break across systems. Write major/minor explicitly and mark atonal clips. Include a CSV listing name, BPM, key, licence and tempo-flagged status.

## Workflow

Rename ten samples, complete metadata, then see if a colleague can find one by BPM and key within 30 seconds. Before adding Sample Pack Metadata Cleanup to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Sample Pack Metadata Cleanup depends on model version, platform terms and human judgement; one good output never replaces the next verification.

Related entries: [Choosing Tools for a Sample Pack](../choose-for-sample-pack/) and [MIDI Delivery Checklist](../midi-delivery-checklist/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
