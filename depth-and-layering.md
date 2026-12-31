---
id: depth-and-layering
site: prod
cat: A6
title: 前后层次
title_en: Front-to-Back Depth
summary: 远近由电平、频段、瞬态与混响共同决定，不只靠音量。
summary_en: Distance comes from level, spectrum, transients and reverb together, not level alone.
level: core
tags: [混音, 层次, 深度, 混响]
tags_en: [mixing, depth, layering, reverb]
alias: [前后层次, 深度, 远近, depth, layering]
links:
  - "[[glossary:reverb]]"
  - "[[glossary:delay]]"
  - "[[instrument:drum-kit]]"
  - "[[period:romantic]]"
instances:
  - pdmx-000450 | 合唱、独唱与乐队并存，远近层次本来就有
  - oga-000002 | 游戏场景元素多，干湿差异大，层次容易糊
  - groove-000007 | 慢速摇滚鼓，近场敲击与房间感的差别容易听
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, depth and reverb chapter.
  - David Gibson, The Art of Mixing, front-to-back perspective.
  - "https://en.wikipedia.org/wiki/Special:Search?search=Front-to-Back%20Depth · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
所有轨都贴在同一平面时，音量再准也会挤。远近不是玄学，它由电平、频段、瞬态和混响共同决定。把这一条当成四个旋钮的组合，而不是一个音量推子，层次感才开始可控。

## 读者前提与学习目标

读这一条前，应已知道混响的干湿比例和预延迟各改变什么，也明白高频和瞬态会随距离被空气与房间削弱。不必搭出真实的物理房间，但要能闭眼指出声部的大致距离。读完应能做到：划分前景、中景、背景；用共享空间而不是每轨一个空间建立距离；在层次不够时先删乐器而不是先加效果。相关术语可回查 [[glossary:reverb]] 与 [[glossary:delay]]，鼓组背景可回查 [[instrument:drum-kit]]。

## 问题

所有轨都贴在同一平面，音量再准也会挤。远近不是玄学，它由电平、频段、瞬态与混响共同决定。

拥挤感的根源是各声部用了同一套距离线索：同样的高频、同样的瞬态、同样的混响量。即使电平排得很好，听感仍像所有东西都贴在前额。制造层次就是让不同声部使用不同的距离线索组合，而不是把某一轨单纯推小声。

## 目标与判断

前景是主唱、主奏与底鼓；中景是节奏吉他与和弦；背景是铺底、氛围与尾音。判断标准是闭上眼能指出每个声部的大致距离，而不是每件都听得清。远不等于小声，近也不等于加高频。层次靠关系，不靠堆叠。

前景、中景、背景是常用的划分起点，不是固定编制：一首只有钢琴和人声的歌同样有远近。判断方法是闭眼听，看能否指出声部的大致位置，而不是每件细节都清楚。远不等于小声，一个远的背景声部可以在电平上不低，只是高频少、瞬态软、混响多；近也不等于加高频。层次是关系，靠对比成立，堆更多乐器只会让关系更乱。

