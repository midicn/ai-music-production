---
id: swing-quantize
site: prod
cat: B2
title: 摇摆量化
title_en: Swing Quantise
summary: 把后半拍往后挪，让平直的八分变成三连音感。
summary_en: Pushes every second eighth later so an even grid takes on a triplet feel.
level: standard
tags: [音序, 摇摆, 量化, 律动]
tags_en: [sequencing, swing, quantise, groove]
alias: [摇摆量化, 摇摆, 摇摆网格, swing, swing quantize, shuffle]
links:
  - "[[glossary:syncopation]]"
  - "[[glossary:tempo]]"
  - "[[instrument:sequencer]]"
instances:
  - groove-000667 | 新奥尔良 shuffle，八分音符前长后短
  - groove-000494 | 爵士摇摆鼓型，ride 的长短比例清楚
  - groove-000014 | 爵士放克律动，适合对照摇摆的十六分
sources:
  - 摇摆百分比与三连音比例的换算（爵士演奏与音序软件说明）。
  - 摇摆网格对八分与十六分细分的处理，参考节奏编程惯例。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
摇摆量化把每一对八分音符的后半拍往后挪，让平直的格子长出长短相间的步子。

## 难在哪

爵士、蓝调与部分流行歌的八分不是等分，而是前长后短。用直网格弹或量化，后半拍会显得抢；完全靠手弹，又难以每遍一样。

## 声音是怎么来的

平直八分的前后两半各占一半，三连音感则是前三分之二、后三分之一。摇摆量常用百分比表示，百分之五十是平直，百分之六十七接近三连音。网格把每对细分中的第二个点整体后移，强拍不动。

## 旋钮与做法

先决定摇摆的是八分还是十六分；轻摇摆取百分之五十四到五十八，硬摇摆取百分之六十以上；只作用于踩镲、ride 与节奏吉他，旋律保持直音；已有的三连音材料不要再套摇摆格。

## 耳朵要抓的点

听每一对音的长短比例，跟着点头是否能对上。比例过头会变成三连音，比例不足则像单纯的迟到。

## 容易弄错的

