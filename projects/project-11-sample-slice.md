---
id: projects/project-11-sample-slice
site: prod
cat: PROJECT
title: 项目 11：鼓采样切片与律动重编
title_en: Project 11: Drum sample slicing and groove recomposition
summary: 把一段 8 小节鼓循环切片重排成新的律动
summary_en: Slice an eight-bar drum loop and rearrange it into a new groove.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1011
sources:
  - 站内方法条目：sample-loop-points、sample-loops-and-crossfades、gm-drum-map、granular-sampling（2026-12-31 核对）。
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

用一段自录或已获授权的鼓循环切出 16 个切片，重新编排成 8 小节、含变化和留白的新律动。

## 制作步骤

1. 先在瞬态起点手动打标，切片精度以 1–5 ms 为准；切片尾部保证 5 ms 淡出防止咔哒。

2. 把切片映射到 4×4 打击垫，按第 1、2 小节建立主律动，第 3、4 小节做切分与反拍。

3. 第 5–6 小节复制主律动后加入切片重排与半速处理，第 7 小节只留底鼓与镲片作为留白。

4. 全部对齐到 16 分音符网格后，加入 10–20% 的摇摆或微小时值偏移，导出切片包与 MIDI 触发谱各一份。

## 交付与验收

**交付物**

- 16 个切片 WAV 与映射表。
- 8 小节新律动音频与触发 MIDI。

**验收标准**

- 切片循环播放无咔哒，瞬态不软塌。
- 8 小节之间有可辨识变化且回到第 1 小节衔接自然。

## 关联阅读

方法依据与参数边界见站内条目：[sample loop points](../../sample-loop-points/)、[sample loops and crossfades](../../sample-loops-and-crossfades/)、[gm drum map](../../gm-drum-map/)、[granular sampling](../../granular-sampling/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

Slice a self-recorded or cleared drum loop into sixteen hits and rearrange it into an eight-bar groove with variation and space.

## Production steps

1. Mark transients by hand to 1–5 ms accuracy and keep a 5 ms fade-out on every slice to avoid clicks.

2. Map the slices across a 4×4 pad grid. Build the main groove in bars 1–2 and syncopated answers in bars 3–4.

3. Repeat the groove in bars 5–6 with rearranged slices and half-time feel; leave only kick and cymbals in bar 7 as breathing space.

4. Snap everything to a sixteenth grid, then add 10–20% swing or tiny timing offsets. Export the slice pack and a trigger MIDI.

## Deliverables and acceptance

**Deliverables**

- Sixteen slice WAVs plus the pad mapping.
- The eight-bar audio groove and trigger MIDI.

**Acceptance criteria**

- Slices loop without clicks and transients remain crisp.
- Changes across the eight bars are clear and bar 8 leads naturally back into bar 1.

## Related reading

Method references and parameter boundaries: [sample loop points](../../sample-loop-points/), [sample loops and crossfades](../../sample-loops-and-crossfades/), [gm drum map](../../gm-drum-map/), [granular sampling](../../granular-sampling/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::
