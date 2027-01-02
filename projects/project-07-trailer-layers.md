---
id: projects/project-07-trailer-layers
site: prod
cat: PROJECT
title: 项目 07：电影感预告片音效分层
title_en: Project 07: Layered sound design for a cinematic trailer
summary: 用冲击、上升与尾韵三层做一段 20 秒预告片音效
summary_en: Build a 20-second trailer hit from impact, rise and tail layers.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1007
sources:
  - 站内方法条目：job-foley、reverb-space、compressor-parameters、loudness-standards（2026-12-31 核对）。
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

为一段 20 秒黑屏转场设计三层音效：前 4 秒上升、落点冲击、8 秒尾韵，并保持动态对比。

## 制作步骤

1. 上升层用反向铙钹、噪声扫频与低频嗡鸣叠出，编辑成 4 秒从弱到强的曲线，落点前留 50 ms 静默。

2. 冲击层分三部分：50–80 Hz 低频正弦下扫、200–800 Hz 噪声爆点、2–6 kHz 高频裂片，各自独立包络后合并。

3. 尾韵使用长混响或反向采样，长度 6–8 秒并逐渐高通衰减，避免与随后旁白抢 1–3 kHz 清晰度。

4. 总线留 -6 dB 峰值余量，最后用限幅器仅收 2–3 dB 峰值；导出时附无尾韵版本方便后期贴合画面。

## 交付与验收

**交付物**

- 20 秒立体声 48 kHz/24 bit 母版与无尾韵分轨。
- 一份分层说明，标出每个采样来源与许可。

**验收标准**

- 落点比上升段至少高 6 dB 的短时响度，形成清楚动态对比。
- 所有采样来源可追溯，未使用未授权素材。

## 关联阅读

方法依据与参数边界见站内条目：[job foley](../../job-foley/)、[reverb space](../../reverb-space/)、[compressor parameters](../../compressor-parameters/)、[loudness standards](../../loudness-standards/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

Design a 20-second black-to-picture transition in three layers: a four-second rise, an impact and an eight-second tail with real dynamic contrast.

## Production steps

1. Build the four-second rise from reversed cymbal, filtered noise and a low hum, with a 50 ms gap of silence before the hit.

2. Split the impact into a 50–80 Hz sine drop, a 200–800 Hz noise burst and a 2–6 kHz crack; shape each envelope before combining.

3. Use a long reverb or reversed sample for an 8-second tail that narrows and high-passes as it decays, leaving 1–3 kHz clear for voiceover.

4. Leave -6 dB peak headroom on the bus and take no more than 2–3 dB with the limiter; deliver a tail-free stem for picture editors.

## Deliverables and acceptance

**Deliverables**

- A 20-second stereo 48 kHz/24-bit master plus a stem without the tail.
- A layer note listing every sample source and its licence.

**Acceptance criteria**

- The hit is at least 6 dB louder in short-term loudness than the rise, making the dynamic contrast clear.
- Every sample is traceable and no uncleared material is used.

## Related reading

Method references and parameter boundaries: [job foley](../../job-foley/), [reverb space](../../reverb-space/), [compressor parameters](../../compressor-parameters/), [loudness standards](../../loudness-standards/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::
