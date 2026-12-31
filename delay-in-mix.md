---
id: delay-in-mix
site: prod
cat: A6
title: 延迟的用法
title_en: Using Delay in a Mix
summary: 延迟先对齐节奏，再谈空间；重复落在空隙里才有用。
summary_en: Delay locks to the rhythm before it creates space; its repeats only help when they land in the gaps.
level: core
tags: [混音, 延迟, 节奏, 空间]
tags_en: [mixing, delay, rhythm, space]
alias: [延迟处理, 延时, delay use]
links:
  - "[[glossary:delay]]"
  - "[[glossary:reverb]]"
  - "[[instrument:acoustic-guitar]]"
  - "[[period:contemporary]]"
instances:
  - groove-000000 | 放克鼓组节奏清楚，适合判断延迟音符是否对齐（C1）
  - oga-000018 | 游戏城堡段结构清楚，重复容易听出是否落进空隙（C1）
  - openscore-000018 | 练声曲长句多，适合听延迟如何补住句尾（C1）
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, delay and spatial effects.
  - David Gibson, The Art of Mixing, rhythmic delay placement.
  - "https://en.wikipedia.org/wiki/Special:Search?search=Using%20Delay%20in%20a%20Mix · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
延迟一开就乱，通常不是延迟不好听，而是重复没和歌曲对齐。它是节奏工具在先、空间工具在后；重复落在主唱停顿或鼓的空隙里才有价值，落在歌词上就变成干扰。

## 读者前提与学习目标

读这一条前，应已知道延迟是把信号推迟后叠加，也明白附点音符和直音符的时值差别。不必记牢某首歌的设定，但要能在节拍上听出重复落在哪里。读完应能做到：按速度选一个时值起点；用发送方式统一控制效果；通过滤波和侧链让重复退到后面。相关术语可回查 [[glossary:delay]] 与 [[glossary:reverb]]，吉他背景可回查 [[instrument:acoustic-guitar]]。

## 问题

延迟一开，重复与底鼓错半拍，越听越乱；反馈加多后，中低频堆成一片；人声句尾被自己的重复盖住。问题通常不是延迟不好听，而是音符时值没有和歌曲对齐，滤波也没有做。

这三种毛病有个共同根源：参数选择脱离了歌曲。时值不对齐，重复就与节奏打架；反馈过高且不过滤，中低频不断叠加；不给重复让路，句尾就被自己盖住。把它们看成设置问题而不是效果问题，解决方向就清楚了。

## 目标与判断

延迟首先是一个节奏工具，其次才是空间工具。判断时把延迟单独听，重复应落在主唱停顿或鼓的空隙里；若重复与歌词抢字，就换时值或缩短。宽度不是越多越好，单声道延迟也能把一个元素推到侧后方。干声始终优先。

单独听延迟是判断的关键：把干声关掉，只听重复，看它是否落在空隙里。若与歌词抢字，换更短的时值或改音符类型。宽度不是质量指标，单声道延迟配合声像也能把元素推到侧后方。干声优先是底线：任何让主体变模糊的设置都要回退。判断时先节奏、后空间，顺序不能反。

