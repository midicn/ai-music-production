---
id: projects/project-17-reverb-space
site: prod
cat: PROJECT
title: 项目 17：三种空间混响设计
title_en: Project 17: Designing three reverb spaces
summary: 用同一段干声做出近室、大厅与远场三种空间
summary_en: Use one dry take to build near-room, hall and distant spaces.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1017
sources:
  - 站内方法条目：reverb-space、reverb-algorithms、pre-delay、reverberation-time（2026-12-31 核对）。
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

用同一段 20 秒干声，分别做出小房间、音乐厅与远场环境三种版本，掌握混响时间、预延迟与湿声比例的取舍。

## 制作步骤

1. 把干声复制到三条辅助轨，分别加载卷积或算法混响：小房间 RT60 0.4 秒、音乐厅 2.2 秒、远场 3.5 秒。

2. 预延迟按空间递增：小房间 0–10 ms、大厅 30–50 ms、远场 80–120 ms；每次只改一个参数并做 A/B。

3. 对低鼓与低频保持干燥：在混响发送前做 120–200 Hz 高通；保持干声电平不变，只调湿声回报。

4. 最后把三种版本与干声排序试听，记录哪个参数变化最容易让声源“变远”，并检查每版单声道兼容性。

## 交付与验收

**交付物**

- 三段 20 秒对比音频：干声、小房间、音乐厅、远场。
- 参数表（RT60、预延迟、干湿比、低切）。

**验收标准**

- 三种空间差异明显但不人工，远场版本仍能辨清歌词。
- 所有混响返回不产生低于 -40 dBFS 的明显低频堆积。

## 关联阅读

方法依据与参数边界见站内条目：[reverb space](../../reverb-space/)、[reverb algorithms](../../reverb-algorithms/)、[pre delay](../../pre-delay/)、[reverberation time](../../reverberation-time/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

Use one twenty-second dry take to build a small room, a concert hall and a far-field space while learning reverb time, pre-delay and wet balance.

## Production steps

1. Copy the dry take onto three aux tracks and load convolution or algorithmic reverbs: small room RT60 0.4 s, hall 2.2 s, distance 3.5 s.

2. Increase pre-delay with distance: 0–10 ms room, 30–50 ms hall, 80–120 ms far field. Change one parameter at a time and A/B each move.

3. Keep low frequencies dry: high-pass the reverb send at 120–200 Hz, leave the dry level fixed and adjust only the wet return.

4. Rank dry, room, hall and far-field versions back to back, note which parameter most obviously creates distance, and check mono compatibility.

## Deliverables and acceptance

**Deliverables**

- Four 20-second clips: dry, small room, hall and far field.
- A parameter sheet (RT60, pre-delay, dry/wet, high-pass).

**Acceptance criteria**

- The spaces differ clearly without sounding artificial and lyrics remain intelligible in the far version.
- Wet returns show no low-frequency build-up above -40 dBFS.

## Related reading

Method references and parameter boundaries: [reverb space](../../reverb-space/), [reverb algorithms](../../reverb-algorithms/), [pre delay](../../pre-delay/), [reverberation time](../../reverberation-time/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::
