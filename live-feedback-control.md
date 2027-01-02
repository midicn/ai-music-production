---
id: "live-feedback-control"
site: "prod"
cat: "A5"
title: "现场扩声的反馈抑制"
title_en: "Live Sound Feedback Control"
summary: "现场扩声的啸叫是麦克风拾取扬声器声音后再次放大形成的循环，控制它要从声源。"
summary_en: "Live feedback occurs when a microphone picks up loudspeaker sound and reamplifies it; control depends on source, placement and frequency."
level: "brief"
tags:
  - "现场扩声的反馈抑制"
  - "live"
  - "prod"
tags_en:
  - "Live Sound Feedback Control"
  - "live"
  - "prod"
alias:
  - "现场扩声的反馈抑制"
  - "Live Sound Feedback Control"
order: 801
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
现场扩声的啸叫是麦克风拾取扬声器声音后再次放大形成的循环，控制它要从声源、摆位与频率三方面入手。

```image
{"src": "assets/images/new-live-feedback-control-zh.svg", "alt": "「现场扩声的反馈抑制」三个关键点的结构示意：麦克风尽量靠近声源、远离音箱，并避免正对高音单元等。", "alt_en": "Structure diagram for Live Sound Feedback Control: three checkable points on this page.", "caption": "本页结构图：把「现场扩声的反馈抑制」拆成三个可核对要点。", "caption_en": "Page diagram: Live Sound Feedback Control in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 原理与取舍

麦克风尽量靠近声源、远离音箱，并避免正对高音单元；用图示均衡器找出啸叫频点后窄带衰减，比整体降音量更保留响度；返送监听与主扩声分开处理，减少舞台上的循环路径。

## 操作流程

在演出前逐路缓慢推高增益直到临界啸叫，记下频点并做窄带衰减，再恢复正常增益。把「现场扩声的反馈抑制」放进实际工程前，先写下房间、设备与交付格式三项限制。

## 验收要点

执行「现场扩声的反馈抑制」时先确认目标与限制，再决定工具；任何步骤如果无法在监听与回放中核对，就不应写进交付说明。

相关条目：[监听音箱摆放](../monitor-placement/) 与 [母带多段处理](../multiband-mastering/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Live feedback occurs when a microphone picks up loudspeaker sound and reamplifies it; control depends on source, placement and frequency.

```image
{"src": "assets/images/new-live-feedback-control-en.svg", "alt": "Structure diagram for Live Sound Feedback Control: three checkable points on this page.", "alt_en": "Structure diagram for Live Sound Feedback Control: three checkable points on this page.", "caption": "Page diagram: Live Sound Feedback Control in three checkable points.", "caption_en": "Page diagram: Live Sound Feedback Control in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Why It Works

Keep microphones close to sources, away from speakers and off the horn axis. Cut the ringing frequency with a narrow graphic-EQ notch rather than lowering overall level. Treat monitors separately from the main PA to reduce loops on stage.

## Workflow

Before the show raise each channel slowly to ringing, note the frequency, notch it, then restore gain. Before applying Live Sound Feedback Control, write down the room, gear and delivery format constraints.

## Acceptance Checks

Before using Live Sound Feedback Control, state the goal and constraints; if a step cannot be checked in monitoring or playback, it does not belong in the delivery note.

Related entries: [Monitor Placement](../monitor-placement/) and [Multiband Mastering](../multiband-mastering/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
