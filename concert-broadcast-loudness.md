---
id: "concert-broadcast-loudness"
site: "prod"
cat: "A5"
title: "演出转播响度管理"
title_en: "Concert Broadcast Loudness"
summary: "现场转播要兼顾客厅收看的对话清晰度、音乐冲击与广告/平台响度规范。"
summary_en: "Live broadcasts must balance dialogue clarity, musical impact and platform loudness rules, not copy the front-of-house dynamic range."
level: "brief"
tags:
  - "演出转播响度管理"
  - "live"
  - "prod"
tags_en:
  - "Concert Broadcast Loudness"
  - "live"
  - "prod"
alias:
  - "演出转播响度管理"
  - "Concert Broadcast Loudness"
order: 844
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
现场转播要兼顾客厅收看的对话清晰度、音乐冲击与广告/平台响度规范，不能直接照搬现场扩声的动态。

```image
{"src": "assets/images/new-concert-broadcast-loudness-zh.svg", "alt": "「演出转播响度管理」三个关键点的结构示意：现场扩声常为投满场馆而压缩，转播需要更保守的限幅与更高中等。", "alt_en": "Structure diagram for Concert Broadcast Loudness: three checkable points on this page.", "caption": "本页结构图：把「演出转播响度管理」拆成三个可核对要点。", "caption_en": "Page diagram: Concert Broadcast Loudness in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 原理与取舍

现场扩声常为投满场馆而压缩，转播需要更保守的限幅与更高中频清晰度；设置独立广播混音，突出人声与底鼓，同时保留掌声与观众感；按平台响度目标做实时或后期归一化，避免广告段跳变。

## 操作流程

用同一场彩排分别录“现场主输出”和“广播输出”，在耳机与手机扬声器上交叉比较。把「演出转播响度管理」放进实际工程前，先写下房间、设备与交付格式三项限制。

## 验收要点

「演出转播响度管理」不是一套永不改动的标准，场地、曲风与平台要求变化时，参数也要重新验证。

相关条目：[各平台响度目标](../platform-loudness-targets/) 与 [打击乐编排](../percussion-arrangement/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Live broadcasts must balance dialogue clarity, musical impact and platform loudness rules, not copy the front-of-house dynamic range.

```image
{"src": "assets/images/new-concert-broadcast-loudness-en.svg", "alt": "Structure diagram for Concert Broadcast Loudness: three checkable points on this page.", "alt_en": "Structure diagram for Concert Broadcast Loudness: three checkable points on this page.", "caption": "Page diagram: Concert Broadcast Loudness in three checkable points.", "caption_en": "Page diagram: Concert Broadcast Loudness in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Why It Works

PA compression fills a venue; broadcast needs gentler limiting and clearer mids. Use a dedicated broadcast mix that lifts voice and kick while keeping applause. Normalise to the platform target in real time or post to avoid level jumps across breaks.

## Workflow

Record PA and broadcast mixes from one rehearsal and compare them on headphones and phone speakers. Before applying Concert Broadcast Loudness, write down the room, gear and delivery format constraints.

## Acceptance Checks

Concert Broadcast Loudness is not a fixed standard; when venue, genre or platform changes, re-verify the settings.

Related entries: [Platform Loudness Targets](../platform-loudness-targets/) and [Percussion Arrangement](../percussion-arrangement/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
