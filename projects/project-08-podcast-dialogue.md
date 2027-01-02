---
id: projects/project-08-podcast-dialogue
site: prod
cat: PROJECT
title: 项目 08：双人播客对白剪辑
title_en: Project 08: Two-person podcast dialogue edit
summary: 把两条远程录音剪成 8 分钟节奏自然的播客片段
summary_en: Edit two remote recordings into an eight-minute podcast segment with natural pacing.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1008
sources:
  - 站内方法条目：adobe-audition、vocal-chain、loudness-standards、job-podcast-jingle（2026-12-31 核对）。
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

完成一段 8 分钟双人对话：响度一致、齿音受控、剪掉重启与长停顿但不损语义。

## 制作步骤

1. 把两人音轨各放一轨并做 10 ms 以内的对齐；用各自 30 秒独白匹配响度到 -16 LUFS 左右。

2. 按句子剪掉口误、重复开头与超过 1.2 秒的无信息停顿，保留自然呼吸；每处剪辑做 10–20 ms 交叉淡化。

3. 各自做 80 Hz 低切、200–400 Hz 清理与 5–8 kHz 去齿音；不要用降噪器过度处理，以免声音发闷。

4. 整段送入总线压限：压缩比 2:1、2–3 dB 增益衰减，限幅器把真峰值控制在 -1 dBTP，最后导出 MP3 与 WAV 各一版。

## 交付与验收

**交付物**

- 8 分钟成片 WAV 与 192 kbps MP3。
- 剪辑日志：每处删减的时间码与理由。

**验收标准**

- 两人响度差小于 1 LU，整段无爆音或明显口水音。
- 剪辑后语句通顺，没有截断词尾或改变原意。

## 关联阅读

方法依据与参数边界见站内条目：[adobe audition](../../adobe-audition/)、[vocal chain](../../vocal-chain/)、[loudness standards](../../loudness-standards/)、[job podcast jingle](../../job-podcast-jingle/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

Finish an eight-minute two-person conversation with matched loudness, controlled sibilance, natural pacing and no lost meaning.

## Production steps

1. Put each speaker on a separate track and align within 10 ms. Use 30 seconds of solo speech from each to match loudness around -16 LUFS.

2. Cut fluffs, repeated starts and empty pauses over 1.2 seconds by phrase, keep natural breaths, and crossfade every edit over 10–20 ms.

3. Apply an 80 Hz high-pass, clean 200–400 Hz and de-ess around 5–8 kHz to each voice; avoid over-denoising, which makes voices dull.

4. Use 2:1 bus compression with 2–3 dB gain reduction and a limiter at -1 dBTP true peak. Export both WAV and MP3.

## Deliverables and acceptance

**Deliverables**

- An eight-minute master WAV and a 192 kbps MP3.
- An edit log giving the timecode and reason for every cut.

**Acceptance criteria**

- The two voices sit within 1 LU and there are no plosive spikes or obvious mouth clicks.
- Every sentence remains grammatical; no word tails are clipped and no meaning changes.

## Related reading

Method references and parameter boundaries: [adobe audition](../../adobe-audition/), [vocal chain](../../vocal-chain/), [loudness standards](../../loudness-standards/), [job podcast jingle](../../job-podcast-jingle/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::
