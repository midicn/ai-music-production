---
id: "drum-overhead-phase"
site: "prod"
cat: "A4"
title: "鼓组头顶麦克风相位"
title_en: "Drum Overhead Phase"
summary: "鼓组头顶麦克风同时拾取镲片与鼓腔，和军鼓、底鼓话筒之间的时间差会造成梳状滤波。"
summary_en: "Drum overheads capture cymbals and shells; their time offset against snare and kick mics creates comb filtering, so phase alignment decides punch."
level: "brief"
tags:
  - "鼓组头顶麦克风相位"
  - "recording"
  - "prod"
tags_en:
  - "Drum Overhead Phase"
  - "recording"
  - "prod"
alias:
  - "鼓组头顶麦克风相位"
  - "Drum Overhead Phase"
order: 805
links:
  - "[[glossary:headroom]]"
  - "[[glossary:latency]]"
  - "[[glossary:limiter]]"
sources:
  - "相关设备、软件与插件官方文档及产品手册（截至 2027-01-02 核对）"
  - "F. Alton Everest & Ken C. Pohlmann, Master Handbook of Acoustics（相关章节，2027-01-02 核对）"
updated: 2027-01-02
reviewed_on: 2027-01-02
next_review: 2027-04-02
freshness: current
source_level: B
content_type: "howto"
---

::: zh
鼓组头顶麦克风同时拾取镲片与鼓腔，和军鼓、底鼓话筒之间的时间差会造成梳状滤波，相位对齐决定鼓组是否结实。

```image
{"src": "assets/images/new-drum-overhead-phase-zh.svg", "alt": "「鼓组头顶麦克风相位」三个关键点的结构示意：三支或两支头顶麦之间距离要尽量对称，避免左右镲片位置偏斜等。", "alt_en": "Structure diagram for Drum Overhead Phase: three checkable points on this page.", "caption": "本页结构图：把「鼓组头顶麦克风相位」拆成三个可核对要点。", "caption_en": "Page diagram: Drum Overhead Phase in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 原理与取舍

三支或两支头顶麦之间距离要尽量对称，避免左右镲片位置偏斜；用鼓手敲军鼓或底鼓，比较头顶麦与近场麦的极性波形；相位反转只能解决 180 度问题，时间对齐需移动话筒或延迟补偿。

## 操作流程

把头顶麦与军鼓麦同时录音放大，逐个反转极性，保留低频最饱满、军鼓最结实的组合。把「鼓组头顶麦克风相位」放进实际工程前，先写下房间、设备与交付格式三项限制。

## 验收要点

「鼓组头顶麦克风相位」不是一套永不改动的标准，场地、曲风与平台要求变化时，参数也要重新验证。

相关条目：[相位与延迟](../phase-and-delay/) 与 [相位问题](../phase-problems/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Drum overheads capture cymbals and shells; their time offset against snare and kick mics creates comb filtering, so phase alignment decides punch.

```image
{"src": "assets/images/new-drum-overhead-phase-en.svg", "alt": "Structure diagram for Drum Overhead Phase: three checkable points on this page.", "alt_en": "Structure diagram for Drum Overhead Phase: three checkable points on this page.", "caption": "Page diagram: Drum Overhead Phase in three checkable points.", "caption_en": "Page diagram: Drum Overhead Phase in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Why It Works

Space overheads symmetrically to keep cymbal image balanced. Tap the snare or kick and compare polarity between overheads and close mics. Polarity flip only fixes 180 degrees; time alignment needs mic placement or delay.

## Workflow

Record overhead and snare together, flip polarity one at a time and keep the setting with fullest low end and snare body. Before applying Drum Overhead Phase, write down the room, gear and delivery format constraints.

## Acceptance Checks

Drum Overhead Phase is not a fixed standard; when venue, genre or platform changes, re-verify the settings.

Related entries: [Phase and Delay](../phase-and-delay/) and [Phase Problems](../phase-problems/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