```image
{"src":"assets/images/prod-delay-in-mix.svg","alt":"延迟的用法的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Using Delay in a Mix: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 确认歌曲速度，按八分附点或四分音符选一个时值作为起点。
2. 用发送而不用插入，让多个声部共享一个延迟并统一控制。
3. 反馈从较低比例起试，逐步增加，避免一上来就堆成一片。
4. 给重复加高通与低通，起点可设在三百赫兹高通、四千赫兹低通附近。
5. 需要干净人声时，让人声出现时侧链衰减延迟。
6. 单独听延迟，确认重复落在空隙里，再回到整体判断干声是否仍清晰。

## 做法

用发送而不用插入，方便统一控制。按歌曲速度选八分附点或四分音符，反馈从百分之十五到三十起试。给重复加三百赫兹高通与四千赫兹低通，让它退到后面。需要干净时加侧链衰减，让人声一开口延迟就让路。乒乓延迟只给一个元素用。

发送方式让多个声部共享一条延迟，反馈和滤波只调一处，也更符合空间一致性的听感。百分之十五到三十的反馈是起点，不是保证：素材和风格不同，合适的重复次数也不同。三百赫兹高通与四千赫兹低通是让重复退到后面的起点，实际边界要按素材听。侧链衰减让人声一开口重复就让路，是兼顾节奏和清晰度的常用手段。乒乓延迟个性强，只给一个元素用能避免整首歌都在左右摇摆。

## 具体案例

groove-000000 是放克鼓组，节奏清楚，适合判断延迟音符是否对齐：在鼓的空隙里听重复有没有落拍，可按 ID 检索核对。

oga-000018 是游戏城堡段，结构清楚，重复容易听出是否落进空隙，适合检验时值选择。openscore-000018 是练声曲，长句多，适合听延迟如何补住句尾而不盖住歌词。三条素材都真实存在，分别对应节奏对齐、空隙判断和句尾补充三种典型场景；它们都不是已经做好延迟的成品，需要自己另做处理对照。

## 听什么

听重复是否落在拍点上，是否盖住下一个字，句尾是否自然消失。下面四个音先听原声，再想象每次重复落在哪里。

听重复时同时注意三件事：落点是否在拍上、是否盖住下一个字、句尾是否自然淡出。反馈与滤波决定重复消失是否自然，时值决定落点。把延迟单独听一遍再回到整体，是避免它悄悄抢走主体位置的简单办法；若单独听时重复已经盖住无形中的下一拍，回到整体只会更乱。下面四个音是干净的，先听原声，再想象八分附点会放在哪里，以及那样会不会挤到下一个音。

```audiolab
{"type":"instrument","gm":"Electric Guitar (clean)","synth":"plucked","phrase":["E4","B4","G4","D5"],"label":"重复落在空隙里","label_en":"Repeats that land in the gaps","hint":"听每个音之后的空位，再想八分附点会放在哪","hint_en":"Hear the space after each note and picture where a dotted eighth would sit"}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 以为延迟可以替代混响 | 需要的是空间还是节奏重复 | 空间用混响，节奏用延迟 |
| 以为反馈越多越宽 | 中低频是否堆积、重复是否抢字 | 降低反馈，加滤波 |
| 以为人声必须加延迟 | 主体是否因此需要处理 | 干声优先，必要时才加 |
| 重复与底鼓错拍 | 时值是否与速度对齐 | 换时值或缩短延迟 |
| 中低频堆成一片 | 反馈是否过高、是否滤波 | 降低反馈，加高通低通 |
| 句尾被重复盖住 | 是否用了侧链衰减 | 让人声出现时压低延迟 |

## 常见误解

以为延迟可以替代混响；以为反馈越多越宽；以为人声必须加延迟。延迟的重复是离散的、可数的，混响是密集的、连续的，两者职责不同；宽度也不由反馈量决定。人声是否需要延迟取决于歌曲，不是默认选项。

## 练习与验收标准

做三个练习。第一，取一段放克鼓，按速度选八分附点和四分音符各做一版，单独听重复，判断哪个落进空隙。第二，把反馈从低往高试，找出中低频开始堆积的临界点，再加高通低通听是否改善。第三，在一句人声上加入侧链衰减，比较 opening 与关闭时句尾的清晰度。

验收标准是：能说清延迟与混响的分工；能用发送方式让多个声部共享一条延迟；能判断重复是否落在空隙而不抢字。做到这三点，延迟就从制造空间的模糊效果，变成了可对齐节奏、可预测落点的实用工具。
:::

::: en
When a delay turns a mix into mush, the problem is rarely the effect itself — the repeats are not locked to the song. Delay is a rhythmic tool first and a spatial one second; repeats only help when they land in vocal pauses or drum gaps, and become interference when they land on the lyric.

