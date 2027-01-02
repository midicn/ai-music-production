---
id: step-sequencer
site: prod
cat: B2
title: 步进音序器
title_en: Step Sequencer
summary: 把时间切成等长格子，每格决定这一步响不响。
summary_en: A grid of equal cells where each cell answers one question, whether that step fires.
level: standard
tags: [音序, 步进, 鼓机, 节奏]
tags_en: [sequencing, step sequencing, drum machine, rhythm]
alias: [步进音序器, 步进序列, 步进编排, step sequencer, step seq]
links:
  - "[[instrument:sequencer]]"
  - "[[glossary:sequence]]"
  - "[[glossary:tempo]]"
instances:
  - groove-000000 | 放克鼓型按十六步排列，开关与重音一眼可辨
  - groove-001103 | 迪斯科的四拍底鼓，每步位置最规整
  - oga-000000 | 二十三秒的游戏配乐，短小到能整段数清步数
sources:
  - 步进音序的格子模型与连步用法；鼓机与音序软件说明是主要依据。
  - 步长、重音与概率触发的参数范围——依据来自电子音乐制作惯例。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
步进音序器把时间切成等长的格子，每一格只回答一个问题：这一步响不响。

## 要解决的事

鼓机与舞曲依赖十六分音符级的重复，靠手弹很难每遍都落在同一位置。演奏关心手感，步进关心位置；把动作拆成开关，重复才稳定。

## 声音是怎么来的

一条轨道是一行格子，行对应音高或鼓件，列对应步。每步有开关、力度与音高偏移，连步把相邻格并成一个长音。时钟每走一步，引擎读取整列，同时触发所有打开的行。步长由音符时值决定，一小节十六步就是十六分音符。

## 旋钮与做法

先定步长与循环长度，再放底鼓和军鼓，最后补踩镲。重音放在每四步的第一格；连步用于滑音与长音；用概率触发或几毫秒的微移打散机械感。改速度后确认步长仍按拍计算，而不是按秒。

## 耳朵要抓的点

听同一格重复时的稳定度，以及重音落在第几步。关掉踩镲只听底鼓，判断骨架是否成立；再打开踩镲，听十六分的密度有没有盖过人声。

## 容易弄错的

