---
id: "livestream-audio-routing"
site: "prod"
cat: "A5"
title: "直播音频路由"
title_en: "Livestream Audio Routing"
summary: "直播音频要把现场扩声、推流编码器与录制备份分开路由，避免主扩声的反馈或音量变化。"
summary_en: "Livestream audio routing separates live PA, encoder feed and recording backup so feedback or level changes in the room do not hit the stream."
level: "brief"
tags:
  - "直播音频路由"
  - "live"
  - "prod"
tags_en:
  - "Livestream Audio Routing"
  - "live"
  - "prod"
alias:
  - "直播音频路由"
  - "Livestream Audio Routing"
order: 843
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
直播音频要把现场扩声、推流编码器与录制备份分开路由，避免主扩声的反馈或音量变化直接进入观众端。

```image
{"src": "assets/images/new-livestream-audio-routing-zh.svg", "alt": "「直播音频路由」三个关键点的结构示意：从调音台取直接输出（direct out）或编组，而不是等。", "alt_en": "Structure diagram for Livestream Audio Routing: three checkable points on this page.", "caption": "本页结构图：把「直播音频路由」拆成三个可核对要点。", "caption_en": "Page diagram: Livestream Audio Routing in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 原理与取舍

从调音台取直接输出（direct out）或编组，而不是用麦克风隔空录现场声；编码器前加限幅器并监听“观众实际听到”的回传；保留单独的备份录音，网络中断时仍可后期上传。

## 操作流程

在调音台上为直播设独立编组，限幅器后录 10 分钟并实际用手机看回放检查。把「直播音频路由」放进实际工程前，先写下房间、设备与交付格式三项限制。

## 验收要点

执行「直播音频路由」时先确认目标与限制，再决定工具；任何步骤如果无法在监听与回放中核对，就不应写进交付说明。

相关条目：[直播音频](../job-live-stream/) 与 [底鼓与贝斯](../kick-and-bass/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Livestream audio routing separates live PA, encoder feed and recording backup so feedback or level changes in the room do not hit the stream.

```image
{"src": "assets/images/new-livestream-audio-routing-en.svg", "alt": "Structure diagram for Livestream Audio Routing: three checkable points on this page.", "alt_en": "Structure diagram for Livestream Audio Routing: three checkable points on this page.", "caption": "Page diagram: Livestream Audio Routing in three checkable points.", "caption_en": "Page diagram: Livestream Audio Routing in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Why It Works

Take direct outs or group sends from the console rather than catching the room through a mic. Add a limiter before the encoder and monitor the actual return feed. Keep a separate backup recording so a dropout can be uploaded later.

## Workflow

Set a separate live group on the console, record ten minutes after the limiter and monitor on a phone. Before applying Livestream Audio Routing, write down the room, gear and delivery format constraints.

## Acceptance Checks

Before using Livestream Audio Routing, state the goal and constraints; if a step cannot be checked in monitoring or playback, it does not belong in the delivery note.

Related entries: [Live Stream Audio](../job-live-stream/) and [Kick and Bass](../kick-and-bass/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
