---
id: projects/project-05-pad-sidechain
site: prod
cat: PROJECT
title: 项目 05：合成器 Pad 的呼吸式侧链
title_en: Project 05: Breathing sidechain for a synth pad
summary: 让 Pad 随底鼓起伏但不过度抽吸
summary_en: Let a pad breathe with the kick without obvious pumping.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1005
sources:
  - 站内方法条目：sidechain-compression、stereo-enhancement、delay-in-mix、compressor-parameters（2026-12-31 核对）。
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

在 120 BPM 的电子流行段落里，让宽 Pad 为底鼓和贝斯让出瞬态空间，同时保持持续的空气感。

## 制作步骤

1. 把 Pad 编成至少两个八度叠层：低层窄、 高层宽，先去掉低于 150 Hz 的内容避免与贝斯冲突。

2. 用底鼓触发侧链：先设 Ratio 2:1、Attack 30 ms、Release 等于半拍（120 BPM 时为 250 ms），压 1.5–2.5 dB。

3. 若仍抽吸，用音量自动化在每拍第一下画平滑下凹，深度约 2 dB、长度 80–120 ms，比纯压缩更可预测。

4. 侧链后用中置瞬态与宽 Pad 做对比，确保 Pad 在底鼓之后自然回升，而不是整个小节都在抖。

## 交付与验收

**交付物**

- Pad 双层音色与侧链设置工程。
- 无侧链、压缩侧链、自动化侧链三版。

**验收标准**

- 侧链后鼓点瞬态更清楚且 Pad 不产生明显抽吸。
- Pad 折叠到单声道时中频不塌陷。

## 关联阅读

方法依据与参数边界见站内条目：[sidechain compression](../../sidechain-compression/)、[stereo enhancement](../../stereo-enhancement/)、[delay in mix](../../delay-in-mix/)、[compressor parameters](../../compressor-parameters/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

In a 120 BPM electro-pop section, let a wide pad make room for the kick and bass transient while retaining air.

## Production steps

1. Layer the pad in at least two octaves: keep the low layer narrow and the upper layer wide; remove content below 150 Hz so it does not fight the bass.

2. Trigger sidechain from the kick. Start at 2:1, 30 ms attack, release of half a beat (250 ms at 120 BPM) and 1.5–2.5 dB gain reduction.

3. If pumping persists, draw a smooth 2 dB volume dip over 80–120 ms on each downbeat; it is more predictable than pure compression.

4. Compare the centred transient with the wide pad: the pad should recover after each kick instead of wobbling through the bar.

## Deliverables and acceptance

**Deliverables**

- A project with both pad layers and the sidechain settings.
- Three versions: no sidechain, compressor sidechain and automation sidechain.

**Acceptance criteria**

- Kick transients become clearer without audible pumping.
- The pad keeps its midrange weight when folded to mono.

## Related reading

Method references and parameter boundaries: [sidechain compression](../../sidechain-compression/), [stereo enhancement](../../stereo-enhancement/), [delay in mix](../../delay-in-mix/), [compressor parameters](../../compressor-parameters/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::