步进不等于电子音乐，任何需要精确重复的段落都能用。步进器也不等于量化，格子只是输入方式，输出仍可带力度与微差。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":138,"label":"十六个等长的步","label_en":"Sixteen equal steps","hint":"先数十六格，再听重音落在第几步","hint_en":"Count sixteen cells, then hear where the accent falls"}
```

## 为什么这些判据成立
鼓机与舞曲依赖十六分音符级的重复，靠手弹很难每遍都落在同一位置；演奏关心手感、步进关心位置，把动作拆成开关，重复才稳定。一条轨道是一行格子，行对应音高或鼓件、列对应步，每步有开关、力度与音高偏移，连步把相邻格并成一个长音；时钟每走一步读取整列，同时触发所有打开的行，这说明位置是离散而确定的。步长由音符时值决定，一小节十六步就是十六分音符，所以改速度后要确认步长仍按拍计算而不是按秒；按秒会让速度变化时步距失真。重音放在每四步的第一格，是因为听者以四步为一组建立律动；连步用于滑音与长音，概率触发或几毫秒的微移打散机械感，是因为完全确定的重复会显得僵硬。关掉踩镲只听底鼓，判断骨架是否成立，是因为高频细节会掩盖底层结构；再打开踩镲听十六分的密度有没有盖过人声，是因为格子越密越容易占用中高频空间。步进不等于电子音乐，任何需要精确重复的段落都能用；步进器也不等于量化，格子只是输入方式，输出仍可带力度与微差。

```image
{"src":"assets/images/prod-step-sequencer.svg","alt":"步进音序器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Step Sequencer: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作
1. 先定步长与循环长度，确认一小节十六步对应十六分音符。
2. 先放底鼓和军鼓，再补踩镲，听骨架是否成立。
3. 把重音放在每四步的第一格，听律动是否以四步为一组。
4. 用连步做滑音与长音，用概率触发或几毫秒微移打散机械感。
5. 改速度后确认步长仍按拍计算，而不是按秒。
6. 关掉踩镲只听底鼓，再打开听十六分密度有没有盖过人声。
7. 回到本页 audiolab，先数十六格，再听重音落在第几步。

## 常见故障定位
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 改速度后步距不对 | 步长按秒而不是按拍 | 把步长改回按拍计算，重听一次 |
| 重复听起来僵硬 | 每步力度与位置完全一致 | 加概率触发或几毫秒微移 |
| 骨架听不清 | 踩镲密度盖过底鼓 | 关掉踩镲，只听底鼓军鼓 |
| 十六分盖过人声 | 格子过密或力度过高 | 删掉多余格子，降低踩镲力度 |
| 长音变成一串短音 | 没有用连步 | 把相邻格并成长音 |
| 重音位置混乱 | 没有以四步为一组 | 把重音放回每四步第一格 |

## 相关条目

进一步对照：[[instrument:sequencer]]、[[glossary:sequence]]、[[glossary:tempo]]。
:::

::: en
A step sequencer cuts time into equal cells, and each cell answers one question: does this step fire.

```image
{"src":"assets/images/prod-step-sequencer-en.svg","alt":"步进音序器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Step Sequencer: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

Drum machines and dance need sixteenth-note repetition that lands identically every pass. Playing by hand is about touch, while step sequencing is about position. Turning gestures into switches makes repetition stable and every cell editable.

## Where the sound comes from

One row is a lane, one column a step. Each cell holds on, off, velocity and pitch offset, and a tie joins adjacent cells into one note. On each clock step the engine reads the column and fires every active lane. Sixteen steps in a bar means sixteenth notes.

## Settings and practice

Set step length and loop length, place kick and snare, then add hats. Accent the first of every four steps, use ties for slides, and add probability or a micro-shift of a few milliseconds. After a tempo change, confirm steps still follow beats.

## What the ear catches

Hear how steady a repeated cell is and which step carries the accent. Mute the hats for the kick skeleton, then judge whether the sixteenths crowd the vocal.

## Common misunderstandings

Step sequencing is not only for electronic music, and a grid is not quantise. The grid is an input method, while the output can still carry velocity and timing offsets.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "s s s s s s s s s s s s s s s s", "bpm": 138, "label": "Sixteen equal steps", "label_en": "Sixteen equal steps", "hint": "先数十六格，再听重音落在第几步", "hint_en": "Count sixteen cells, then hear where the accent falls"}
```

## Walkthrough
1. Set step length and loop length first, confirming that sixteen steps in a bar are sixteenth notes.
2. Place kick and snare first, then add hats, and hear whether the skeleton holds.
3. Put the accent on the first of every four steps and hear whether the groove groups in fours.
4. Use ties for slides and long notes, and probability or a few milliseconds of shift to break stiffness.
5. After a tempo change, confirm step length still follows beats rather than seconds.
6. Mute the hats and listen to the kick alone, then restore them and check whether the sixteenths crowd the vocal.
7. Return to the audiolab on this page, count sixteen cells, then hear where the accent falls.

## Troubleshooting
| Symptom | Likely cause | First check |
|---|---|---|
| Step spacing changes with tempo | Step length set in seconds rather than beats | Return step length to beat-based timing and listen again |
| Repetition sounds stiff | Every velocity and position is identical | Add probability or a few milliseconds of shift |
| Skeleton inaudible | Hat density covers the kick | Mute the hats and listen to kick and snare alone |
| Sixteenths crowd the vocal | Too many cells or too much hat velocity | Remove extra cells and lower hat velocity |
| A long note becomes a string of shorts | No tie used | Join adjacent cells into one long note |
| Accent position is confused | No grouping in fours | Return the accent to the first of every four steps |

## Exercises and acceptance criteria
Exercise one: write a drum pattern in sixteen cells and mark which step carries the accent. Pass: you can count sixteen cells and hear the accent's position. Exercise two: change the tempo once and check that step spacing still follows beats. Pass: you can explain what second-based timing would do. Exercise three: mute the hats to hear the skeleton, then restore them and check density. Pass: you can judge whether the skeleton holds and whether density crowds the vocal. Pass all three and you have treated the step sequencer as a way of writing precise repetition rather than an electronic sound.

## Related entries

See also: [[instrument:sequencer]], [[glossary:sequence]], [[glossary:tempo]].
:::
