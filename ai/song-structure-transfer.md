---
id: "song-structure-transfer"
site: "ai"
cat: "B"
title: "曲式迁移提示"
title_en: "Song Structure Transfer"
summary: "让 AI 按参考曲式生成时，应描述段落顺序、时长与小节数。"
summary_en: "To generate with a reference structure, describe section order, durations and bar counts instead of saying “like this song”, or the model copies surface style"
level: "brief"
tags:
  - "曲式迁移提示"
  - "prompt"
  - "ai"
tags_en:
  - "Song Structure Transfer"
  - "prompt"
  - "ai"
alias:
  - "曲式迁移提示"
  - "Song Structure Transfer"
order: 819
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
让 AI 按参考曲式生成时，应描述段落顺序、时长与小节数，而不是只说“像某首歌的结构”，以免模型只模仿表面风格。

```image
{"src": "assets/images/new-song-structure-transfer-zh.svg", "alt": "「曲式迁移提示」三个关键点的结构示意：先听参考曲分段，记录每段时长、能量与乐器增减等。", "alt_en": "Structure diagram for Song Structure Transfer: three checkable points on this page.", "caption": "本页结构图：把「曲式迁移提示」拆成三个可核对要点。", "caption_en": "Page diagram: Song Structure Transfer in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

先听参考曲分段，记录每段时长、能量与乐器增减；提示词中写“前奏 4 小节、主歌 8 小节、副歌 8 小节、桥段 4 小节”；若模型不支持段长控制，可分段生成后拼接。

## 工作流做法

选一首参考曲画时间轴，写一条不含歌名的结构提示，再生成 30 秒片段对照段落顺序。把「曲式迁移提示」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

处理「曲式迁移提示」时要保留原始生成、提示、种子与修改记录；模型升级或条款变化后，旧结论可能失效。

相关条目：[第 8 课 · 结构控制：分段生成与曲式](../course-l08-structure-control/) 与 [段落结构控制](../structure-control/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
To generate with a reference structure, describe section order, durations and bar counts instead of saying “like this song”, or the model copies surface style only.

```image
{"src": "assets/images/new-song-structure-transfer-en.svg", "alt": "Structure diagram for Song Structure Transfer: three checkable points on this page.", "alt_en": "Structure diagram for Song Structure Transfer: three checkable points on this page.", "caption": "Page diagram: Song Structure Transfer in three checkable points.", "caption_en": "Page diagram: Song Structure Transfer in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Map reference sections with durations, energy and instrument changes. Write exact bar counts such as intro 4, verse 8, chorus 8, bridge 4. If the model lacks length control, generate sections and assemble them.

## Workflow

Map a reference track, write a structure prompt without its title and compare a 30-second generation's order. Before adding Song Structure Transfer to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Keep raw generations, prompts, seeds and edit logs for Song Structure Transfer; a model upgrade or terms change can invalidate old conclusions.

Related entries: [Lesson 8 · Structure Control: Segmented Generation and Form](../course-l08-structure-control/) and [Controlling Song Structure](../structure-control/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
