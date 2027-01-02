---
id: projects/project-15-dialogue-match
site: prod
cat: PROJECT
title: 项目 15：对白室内声匹配
title_en: Project 15: Matching dialogue to an interior space
summary: 把干声对白匹配进教室场景的室内混响
summary_en: Place dry dialogue inside a classroom scene with matched room reverb.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1015
sources:
  - 站内方法条目：reverb-space、reverb-algorithms、pre-delay、adobe-audition（2026-12-31 核对）。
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

为 40 秒教室场景的对白重建空间感，使近景、中景、远景三句台词处在同一房间但距离可辨。

## 制作步骤

1. 先判断房间体积与表面：教室约 8×10 米、硬墙与吸音天花板，混响时间从 0.6–0.9 秒试起。

2. 近景对白干声为主，只加短早期反射；中景把干声降 2 dB、湿声升 2 dB；远景再降干声并增加低频衰减。

3. 对白均衡先做 80 Hz 低切与 3–4 kHz 提亮，再进入混响；混响返回高通 200 Hz 避免低频浑浊。

4. 把对白与环境声轨一起播放，检查每句台词的尾音是否自然延续到下一句；必要时用自动化拉低背景音乐 2–3 dB。

## 交付与验收

**交付物**

- 40 秒对白轨与含混响的立体声版本。
- 三句台词的距离参数记录（干湿比、预延迟、混响时间）。

**验收标准**

- 三句对白处在同一空间但前后距离可辨。
- 对白在背景音乐与室内环境声中始终清晰。

## 关联阅读

方法依据与参数边界见站内条目：[reverb space](../../reverb-space/)、[reverb algorithms](../../reverb-algorithms/)、[pre delay](../../pre-delay/)、[adobe audition](../../adobe-audition/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

Rebuild the room for forty seconds of classroom dialogue so close, mid and far lines share one space yet keep their distance.

## Production steps

1. Estimate room size and surfaces first: a classroom roughly 8×10 m with hard walls and an absorbent ceiling suggests 0.6–0.9 s reverb to test.

2. Keep close dialogue mostly dry with early reflections; for mid-distance drop dry 2 dB and raise wet 2 dB; for far lines lower dry again and damp highs.

3. High-pass dialogue at 80 Hz and add presence around 3–4 kHz before the reverb; high-pass the reverb return at 200 Hz.

4. Play dialogue against ambience and check each line's tail hands over naturally to the next; duck music 2–3 dB if it masks consonants.

## Deliverables and acceptance

**Deliverables**

- A 40-second dialogue stem and a stereo version with reverb.
- A distance note for the three lines (dry/wet, pre-delay, reverb time).

**Acceptance criteria**

- All three lines sit in one room yet their distance is still readable.
- Dialogue stays intelligible over the ambience and music.

## Related reading

Method references and parameter boundaries: [reverb space](../../reverb-space/), [reverb algorithms](../../reverb-algorithms/), [pre delay](../../pre-delay/), [adobe audition](../../adobe-audition/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::
