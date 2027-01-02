---
id: "stem-phase-coherence"
site: "ai"
cat: "D"
title: "生成分轨的相位一致性"
title_en: "Generated Stem Phase Coherence"
summary: "把 AI 分离或生成的分轨重新混合时，各轨之间可能存在延迟、极性或相位差。"
summary_en: "When AI-separated or generated stems are remixed, delay, polarity or phase differences between tracks can cancel low end and soften impact."
level: "brief"
tags:
  - "生成分轨的相位一致性"
  - "post"
  - "ai"
tags_en:
  - "Generated Stem Phase Coherence"
  - "post"
  - "ai"
alias:
  - "生成分轨的相位一致性"
  - "Generated Stem Phase Coherence"
order: 813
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
把 AI 分离或生成的分轨重新混合时，各轨之间可能存在延迟、极性或相位差，造成低频抵消与失去冲击。

```image
{"src": "assets/images/new-stem-phase-coherence-zh.svg", "alt": "「生成分轨的相位一致性」三个关键点的结构示意：先对齐各轨起点，再比较低频波形与反相重放时的能量等。", "alt_en": "Structure diagram for Generated Stem Phase Coherence: three checkable points on this page.", "caption": "本页结构图：把「生成分轨的相位一致性」拆成三个可核对要点。", "caption_en": "Page diagram: Generated Stem Phase Coherence in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

先对齐各轨起点，再比较低频波形与反相重放时的能量；相位偏移常来自分离模型的滤波延迟；混音时用相关表只作参考，最终以低频饱满度与瞬态为准。

## 工作流做法

把底鼓与贝斯分轨同时播放，再反转其中一轨，若低频几乎消失则说明相位高度相关。把「生成分轨的相位一致性」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

处理「生成分轨的相位一致性」时要保留原始生成、提示、种子与修改记录；模型升级或条款变化后，旧结论可能失效。

相关条目：[AI 分轨的增益结构](../gain-staging-ai/) 与 [响度对齐实测](../lab-loudness-match/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
When AI-separated or generated stems are remixed, delay, polarity or phase differences between tracks can cancel low end and soften impact.

```image
{"src": "assets/images/new-stem-phase-coherence-en.svg", "alt": "Structure diagram for Generated Stem Phase Coherence: three checkable points on this page.", "alt_en": "Structure diagram for Generated Stem Phase Coherence: three checkable points on this page.", "caption": "Page diagram: Generated Stem Phase Coherence in three checkable points.", "caption_en": "Page diagram: Generated Stem Phase Coherence in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Align track starts first, then compare low-frequency waveform and energy under polarity inversion. Phase offset often comes from separation-model filter delay. Use correlation meters as a guide but judge by low-end fullness and transients.

## Workflow

Play kick and bass stems together, flip one polarity; if lows nearly vanish, phase is highly correlated. Before adding Generated Stem Phase Coherence to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Keep raw generations, prompts, seeds and edit logs for Generated Stem Phase Coherence; a model upgrade or terms change can invalidate old conclusions.

Related entries: [Gain Staging AI Stems](../gain-staging-ai/) and [Loudness Matching Test](../lab-loudness-match/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
