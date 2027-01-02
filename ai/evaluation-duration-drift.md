---
id: "evaluation-duration-drift"
site: "ai"
cat: "H"
title: "长音频评测漂移"
title_en: "Long-Form Evaluation Drift"
summary: "几分钟以上的 AI 音频容易在后半段出现结构松散、重复或音色漂移。"
summary_en: "AI audio longer than a few minutes tends to loosen structure, repeat or drift in timbre; high short-clip scores do not prove a whole track works."
level: "brief"
tags:
  - "长音频评测漂移"
  - "eval"
  - "ai"
tags_en:
  - "Long-Form Evaluation Drift"
  - "eval"
  - "ai"
alias:
  - "长音频评测漂移"
  - "Long-Form Evaluation Drift"
order: 833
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
content_type: "reference"
---

::: zh
几分钟以上的 AI 音频容易在后半段出现结构松散、重复或音色漂移，短片段评分高不能代表整曲可用。

```image
{"src": "assets/images/new-evaluation-duration-drift-zh.svg", "alt": "「长音频评测漂移」三个关键点的结构示意：评测时把长曲切成 30 秒片段并记录每段能量、声部与重复等。", "alt_en": "Structure diagram for Long-Form Evaluation Drift: three checkable points on this page.", "caption": "本页结构图：把「长音频评测漂移」拆成三个可核对要点。", "caption_en": "Page diagram: Long-Form Evaluation Drift in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

评测时把长曲切成 30 秒片段并记录每段能量、声部与重复度；重点听 1 分钟、2 分钟与结尾处，是否出现旋律循环或人声糊化；最终以“完整听完的可用性”打分，而不是抽取最好片段。

## 工作流做法

把一首 3 分钟生成曲每 30 秒截一段并打分，画出漂移曲线找出问题位置。把「长音频评测漂移」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

「长音频评测漂移」涉及模型版本、平台条款与人工判断；任何一次成功输出都不能替代下一次核验。

相关条目：[MIDI 生成模型](../model-midi-ai/) 与 [游戏音频](../ai-for-game-audio/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
AI audio longer than a few minutes tends to loosen structure, repeat or drift in timbre; high short-clip scores do not prove a whole track works.

```image
{"src": "assets/images/new-evaluation-duration-drift-en.svg", "alt": "Structure diagram for Long-Form Evaluation Drift: three checkable points on this page.", "alt_en": "Structure diagram for Long-Form Evaluation Drift: three checkable points on this page.", "caption": "Page diagram: Long-Form Evaluation Drift in three checkable points.", "caption_en": "Page diagram: Long-Form Evaluation Drift in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Split long tracks into 30-second segments and log energy, voices and repetition. Focus on the 1-minute, 2-minute and ending regions for melodic loops or vocal smearing. Score whole-listen usability rather than the best excerpt.

## Workflow

Score one three-minute generated track every 30 seconds and plot the drift curve to locate problems. Before adding Long-Form Evaluation Drift to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Long-Form Evaluation Drift depends on model version, platform terms and human judgement; one good output never replaces the next verification.

Related entries: [Symbolic MIDI Generation](../model-midi-ai/) and [AI for Game Audio](../ai-for-game-audio/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
