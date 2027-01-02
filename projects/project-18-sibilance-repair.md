---
id: projects/project-18-sibilance-repair
site: prod
cat: PROJECT
title: 项目 18：齿音与共振清理复核
title_en: Project 18: Sibilance and resonance cleanup
summary: 对一条问题人声做齿音、共振与噪声的系统清理
summary_en: Systematically clean sibilance, resonances and noise from a problem vocal take.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1018
sources:
  - 站内方法条目：dynamic-eq、eq-q-factor、vocal-chain、fabfilter-pro-q（2026-12-31 核对）。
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

在不发闷的前提下修复一条齿音刺耳、400 Hz 浑浊且带低频隆鸣的人声。

## 制作步骤

1. 先用扫频找问题：在 80–400 Hz 与 4–10 kHz 用窄 Q 的增强扫一遍，记录最刺耳的两个中心频率。

2. 低频用 70–90 Hz 高通；400 Hz 附近做 1.5–3 dB 的窄带衰减，Q 值约 2–4，避免宽频削弱胸声。

3. 齿音用 6–9 kHz 动态均衡或去齿音器，只看超过阈值的峰值，单次衰减不超过 4 dB，串联两级时总衰减不超过 6 dB。

4. 以 30% 与 100% 处理量做 A/B，并对比处理前后频谱；如果人声变薄，回退 1–2 dB 的衰减而不是加激励器。

## 交付与验收

**交付物**

- 处理前后 30 秒 A/B 对照。
- 处理链参数表与扫频记录。

**验收标准**

- 齿音不再刺耳但“s”音没有消失，400 Hz 浑浊感下降且人声仍有厚度。
- 处理量在 100% 时无明显噪声抽吸或金属感。

## 关联阅读

方法依据与参数边界见站内条目：[dynamic eq](../../dynamic-eq/)、[eq q factor](../../eq-q-factor/)、[vocal chain](../../vocal-chain/)、[fabfilter pro q](../../fabfilter-pro-q/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

Repair a harsh, muddy vocal take with sibilance, 400 Hz build-up and low-frequency rumble without making it dull.

## Production steps

1. Sweep first: boost with a narrow Q between 80–400 Hz and 4–10 kHz and note the two most offending centre frequencies.

2. High-pass at 70–90 Hz and cut 1.5–3 dB around 400 Hz with Q of about 2–4, keeping the cut narrow so chest tone survives.

3. Use dynamic EQ or a de-esser at 6–9 kHz on peaks only: no more than 4 dB per stage and no more than 6 dB in total.

4. A/B at 30% and 100% processing and compare spectra. If the voice thins out, back off 1–2 dB rather than adding an exciter.

## Deliverables and acceptance

**Deliverables**

- A 30-second before/after A/B clip.
- A signal-chain parameter sheet and sweep notes.

**Acceptance criteria**

- Sibilance no longer pierces while the s sound survives; 400 Hz mud falls without losing body.
- At 100% processing there is no obvious noise pumping or metallic tone.

## Related reading

Method references and parameter boundaries: [dynamic eq](../../dynamic-eq/), [eq q factor](../../eq-q-factor/), [vocal chain](../../vocal-chain/), [fabfilter pro q](../../fabfilter-pro-q/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::