```image
{"src":"assets/images/prod-depth-and-layering.svg","alt":"前后层次的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Front-to-Back Depth: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先给声部分组：哪些属于前景、中景、背景，写下理由。
2. 对背景轨先降低高频、软化瞬态，再加一段短混响。
3. 对前景保持较少混响和较多干声，必要时用预延迟把主唱与房间分开。
4. 用低切去掉远处声部的低频，避免它们占据底部的能量。
5. 优先共享一两个混响空间，而不是每轨一个。
6. 按段落调整混响发送量，副歌可以比主歌更湿，并在层次不足时先考虑删除一件乐器。

## 做法

先降背景轨的高频与瞬态，再给短混响；前景少混响、多干声。用预延迟把主唱与房间分开，用低切去掉远处声部的低频。避免每轨用不同混响，优先共享一两个空间。混响发送量按段落调整，副歌可以比主歌更湿。层次不够时，先删掉一件乐器，再考虑加效果。

背景轨的处理顺序有讲究：先削高频和瞬态建立距离，再补混响把它放远。前景保持干声，预延迟让人声与房间分开，既清楚又有空间。低切去掉远处的低频，是因为高频和低频都随距离变化，远处的低频如果还满，会让人误以为它很近。共享空间让所有声部处于同一个房间，每轨一个空间会破坏这种一致性。副歌比主歌更湿是常见做法，起点而非硬规则。层次不够时先删乐器，因为做减法往往比再加效果更有效。

## 具体案例

pdmx-000450 里合唱、独唱与乐队并存，远近层次本来就有：听它能练习在不改电平的前提下辨认远近关系，可按 ID 检索核对。先找出最靠前的声部，再依次往后排，注意远近是由高频、瞬态和混响量共同告诉你的，而不是谁的声音更大。

oga-000002 是游戏场景，元素多、干湿差异大，层次容易糊；它适合检验共享空间与低切是否让背景后退。groove-000007 是慢速摇滚鼓，近场敲击与房间感的差别容易听，适合检验瞬态与混响如何共同决定距离。三条素材都真实存在，分别对应天然分层、容易糊的场景和鼓组距离，都是练习材料而非现成结论。

## 听什么

听主歌进入副歌时背景是否后退；听主唱尾音是否被混响拖住；把混响全部旁通，检查层次是否只靠音量。

副歌进来时若背景没有后退，说明段落间的混响发送没有变化。主唱尾音被混响拖得太久，会让歌词发糊，需要缩短衰减或降低发送。把混响全部旁通是一次有效检查：如果层次立刻消失，说明它只靠音量，还需要补频段和瞬态线索。下面这段合唱用来做远近对比：先听干声，再加混响听距离变化。

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"vocal","phrase":["A3","C4","E4","D4"],"label":"远近对比","label_en":"Near and far","hint":"先听干声，再加混响听距离变化","hint_en":"Hear the dry sound, then add reverb and hear the distance change"}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 以为混响越大越远 | 高频与瞬态是否仍很近 | 先削高频、软瞬态，再补混响 |
| 以为远近只靠音量 | 旁通混响后层次是否消失 | 加入频段、瞬态、混响线索 |
| 以为每轨都该有独立空间 | 是否共享一两个空间 | 统一空间，避免房间感冲突 |
| 副歌背景没有后退 | 段落间发送量是否变化 | 按段落调整混响发送 |
| 主唱尾音被拖住 | 衰减时间与发送量是否过高 | 缩短衰减或降低发送 |
| 层次不够就加乐器或效果 | 是否先做过减法 | 先删一件乐器，再考虑加效果 |

## 常见误解

以为混响越大越远；以为远近只靠音量；以为每轨都该有独立空间。距离是四类线索共同作用的结果，单靠混响或音量都会失真；每轨独立空间会让声部像在不同房间里，反而失去整体感。

## 练习与验收标准

做三个练习。第一，取一段合唱素材，先听干声，再加混响，记录距离感从哪里开始变化。第二，把一首歌的声部分成前景、中景、背景三类，写出每类的电平、高频、瞬态和混响策略。第三，把混响全部旁通，判断层次是否还成立；若只剩音量差，补上其他线索再听一次。

验收标准是：能闭眼指出声部的大致距离；能用四个线索解释某个声部为什么显得远；能在层次不足时先想到删乐器而不是加效果。做到这三点，前后层次就从模糊的听感变成了可设计的组合。
:::

::: en
When every track sits on the same plane, accurate levels still feel crowded. Distance is not mysterious. It comes from level, spectrum, transients and reverb together. Treat it as a combination of four controls rather than one fader and layering starts to become controllable.

```image
{"src":"assets/images/prod-depth-and-layering-en.svg","alt":"前后层次的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Front-to-Back Depth: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know what a reverb's wet/dry ratio and pre-delay each change, and that high frequencies and transients are weakened by air and room with distance. You need not build a physical room, but you should point to a part's approximate distance with eyes closed. By the end you should be able to: assign foreground, midground and background; use one or two shared spaces rather than one per track; and delete a part before adding an effect when depth is missing. Revisit [[glossary:reverb]] and [[glossary:delay]] for terminology, and [[instrument:drum-kit]] for drum background.

## The problem

When every track sits on the same plane, accurate levels still feel crowded. Distance is not mysterious. It comes from level, spectrum, transients and reverb together.

Crowding comes from every part using the same distance cues: the same highs, the same transients, the same reverb amount. Even with well-ordered levels, the result feels as if everything is pasted on your forehead. Creating depth means giving different parts different combinations of distance cues, not simply turning one track down.

## Goal and judgement

Foreground is lead vocal, solo line and kick. Midground is rhythm guitar and chords. Background is pads, atmosphere and tails. The test: with eyes closed, you can point to roughly where each part sits, without needing to hear every detail. Far does not mean quiet; near does not mean brighter. Depth comes from relationships, not from stacking more parts.

Foreground, midground and background are common starting groups, not a fixed lineup; a song with only piano and voice still has depth. Judge by closing your eyes and locating parts roughly, not by hearing every detail clearly. Far does not mean quiet: a distant background part can sit at a decent level yet sound less bright, softer in transient and wetter; near does not mean brighter. Depth is a relationship that lives on contrast, and piling on more instruments only muddies it.

## Actionable steps

1. Group the parts into foreground, midground and background, writing a reason for each.
2. On background parts, first roll off highs and soften transients, then add a short reverb.
3. Keep the foreground dry with little reverb, using pre-delay to separate the lead from the room if needed.
4. High-pass distant parts so their low end does not occupy the bottom.
5. Share one or two reverb spaces rather than giving every track its own.
6. Automate reverb sends by section; the chorus can be wetter than the verse, and when depth is missing, consider deleting a part first.

## Method

Roll off highs and soften transients on background parts, then add a short reverb. Keep the foreground dry and close. Use pre-delay to separate the lead from the room, and high-pass distant parts. Avoid a different reverb on every track; share one or two spaces. Automate reverb sends by section; the chorus can be wetter than the verse. When depth is missing, remove an instrument before adding another effect.

The order for background parts matters: cut highs and soften transients first to establish distance, then add reverb to place it farther back. Keep the foreground dry; pre-delay separates the voice from the room so it stays clear while still having space. High-pass distant lows because low frequencies also carry distance cues, and a full bottom on a far part makes it seem near. Shared spaces put all parts in one room; one space per track destroys that unity. A wetter chorus than verse is a common starting point, not a hard rule. When depth is missing, delete a part first, since subtraction often beats another effect.

## Concrete cases

pdmx-000450 has choir, solo voice and band coexisting, with depth layers already present: use it to practise identifying near and far without changing levels. It can be checked by ID.

oga-000002 is a game scene with many elements and a large dry/wet spread, where layers easily blur; it is suited to testing whether a shared space and high-pass make the background step back. groove-000007 is slow rock drums where near-field hits and room feel are easy to hear, ideal for checking how transients and reverb together decide distance. All three are real entries covering natural layering, blurring-prone scenes and drum distance; they are practice material, not ready-made conclusions.

## What to listen for

Whether the background steps back when the chorus arrives; whether reverb drags the vocal tail; whether the layers survive with all reverbs bypassed.

If the background does not step back when the chorus arrives, reverb sends are not changing between sections. A vocal tail dragged too long makes the lyric mushy; shorten the decay or lower the send. Bypassing all reverbs is a useful check: if depth collapses, it was only level, and you need to add spectrum and transient cues. The choir below is for near/far comparison: hear the dry sound, then add reverb and hear the distance change.

```audiolab
{"type": "instrument", "gm": "Choir Aahs", "synth": "vocal", "phrase": ["A3", "C4", "E4", "D4"], "label": "Near and far", "label_en": "Near and far", "hint": "先听干声，再加混响听距离变化", "hint_en": "Hear the dry sound, then add reverb and hear the distance change"}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| More reverb assumed to mean more distance | Whether highs and transients are still near | Cut highs and soften transients first, then add reverb |
| Distance assumed to be level alone | Whether depth survives bypass | Add spectrum, transient and reverb cues |
| Every track assumed to need its own space | Whether one or two spaces could be shared | Unify spaces and avoid conflicting room feels |
| Background does not step back in the chorus | Whether sends change between sections | Automate reverb sends by section |
| Vocal tail dragged too long | Decay time and send too high | Shorten decay or lower the send |
| Missing depth answered with more parts or effects | Whether subtraction was tried | Delete a part before adding anything |

## Common misconceptions

That more reverb means more distance; that distance is only level; that every track needs its own space. Distance is the joint result of four cue families, so reverb or level alone distorts it; separate spaces make parts sound as if in different rooms and lose the sense of a whole.

## Exercises and acceptance criteria

Run three exercises. First, take a choir passage, hear it dry, then add reverb and note where the sense of distance begins to change. Second, divide a song's parts into foreground, midground and background, and write the level, high-frequency, transient and reverb strategy for each. Third, bypass all reverbs and judge whether depth survives; if only level differences remain, add the other cues and listen again.

The acceptance criteria are these: you can point to a part's approximate distance with eyes closed; you can explain with four cues why a part seems far; and, when depth is missing, you think of deleting a part before adding an effect. Reach that point and front-to-back depth turns from a vague impression into a designable combination.
:::
