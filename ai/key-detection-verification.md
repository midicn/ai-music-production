---
id: "key-detection-verification"
site: "ai"
cat: "D"
title: "生成音频的调性核对"
title_en: "Key Detection Verification"
summary: "自动调性检测在循环和弦、不协和音与无调性素材上容易误判，应结合低音。"
summary_en: "Automatic key detection often fails on loops, dissonance and atonal material; verify with bass, chords and melodic cadences."
level: "brief"
tags:
  - "生成音频的调性核对"
  - "post"
  - "ai"
tags_en:
  - "Key Detection Verification"
  - "post"
  - "ai"
alias:
  - "生成音频的调性核对"
  - "Key Detection Verification"
order: 812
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
自动调性检测在循环和弦、不协和音与无调性素材上容易误判，应结合低音、和弦与旋律终止音人工核对。

```image
{"src": "assets/images/new-key-detection-verification-zh.svg", "alt": "「生成音频的调性核对」三个关键点的结构示意：小调与大调关系调容易混淆，检测器可能把关系大调当主调等。", "alt_en": "Structure diagram for Key Detection Verification: three checkable points on this page.", "caption": "本页结构图：把「生成音频的调性核对」拆成三个可核对要点。", "caption_en": "Page diagram: Key Detection Verification in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

小调与大调关系调容易混淆，检测器可能把关系大调当主调；循环和弦没有明确终止时，要依赖低频根音与常用音阶；调性不确定时，应标注“多调/无明确调性”而不是硬填一个调。

## 工作流做法

用自动检测与手动弹奏主音、属音和终止三遍，比较三者是否一致。把「生成音频的调性核对」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

「生成音频的调性核对」涉及模型版本、平台条款与人工判断；任何一次成功输出都不能替代下一次核验。

相关条目：[MIDI 生成模型](../model-midi-ai/) 与 [和声控制](../harmony-control/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Automatic key detection often fails on loops, dissonance and atonal material; verify with bass, chords and melodic cadences.

```image
{"src": "assets/images/new-key-detection-verification-en.svg", "alt": "Structure diagram for Key Detection Verification: three checkable points on this page.", "alt_en": "Structure diagram for Key Detection Verification: three checkable points on this page.", "caption": "Page diagram: Key Detection Verification in three checkable points.", "caption_en": "Page diagram: Key Detection Verification in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Relative major and minor are often confused. Loops without cadences need bass roots and common scales. When uncertain, label the clip as multi-key or no clear key instead of guessing.

## Workflow

Run automatic key detection, then play tonic, dominant and a cadence manually to see if all agree. Before adding Key Detection Verification to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Key Detection Verification depends on model version, platform terms and human judgement; one good output never replaces the next verification.

Related entries: [Symbolic MIDI Generation](../model-midi-ai/) and [Controlling Harmony](../harmony-control/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