```image
{"src":"assets/images/prod-delay-in-mix-en.svg","alt":"延迟的用法的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Using Delay in a Mix: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that delay puts a signal off in time and sums it back, and that dotted and straight note values differ in length. You need not memorise a song's settings, but you should hear where repeats fall against the beat. By the end you should be able to: pick a note value from tempo as a starting point; use a send for unified control; and push repeats back with filtering and ducking. Revisit [[glossary:delay]] and [[glossary:reverb]] for terminology, and [[instrument:acoustic-guitar]] for guitar background.

## The problem

Turn on a delay and the repeats fall half a beat away from the kick, making the groove messier. More feedback piles up the low mids, and the vocal's own repeats cover the end of its phrases. The delay is rarely the problem; the note value is not locked to the song and repeats are unfiltered.

These three faults share a root: settings chosen apart from the song. Misaligned note value makes repeats fight the rhythm; high feedback without filtering stacks low mids; repeats that do not yield cover the phrase end. See them as settings problems rather than effect problems and the direction becomes clear.

## Goal and judgement

Delay is a rhythmic tool first and a spatial tool second. Solo the effect and check that repeats land in vocal pauses or drum gaps. If they compete with the lyric, change the note value or shorten the delay. Width is not a measure of quality; a mono delay can push an element back and to one side. The dry signal always comes first.

Soloing the delay is the key judgement: turn off the dry signal and hear whether repeats land in the gaps. If they compete with the lyric, choose a shorter value or different note type. Width is not quality; a mono delay with panning can push an element back and off-centre. Dry-first is the bottom line: any setting that blurs the main part should be rolled back. Judge rhythm before space, in that order.

## Actionable steps

1. Confirm the song tempo and pick a dotted eighth or quarter note as a starting value.
2. Use a send rather than an insert so several parts share one delay under one control.
3. Start feedback low and increase gradually instead of piling up immediately.
4. Filter the repeats with high-pass and low-pass; a starting point is high-pass near 300 Hz and low-pass near 4 kHz.
5. For a clean lead, duck the delay whenever the voice is present.
6. Solo the delay to confirm repeats land in gaps, then return to the whole mix and check the dry signal is still clear.

## Method

Use a send rather than an insert so the effect stays under one control. Choose a dotted eighth or a quarter note at the song tempo, and start with fifteen to thirty percent feedback. High-pass the repeats at three hundred hertz and low-pass them at four thousand so they sit behind. For a clean lead, duck the delay whenever the voice is present. Reserve ping-pong for one element only.

A send lets several parts share one delay, so feedback and filtering are adjusted once and the sense of space stays consistent. Fifteen to thirty percent feedback is a starting point, not a promise: material and style change the right number of repeats. The 300 Hz high-pass and 4 kHz low-pass are starting points for pushing repeats back; adjust by ear. Ducking makes repeats yield whenever the vocal enters, a common way to keep both rhythm and clarity. Ping-pong is distinctive, so using it on one element avoids a whole song swaying left and right.

## Concrete cases

groove-000000 is a funk kit with a clear rhythm, ideal for judging whether delay notes align: listen in the drum gaps for whether repeats land on the beat. It can be checked by ID.

oga-000018 is a game castle section with clear structure, where repeats reveal whether they fall into the gaps, good for testing note-value choice. openscore-000018 is a vocalise with long phrases, suited to hearing how delay fills a phrase end without covering the lyric. All three are real entries covering rhythmic alignment, gap judgement and phrase-end filling; none is a finished delay product, so build the comparison yourself.

## What to listen for

Hear whether repeats land on the beat, cover the next word, or let the tail disappear naturally. The four notes below are dry; hear them, then picture where each repeat falls.

Judge three things at once: whether the landing is on the beat, whether it covers the next word, and whether the tail fades naturally. Feedback and filtering decide how natural the fade is; note value decides the landing. The four notes below are clean; hear them dry, then picture where a dotted eighth would sit and whether it would crowd the next note.

```audiolab
{"type": "instrument", "gm": "Electric Guitar (clean)", "synth": "plucked", "phrase": ["E4", "B4", "G4", "D5"], "label": "Repeats that land in the gaps", "label_en": "Repeats that land in the gaps", "hint": "听每个音之后的空位，再想八分附点会放在哪", "hint_en": "Hear the space after each note and picture where a dotted eighth would sit"}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Delay assumed to replace reverb | Whether you need space or rhythmic repeats | Use reverb for space, delay for rhythm |
| More feedback assumed to mean more width | Low mids piling up, repeats competing with words | Lower feedback, add filtering |
| Every vocal assumed to need delay | Whether the main part needs treatment | Dry first; add only when warranted |
| Repeats off the kick | Note value aligned to tempo? | Change value or shorten delay |
| Low mids pile into a wash | Feedback too high, no filtering | Lower feedback, add high-pass and low-pass |
| Phrase end covered by repeats | Ducking in use? | Duck the delay when the voice enters |

## Common misconceptions

That delay can replace reverb; that more feedback means more width; that every vocal needs a delay. Delay's repeats are discrete and countable, reverb is dense and continuous, so their jobs differ; width is not set by feedback. Whether a vocal needs delay depends on the song, not on a default.

## Exercises and acceptance criteria

Run three exercises. First, take a funk drum passage and make two versions with dotted eighth and quarter note, solo the delay and judge which lands in the gaps. Second, raise feedback from low to find where low mids begin to pile up, then add high-pass and low-pass to hear the improvement. Third, add ducking to a vocal phrase and compare phrase-end clarity with ducking on and off.

The acceptance criteria are these: you can state the division of labour between delay and reverb; you can share one delay among several parts with a send; and you can judge whether repeats land in gaps without competing with words. Reach that point and delay turns from a vague space effect into a tool you can lock to the rhythm.
:::