摇摆不是速度变化，拍速始终不变；它也不只属于爵士，任何需要前长后短的律动都用得上。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e e e e e e e","bpm":120,"label":"平直的八分","label_en":"Straight eighths","hint":"记住这个平直感，再想后半拍要挪多少","hint_en":"Hold this even feel, then move the second half"}
```

## 为什么这些判据成立
爵士、蓝调与部分流行歌的八分不是等分，而是前长后短；用直网格弹或量化，后半拍会显得抢，完全靠手弹又难以每遍一样，所以需要一种可重复又不平直的网格。平直八分的前后两半各占一半，三连音感则是前三分之二、后三分之一；摇摆量常用百分比表示，百分之五十是平直，百分之六十七接近三连音，这说明百分比描述的是一对音内部的长短比例，而不是速度。网格把每对细分中的第二个点整体后移、强拍不动，所以拍速始终不变；把摇摆当成速度变化，会同时挪动强拍，律动就散了。先决定摇摆的是八分还是十六分，是因为网格作用在不同细分上；轻摇摆取 54 到 58、硬摇摆取 60 以上，是因为比例过头就变成三连音、比例不足则像单纯的迟到。只作用于踩镲、ride 与节奏吉他、旋律保持直音，是因为若所有声部同时摇摆，长短关系会叠在一起难以辨认；已有的三连音材料不要再套摇摆格，是因为两层摆动会互相干扰。听每一对音的长短比例、跟着点头是否能对上，是判断摇摆是否成立的直接方法。摇摆也不只属于爵士，任何需要前长后短的律动都用得上。

```image
{"src":"assets/images/prod-swing-quantize.svg","alt":"摇摆量化的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Swing Quantise: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作
1. 先决定摇摆的是八分还是十六分，确认网格作用在哪种细分上。
2. 从平直的 50 开始，把后半拍往后挪，听长短比例是否出现。
3. 轻摇摆取 54 到 58，硬摇摆取 60 以上，分别回听，确认没有变成三连音。
4. 只作用于踩镲、ride 与节奏吉他，旋律保持直音。
5. 已有的三连音材料不要套摇摆格，避免两层摆动互相干扰。
6. 跟着点头，确认每一对音的长短比例对得上；比例过头会变成三连音，不足则像迟到。
7. 回到本页 audiolab，记住平直感，再想后半拍要挪多少。

## 常见故障定位
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 后半拍显得抢 | 用了平直网格 | 把后半拍后移，从 50 起逐步试 |
| 摇摆变成三连音 | 百分比过头 | 退回 54 到 58 的轻摇摆起点 |
| 听起来只是迟到 | 百分比不足 | 适度增加后移量，再点头核对 |
| 强拍跟着移动 | 把摇摆当成速度变化 | 保持强拍不动，只移动每对后半拍 |
| 长短关系难以辨认 | 所有声部同时摇摆 | 只作用于踩镲、ride 与节奏吉他，旋律保持直音 |
| 出现两层摆动 | 三连音材料又套摇摆格 | 三连音材料保持原样 |

## 相关条目

进一步对照：[[glossary:syncopation]]、[[glossary:tempo]]、[[instrument:sequencer]]。
:::

::: en
Swing quantise pushes the second half of every eighth-note pair later, so an even grid grows a long-short step.

```image
{"src":"assets/images/prod-swing-quantize-en.svg","alt":"摇摆量化的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Swing Quantise: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it gets hard

Jazz, blues and some pop do not divide eighths evenly; the first half is longer. A straight grid makes the second half sound early, while playing by hand rarely repeats the same feel.

## Where the sound comes from

A straight eighth splits evenly, while a triplet feel gives two thirds to the first half and one third to the second. Swing amount is often a percentage: fifty is straight and sixty-seven approaches triplets. The grid moves the second point of each pair and keeps downbeats fixed.

## Settings and practice

Decide whether eighths or sixteenths swing. Use fifty-four to fifty-eight percent for light swing and sixty percent or more for hard swing. Apply it to hats, ride and rhythm guitar while the melody stays straight, and do not put a swing grid under existing triplets.

## What the ear catches

Hear the length ratio inside each pair and whether your foot still agrees. Too much becomes triplets, too little sounds merely late.

## Common misunderstandings

Swing is not a tempo change, since the beat stays fixed. It is not exclusive to jazz either; any long-short groove can use it.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "e e e e e e e e", "bpm": 120, "label": "Straight eighths", "label_en": "Straight eighths", "hint": "记住这个平直感，再想后半拍要挪多少", "hint_en": "Hold this even feel, then move the second half"}
```

## Walkthrough
1. Decide first whether eighths or sixteenths swing and confirm which subdivision the grid acts on.
2. Start from straight fifty and move the second half later, listening for the long-short ratio to appear.
3. Try light swing at 54 to 58 and hard swing at sixty or more, listening back to confirm it has not become triplets.
4. Apply it only to hats, ride and rhythm guitar, keeping the melody straight.
5. Do not put a swing grid under existing triplet material, so the two layers do not interfere.
6. Nod along and confirm the long-short ratio of each pair agrees; too far becomes triplets, too little is merely late.
7. Return to the audiolab on this page, hold the even feel, then decide how far the second half should move.

## Troubleshooting
| Symptom | Likely cause | First check |
|---|---|---|
| The second half sounds early | A straight grid is in use | Move the second half later, starting from fifty |
| Swing becomes triplets | Percentage too high | Return to light swing at 54 to 58 |
| It sounds merely late | Percentage too low | Increase the shift a little and nod to check |
| Downbeats move too | Swing treated as a tempo change | Keep downbeats fixed and move only the second half of each pair |
| Long-short relations are hard to read | Every part swings at once | Apply swing only to hats, ride and rhythm guitar and keep the melody straight |
| Two layers of swing appear | Triplet material given a swing grid | Leave the triplet material as it is |

## Exercises and acceptance criteria
Exercise one: make three swing settings starting from straight fifty and record the long-short ratio. Pass: you can state the audible difference between 54 to 58 and sixty-plus. Exercise two: nod along and check that the swing agrees. Pass: you can hear both failures, becoming triplets and merely being late. Exercise three: swing only the hats on a passage and keep the melody straight. Pass: you can explain why swinging every part makes the long-short relation hard to read. Pass all three and you have treated swing as a bounded groove treatment rather than a tempo change.

## Related entries

See also: [[glossary:syncopation]], [[glossary:tempo]], [[instrument:sequencer]].
:::
