---
id: projects/project-19-tempo-groove
site: prod
cat: PROJECT
title: 项目 19：节拍网格与摇摆感重编
title_en: Project 19: Groove and swing re-programming
summary: 把完全量化的 8 小节鼓组改成有摇摆感的律动
summary_en: Turn a fully quantised eight-bar drum part into a grooving swung pattern.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1019
sources:
  - 站内方法条目：gm-drum-map、sample-loop-points、job-demo-song、swing-quantize、microtiming-and-groove（2026-12-31 核对）。
  - 本页为站内项目练习规格，参数为起始参考值，不引用外部作品或受版权保护的素材。
updated: 2027-01-02
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
content_type: article
source_level: B
---

::: zh
## 项目目标

在 100 BPM 下把一段直拍鼓组改成带 55% 摇摆与微小时值偏差的律动，同时保持可编辑的 MIDI。

## 制作步骤

1. 复制原直拍作为对照；把所有 16 分音符按 55% 摇摆量化，先只改踩镲，对比 8 分与 16 分摇摆的差别。

2. 底鼓保持网格但把反拍底鼓延后 8–15 ms；军鼓落在 2、4 拍并稍提前 5–10 ms，形成向前推力。

3. 幽灵音单独降低到 1–2 级力度，踩镲开合做 3–5 级力度起伏；保持所有 MIDI 数据可回溯。

4. 录一版真实手打的 2 小节加入，与程序化律动 A/B；最终导出 MIDI 与音频，并保存两版便于后续替换。

## 交付与验收

**交付物**

- 100 BPM、8 小节摇摆律动 MIDI 与音频。
- 直拍/摇摆 A/B 对照与量化设置记录。

**验收标准**

- 55% 摇摆后不拖泥带水，底鼓与反拍仍清楚。
- 所有力度与时值变化可编辑，没有硬切或截断音符。

## 关联阅读

方法依据与参数边界见站内条目：[gm drum map](../../gm-drum-map/)、[sample loop points](../../sample-loop-points/)、[job demo song](../../job-demo-song/)、[swing quantize](../../swing-quantize/)、[microtiming and groove](../../microtiming-and-groove/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

Turn eight bars of fully quantised drums at 100 BPM into a swung groove with subtle timing offsets while keeping editable MIDI.

## Production steps

1. Duplicate the straight version as a reference. Quantise only the hats to 55% swing first, comparing eighth-note against sixteenth-note swing.

2. Keep kicks on the grid but delay off-beat kicks 8–15 ms; place snare on beats 2 and 4, 5–10 ms early for forward push.

3. Bring ghost notes down one or two velocity levels and shape hat openness across three to five levels. Keep every MIDI edit reversible.

4. Record two bars of real hand-played drums and A/B against the programmed groove. Export both MIDI and audio and keep both versions.

## Deliverables and acceptance

**Deliverables**

- An eight-bar swung groove at 100 BPM in MIDI and audio.
- Straight/swung A/B files and the quantise settings.

**Acceptance criteria**

- At 55% swing the groove stays tight and kick/backbeat remain clear.
- All velocity and timing changes remain editable, with no hard cuts or truncated notes.

## Related reading

Method references and parameter boundaries: [gm drum map](../../gm-drum-map/), [sample loop points](../../sample-loop-points/), [job demo song](../../job-demo-song/), [swing quantize](../../swing-quantize/), [microtiming and groove](../../microtiming-and-groove/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::
