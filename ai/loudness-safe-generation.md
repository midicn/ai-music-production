---
id: "loudness-safe-generation"
site: "ai"
cat: "D"
title: "生成阶段留响度余量"
title_en: "Loudness-Safe Generation"
summary: "部分模型输出电平偏高，直接把多段拼接会累积削波；"
summary_en: "Some models output hot levels; stacking segments accumulates clipping, so leaving 3–6 dB headroom at generation and assembly is safer than mastering repair."
level: "brief"
tags:
  - "生成阶段留响度余量"
  - "post"
  - "ai"
tags_en:
  - "Loudness-Safe Generation"
  - "post"
  - "ai"
alias:
  - "生成阶段留响度余量"
  - "Loudness-Safe Generation"
order: 828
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
部分模型输出电平偏高，直接把多段拼接会累积削波；在生成与拼接阶段保留 3–6 dB 余量，比母带修补更安全。

```image
{"src": "assets/images/new-loudness-safe-generation-zh.svg", "alt": "「生成阶段留响度余量」三个关键点的结构示意：每段生成先测峰值与真峰值，不只看平均响度等。", "alt_en": "Structure diagram for Loudness-Safe Generation: three checkable points on this page.", "caption": "本页结构图：把「生成阶段留响度余量」拆成三个可核对要点。", "caption_en": "Page diagram: Loudness-Safe Generation in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

每段生成先测峰值与真峰值，不只看平均响度；拼接前统一各段增益，避免段落间音量跳变；最终母带限幅只处理瞬态，不承担长期压扁任务。

## 工作流做法

对三段生成音频分别测峰值，统一到 -6 dBFS 后拼接，听接缝是否还有音量跳变。把「生成阶段留响度余量」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

处理「生成阶段留响度余量」时要保留原始生成、提示、种子与修改记录；模型升级或条款变化后，旧结论可能失效。

相关条目：[第 12 课 · 母带与响度](../course-l12-mastering-loudness/) 与 [第 9 课 · 混音、母带、响度与交付格式](../lab-l09-mix-master-delivery/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Some models output hot levels; stacking segments accumulates clipping, so leaving 3–6 dB headroom at generation and assembly is safer than mastering repair.

```image
{"src": "assets/images/new-loudness-safe-generation-en.svg", "alt": "Structure diagram for Loudness-Safe Generation: three checkable points on this page.", "alt_en": "Structure diagram for Loudness-Safe Generation: three checkable points on this page.", "caption": "Page diagram: Loudness-Safe Generation in three checkable points.", "caption_en": "Page diagram: Loudness-Safe Generation in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Measure peak and true peak per generation, not just average loudness. Match segment gains before assembly to avoid jumps. Final limiting should catch transients, not flatten the whole mix.

## Workflow

Measure peaks of three segments, normalise to -6 dBFS, assemble and listen for level jumps. Before adding Loudness-Safe Generation to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Keep raw generations, prompts, seeds and edit logs for Loudness-Safe Generation; a model upgrade or terms change can invalidate old conclusions.

Related entries: [Lesson 12 · Mastering and Loudness](../course-l12-mastering-loudness/) and [Lesson 9 · Mixing, Mastering, Loudness and Delivery Formats](../lab-l09-mix-master-delivery/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
