---
id: "film-tempo-map"
site: "prod"
cat: "A9"
title: "影视配乐的速度图"
title_en: "Film Tempo Map"
summary: "速度图把画面时间点与音乐速度对应起来，让配乐在剪辑点。"
summary_en: "A tempo map links picture time points to musical tempo, letting score accents land on edits, dialogue gaps and camera cuts."
level: "brief"
tags:
  - "影视配乐的速度图"
  - "film"
  - "prod"
tags_en:
  - "Film Tempo Map"
  - "film"
  - "prod"
alias:
  - "影视配乐的速度图"
  - "Film Tempo Map"
order: 812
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
速度图把画面时间点与音乐速度对应起来，让配乐在剪辑点、对白间隙与镜头切换处准确落拍。

```image
{"src": "assets/images/new-film-tempo-map-zh.svg", "alt": "「影视配乐的速度图」三个关键点的结构示意：先由 spotting 确定需要音乐的事件点，再把时间点等。", "alt_en": "Structure diagram for Film Tempo Map: three checkable points on this page.", "caption": "本页结构图：把「影视配乐的速度图」拆成三个可核对要点。", "caption_en": "Page diagram: Film Tempo Map in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 原理与取舍

先由 spotting 确定需要音乐的事件点，再把时间点写成 tick 或小节拍点；速度曲线可以逐渐加速或减速，避免突然变速暴露剪辑；时间码与采样率要统一，防止 24/25/30 帧转换造成偏移。

## 操作流程

选一段 30 秒画面，标出三个必须落拍的事件，再做一条速度图并核对每处是否对齐。把「影视配乐的速度图」放进实际工程前，先写下房间、设备与交付格式三项限制。

## 验收要点

「影视配乐的速度图」的做法要服从当前房间、设备与交付格式；照搬参数而不测量，往往会把别人的问题复制过来。

相关条目：[贴片剪辑](../music-editing-to-picture/) 与 [时间码 LTC 与 MTC](../timecode-ltc-mtc/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
A tempo map links picture time points to musical tempo, letting score accents land on edits, dialogue gaps and camera cuts.

```image
{"src": "assets/images/new-film-tempo-map-en.svg", "alt": "Structure diagram for Film Tempo Map: three checkable points on this page.", "alt_en": "Structure diagram for Film Tempo Map: three checkable points on this page.", "caption": "Page diagram: Film Tempo Map in three checkable points.", "caption_en": "Page diagram: Film Tempo Map in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Why It Works

Spotting first identifies musical events, then time points become tick or bar markers. Tempo curves accelerate or slow gradually to avoid exposing edits. Timecode and sample rate must match to avoid 24/25/30-frame drift.

## Workflow

Take a 30-second clip, mark three hit points, build a tempo map and check alignment at each. Before applying Film Tempo Map, write down the room, gear and delivery format constraints.

## Acceptance Checks

Apply Film Tempo Map to the room, gear and delivery format in front of you; copying parameters without measuring imports someone else's problem.

Related entries: [Music Editing to Picture](../music-editing-to-picture/) and [Timecode, LTC and MTC](../timecode-ltc-mtc/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
