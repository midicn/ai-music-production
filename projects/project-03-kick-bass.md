---
id: projects/project-03-kick-bass
site: prod
cat: PROJECT
title: 项目 03：底鼓与贝斯的低频锁定
title_en: Project 03: Locking kick and bass in the low end
summary: 用侧链、音区与相位检查解决低频打架
summary_en: Resolve low-end clashes with sidechain, register separation and phase checks.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1003
sources:
  - 站内方法条目：kick-and-bass、sidechain-compression、phase-and-delay、eq-phase（2026-12-31 核对）。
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

让四拍底鼓与贝斯线在 60–120 Hz 各占其位，侧链后仍有律动而非抽吸感。

## 制作步骤

1. 单独听底鼓与贝斯：如果贝斯基频与底鼓基频落在同一音，先把贝斯临时升八度或移调试听。

2. 贝斯侧链压缩从 Ratio 4:1、Attack 10 ms、Release 80–120 ms、2–4 dB 增益衰减开始，用底鼓触发。

3. 让贝斯保留 200–800 Hz 的琴弦与指感，底鼓保留 2–5 kHz 的敲击点；两侧在同一频段只留一个主要声源。

4. 检查单声道兼容：合并到单声道后低频音量下降不超过 2 dB，否则先修正相位再谈宽度。

## 交付与验收

**交付物**

- 含侧链路由的工程片段与无侧链对照。
- 一段 30 秒循环，分别以音箱与耳机复核。

**验收标准**

- 侧链不再产生明显呼吸抽吸，鼓贝同奏时低频不浑浊。
- 单声道折叠后不丢低频，底鼓仍能穿透。

## 关联阅读

方法依据与参数边界见站内条目：[kick and bass](../../kick-and-bass/)、[sidechain compression](../../sidechain-compression/)、[phase and delay](../../phase-and-delay/)、[eq phase](../../eq-phase/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

Make a four-on-the-floor kick and bass line share 60–120 Hz without masking, keeping groove after sidechain instead of pumping.

## Production steps

1. Solo kick and bass. If the bass root sits on the same pitch as the kick fundamental, temporarily raise or transpose the bass and listen again.

2. Start sidechain compression at 4:1, 10 ms attack, 80–120 ms release and 2–4 dB gain reduction, triggered by the kick.

3. Keep the bass string and finger detail around 200–800 Hz and the kick click at 2–5 kHz; in any shared band let one source lead.

4. Check mono compatibility: a level drop of more than 2 dB when summed means fix phase before adding any stereo width.

## Deliverables and acceptance

**Deliverables**

- A project excerpt with the sidechain routing plus a no-sidechain version.
- One 30-second loop checked on both speakers and headphones.

**Acceptance criteria**

- No obvious pumping; kick and bass coexist without low-end mud.
- Folding to mono does not lose low end and the kick still cuts through.

## Related reading

Method references and parameter boundaries: [kick and bass](../../kick-and-bass/), [sidechain compression](../../sidechain-compression/), [phase and delay](../../phase-and-delay/), [eq phase](../../eq-phase/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::
