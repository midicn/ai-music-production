---
id: "negative-prompt-ablation"
site: "ai"
cat: "B"
title: "负向提示消融测试"
title_en: "Negative Prompt Ablation"
summary: "负向提示常被堆叠很多词但没有实际效果，应逐项加入与删除做消融。"
summary_en: "Negative prompts are often stacked without effect; add and remove each term in ablation tests to see whether it changes output."
level: "brief"
tags:
  - "负向提示消融测试"
  - "prompt"
  - "ai"
tags_en:
  - "Negative Prompt Ablation"
  - "prompt"
  - "ai"
alias:
  - "负向提示消融测试"
  - "Negative Prompt Ablation"
order: 822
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
负向提示常被堆叠很多词但没有实际效果，应逐项加入与删除做消融，确认每个词是否改变输出。

```image
{"src": "assets/images/new-negative-prompt-ablation-zh.svg", "alt": "「负向提示消融测试」三个关键点的结构示意：固定种子、正向提示与时长，一次只改一个负向词等。", "alt_en": "Structure diagram for Negative Prompt Ablation: three checkable points on this page.", "caption": "本页结构图：把「负向提示消融测试」拆成三个可核对要点。", "caption_en": "Page diagram: Negative Prompt Ablation in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

固定种子、正向提示与时长，一次只改一个负向词；比较时看结构、噪声、人声清晰度与风格漂移四项；若多项负向词效果相互抵消，应精简保留最稳定的两三项。

## 工作流做法

做 6 次生成：无负向、逐个加 A、加 B、加 A+B、删 A、删 B，记录每项差异。把「负向提示消融测试」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

处理「负向提示消融测试」时要保留原始生成、提示、种子与修改记录；模型升级或条款变化后，旧结论可能失效。

相关条目：[提示词单变量对照](../lab-prompt-one-variable/) 与 [参考音频 A/B 对照](../lab-reference-audio-ab/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Negative prompts are often stacked without effect; add and remove each term in ablation tests to see whether it changes output.

```image
{"src": "assets/images/new-negative-prompt-ablation-en.svg", "alt": "Structure diagram for Negative Prompt Ablation: three checkable points on this page.", "alt_en": "Structure diagram for Negative Prompt Ablation: three checkable points on this page.", "caption": "Page diagram: Negative Prompt Ablation in three checkable points.", "caption_en": "Page diagram: Negative Prompt Ablation in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Fix seed, positive prompt and duration, changing one negative term at a time. Compare structure, noise, vocal clarity and style drift. If terms cancel out, keep only the two or three most reliable.

## Workflow

Run six generations: none, add A, add B, A+B, remove A, remove B, and log the differences. Before adding Negative Prompt Ablation to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Keep raw generations, prompts, seeds and edit logs for Negative Prompt Ablation; a model upgrade or terms change can invalidate old conclusions.

Related entries: [Prompt One-variable Test](../lab-prompt-one-variable/) and [Reference Audio A/B Test](../lab-reference-audio-ab/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
