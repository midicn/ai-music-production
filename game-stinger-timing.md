---
id: "game-stinger-timing"
site: "prod"
cat: "A9"
title: "游戏提示音时机"
title_en: "Game Stinger Timing"
summary: "提示音（stinger）要在事件发生时无缝接入，同时不打断循环音乐。"
summary_en: "A stinger must enter seamlessly when an event happens without breaking looped music, so it needs trigger lead time, a skippable attack and a clear tail."
level: "brief"
tags:
  - "游戏提示音时机"
  - "game"
  - "prod"
tags_en:
  - "Game Stinger Timing"
  - "game"
  - "prod"
alias:
  - "游戏提示音时机"
  - "Game Stinger Timing"
order: 821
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
提示音（stinger）要在事件发生时无缝接入，同时不打断循环音乐，因此需要预判触发、可跳过的音头与明确尾部。

```image
{"src": "assets/images/new-game-stinger-timing-zh.svg", "alt": "「游戏提示音时机」三个关键点的结构示意：stinger 常设计成 1–4 秒，音头与音乐同调，尾等。", "alt_en": "Structure diagram for Game Stinger Timing: three checkable points on this page.", "caption": "本页结构图：把「游戏提示音时机」拆成三个可核对要点。", "caption_en": "Page diagram: Game Stinger Timing in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 原理与取舍

stinger 常设计成 1–4 秒，音头与音乐同调，尾部留衰减；触发点提前设置几十毫秒，避免玩家感知延迟；若事件取消或切换，要有快速淡出或替代尾音。

## 操作流程

把一段循环音乐与三个 stinger 放进引擎，分别测试触发、取消与连续触发三种情况。把「游戏提示音时机」放进实际工程前，先写下房间、设备与交付格式三项限制。

## 验收要点

「游戏提示音时机」的做法要服从当前房间、设备与交付格式；照搬参数而不测量，往往会把别人的问题复制过来。

相关条目：[游戏循环与交互层](../job-game-loop/) 与 [游戏音频导论](../game-audio-introduction/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
A stinger must enter seamlessly when an event happens without breaking looped music, so it needs trigger lead time, a skippable attack and a clear tail.

```image
{"src": "assets/images/new-game-stinger-timing-en.svg", "alt": "Structure diagram for Game Stinger Timing: three checkable points on this page.", "alt_en": "Structure diagram for Game Stinger Timing: three checkable points on this page.", "caption": "Page diagram: Game Stinger Timing in three checkable points.", "caption_en": "Page diagram: Game Stinger Timing in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Why It Works

Stingers often run 1–4 seconds, tuned to the music with a decaying tail. Trigger points are set tens of milliseconds early to avoid perceived lag. Cancelled events need fast fades or alternate endings.

## Workflow

Put a music loop and three stingers in-engine and test trigger, cancel and rapid retrigger cases. Before applying Game Stinger Timing, write down the room, gear and delivery format constraints.

## Acceptance Checks

Apply Game Stinger Timing to the room, gear and delivery format in front of you; copying parameters without measuring imports someone else's problem.

Related entries: [Game Loops and Interactive Layers](../job-game-loop/) and [Introduction to Game Audio](../game-audio-introduction/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
